# Lab 4: Zabbix Network Monitoring

Report file: `Module 6 Lab 4 Zabbix Report.docx`

## Overview

Zabbix is a network and infrastructure monitoring platform. It monitors:

- **Servers:** CPU, RAM, disk, uptime (Windows and Linux)
- **Network devices:** routers and switches through SNMP
- **Services:** Apache, MySQL, SSH, HTTP response times
- **Applications:** custom metrics through scripts or APIs

It raises alerts when a server goes down, CPU goes above a threshold, a disk is almost full, a service stops responding, or any custom threshold is crossed.

## Requirements

- A Linux server (Ubuntu/Debian) with root or sudo access
- Internet access to `repo.zabbix.com`
- A second machine or the same host with a web browser

## Steps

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

## Monitoring the Apache service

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

## CPU alert and stress test

1. Create a trigger such as `High CPU usage on {HOST.NAME}` with severity Average. The expression builder was used with `avg()` over the last `5m` on `Zabbix server: CPU utilization` and a value of `80`.
   For a threshold alert, use the `>` operator, for example `avg(/Zabbix server/system.cpu.util,5m)>80`.
2. Install and run the stress tool:

   ```bash
   sudo apt install stress -y
   stress --cpu 4 --timeout 120
   ```

3. Watch the **Global view** dashboard. In the lab, CPU rose to about 103% and a "High: CPU usage is higher than 90%" problem appeared. A 3-minute or 5-minute average can take a moment to fire.

## Verify

- `systemctl status zabbix-server` shows active (running)
- The setup wizard ends with "You have successfully installed Zabbix frontend"
- Stopping Apache creates the "Apache is DOWN" problem; starting it clears it
- The CPU stress test creates a High CPU problem

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Wizard cannot connect to the database | User privileges, or `localhost` socket issue | Use host `127.0.0.1`; re-grant privileges |
| Import error about `log_bin_trust_function_creators` | Binary logging restricts function/trigger creation | Set the flag to `1`, import again, set back to `0` |
| Log shows `Table 'zabbix.<name>' doesn't exist` | Schema was not imported | Run the schema import (step 4) |
| Server will not start | Wrong `DBPassword` | Fix `zabbix_server.conf`, restart |

---

## Notes for the report

- Replace the placeholders on the report's title page (name, course, section, professor).
- Passwords shown in the Zabbix screenshots are lab-only values; use your own strong password outside the lab.
- The report describes the screenshots in the passive voice and answers the review questions.
