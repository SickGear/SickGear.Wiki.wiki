**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## Windows 7 and newer

The following 5 step installation guide should take no longer than 10 mins to complete.  
<img src="images/networkblank.png" width="64px" height="1px" alt="" />  
  
#### Requirements..  
* [Git for Windows](http://anonymz.com/?https://git-for-windows.github.io/), click 'Download', scroll down, then choose a 32 or 64 bit exe  
* [ActiveState Python 2.7.13](http://anonymz.com/?https://www.activestate.com/activepython/downloads) series (**not 3.x**). Save on install to host (not network drive)  
  
<img src="images/networkblank.png" width="64px" height="1px" alt="" />
  
1) Install Git for Windows, noting the location where Git will be installed for the [post installation](https://github.com/SickGear/SickGear.Wiki/wiki/Install-SickGear-%5B1%5D-Windows#post-installation) stage  
Use the default install options **except** the highlighted changes in the following screenshots...  

|Git options to change during installation|
|:---------------------:|
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear.Wiki/images/install-[1]-git-01.png" /> |
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear.Wiki/images/install-[1]-git-02.png" /> |
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear.Wiki/images/install-[1]-git-03.png" /> |  
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear.Wiki/images/install-[1]-git-04.png" /> |  
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear.Wiki/images/install-[1]-git-05.png" /> |  
| <img align="center" src="https://raw.githubusercontent.com/wiki/SickGear/SickGear.Wiki/images/install-[1]-git-06.png" /> |  
  
<a title="top" href="#windows-7-and-newer"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>
  
2) **Skip** to *fresh installation<sup>*</sup>* if Python is not installed. 
Otherwise, the following steps list existing Python modules to reinstall later and backoff the existing Python install. 
You must exit everything that uses the existing Python installation, then at a command prompt, enter...
  * `md c:\py27inf && cd c:\py27inf`
  * `pip list >piplist.txt && type piplist.txt` ...*to save list of existing python modules<sup>a1</sup>*
  * `move c:\python27 c:\python27_orig` ...*to create space for the new install*

**fresh installation<sup>*</sup>**
* Install the downloaded ActiveState Python (use the default install options)
* Verify the Python installation, open a new command prompt **as Administrator** and enter...
  * `python -V`  ... (Capital V) *and make sure that* **Python 2.7.13** is displayed in the console
  * `python -m pip list` ...*to view current installed python modules*

  A fresh install will typically list python modules...
```
    astronomia (0.4.1)
    Baker (1.3)
    colorama (0.3.7)
    coverage (4.3.4)
    filelike (0.4.1)
    MarkupSafe (0.23)
    pip (9.0.1)
    py (1.4.32)
    pyflakes (1.5.0)
    pyparsing (2.1.10)
    pypiwin32 (219)
    pytest (3.0.5)
    python-dateutil (2.6.0)
    requests (2.12.5)
    setuptools (33.1.1)
    simplejson (3.10.0)
    six (1.10.0)
    tappy (0.9.2)
    virtualenv (15.1.0)
```
  
* Install and verify some modules<sup>a2</sup>...  
  You **will** get errors and fail if you do not open the command prompt **as Administrator**  
  * `python -m pip install -U pip`
  * `python -m pip install -U pyopenssl`
  * `python -m pip install -U virtualenv`
  * `easy_install ndg-httpsclient`
  * `easy_install cheetah`
  * `easy_install lxml`
  * `python -m pip list`
  
You may find "Requirement already up-to-date" - meaning everything is fine, just continue with the next items in the list.
  
Once done, you may reference the piplist.txt<sup>a1</sup> file to re-install<sup>a2</sup> any required modules into this new install.

8 Mar 2017, with the added modules, expect a list similar to the following...  
```
    appdirs (1.4.3)
    astronomia (0.4.1)
    Baker (1.3)
    cffi (1.9.1)
    cheetah (2.4.4)
    colorama (0.3.7)
    coverage (4.3.4)
    cryptography (1.7.2)
    enum34 (1.1.6)
    filelike (0.4.1)
    idna (2.5)
    ipaddress (1.0.18)
    lxml (3.7.3)
    markdown (2.6.8)
    MarkupSafe (0.23)
    ndg-httpsclient (0.4.2)
    packaging (16.8)
    pip (9.0.1)
    py (1.4.32)
    pyasn1 (0.2.3)
    pycparser (2.17)
    pyflakes (1.5.0)
    pyOpenSSL (16.2.0)
    pyparsing (2.2.0)
    pypiwin32 (219)
    pytest (3.0.5)
    python-dateutil (2.6.0)
    requests (2.12.5)
    setuptools (34.3.1)
    simplejson (3.10.0)
    six (1.10.0)
    tappy (0.9.2)
    virtualenv (15.1.0)
```  
  
ActiveState Python 2.7.13 deprecated the following...
```  
    pypm (1.4.3)
    pythonselect (1.3)
    pywin32 (218.3)
```  
(so far, there has been no loss of function without the above 3 items)  
  
**tip**: to update modules later on in time, from an Administrator cmd prompt  
  * `python -m pip install -U pip`
  * `python -m pip install -U cryptography`
  
cryptography may also upgrade setuptools, enum34, ipaddress, pyasn, six, idna, cffi, and pycparser  
Therefore, only the following may need individual upgrades...  
  * `python -m pip install -U ndg-httpsclient`
  * `python -m pip install -U pyOpenSSL`
  * `python -m pip list`
  
<a title="top" href="#windows-7-and-newer"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>
  
3) Create folders for SG, its data, then fetch its files  
  * `md c:\SickGear && cd c:\SickGear`
  * `md data`
  * `git clone https://github.com/SickGear/SickGear`  
  
**tip**: reboot Windows if the git command is not found
  
<a title="top" href="#windows-7-and-newer"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>
  
##### Note: Do NOT use vbs scripts to start SG, they're a 100% nonsense, instead simply...  
(Running Python as a Windows service (SCM) is not recommended or supported)  
    
4) Create a SickGear shortcut... right click on the desktop, select 'New'/'Shortcut', in 'Location' enter  
  * `pythonw.exe C:\SickGear\SickGear\SickBeard.py --datadir "c:\SickGear\data"`  
    
Click Next and Finish.   (Tip: You can enter the above in a console window to test - it is that simple).  
    
Alternatively; if you want to see a SickGear console output window, enter 'Location' above as...  
  * `python.exe C:\SickGear\SickGear\SickBeard.py --datadir "c:\SickGear\data"` (no 'w')  
    
It failed? Run ```python -V``` and make sure you are _not_ trying to use Python version 3.x.x ;)
  
<a title="top" href="#windows-7-and-newer"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>
  
5) Copy the shortcut to your startup folder to auto run each bootup, double click it to run now

Nearly done, you can access SickGear at http://localhost:8081  
  
  
##### Post installation
In SickGear, at page /config/general/advanced set 'Git executable path' to that noted in step 1...  
 E.g. ```C:\Program Files (x86)\Git\bin\git.exe```
  
  
All Done - now go play  
  
***