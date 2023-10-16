# Pandora FMS
<p align="center">
<img src="https://github.com/MicahKezar/SEC-480/assets/71364527/e3ac26f1-2506-476d-a4ee-acef51114e1c" data-canonical-src="https://github.com/MicahKezar/SEC-480/assets/71364527/e3ac26f1-2506-476d-a4ee-acef51114e1c" width="500" height="500" />
</p>



## What is Pandora FMS? 
Pandora FMS is a network monitoring tool that allows you to see the status and performance across various devices and applications. It supports both Windows and Linux installations. There are various Pros and Cons to using Pandora FMS.

### Pros:
- Highly Customizable
- Scalable
- Notifications
- Community Edition (Free)
- Good Documentation provided by Pandora FMS

### Cons:
- VERY Complex Configuration
- Potentially Resource Intensive
- Complex UI
- No Third Party Integration
- Small Community surrounding Pandora FMS

# Remote Code Execution
In Pandora FMS v7.0NG.742, there is an [Authenticated Remote Code Execution exploit](https://www.exploit-db.com/exploits/50961) that allows authenticated administrators to upload malicious PHP scripts, and execute them via base64 decoding of the file location. This is a pretty massive vulnerability that has exploits crafted for it.

## Installing Pandora FMS v7.0NG.742
[Here](https://sourceforge.net/projects/pandora/files/Pandora%20FMS%207.0NG/742_FIX_PERL2020/) is the link to the specific version of Pandora FMS we need. You can select from Debian/Ubuntu, CentOS, SUSE, Windows, or you can Tarball it. For this project in specific, we will be running Ubuntu 22.04.

Once your file (in this case, .deb) is done installing, we can run these commands:
```
sudo apt-get -f install
sudo dpkg -i pandorafms.agent_unix_7.0NG.742.deb
```

Now we need to make sure a few services are installed so Pandora can work properly.

### Install Apache2
```
sudo apt-get update
sudo apt install apache2
```

Now we need to make sure it's running.
```
sudo systemctl start apache2.service
sudo systemctl status apache2.service
```

### Install MariaDB
```
sudo apt install mariadb-server mariadb-client
sudo systemctl start mariadb.service
sudo systemctl status mariadb.service
sudo mysql_secure_installation
sudo systemctl mysql restart
```
Now we need to configure the Database

```
sudo mysql -u root -p
USE mysql;
UPDATE USER SET plugin='mysql_native_password' WHERE User='root';
FLUSH PRIVILEGES;
EXIT;
sudo nano /etc/pandora/pandora_server.conf
```