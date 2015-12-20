**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## Debian(confirmed with Jessie) with Pyenv : SickGear Install Guide


<hr>
<h4>Python development dependencies</h4>  
  
You need to install development dependencies for python manually. This guide doesn't
cover those. Usually this means that you need a working compiler and standard headers.  
Debian / Ubuntu:
```
# apt-get install curl git-core build-essential libsqlite3-dev libbz2-dev libreadline-dev libssl-dev zlib1g-dev

BUILD FAILS ? Check your dependencies.
```

<hr>
<a name="install"></a>
<h4>Installation</h4>

First, clone the repository. Please update the commands with the user you wish to run SickGear as,
in this case, the commands below are run logged in as **user1**
```
sudo mkdir -p /opt/sickgear/data
sudo chown user1 -R /opt/sickgear
git clone https://github.com/SickGear/SickGear.git /opt/sickgear/app
```

(To build Python) Install pyenv (can take a few minutes to build)
```
git clone https://github.com/yyuu/pyenv /opt/sickgear/.pyenv
```

Install the desired python version (here it is 2.7.13 - Date: 22, Dec 2016)
```
PYENV_ROOT=/opt/sickgear/.pyenv /opt/sickgear/.pyenv/bin/pyenv install 2.7.13
```

Install SickGear dependencies
```
cd /opt/sickgear/app
/opt/sickgear/.pyenv/versions/2.7.13/bin/pip install --upgrade pip
/opt/sickgear/.pyenv/versions/2.7.13/bin/pip install --upgrade pyopenssl ndg-httpsclient virtualenv lxml
/opt/sickgear/.pyenv/versions/2.7.13/bin/pip install -r requirements.txt
```

To start SickGear at boot, here is the systemd approach...
```
sudo cp /opt/sickgear/app/init-scripts/init.systemd /etc/systemd/system/sickgear@.service
```
Edit the copied /etc/systemd/system/sickgear@.service file  
* replace user=sickgear and group=sickgear to fit your set up (e.g. user1)  
* replace the entire line `ExecStart=/usr/bin/python2` with the following pyenv line...  
```
ExecStart=/opt/sickgear/.pyenv/versions/2.7.13/bin/python2 /opt/sickgear/app/SickBeard.py --systemd --datadir=/opt/sickgear/data --port=%I
```

Enable the unit file and define the port that you want sg to run with...
```
sudo systemctl enable sickgear@8081
```
Expect output similar to...
```
Created symlink from /etc/systemd/system/multi-user.target.wants/sickgear@8081.service to /etc/systemd/system/sickgear@.service.
```
Let's go...
```
sudo systemctl daemon-reload
sudo systemctl start sickgear@8081
sudo systemctl status sickgear@8081
```

Alternatively, to start SickGear without systemd...
```
/opt/sickgear/.pyenv/versions/2.7.13/bin/python2 /opt/sickgear/app/SickBeard.py --datadir=/opt/sickgear/data
```

With either approach... you can access SickGear at `http://localhost:8081` (`http://server:8081`)
***
