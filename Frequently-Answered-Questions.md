**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | **Frequently Answered Questions** | [Install Guides](Installation-Instructions)

## Frequently Answered Questions (FAQ)

* [A release with a different show name than listed in SickGear won't process/snatch](#not-process)
* [How to use Cookies (e.g. TD, IPT, SceneTime, etc.)](#cauth)
* [How to quickly set multiple snatches episodes as downloaded](#multiclick)
* [What does "Scene numbering" do?](#scene)
* [Cannot update SickGear, Git gives FETCH_HEAD error](#fetch_head-error)
* [Cannot switch branch](#switch_branch-error)
* [Reverse Proxy is not working](#reverse-proxy)
* [Error: Rar Not Supported: No suitable RAR unpacker installed](#error-rar)
* [Drop down selector is unreadable due to colours on G-Chrome](#g-css-bug)
* [rTorrent](#rtorrent)
* [Can you please add a provider?](#can-you-please-add-a-provider)
* [Can other languages be supported?](#other-langs)

<hr>
<a name="not-process"></a><a name="not-snatched"></a>
<h4>A release with a different show name than listed in SickGear won't process/snatch</h4>

If you encounter a release with a different show name than the one SickGear uses for display, you can add it as an alternative show name.

A common use case is a show name without a year (i.e. _Revolution_), where some releases add the premiered year of the show (i.e. _Revolution (2012)_), another is an acronym filename (i.e. TBBT).

Alternative titles are easy to spot, look in the logs for "_Must add show to SickGear..._". To add an alt, display the show details, click "Edit", then "Add" an "Alternative.Showname" as required.

SickGear will process releases named in the original and all alternative ways that you provide.
<img src="images/screenies/editshow-alt-name.gif">
Note: This image shows the original listed name in the title, in white text after "_Edit_", that is "**3%**"

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="scene"></a>
<h4>What does "Scene numbering" do?</h4>

Scene numbering addresses the issue where released episodes are numbered differently to what the broadcast network lists them as. The [tvdb (network)](http://anonymz.com/?http://goo.gl/cJMSD) listing of American Dad highlight scene number differences.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="fetch_head-error"></a>
<h4>Cannot update SickGear, Git gives FETCH_HEAD error</h4>

Example error text... **'Your local changes to the following files would be overwritten by merge'**

Reason; at least one SickGear source file has been modified, use the following commands...

##### _On Windows or OS X_
```
git stash
git stash drop
git pull
```

##### _On Synology_
* Stop SG using Syno package tool
* Remove current sourcecode
* Fresh clone
* Start SG using Syno package tool
```
cd /volume1/@appstore/sickbeard-custom/var
rm -Rf SickBeard
/volume1/@appstore/git/bin/git clone https://github.com/SickGear/SickGear.git SickGear
```


##### _Other Systems or if the above fails_
* From commandline, in the SickGear folder run:
```
git reset --hard origin/master
```


<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="switch_branch-error"></a>
<h4>Cannot switch branch</h4>

A failure to switch to the develop branch may be because there is *'not a git repository'* - or  - logs may produce the following output...
```
git checkout -f develop returned : error: pathspec 'develop' did not match any file(s) known to git
```
Possible reason: A local git repo was not yet properly set up for SickGear

<a name="switch_branch-fix"></a>
**Run the following commands to switch to use the SickGear repo...**
```
cd to_base_path_of_sickgear_files
```
If the path above does **not** contain a .git directory (check with `dir` or `ls -la`), initialize a repo...
```
git init
```
Otherwise, continue here... 
(if the line below ```git remote rm origin``` reports "fatal: No such remote: origin", that's fine, just continue)  
```
git remote rm origin
git remote add origin http://github.com/SickGear/SickGear.git
git pull -f origin
git checkout -f --track -B master remotes/origin/master
git checkout -f --track -B develop remotes/origin/develop
```

Roughly, what to expect in the display when running the above commands...
<img src="images/screenies/setuprepo.png">

When you start SickGear, your files are the latest `develop` branch files - check the About/help page.

If the above fails, best that you follow [steps to properly install SickGear](https://github.com/SickGear/SickGear.Wiki/wiki/Installation-Instructions).

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="reverse-proxy"></a>
<h4>Reverse Proxy is not working</h4>

Make the following changes to your config.ini file:
* _web_host=0.0.0.0_
* _localhost_ip=[your LAN IP]_

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
<a name="error-rar"></a>
<h4>Error: Rar Not Supported: No suitable RAR unpacker installed</h4>

SickGear has ability to unpack RAR archived releases but is distributed only with Windows UNRAR binary. If you get this error, download a RAR binary and place it in _SickGear/lib/rarfile/_

UnRAR Binary for...
* Windows: [UNRAR for Windows](http://www.rarlab.com/rar/wrar55b6.exe) - extract Trial package, then copy freeware UnRar.exe
* Linux x32: [UNRAR for Linux x32](http://www.rarlab.com/rar/rarlinux-5.5.b6.tar.gz)
* Linux x64: [UNRAR for Linux x64](http://www.rarlab.com/rar/rarlinux-x64-5.5.b6.tar.gz)
* Mac OS X: [UNRAR for OS X](http://www.rarlab.com/rar/rarosx-5.5.b6.tar.gz) - then _chmod +x unrar_ in Terminal.
* For other platforms: http://www.rarlab.com/rar_add.htm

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
<a name="rtorrent"></a>
<h4>Connect to rTorrent</h4>

* rTorrent must be compiled with `xmlrpcenabled`
* In `.rtorrent.rc` make sure to set `scgi_port = 127.0.0.1:5000`
* rTorrent can run local to an SG install using `scgi://localhost:5000/`
* SG has been verified to work on a remote box to the rtorrent/rutorrent setup, 
  the result of clicking [Test connection] was "Success: Connected and Authenticated"
  
(with thanks to Dominian and tehspede in IRC)

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>


<hr>
<a name="can-you-please-add-a-provider"></a>
<h4>Can you please add a provider?</h4>

Before raising a request, please check the following

1) The provider must be an English written site providing English releases  
2) We require login access to maintain availability of private sites  

Note: A provider may be rejected, or removed if considered dead or fails to uphold access for SG dev  

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr><a name="other-langs"></a>
<h4>Can other languages be supported?</h4>


Stability and new ideas is central to SickGear, any text addition or change would need work in every language *known* to SickGear, even for error messages. We cannot maintain
even a fraction of what is required for other languages, and this also applies to finding content from other languages, English is the only language supported.

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr><a name="cauth"></a>
<h4>How to use Cookies (e.g. TorrentDay, SceneTime, etc.)</h4>


A simple method to get cookies for a logged into provider (like TorrentDay, SceneTime)...
<video autoplay="" muted="" loop="">
  <source src="images/screenies/cookies.mp4">
  <source src="images/screenies/cookies.mp4" type="video/mp4">
  <img src="images/screenies/cookies.gif">
</video>
(tip: hard refresh your browser to replay the above video)

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr><a name="multiclick"></a>
<h4>How to quickly set multiple snatches episodes as downloaded</h4>


This linked video shows how to,<br>
  1) Target shows with status snatched episodes  
  2) Quickly select multiple episodes and change status  

<a title="how-to video" href="[How-to]-Quickly-change-multiple-status">Click for video guide</a>

<a title="top" href="#frequently-answered-questions-faq"><img src="images/top.gif" width="31px" height="11px" alt="" /></a>

<hr>
