[**SickGear Wiki**](Home): **Reporting Issues** | [Frequently Answered Questions](Frequently-Answered-Questions) | [Install Guides](Installation-Instructions)

### Issue Report Requirements
Caveat: Please don't tell us what is and isn't important for tracking down an issue, provide what we ask and let the developers decide what's important.

1. State branch and current commit hash  
2. Explain what you expect to see **and** what you actually see (pretend you have 200 chars)
3. Clearly state steps taken to reproduce the issue with page names where appropriate e.g. "Show List" page
4. Include relevant logs / screenshots / configuration information  

**NOTE: 1 - 4 are MUST! MUST! MUST! MUST!**


### Issue Report Tips

:+1: Do enclose log lines in "\<pre>" tags. E.g. **\<pre> log stuff here \</pre>** to wrap them up for better readability   
:-1: Don't write a book. Long issue reports are likely to take longer to answer because of a well known human reaction that is [TL;DR](https://en.wiktionary.org/wiki/TL;DR)


***

### An Issue Report Example

Applies to: develop (d452f199b6291300a4dcda46ebe0dd4bb773c942)  
Issue: Moving a show directory results in show not loading in the SickGear showlist  

Reproduce steps:  
1. Add show e.g. "House"  
2. Delete show folder. e.g. /home/shows/house  
3. Restart SickGear  
4. Show does not appear on show list on homepage and error message in log  

Log:
<pre>2014-10-19 00:25:57 INFO     MAIN :: 152831: Loading show info from database
2014-10-19 00:25:57 DB       MAIN :: sickbeard.db: SELECT * FROM tv_shows WHERE indexer_id = ? with args [152831]
2014-10-19 00:25:57 DEBUG    MAIN :: Setter sets location to /home/shows/house
2014-10-19 00:25:57 ERROR    MAIN :: There was an error creating the show in /home/shows/house: Invalid folder for the show!</pre>

Additional notes:  
Doesn't appear to be loading the show into the showlist global variable at all

***
