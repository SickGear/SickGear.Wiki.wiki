[**SickGear Wiki**](Home): **Reporting Issues** | [Frequently Answered Questions](Frequently-Answered-Questions) | [Install Guides](Installation-Instructions)

### Issue Report Requirements
Caveat: Please don't tell us what is and isn't important for tracking down an issue, provide what we ask and let the developers decide what's important.

**1.** State branch and current commit hash  
**2.** Explain what you expect to see **and** what you actually see (pretend you have 200 chars)  
**3.** Clearly state steps taken to reproduce the issue and include the page name where appropriate e.g. "Show List" page  
**4.** Include relevant logs / screenshots / configuration information  

**ALL 1 - 4 are CRITICAL! If you don't supply 3 and 4, your issue will likely be closed**  
 
*You need to investigate and provide detailed info that we can use to duplicate your issue on our systems to investigate further.*

### Issue Report Tips

:+1: Do enclose log lines in "\<pre>" tags. <sup>5</sup>E.g. **\<pre> log stuff here \</pre>** to wrap them up for better readability   
:-1: Don't write a book. Long issue reports are likely to take longer to answer because of a well known human reaction that is [TL;DR](https://en.wiktionary.org/wiki/TL;DR)


***

### Issue Report Examples
Here are two great issue reports. The detail enabled a quick confirmation of the issue and therefore a ***quick fix***.  
* [Great real user issue #1](https://github.com/SickGear/SickGear/issues/467)  
* [Great real user issue #2](https://github.com/SickGear/SickGear/issues/469)  

Another example...  
**(1)**  
Applies to: develop (d452f199b6291300a4dcda46ebe0dd4bb773c942)  

**(2)**  
Issue: Moving a show directory results in show not loading in the SickGear showlist  

**(3)**  
 Reproduce steps:  
1. Add show (I tested with "House")  
2. Delete show folder. e.g. /home/shows/house  
3. Restart SickGear  
4. Show does not appear on show list on homepage and the error message in log  

**(4)** (wrapped in **pre<sup>5</sup>** tags)  
Log:  
<pre>2014-10-19 00:25:57 INFO     MAIN :: 152831: Loading show info from database
2014-10-19 00:25:57 DB       MAIN :: sickbeard.db: SELECT * FROM tv_shows WHERE indexer_id = ? with args [152831]
2014-10-19 00:25:57 DEBUG    MAIN :: Setter sets location to /home/shows/house
2014-10-19 00:25:57 ERROR    MAIN :: There was an error creating the show in /home/shows/house: Invalid folder for the show!</pre>

Additional notes:  
Doesn't appear to be loading the show into the showlist global variable at all
***
