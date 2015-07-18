[**SickGear Wiki**](Home): [Reporting Issues]([How-to]-Report-Issues) | **Frequently Answered Questions** | [Install Guides](Installation-Instructions)

## Frequently Answered Questions (FAQ)

* [What does "Scene numbering" do?](#scene)  
* [Does SickGear support NAS hardware?](#nas)  
* [Cannot update SickGear, Git gives FETCH_HEAD error](#fetch_head-error)
* [How to enable debug logging for better issue logging](#enable-debug-logging)
* [Reverse Proxy is not working](#reverse-proxy)
* [Releases with a different show name than listed in SickGear, and are not snatched](#not-snatched)
* [Error: Rar Not Supported: No suitable RAR unpacker installed](#error-rar)  
* [Error while searching ..., skipping: 'NoneType' object is not iterable](#object-is-not-iterable)
* [Can you please add a provider?](#can-you-please-add-a-provider)  
* [Drop down selector is unreadable due to colours on G-Chrome](#g-css-bug)  

<hr>
<a name="scene"></a>
<h4>What does "Scene numbering" do?</h4>

Scene numbering addresses the issue where released episodes are numbered differently to what the broadcast network lists them as. The [tvdb (network)](http://anonymz.com/?http://goo.gl/cJMSD) and [tvrage (scene)](http://anonymz.com/?http://goo.gl/eCxgtN) listings of American Dad highlight scene number differences.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="nas"></a>
<h4>Does SickGear support NAS hardware?</h4>

Sorry, we don't have any _pre-built_ NAS versions of SickGear.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="fetch_head-error"></a>
<h4>Cannot update SickGear, Git gives FETCH_HEAD error</h4>

error text can include...  
**"Your local changes to the following files would be overwritten by merge"**  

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
* Fresh clone
* Start SB using Syno package tool
```
cd /volume1/@appstore/sickbeard-custom/var
rm -Rf SickBeard
/volume1/@appstore/git/bin/git clone https://github.com/SickGear/SickGear.git SickGear
```
  
  
_Other Systems or if the above fails:_  
* From commandline, and in your sickgear folder run:
```
git reset --hard origin/master
```


<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="enable-debug-logging"></a>
<h4>How to enable debug logging for better issue logging</h4>

Shutdown SickGear, and edit the config.ini in your favourite editor. Add debug=1 in the configuration in the very first line and start SickGear. 
Once the error happens again, use the logfile, paste it on [pastebin] (http://pastebin.org) or an equivalent site and create, or update your issue.

Don't forget to remove the debug line once you're done as the output can be too much.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="reverse-proxy"></a>
<h4>Reverse Proxy is not working</h4>

Make the following changes to your config.ini file:
* _web_host=0.0.0.0_
* _localhost_ip=[your LAN IP]_

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="not-snatched"></a>
<h4>Releases with a different show name than listed in SickGear, and are not snatched</h4>

If you encounter releases that use different show name than the one from TVDb or TVRage that SickGear uses, you can add a Scene Exception to your show [Go to Show, Edit Show] with the name that the releases are using. 

A common use case is when a TVDb show has a name without a year (i.e. _Revolution_), while releases add the year that the show premiered (i.e. _Revolution (2012)_)

SickGear will now recognize this show by the official and all scene exception names you provide.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="error-rar"></a>
<h4>Error: Rar Not Supported: No suitable RAR unpacker installed</h4>

SickGear has ability to unpack RAR archived releases but is distributed without an OS-specific UNRAR binary. If you get this error, download a RAR binary and place it in _SickGear/lib/unrar2/_

RAR Binary for...
* Windows: [UNRAR for Windows] (http://www.rarlab.com/rar/unrarw32.exe)
* Linux x32: [UNRAR for Linux x32] (http://www.rarlab.com/rar/rarlinux-4.1.1.tar.gz)
* Linux x64: [UNRAR for Linux x64] (http://www.rarlab.com/rar/rarlinux-x64-4.1.1.tar.gz)
* Mac OS X: [UNRAR for OS X] (http://www.rarlab.com/rar/rarosx-5.1.b3.tar.gz) **DEAD LINK** - then _chmod +x unrar_ in Terminal.
* For other platforms: http://www.rarlab.com/rar_add.htm

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="object-is-not-iterable"></a>
<h4>Error while searching ..., skipping: 'NoneType' object is not iterable</h4>

Close SickGear, then delete _cache.db_ in your SickGear directory. This may solve the problem. 

If you still have the same issues, search the repository for the error message (without the specific provider name) and if there's an open issue, copy your log (at Debug level). If no such issue exists, open a new one. 

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="can-you-please-add-a-provider"></a>
<h4>Can you please add a provider?</h4>

Before raising a request, please check that the provider meets the following requirements  
  
1) Is an English site providing English torrents  
2) Has an API (JSON based)  
3) Can provide the devs with an invite to the site  
  
Final words...
* Be aware that a provider may be rejected regardless of its availability in other places  
* SG devs have final say. Want to moan? Go elsewhere, we have zero need for attitude  
  
<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="g-css-bug"></a>
<h4>Drop down selector is unreadable due to colours on G-Chrome?</h4>
 

Edit: 25 Oct 2015 ... confirmed Google Chrome version 46.0.2490.80 was the first release to contain the fixed CSS code.
 
The drop down selectors in some place are incorrectly coloured on version 45 of the Chromium browser, the issue has been
confirmed by the G developers and fixed for version 47. We suggest you use another browser until released (Sep 2015).
 
Further reading... <a title="Issue 526077" href="https://code.google.com/p/chromium/issues/detail?id=526077">Issue 526077</a>
 
<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>