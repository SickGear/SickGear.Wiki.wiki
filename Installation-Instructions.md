[**SickGear Wiki**](Home): [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | **Install Guides**

## SickGear Installation

1. [Ubuntu](#ubuntu)
2. [CentOS / RHEL / Fedora](#centos)
3. [Arch Linux](#arch)
4. [Synology](#synology)

These guide were kindly donated by stepjohn (1-2), alazare619 (3), ItsMike (4), thanks guys.

<hr>
<a name="ubuntu"></a>
### 1. Ubuntu
Update first

```bash 
sudo apt-get update
````
Install the dependencies that are required

```bash 
sudo apt-get install python-cheetah unrar-free git -y
```

Clone the repository to where you want to install it, in this case /opt/SickGear
Please update the commands with the user you wish to run SickGear as.
In this case it's going to be **user1**.

```bash 
sudo git clone https://github.com/SickGear/SickGear.git /opt/SickGear
sudo chown user1 -R /opt/SickGear
```
Start SickGear

```bash
sudo -u user1 python /opt/SickGear/SickBeard.py 
```
You should be able to access SickGear at http://localhost:8081.

If you want SickGear to start at boot.

```bash 
sudo nano /etc/init/SickGear.conf
```
Copy and paste the following into the file.
```bash
description "Upstart jobs for SickGear"

setuid user1

start on runlevel [2345]
stop on runlevel [016]

respawn

exec /opt/SickGear/SickBeard.py

```
Now make sure SickGear isn't running and start the service.

Run the service

```bash
sudo service SickGear start
```

All done, you can access SickGear at http://localhost:8081

***

<a name="centos"></a>
### 2. CentOS / RHEL / Fedora

The installation should also be applicable to RHEL 6 and Fedora (12, 13, or 14) with minimal changes.

The installation assumes that you're not using the root user to install/run SickGear - the entries for **user:group** throughout the document will have to be modified to match your user configuration.

1. Install rpmFusion non-free repository 
    The repository is needed for unrar installation

   ```bash
   sudo rpm -ivh http://download1.rpmfusion.org/nonfree/el/updates/6/i386/rpmfusion-nonfree-release-6-1.noarch.rpm
   ```

2. Install prerequisites

   ```bash
    sudo yum install python-cheetah unrar wget git 
    ```

3. Clone SickGear git repo

    ```bash
    sudo git clone https://github.com/SickGear/SickGear.git /usr/share/SickGear
    ```

4. Set correct ownership

    ```bash
    chown -R user:group /usr/share/SickGear
    ```

5. Copy init file to system init

    ```bash
    sudo cp /usr/share/SickGear/init.fedora /etc/init.d/SickGear
    ```

6. Make init file executable

    ```bash
    sudo chmod +x /etc/init.d/SickGear
    ```

7. Modify init file

    ```bash
    sudo sed 's|/etc/sysconfig/sickbeard|/etc/sysconfig/SickGear|' -i /etc/init.d/SickGear
    ```

8. Create configuration file /etc/sysconfig/SickGear with the following content

    ```bash
    # SickGear service configuration
    
    #run Sickbeard as
    SB_USER=media
    SB_HOME=/usr/share/SickGear
    SB_DATA=/usr/share/SickGear
    SB_PIDFILE=/usr/share/SickGear/SickGear.pid
    
    #gui address, eg: \${protocol}://\${host}:\${port}/SickGear/
    protocol=http
    host='<<< hostname or IP >>>' #example host=mymachine
    port='<<<Desired Port>>>'     #example port=8081
    
    #leave blank if no username/password is required to access the gui
    username=
    password=
    
    #use nice, ionice, taskset to start SickGear
    nicecmd=
    #  example: nicecmd="nice -n 19 ionice -c3"
    ```

9. Add the sickbeard service to system services
    
    ```bash
    sudo chkconfig --add SickGear
    ```

10. Configure SickGear service to start on system startup
    
    ```bash
    sudo chkconfig SickGear on
    ```

11. Start SickGear service
    
    ```bash
    sudo service SickGear start
    ```

All done, verify that SickGear is accessible at gui address, eg: http://mymachine:8081/SickGear

Celebrate with some impromptu dancing!!

***

<a name="arch"></a>
### 3. Arch Linux

Update first

    
    sudo pacman -Sy
    sudo pacman -Syua
    

Install required dependencies

    
    sudo pacman -S python-cheetah git python2
    

Clone repository to the install path, in this case **/opt/sickgear/app/**<br>
Update commands with the user to run SickGear as, in this case **user1** and **group1**

    
    sudo mkdir -p /opt/sickgear/app
    sudo mkdir -p /opt/sickgear/data
    sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear/app
    sudo chown user1:group1 -R /opt/sickgear
    sudo chmod +x /opt/sickgear/app/startup-scripts/*
    sudo chomod -R 755 /opt/sickgear/
    

Start SickGear

    
    sudo -u user1 python2 /opt/sickgear/app/SickBeard.py  -q --daemon --nolaunch --datadir=/opt/sickgear/data
    

You should be able to access SickGear at http://localhost:8081

<br>

**To start SickGear at boot up** copy the unit file to the systemd directory
    
    sudo cp /opt/sickgear/app/startup-scripts/arch /etc/systemd/system/multi-user.target.wants/sickgear.service
    
Verify it is set to executable
    
    chmod +x /etc/systemd/system/multi-user.target.wants/sickgear.service
    
Modify the files user and groups, I use 1000 and 100 the default uid to the first user setup and the default gid
    
    sudo nano /etc/systemd/system/multi-user.target.wants/sickgear.service
    
Make sure SickGear isn't running
    
    sudo killall sick*
    

[Optional]
* Make sure there is no left over files from previous versions and forks

    ```
    ls -all /opt/
    ```

* If you see sick _anything_ other then sickgear, then remove... 

    ```
    sudo rm -rf /opt/sick<name of fork>
    ```

Run the service

    
    sudo systemctl daemon-reload
    sudo systemctl enable sickgear
    sudo systemctl start sickgear
    

All done, you can access SickGear at http://localhost:8081

***

<a name="synology"></a>
### 4. Synology

1. Open the Package Center

2. Go to Settings > General

3. Change the Trust Level to Any Publisher

4. Install Git

5. Install Sickbeard-Custom with the following options:

    ```
    Fork URL: git://github.com/SickGear/SickGear.git
    Fork branch: master
    ```
