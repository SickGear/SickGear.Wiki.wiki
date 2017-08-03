**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## onTxComplete - A script for Windows torrent clients

The SickGear autoProcessTV folder has a batch file for torrent clients called onTxComplete.bat

This batch file copies select files to an isolated location for SickGear to post process with the 'Move' episode method so that seeding files are no longer post processed over and over, **using this greatly improves overall performance**.

#### Supported Windows clients
* Deluge clients 1.3.15 and newer clients
* qBittorrent 3.3.12 and newer clients
* Transmission 2.84 and newer clients
* uTorrent 2.2.1 and newer clients

## How it works
Simply...
* Completed downloads are copied from a seeding location to an isolated location
* SickGear will 'Move' processed content from isolation to the final show location

The script is controlled using up to 4 input parameters...  

*param1* = Isolation path where to copy completed downloads for SickGear to process.  
This path should be created on first run, if not, create it yourself.  
This value *must* ..  
1) be different to the path where the client saves completed downloads  
2) be configured in SickGear, see step (a) below  

*param2* = This filter value is compared with either a client set label, or the tail of the path where the client downloaded seeding file is located. Every download is skipped except those that compare successfully with this value. Therefore, your manual or other downloads will be ignored

*param3* = Client set downloaded item category or label (e.g. `%L`)

*param4* = Client set downloaded item content path (e.g. `%F` or `%D\%F` etc)

The values of *param3* and *param4* can be found documented in the download client or at the client website. Other clients may be able to replace param3 and param4 to fit (see examples).


## To set up SickGear

a) Set /config/postProcessing/Post Processing -> "Completed TV downloads" .. to match *param1*

b) Set /config/postProcessing/Post Processing -> "Process episode method" .. to 'Move'

c) Enable /config/postProcessing/Post Processing -> "Scan and post process"

d) Enable /config/postProcessing/Post Processing -> "Postpone post processing"

e) Set /config/search/Torrent Results -> "Set torrent label/category"  
   * If using "Black hole" method or if there is no label field, then you must use client auto labeller or a torrent completed save path that ends with *param2*, for Transmission, see its note(2)


## To set up the download client

### For Deluge
Deluge clients call scripts with fixed params that prevent passing params,  
rename onTxComplete.sample.cfg as onTxComplete.cfg and edit parameters there.

A Deluge label is used to isolate SickGear downloads from everything else.

1) Enable the "Label" plugin

2) Enable the "Execute" plugin

3) In the "Execute" plugin settings `/Add Command/Event/Torrent Complete`
   set command to ... `[script dir]\onTxComplete.bat`

4) Add the label set in step (e) to Deluge, right click the label and select  
   `Label Options/Location/Move completed to/Other/` .. choose a folder created where 
   its name is identical to this label e.g. [path]\\[label] (F:\Files\SG) and set param2 in the config to match

Reference: http://dev.deluge-torrent.org/wiki/Plugins/Execute

---

### For qBittorrent
The above four parameters are used to configure and run the script.

Use one cmd from below replacing "[script dir]" with the path to the script

Set `Options/Downloads/Run an external program on torrent completion`

.. to run in windowless mode (the normal run mode used)  
* `cmd /c start "" /B [script dir]\onTxComplete.bat "F:\sg_pp" "SG" "%L" "%F"`

OR ..  
.. to run in console window mode (test mode to see console output)  
* `cmd /c start "" /min [script dir]\onTxComplete.bat "F:\sg_pp" "SG" "%L" "%F"`

---

### For Transmission
Transmission clients call scripts with fixed params that prevent passing params,  
rename onTxComplete.sample.cfg as onTxComplete.cfg and edit parameters there.

Transmission does not contain labels, instead, the set path(2) is compared to the config file param2 value to isolate SickGear downloads from everything else.

1) Edit `/Preferences/Downloading/Call script when torrent is completed`  
   ... Navigate to the script location and select it

2) Follow "To set up SickGear" instruction but at step (e), set `Downloaded files location`  
   to a created folder with name ending in the config file value of *param2*  
   For example, [path]\\[param2value] or `F:\Files\SG`

Reference: https://trac.transmissionbt.com/wiki/Scripts

---

### For uTorrent
The above four parameters are used to configure and run the script.

Use the cmd below replacing "[script dir]" with the path to the script

1) Set `Preferences/Advanced/Run program/Run this program when a torrent finishes`  
   to `cmd /c start "" /B [script dir]\onTxComplete.bat "F:\sg_pp" "SG" "%L" "%D\%F"`

It is advised to not use the uTorrent "Move completed downloads" feature because
it runs scripts before move actions complete, bad. Consider switching.

Reference: https://stackoverflow.com/a/29071224

***