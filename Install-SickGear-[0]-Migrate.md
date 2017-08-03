**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## Migrate from Sick Beard (or one of its forks)  
  
This guide shows how to migrate from the alternative Sickbeard, Sickrage, or other forks  
  
Difficulty - Easy, estimated max. time: 10 mins.  
  
##### Requirement  
If SickGear isn't installed, complete an [installation](https://github.com/SickGear/SickGear.Wiki/wiki/Installation-Instructions) for your platform then continue below...  
  
##### Either... (Method 1)
* Duplicate the Sick Beard ```/data/``` folder to a new ```<location>/data/```  
* Delete ```<location>/data/cache.db```  

##### OR (Method 2) if method 1 fails...
* Copy one ```old/sick*.db``` as ```<location>/data/sickbeard.db``` (newest largest file)  
* Copy ```old/config.ini``` to the same ```<location>/data/config.ini```  
  
where **\<location\>** must be a full absolute path and not a relative path  

Edit the new config.ini
* find for example, "sickbeard" (change to suit), modify items to fit your new installation  
* find ```encryption_version```.  If 2 then change to 0 and re-enter values for items with a title containing "password"  
  
Or if thats too much, just delete the config.ini and reconfigure your sg install from scratch.  
  
  
##### Finally, after completing a method above
* Run SickGear with.. ``` python path.to/sickbeard.py --datadir <location>/data/```  
  
where **\<location\>** must be a full absolute path and not a relative path  
  
Then display all episodes set "Wanted" ... go to ```/manage/episodeStatuses?whichStatus=3```, click "Select all" button on the left, at the top, set checked shows/epsiodes to "Ignore", then click "Go".  
After this you can decide which shows "really" should be "wanted" in the Episode Overview.  
  
***Note***: Missing poster images are filled daily at 3am. You can update sooner by using 'Force' in Daily Show Update under menu Manage/Show Processes - refresh that page after a few seconds to view the queue show data (incl. images) being updated.  

Many shows (e.g. over 50) may take some time to fetch show and image data from remote servers.

***