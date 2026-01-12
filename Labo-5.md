Note after completing this lab : We should have installed everything with a script rather than doing it by hand. it was far more painfull the way we did it.


We chose to install librenms directly on one of our debian VM. we followed theses steps : https://docs.librenms.org/Installation/Install-LibreNMS/

**Before we can install librenms we need to check if the system is updated and then we install those important stuff** :

```
apt install acl ca-certificates curl fping git graphviz imagemagick lsb-release mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-command-runner python3-dotenv python3-pip python3-psutil python3-pymysql python3-redis python3-setuptools python3-systemd rrdtool snmp snmpd unzip wget whois
```


**Add the user "librenms" and give him rigths for the new directory**

`useradd librenms -d /opt/librenms -M -r -s "$(which bash)"`

**clone/"install" librenms**

```
cd /opt
git clone https://github.com/librenms/librenms.git
```

**set permission **

```
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

**switch to the new user and install php dependencies**

`su - librenms`

```
./scripts/composer_wrapper.php install --no-dev
exit
```

### MariaDB Configuration
Now that we installed everything, we can begin the configuration process by modifying the mariadb files dans creating a database.

`nano /etc/mysql/mariadb.conf.d/50-server.cnf`

Then we added these lines under "[mysqld]" :

```
innodb_file_per_table=1
lower_case_table_names=0
```

we need to relaunch MariaDB in order to apply these settings
```
systemctl enable mariadb
systemctl restart mariadb
```

Create a database using MariaDB for our LibreNMS using this command , then adding the SQL lignes below :

```
mysql -u root
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci; CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password'; GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost'; FLUSH PRIVILEGES;
```

### PHP
Before using LibreNMS, PHP-FPM must be properly configured. To do this, we start by duplicating the default PHP-FPM pool configuration file and adapting it specifically for LibreNMS.

```
cp /etc/php/8.4/fpm/pool.d/www.conf /etc/php/8.4/fpm/pool.d/librenms.conf
nano /etc/php/8.4/fpm/pool.d/librenms.conf
```

Once the file is opened, every occurrence of www must be replaced with librenms. Then, the following parameters are added or modified:

```
user = librenms
group = librenms
listen = /run/php-fpm-librenms.sock
```


### Nginx Configuration

To access the LibreNMS web interface, Nginx must be configured using a dedicated virtual host. We therefore create a new configuration file and insert the required server configuration.


`nano /etc/nginx/sites-enabled/librenms.vhost`


Add the following content to the file:

```
server {
    listen 80;
    server_name librenms.example.com;
    root /opt/librenms/html;
    index index.php;

    charset utf-8;
    gzip on;
    gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ [^/].php(/|$) {
        fastcgi_pass unix:/run/php-fpm-librenms.sock;
        fastcgi_split_path_info ^(.+.php)(/.+)$;
        include fastcgi.conf;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```



Important: The default Nginx configuration must be removed so that the new virtual host is used.

`rm /etc/nginx/sites-enabled/default`


### LNMS Commands Installation

To simplify LibreNMS management, we install the lnms command-line tool and enable shell auto-completion.

```
ln -s /opt/librenms/lnms /usr/bin/lnms
cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/

```

### SNMPD Configuration

SNMP must be configured to allow LibreNMS to monitor devices. We begin by copying the example configuration file and editing it.

```
cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
nano /etc/snmp/snmpd.conf
```

In this file, replace RANDOMSTRINGGOESHERE with the community string monitoring.



Next, download and install the distro script:

```
curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
chmod +x /usr/bin/distro
```

Finally, enable and restart the SNMP service:

```
systemctl enable snmpd
systemctl restart snmpd
```

LibreNMS – Terminal Setup (Step 3)

We access the LibreNMS web installer by entering the IP address configured in the Nginx server name (in our case 10.23.0.62) from another virtual machine located on the same VLAN. For testing purposes, a VM named test was used.


The interface confirms that the PHP configuration is correct. We can now proceed with the database configuration.

Database Credentials

At this stage, the database connection information must be provided, including the host, port, username, and password.


After clicking Check Credentials, the confirmation screen appears


We then select Build Database.

Choose a secure password for the admin account and complete the installation as shown below:


<img width="912" height="783" alt="Capture d&#39;écran 2026-01-11 184140" src="https://github.com/user-attachments/assets/9322e5b9-78a6-4996-b4ca-a9639874ae26" />


Once finished, log in to the LibreNMS interface:

### Adding Devices

Now that LibreNMS is operational, devices can be added for monitoring.

Initially, no devices are present.

Before adding them via the LibreNMS interface, we prepare two machines with SNMP installed: the test VM and a second VM named bomb.

On each VM, update the system and install SNMP:

```
apt update
apt install snmp
```



Edit the SNMP configuration file:

`nano /etc/snmp/snmpd.conf`


Add or modify the following lines:

`rocommunity ip-address`
(Use the IP address of the main LibreNMS VM. The rocommunity6 option is not required since IPv6 is not used.)

<img width="992" height="653" alt="Capture d&#39;écran 2026-01-12 112350" src="https://github.com/user-attachments/assets/0f0dc868-6133-4074-9fe4-d6683b2686d3" />



`agentAddress udp:161`
(Port 161 is the default SNMP port.)

<img width="285" height="71" alt="Capture d&#39;écran 2026-01-12 112435" src="https://github.com/user-attachments/assets/c29510c8-36f7-4b6b-af2a-2eed8652597f" />


sysLocation Proxmox Name

sysContact YourName you@example.com

<img width="562" height="74" alt="Capture d&#39;écran 2026-01-12 112732" src="https://github.com/user-attachments/assets/2f6014f7-3f24-41c2-b744-49e1cc35509f" />


Restart SNMP and verify its status

Before finishing we need to set firewall rules otherwise snmp and Icmp won't work, go to Firewall > Rules and select the interface where LibreNMS is located. Add the following rules : 


It is simpler to create an alias and put it instead of the ip address 


Action | Proto | Source | Port | Destination | Port | Description
-- | -- | -- | -- | -- | -- | --
Pass | UDP | IP LibreNMS | * | IP Proxmox Nodes | 161 (SNMP) | 
Pass | ICMP | IP LibreNMS | * | IP Proxmox Nodes | * | 



Using the following command confirms that SNMP communication is working correctly across all machines:

`snmpwalk -v 2c -c librenms ip 1.3.6.1.2.1.1.5`


The device names are displayed, confirming that SNMP is functional and port 161 is open.

Devices are then added via the Add Device button in LibreNMS. (Do not do like us and just type the ip address)

<img width="895" height="756" alt="Capture d&#39;écran 2026-01-12 113130" src="https://github.com/user-attachments/assets/6dae72b7-8883-4483-b170-36d162878a8a" />


The devices now appear in the list and can be monitored without issues.


### Required Background Services

If the device status shows “never polled”, additional services must be enabled. This is resolved by configuring cron jobs and the LibreNMS scheduler.

```
cd /opt/librenms
cp dist/librenms.cron /etc/cron.d/librenms
cp dist/librenms-scheduler.service dist/librenms-scheduler.timer /etc/systemd/system/
systemctl daemon-reload
systemctl enable librenms-scheduler.timer
systemctl start librenms-scheduler.timer
```

Force an immediate poll:

```
sudo -u librenms php artisan schedule:run
sudo -u librenms ./poller.php -h all
```

<img width="1573" height="811" alt="Capture d&#39;écran 2026-01-12 121702" src="https://github.com/user-attachments/assets/cb4f3507-fa41-414c-9728-956b9d423b64" />


Adding the Proxmox Host

To monitor the actual Proxmox hypervisor, the same SNMP installation steps are followed directly on the host. SNMP connectivity is verified using snmpwalk, then the IP address is added in LibreNMS.



## "_Produce a synthesis of SNMP related concepts in particular_"
### 1.OID and MIB

MIB or Management Information base is a structured, hierarchical database that defines managed objet in a network device when monitoring with SNMP. 
OID or Object Identifier indentify objects in the MIB. It is a unique path that identify a precise object (exemple : 1.3.6.1.2.1.1.5.0)

### Authentication and community
In SNMPv1 an v2 the manager and the agent use a password to authentificate each other but it is not encrypted so it is not realy secured. This password is the community string.
There is the public community and private community. Public being read-only and private is read-write

### The benefits of SNMPv3
SNMPv3 replace all of that with : 
- users
- passwords
- encryption

No more communities


### SNMP Traps

There is SNMP GET/WALK where the manager ask the agent what's going on and then there is SNMP Trap where the agent alerts the manager on its own (automatic). A good exemple of that would be if the CPU is throttling then the agent would send a trap to the manager to alert of this situation.
Trap = OID + details + severity

bibliography : 
https://www.paessler.com/it-explained/what-is-an-snmp-community-string
https://www.paessler.com/it-explained/snmp-mibs-and-oids-an-overview#what-are