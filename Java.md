# Install Java Development Kit for Java 8
*NOTE: These instructions are for Linux, specifically Ubuntu*
1. Check the Current Version of the JDK Already Installed
```
java -version
javac -version
```
2. Install Java
```
sudo apt install openjdk-8-jre-headless
```
3. Install Java Compiler
```
sudo apt install openjdk-8-jdk-headless
```
## Install Ant
```
sudo apt install ant
```
## Install Tomcat
1. Create a "tomcat" user
```
sudo groupadd tomcat
sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
```
2. Download Tomcat
```
cd /tmp  <-- Download file to the tmp folder
curl -O <url-to-tomcat-dist>.tar.gz
```
3. Extract and Install Tomcat into /opt/tomcat
```
sudo mkdir /opt/tomcat
sudo tar xzvf apache-tomcat-9*tar.gz -C /opt/tomcat --strip-components=1
```
4. Set Permissions for the tomcat User
```
cd /opt/tomcat
sudo chgrp -R tomcat /opt/tomcat
sudo chmod -R g+r conf
sudo chmod g+x conf
sudo chown -R tomcat webapps/ work temp/ logs
```
5. Create a systemd Service File
```
sudo update-java-alternatives -l
sudo nano /etc/systemd/system/tomcat.service
```
Copy this into the tomcat.service file, and the change <java-version> to the version of Java you are using listed under the update-java-alternatives.
```
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking

Environment=JAVA_HOME=/usr/lib/jvm/<java-version>
Environment=CATALINA_PID=/opt/tomcat/latest/temp/tomcat.pid
Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINA_BASE=/opt/tomcat
Environment=’CATALINA_OPTS=-Xms512M –Xmx1024M –server –XX:+UserParallelGC’
Environment=’JAVA_OPTS=-Djava.awt.headless=true Djava.security.egd=file:/dev/./urandom’

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

User=tomcat
Group=tomcat
UMast=0007
RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```
Reload the Daemon and Start the New Service
```
sudo systemctl daemon-reload
sudo systemctl start tomcat
sudo systemctl status tomcat
```
6. Open 8080 in Firewall, if needed
```
sudo ufw allow 8080/tcp
```
7. Setup Web Management Interface
```
sudo nano /opt/tomcat/conf/tomcat-users.xml
```
Copy these roles and user nodes into the file and enter a password:
```
<tomcat-users>
  <role rolename="admin-gui"/>
  <role rolename="manager-gui"/>
  <user username="admin" password="<password>" roles="admin-gui, manager-gui"/>
</tomcat-users>
```
# Arrays and Collections
## Mapping Lists
```
import java.util.function.Function;
import java.util.stream.Collectors;

Function<DataType In, DataType Returned> functionName = (valueIn) -> {
    valueIn.value = valueIn.value * 2;
    return valueIn;
};

arrayList = arrayList.stream().map(functionName).collect(Collectors.toList());
OR
List<DataType> newArrayList = arrayList.stream().map(functionName).collect(Collectors.toList());
```
## Filtering Lists
```
import java.util.stream.Collectors;
import java.util.function.Predicate;

Predicate<DataType> functionName = (valueIn) -> valueIn.id % 2 == 0;
arrayList = arrayList.stream().filter(functionName).collect(Collectors.toList());
OR
List<DataType> newArrayList = arrayList.stream().filter(functionName).collect(Collectors.toList());
```
```
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.function.Predicate;

Function<*DataType In*, *Predicate<DataType*> Returned> functionName = (valueIn) -> {
    return (predicateValue) -> predicateValue.id.length() > valueIn;
};

Predicate<DataType> predicateFunctionName = functionName.apply(3);

arrayList = arrayList.stream().filter(predicateFunctionName).collect(Collectors.toList());
```
# Database
## Install MySQL and Create a New User with Password
```
sudo apt install mysql-server
sudo mysql
CREATE USER '<newuser>'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON * . * TO '<newuser>'@'localhost';
FLUSH PRIVILEGES;
```