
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
