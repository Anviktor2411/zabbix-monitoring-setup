# Zabbix Monitoring Server Setup

Zabbix monitooringu serveri seadistamine Debian VM-il. Projekt kooli praktikumi raames.

## Stack

- **OS**: Debian 12
- **Monitoring**: Zabbix 6.x
- **Database**: MySQL
- **Virtualisatsioon**: VMware / VirtualBox

## Mida teeb

- Monitoorib võrguseadmeid ja servereid (CPU, RAM, disk, network)
- Saadab hoiatusi kui midagi läheb valesti
- Web-liides statistika vaatamiseks

## Seadistus

### 1. Süsteemi ettevalmistus

```bash
sudo apt update && sudo apt upgrade -y
sudo hostnamectl set-hostname zabbixsrvvik
```

### 2. MySQL installimine

```bash
sudo apt install mysql-server -y
sudo mysql
```

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'parool';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 3. Zabbix installimine

```bash
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4+debian12_all.deb
sudo dpkg -i zabbix-release_6.0-4+debian12_all.deb
sudo apt update
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y
```

### 4. Andmebaasi skeem

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | sudo mysql -u zabbix -p zabbix
```

### 5. Zabbix serveri konfiguratsioon

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

Muuda:
```
DBPassword=parool
```

### 6. Teenuste käivitamine

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

### 7. Web-liides

Ava brauseris: `http://server-ip/zabbix`  
Vaikimisi kasutaja: `Admin` / parool: `zabbix`

## Õpitud

- Zabbix serveri ja agendi arhitektuur
- MySQL andmebaasi seadistamine monitooringu jaoks
- Linux teenuste haldamine (`systemctl`)
- Võrguseadmete monitooring SNMP kaudu
