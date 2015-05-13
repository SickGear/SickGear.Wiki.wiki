[**SickGear Wiki**](Home): [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | **Install Guides**

## SickGear Upgrade ... SSL
  
Some users experience SSL connection errors that contain the following text:  
`error:14077438:SSL routines:SSL23_GET_SERVER_HELLO:tlsv1 alert internal error...`
  
* [Causes](#causes)
* [Solutions](#solutions)
* [Windows](#windows-x64-should-work-for-x86-too)
* [QNAP](#qnap)
* [Notes](#notes)
  
___
### Causes

* Your installed OpenSSL version is less than 1.0.1

___
### Solutions
Hopefully, one of the following solutions will work for you, otherwise it's search engine time. 
Architecture and system dependant files are fulfilled by the following solutions...

### Windows x64 (should work for x86 too)  
Prerequisites: For our needs, verson 2.7.9 is bundled with OpenSSL version 1.0.1j, so download [ActiveState Python](http://anonymz.com/?https://www.activestate.com/activepython/downloads) 2.7.8.10 or newer. As it turns out, Python verson 2.7.9 installs from the 2.7.8.10 listed download, go figure!
  
  
**Skip** to *fresh installation<sup>*</sup>* if Python is not installed. Otherwise, create a fresh base to install into by listing existing python modules for future reference and taking a backup... that is, exit anything that uses the existing Python installation, then at a command prompt, type...  
  * `md c:\py27inf && cd c:\py27inf`  
  * `pip list >piplist.txt && type piplist.txt` *saving list of existing python modules<sup>1</sup>*  
  * `move c:\python27 c:\python27_orig` *creating space for the new install*  
  
**fresh installation<sup>*</sup>**
* With all options enabled, install from file *ActivePython-2.7.8.10-win64-x64.msi*  
* Verify the base Python installation, open a new command prompt and type...  
  * `python -V`  *to verify that* **Python 2.7.9** *is output*  
  * `pip list` *to see current installed modules*  
  
A fresh install will typically list...  
```
    pip (1.5.6)  
    pypm (1.4.3)  
    pythonselect (1.3)  
    pywin32 (218.3)  
    setuptools (5.2)  
    virtualenv (1.11.6)  
    wsgiref (0.1.2)  
```
* Install then verify some modules<sup>2</sup>...  
  * `pip install --upgrade pyopenssl`  
  * `easy_install ndg-httpsclient`  
  * `easy_install cheetah`  
  * `pip list`  
  
With the added modules, expect a list similar to the following...  
```
    cffi (1.0.1)  
    cheetah (2.4.4)  
    cryptography (0.9)  
    enum34 (1.0.4)  
    idna (2.0)  
    ipaddress (1.0.7)  
    markdown (2.6.2)  
    ndg-httpsclient (0.4.0)  
    pip (1.5.6)  
    pyasn1 (0.1.7)  
    pycparser (2.13)  
    pyOpenSSL (0.15.1)  
    pypm (1.4.3)  
    pythonselect (1.3)  
    pywin32 (218.3)  
    setuptools (16.0)  
    six (1.9.0)  
    virtualenv (1.11.6)  
    wsgiref (0.1.2)  
```  
That's all there is to it. You are now using Python 2.7.9 with no more SSL errors. You can reference the piplist.txt<sup>1</sup> file to re-install<sup>2</sup> any required modules into this new install.

___
### Others (adapted from an original text)

1. Check you have OpenSSL 1.0.1 with `# openssl version` and **upgrade** if required.

2. **Downgrade** pyOpenSSL or **install** missing modules.

a. Downgrade pyOpenSSL (Perhaps the easiest solution for platforms with apt)
```
# sudo apt-get install --reinstall build-essential python-pip python-dev libssl-dev libffi-dev
# sudo pip2.7 install -U setuptools pip pyasn1 ndg-httpsclient pyopenssl==0.13.1
```

b. Install the Python cryptography module (**warning**: not compatible on all platforms)

The following should build and install all packages needed to use pyOpenSSL:
```
# sudo apt-get install build-essential python-pip python-dev libffi-dev libssl-dev
# wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | sudo python2
# sudo pip install -U cryptography ndg-httpsclient pyopenssl
```

c. Upgrade Python to 2.7.9

___
### Notes

* The wget line is for distros that do not have setuptools available
* If you have problems with the wget command, try the following instead:
```
# curl http://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O -L
# sudo python2 ez_setup.py
```
* `urllib3` does not run using `pyopenssl` unless `ndg-httpsclient`, `pyasn1`, and `pyopenssl` modules are installed, it does run with the standard `ssl` built into python

___
### QNAP
```
# curl https://bootstrap.pypa.io/get-pip.py -L -k | python2.7
# ipkg install openssl-dev
# pip2.7 install -U setuptools pip pyopenssl==0.13.1
```

***
### References
* Further reading: https://github.com/pyca/pyopenssl/issues/157

Apart from the Windows section, this document is adapted from original text by D Gibson.
***