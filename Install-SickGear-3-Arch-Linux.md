[**SickGear Wiki**](Home): [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | **Install Guides**

## SickGear Install Guide ... Arch Linux

### 3. Arch Linux

Update first

    
    sudo pacman -Sy
    sudo pacman -Syua
    

Install required dependencies

    
    sudo pacman -S python-cheetah git python2
    

Clone repository to the install path, in this case **/opt/sickgear/app/**<br>
Issue the following commands with credentials to run SickGear under, the example shows **[user]** and **[group]**

    
    sudo mkdir -p /opt/sickgear/app
    sudo mkdir -p /opt/sickgear/data
    sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear/app
    sudo chown [user]:[group] -R /opt/sickgear
    sudo chmod +x /opt/sickgear/app/startup-scripts/*
    sudo chomod -R 755 /opt/sickgear/
    
* [user] should be replaced with a user of your choice, e.g. PVR
* [group] should be replaced with a group of your choice, e.g. apps

Start SickGear

    
    sudo -u [user] python2 /opt/sickgear/app/SickBeard.py  -q --daemon --nolaunch --datadir=/opt/sickgear/data
    
* [user] should be replaced with a user of your choice, e.g. PVR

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