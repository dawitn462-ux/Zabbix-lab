# NetOps Academy: Module 6 Labs

Lab write-ups for Module 6. Each lab has a short overview, the commands used, how to verify the result, and notes from the screenshots.

| Lab | Topic | Report file |
|-----|-------|-------------|
| Lab 4 | Zabbix 7.0 monitoring server: install, Apache check, CPU alert | `Module 6 Lab 4 Zabbix Report.docx` |
| Lab 6 | Fail2Ban: automatic blocking of SSH brute-force attempts | `Module 6 Lab 6 Fail2Ban Report.docx` |

---

## Lab 4: Zabbix Network Monitoring

### Overview

Zabbix is a network and infrastructure monitoring platform. It monitors:

- **Servers:** CPU, RAM, disk, uptime (Windows and Linux)
- **Network devices:** routers and switches through SNMP
- **Services:** Apache, MySQL, SSH, HTTP response times
- **Applications:** custom metrics through scripts or APIs

It raises alerts when a server goes down, CPU goes above a threshold, a disk is almost full, a service stops responding, or any custom threshold is crossed.

### Requirements

- A Linux server (Ubuntu/Debian) with root or sudo access
- Internet access to `repo.zabbix.com`
- A second machine or the same host with a web browser

### Steps

1. **Add the Zabbix repository**

   ```bash
   wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-2+ubuntu$(lsb_release -rs)_all.deb
   sudo dpkg -i zabbix-release_7.0-2+ubuntu$(lsb_release -rs)_all.deb
   sudo apt update
   ```

   In the lab screenshots, the equivalent package `zabbix-release_latest+debian12_all.deb` was used.

2. **Install the server, frontend, and agent**

   ```bash
   sudo apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent
   ```

3. **Create the MySQL database and user**

   ```bash
   sudo mysql -u root -p
   ```

   ```sql
   CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
   CREATE USER 'zabbix'@'localhost' IDENTIFIED BY '<your-password>';
   GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
   SET GLOBAL log_bin_trust_function_creators = 1;
   QUIT;
   ```

4. **Import the schema** (before starting the server)

   ```bash
   zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | sudo mysql --default-character-set=utf8mb4 -uzabbix -p'<your-password>' -h 127.0.0.1 zabbix
   ```

   Then turn the flag off again in MySQL:

   ```sql
   SET GLOBAL log_bin_trust_function_creators = 0;
   ```

5. **Set the database password in the server configuration**

   ```bash
   sudo nano /etc/zabbix/zabbix_server.conf
   ```

   ```ini
   DBPassword=<your-password>
   ```

6. **Restart and enable the services**

   ```bash
   sudo systemctl restart zabbix-server zabbix-agent apache2
   sudo systemctl enable zabbix-server zabbix-agent apache2
   sudo systemctl status zabbix-server
   ```

7. **Run the web setup wizard** at `http://<server-ip>/zabbix`

   | Setting | Value |
   |---------|-------|
   | Database type | MySQL |
   | Database host | `127.0.0.1` (not `localhost`) |
   | Database name | `zabbix` |
   | User | `zabbix` |
   | Password | the password set above |

   Default login: `Admin` / `zabbix`. Change the password right away.

8. **If the wizard cannot connect**, grant the privileges again in MySQL:

   ```sql
   CREATE USER IF NOT EXISTS 'zabbix'@'localhost' IDENTIFIED BY '<your-password>';
   GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
   FLUSH PRIVILEGES;
   ```

9. **Optional: let MySQL listen on all interfaces**

   ```bash
   sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
   ```

   ```ini
   bind-address = 0.0.0.0
   ```

   This exposes the database to the network. Use a firewall and a strong password if it is kept.

### Monitoring the Apache service

1. Go to **Monitoring > Hosts**, open the host menu, and choose **Items**.
2. Create an item:
   - Name: `Apache Service Status`
   - Type: Zabbix agent
   - Key: `net.tcp.service[http,,80]`
   - Type of information: Numeric (unsigned)
   - Update interval: `30s`
3. From the host menu, choose **Triggers** and create a trigger:
   - Name: `Apache is DOWN on {HOST.NAME}`
   - Expression: `last(/Zabbix server/net.tcp.service[http,,80])=0`
4. Test it:

   ```bash
   sudo systemctl stop apache2
   sudo systemctl start apache2
   ```

   The problem should appear on the **Global view** dashboard while Apache is stopped.

### CPU alert and stress test

1. Create a trigger such as `High CPU usage on {HOST.NAME}` with severity Average. The expression builder was used with `avg()` over the last `5m` on `Zabbix server: CPU utilization` and a value of `80`.
   For a threshold alert, use the `>` operator, for example `avg(/Zabbix server/system.cpu.util,5m)>80`.
2. Install and run the stress tool:

   ```bash
   sudo apt install stress -y
   stress --cpu 4 --timeout 120
   ```

3. Watch the **Global view** dashboard. In the lab, CPU rose to about 103% and a "High: CPU usage is higher than 90%" problem appeared. A 3-minute or 5-minute average can take a moment to fire.

### Verify

- `systemctl status zabbix-server` shows active (running)
- The setup wizard ends with "You have successfully installed Zabbix frontend"
- Stopping Apache creates the "Apache is DOWN" problem; starting it clears it
- The CPU stress test creates a High CPU problem

### Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Wizard cannot connect to the database | User privileges, or `localhost` socket issue | Use host `127.0.0.1`; re-grant privileges |
| Import error about `log_bin_trust_function_creators` | Binary logging restricts function/trigger creation | Set the flag to `1`, import again, set back to `0` |
| Log shows `Table 'zabbix.<name>' doesn't exist` | Schema was not imported | Run the schema import (step 4) |
| Server will not start | Wrong `DBPassword` | Fix `zabbix_server.conf`, restart |

---

## Lab 6: Fail2Ban

### Overview

Fail2Ban monitors log files (such as `/var/log/auth.log`, or the systemd journal) and bans IP addresses that show malicious behavior, such as too many failed SSH logins.

How it works:

1. Someone tries to SSH in with a wrong password several times
2. Fail2Ban detects the failures in the log
3. It adds a firewall rule (iptables) to block that IP
4. After the ban time, the IP is unbanned automatically

Key terms:

| Term | Meaning | Lab value |
|------|---------|-----------|
| Jail | Rule set for one service (SSH, Apache, FTP) | `sshd` |
| `maxretry` | Failures allowed before a ban | `3` |
| `findtime` | Window in which failures are counted | `10m` |
| `bantime` | How long the IP stays banned | `5m` |

### Steps

1. **Install Fail2Ban**

   ```bash
   sudo apt install fail2ban -y
   ```

2. **Create the local configuration** (never edit `jail.conf` directly, because updates can overwrite it)

   ```bash
   sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
   sudo nano /etc/fail2ban/jail.local
   ```

   In the `[sshd]` section:

   ```ini
   [sshd]
   enabled = true
   port = ssh
   maxretry = 3
   findtime = 10m
   bantime = 5m
   ```

3. **Restart and check the service**

   ```bash
   sudo systemctl restart fail2ban
   sudo systemctl status fail2ban
   ```

4. **Trigger the ban** from a second machine with three wrong passwords:

   ```bash
   ssh <user>@<server-ip>
   ```

   Fail2Ban runs silently. No error is shown, and further connection attempts from the banned address are blocked.

5. **Verify the ban**

   ```bash
   sudo fail2ban-client status sshd
   ```

   In the lab, the jail showed 3 total failed, 1 currently banned, and the banned IP `192.168.6.130`.

6. **Unban**

   ```bash
   sudo fail2ban-client unban <ip-address>
   sudo fail2ban-client unban --all
   ```

7. **Review the log as forensic evidence**

   ```bash
   sudo tail -50 /var/log/fail2ban.log
   ```

   The log shows the jail start-up settings (`maxRetry`, `findtime`, `banTime`), each `Found` failure with its timestamp, and the `Ban` entry.

### Verify

- `systemctl status fail2ban` shows active (running)
- `fail2ban-client status sshd` lists the offending IP after three failures
- `fail2ban.log` shows three `Found` lines followed by a `Ban` line

### Notes

- The jail in the lab read the systemd journal (`_SYSTEMD_UNIT=ssh.service + _COMM=sshd`) rather than `/var/log/auth.log`.
- Fail2Ban also ships jails for other services, such as Apache (`apache-auth`) and FTP servers.
- It reduces the attack surface in real time without human intervention, which supports risk mitigation.

---

## Notes for the reports

- Replace the placeholders on each report's title page (name, course, section, professor).
- Passwords shown in the Zabbix screenshots are lab-only values; use your own strong password outside the lab.
- Each report describes the screenshots in the passive voice and answers the review questions for its lab.
