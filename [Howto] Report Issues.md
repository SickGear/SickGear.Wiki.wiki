### Bug Report Requirements
Caveat: Please don't tell us what is and isn't important for tracking down a bug, provide what we ask and let the developers decide what's important, otherwise we simply won't work on your issues.

1. Must state branch and current commit hash  
2. Must explain what you expect to see **and** what you actually see (pretend you only have 200 chars)
3. Must clearly state steps taken to reproduce the issue
4. Must include relevant logs / screenshots / configuration information  

NOTE: 1-4 are MUST! MUST! MUST!

Don't write a book, long issue reports are likely to take longer to answer because of a well known human reaction that is [TL;DR](https://en.wiktionary.org/wiki/TL;DR)


### A Bug Report Example

Applies to: develop (d452f199b6291300a4dcda46ebe0dd4bb773c942)  
Issue: Moving a show directory results in show not loading in SR showlist  

Reproduction Steps:  
1. Add show  
2. Delete show folder. eg C:\Shows\House  
3. Restart SR  
4. Show does not appear on show list on homepage and error message in log  

Log:
<pre>2014-10-19 00:25:57 INFO     MAIN :: 152831: Loading show info from database
2014-10-19 00:25:57 DB       MAIN :: sickbeard.db: SELECT * FROM tv_shows WHERE indexer_id = ? with args [152831]
2014-10-19 00:25:57 DEBUG    MAIN :: Setter sets location to /home/shows/Adventure Time
2014-10-19 00:25:57 ERROR    MAIN :: There was an error creating the show in /home/shows/Adventure Time: Invalid folder for the show!</pre>

Additional notes:  
Doesn't appear to be loading the show into the showlist global variable at all

### Bug Report tips
Enclose log lines in "\<pre>" tags. eg \<pre> log stuff here \</pre>
