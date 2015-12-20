**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## Pyenv : SickGear Install Guide


* [Install](#install)


<hr>
<h4>Python development dependencies</h4>

```
You need to install development dependencies for python manually. This guide doesn't
cover those. Usually this means that you need a working compiler and standard headers

CentOS / RHEL / Fedora:
gcc is needed for RHEL, possibly others.  
# yum install patch sqlite-devel bzip2-devel readline-devel zlib-devel openssl-devel

Debian / Ubuntu:  
# apt-get install curl git-core build-essential libsqlite3-dev libbz2-dev libreadline-dev libssl-dev zlib1g-dev
```

<hr>
<a name="install"></a>
<h4>Installation</h4>

Clone the repository to where you want to install it, in this case /opt/sickgear
Please update the commands with the user you wish to run SickGear as.
In this case it's going to be **user1**.

The commands below are run as as **user1**.

```
sudo git clone https://github.com/SickGear/SickGear.git /opt/sickgear
sudo chown user1 -R /opt/sickgear
```

Install pyenv
```
git clone https://github.com/yyuu/pyenv /opt/sickgear/.pyenv
```

Install the desired python version
```
PYENV_ROOT=/opt/sickgear/.pyenv /opt/sickgear/.pyenv/bin/pyenv install 2.7.10
```

Install SickGear dependencies
```
cd /opt/sickgear && /opt/sickgear/.pyenv/versions/2.7.10/bin/pip install -r requirements.txt
```

Start SickGear

```
/opt/sickgear/.pyenv/versions/2.7.10/bin/python /opt/sickgear/SickBeard.py
```
You should be able to access SickGear at http://localhost:8081.

If you want SickGear to start at boot.  
[Ubuntu] example, you will change this to fit your OS (init.debian, init.fedora)...
```
sudo cp /opt/sickgear/init-scripts/init.ubuntu /etc/init.d/sickgear
```
then,  
```
echo "PYTHON_BIN=/opt/sickgear/.pyenv/versions/2.7.10/bin/python" | sudo tee /etc/default/sickgear
echo "RUN_AS=user1" | sudo tee -a /etc/default/sickgear
update-rc.d sickgear defaults
```

Now make sure SickGear isn't running and start the service.

Run the service

```
sudo service SickGear start
```

All done, you can access SickGear at http://localhost:8081

***
