**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## Base Arch Linux install : SickGear Install Guide  
  
There is a AUR package available...
  
https://aur.archlinux.org/packages/sickgear/
  
Thanks to the package maintainer Carl for his work on this.
  
---

Original installation steps that inspired the above AUR follow...

1) **If using a new installed Arch,** as root user, install sudo. **Otherwise, skip to step 2**
```
$ pacman -S sudo
```
2) Update the system
```
$ sudo pacman -Syu
```
3) Install required dependencies
```
$ sudo pacman -S python-cheetah git python2
```
4) As root or normal account with sudo rights, create a system user to run SickGear under
```
$ sudo useradd -r -U -s /usr/bin/nologin sickgear
```
5) Create install directories, and clone repository to the install path, in this case **/opt/sickgear/app/**<br>
```
$ sudo mkdir -p /opt/sickgear/app
$ sudo mkdir -p /opt/sickgear/data
$ sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear/app
```
6) Set up folder permissions
```
$ sudo chown -R sickgear:sickgear /opt/sickgear
$ sudo chmod -R 755 /opt/sickgear
```

Finally, start SickGear
```
$ sudo -u sickgear python2 /opt/sickgear/app/SickBeard.py -q --daemon --nolaunch --datadir=/opt/sickgear/data  
```
    
    
##### You should be able to access SickGear at http://localhost:8081
  
<br>
  
**Extra, extra... to make SickGear start at system boot up**  
1) Copy the included unit file to the systemd directory
```
$ sudo cp /opt/sickgear/app/init-scripts/init.systemd /etc/systemd/system/sickgear.service  
```
**[*Optional*]** If not using default *"sickgear"* user and group names, edit the unit file and modify `User=` and `Group=` under the [Service] stanza to your personal preference using...<br>`$ sudo nano /etc/systemd/system/sickgear.service`  
<br>
2) Make sure SickGear is not running, use the "Shutdown" item in the top right menu of the ui  

3) Install the startup service
```
$ sudo systemctl daemon-reload
$ sudo systemctl enable sickgear
```
4) Run the service
```
$ sudo systemctl start sickgear
```
All done, you can access SickGear at http://localhost:8081

##### To stop the service
```
$ sudo systemctl stop sickgear
```
or use the "Shutdown" item in the top right menu of the ui  
***
