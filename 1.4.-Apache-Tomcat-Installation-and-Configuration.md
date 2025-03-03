<br>

# Steps

### Download Apache Tomcat 9  
```bash
wget http://mirror.olnevhost.net/pub/apache/tomcat/tomcat-9/v9.0.100/bin/apache-tomcat-9.0.100.tar.gz
```
This command downloads the Apache Tomcat 9 archive from a reliable mirror. The output confirms the download progress and file size.

### Create Tomcat Directory and Extract Archive  
```bash
sudo mkdir /opt/apache-tomcat9
sudo tar xzvf apache-tomcat-9.0.100.tar.gz -C /opt/apache-tomcat9 --strip-components=1
```
These commands create the target directory and extract Tomcat files while removing the top-level folder. They prepare Tomcat for immediate use.

### List Extracted Files  
```bash
ls /opt/apache-tomcat9
```
This command lists all files in the Tomcat directory.  
**Expected output includes:**  
```
BUILDING.txt, CONTRIBUTING.md, LICENSE, NOTICE, README.md, RELEASE-NOTES, RUNNING.txt, bin, conf, lib, logs, temp, webapps, work
```

### Create Tomcat Group and User  
```bash
sudo groupadd tomcat
sudo useradd -s /bin/false -g tomcat -d /opt/apache-tomcat9 tomcat
```
These commands create a dedicated group and user for running Tomcat securely. They restrict login access while allowing proper file ownership.

### Set Ownership and Permissions for Tomcat Files  
```bash
sudo chgrp -R tomcat /opt/apache-tomcat9
sudo chmod -R g+r /opt/apache-tomcat9/conf
sudo chmod g+x /opt/apache-tomcat9/conf
sudo chown -R tomcat /opt/apache-tomcat9/{webapps,work,temp,logs}
```
These commands assign the Tomcat group and user the appropriate permissions on configuration and runtime directories. They ensure Tomcat can read its configuration and write logs securely.

### Verify Directory Permissions  
```bash
ls -ld /opt/apache-tomcat9/conf
```
This command displays the permissions for the `conf` directory.  
**Expected output example:**  
```
drwxr-x--- 2 root tomcat 4096 Feb 13 08:29 /opt/apache-tomcat9/conf
```

### Correct Ownership of Configuration Files  
```bash
sudo chown -R tomcat:tomcat /opt/apache-tomcat9/conf
ls -ld /opt/apache-tomcat9/conf
```
These commands set and then verify the correct ownership for the configuration directory. They enforce secure and proper access rights.

### Add User to Tomcat Group  
```bash
sudo usermod -aG tomcat ubuntu_user_name
newgrp tomcat
```
This command adds your Ubuntu user to the Tomcat group and refreshes group membership. It grants necessary permissions for editing Tomcat configurations.

### List Configuration Files with Permissions  
```bash
ls -l /opt/apache-tomcat9/conf
```
This command lists the files in the Tomcat configuration directory with detailed permissions.  
**Expected output snippet:**  
```
-rw-r----- 1 tomcat tomcat 12953 Feb 13 08:29 catalina.policy
...
```

### Set Execution and Read Permissions  
```bash
sudo chmod +x /opt/apache-tomcat9/conf
sudo chmod 644 /opt/apache-tomcat9/conf/server.xml
```
These commands set the correct executable and read permissions on configuration files. They ensure secure and proper execution of Tomcat.

### Configure Environment Variables  
```bash
sudo nano /etc/environment
```
Edit the file to include:
```
JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"
MAVEN_HOME="/usr/share/maven"
CATALINA_HOME="/opt/apache-tomcat9"
```
This file permanently sets the environment variables for Java, Maven, and Tomcat. It standardizes the paths used by system processes.

### Apply Environment Changes  
```bash
source /etc/environment
echo $JAVA_HOME
```
These commands reload the environment configuration and verify that `JAVA_HOME` is set.  
**Expected output:**  
```
/usr/lib/jvm/java-8-openjdk-amd64
```

### Configure Tomcat Users  
```bash
sudo nano /opt/apache-tomcat9/conf/tomcat-users.xml
```
Edit the file by adding within `<tomcat-users>`:
```xml
<user username="admin" password="password" roles="manager-gui,admin-gui"/>
```
This change enables administrative access to the Tomcat Manager interface. It is a secure and necessary configuration for Tomcat management.

### Verify Tomcat User Configuration  
```bash
grep 'admin' /opt/apache-tomcat9/conf/tomcat-users.xml
```
This command confirms the presence of the admin user entry.  
**Expected output:**  
```xml
<user username="admin" password="password" roles="manager-gui,admin-gui"/>
```

### Create Systemd Service for Tomcat  
```bash
sudo nano /etc/systemd/system/tomcat.service
```
Insert the following content:
```ini
[Unit]
Description=Tomcat 9
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat
ExecStart=/opt/apache-tomcat9/bin/startup.sh
ExecStop=/opt/apache-tomcat9/bin/shutdown.sh
Restart=always

[Install]
WantedBy=multi-user.target
```
This file defines a systemd service to manage Tomcat automatically. It guarantees Tomcat starts on boot and restarts if it fails.

### Enable and Start Tomcat Service  
```bash
sudo systemctl enable tomcat
sudo systemctl start tomcat
sudo systemctl status tomcat
```
These commands enable the Tomcat service, start it, and display its status.  
**Expected output snippet:**  
```
● tomcat.service - Tomcat 9
   Active: active (running) since Sat 2025-03-01 15:06:45 -03; 11s ago
```

### Verify Tomcat Access in Browser  
Visit the following URLs:  
- [http://localhost:8080/](http://localhost:8080/)  
- [http://localhost:8080/manager/html](http://localhost:8080/manager/html)  
These URLs open the default Tomcat page and the Manager interface for further administration.

