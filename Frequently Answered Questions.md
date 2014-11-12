## Frequently Answered Questions (FAQ)

**What does "Scene Numbering" do?**

Scene numbering fixes issues where episodes are numbered differently between the scene and the originating network. The [tvdb (network)](http://anonymz.com/?http://goo.gl/cJMSD) and [tvrage (scene)](http://anonymz.com/?http://goo.gl/eCxgtN) listings of American Dad highlight scene number differences.

**Does SickGear support NAS hardware?**

Yes. There are pre-built NAS versions of _"Sickbeard TVRage"_ now known as SickGear:
* [For QNAP](http://anonymz.com/?http://bit.ly/1j5WtdN) 
* [For Asustor](http://anonymz.com/?http://bit.ly/1pFr1rW)
* [For Thecus] (http://anonymz.com/?http://bit.ly/1fAJukV)

**Error: Rar Not Supported: No suitable RAR unpacker installed**

SickGear has ability to unpack RAR archived releases but is distributed without an OS-specific UNRAR binary. If you get this error, download a RAR binary and place it in _SickGear/lib/unrar2/_

RAR Binary for...
* Windows: [UNRAR for Windows] (http://www.rarlab.com/rar/unrarw32.exe)
* Linux x32: [UNRAR for Linux x32] (http://www.rarlab.com/rar/rarlinux-4.1.1.tar.gz)
* Linux x64: [UNRAR for Linux x64] (http://www.rarlab.com/rar/rarlinux-x64-4.1.1.tar.gz)
* Mac OS X: [UNRAR for OS X] (http://www.rarlab.com/rar/rarosx-5.1.b3.tar.gz) **DEAD LINK** - then _chmod +x unrar_ in Terminal.
* For other platforms: http://www.rarlab.com/rar_add.htm

**Releases with a different show name than listed in SickGear, and are not snatched**

If you encounter releases that use different show name than the one from TVDb or TVRage that SickGear uses, you can add a Scene Exception to your show [Go to Show, Edit Show] with the name that the releases are using. 

A common use case is when a TVDb show has a name without a year (i.e. _Revolution_), while releases add the year that the show premiered (i.e. _Revolution (2012)_)

SickGear will now recognize this show by the official and all scene exception names you provide.

**Error while searching ..., skipping: 'NoneType' object is not iterable'''**

Close SickGear, then delete _cache.db_ in your SickGear directory. This may solve the problem. 

If you still have the same issues, search the repository for the error message (without the specific provider name) and if there's an open issue, copy your log (at Debug level). If no such issue exists, open a new one. 

**How to enable debug logging for better issue logging**

Shutdown SickGear, and edit the config.ini in your favourite editor. Add debug=1 in the configuration in the very first line and start SickGear. 
Once the error happens again, use the logfile, paste it on [pastebin] (http://pastebin.org) or an equivalent site and create, or update your issue.

Don't forget to remove the debug line once you're done as the output can be too much.

**Reverse Proxy is not working**

Make the following changes to your config.ini file:
* _web_host=0.0.0.0_
* _localhost_ip=[your LAN IP]_

**Cannot update SickGear, Git gives FETCH_HEAD error**

Your local SickGear distribution may have changed, use the following commands...

_On Windows or OS X:_
```
git stash
git stash drop
git pull
```

_On Synology:_
* Stop SB using Syno package tool
* Remove current sourcecode
```
cd /volume1/@appstore/sickbeard-custom/var
rm -Rf SickBeard
```
* Fresh clone
```
/volume1/@appstore/git/bin/git clone https://github.com/SickGear/SickGear.git SickGear
```
* Start SB using Syno package tool
* Enjoy!