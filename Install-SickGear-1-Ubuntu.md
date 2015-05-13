[**SickGear Wiki**](Home): [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | **Install Guides**

## SickGear Install Guide ... Ubuntu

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