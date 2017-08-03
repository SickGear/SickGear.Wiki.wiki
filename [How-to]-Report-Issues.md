**SickGear Wiki**: [[Home]] | **Reporting Issues** | [Frequently Answered Questions](Frequently-Answered-Questions) | [Install Guides](Installation-Instructions)

### Issue Report Requirements

Caveat: Guessing what is and isn't important in a report wastes time and ruins a smooth resolution.

* [A really good issue report from a user](https://github.com/SickGear/SickGear/issues/746) .. (tip: a reusable template is at the end of this page)  

**1.** State branch and current commit hash from "About" (old:"Help & Info page") (OS helps too)  
**2.** Explain what you expect to see **and** what you actually see (less than 250 chars for each)  
**3.** Reproduce the issue again yourself and clearly write the steps taken  
**4.** Include relevant logs (see note<sup>4</sup> and image), screenshots and configuration information  

**ALL 1 - 4 are CRITICAL!** Issues missing detail are closed with a link to this page to save time.  

*You are providing clear details so that your issue can be recreated and then handled.*  
  
Also, you can use your written steps to verify that the issue is actually fixed.  
  
Note<sup>4</sup>: Logs *must* be created by setting "File logging level" to "DB and the next 4 levels" at General Config
**before** you reproduce the issue again yourself at step 3 above.
<img src="https://raw.githubusercontent.com/wiki/SickGear/SickGear.Wiki/images/screenies/config-log-level-debug.png">


### Issue Report Tips

:+1: Do wrap log lines in "\<pre>" tags for better readability. <sup>5</sup>E.g. **\<pre> log text here \</pre>**  
:-1: Don't write an essay. Long reports take longer to answer due to a human reaction that is [TL;DR](https://en.wiktionary.org/wiki/TL;DR)
:+1: Do use the GitHub Gists feature instead of Pastebin...
<img src="https://raw.githubusercontent.com/wiki/SickGear/SickGear.Wiki/images/prefer-gists.png">
***

### Issue Report Examples
Here are other great issue reports with detail so clear and complete that they enabled a ***quick fix***.  
* [Another good report](https://github.com/SickGear/SickGear/issues/467)  
* [A third great report](https://github.com/SickGear/SickGear/issues/469)  

Another example...  
as step **(1)**  
> Applies to: develop (d452f199b6291300a4dcda46ebe0dd4bb773c942)  

as step **(2)**  
> Issue: Moving a show directory results in show not loading in the SickGear showlist  

as step **(3)**  
> Steps to reproduce:  
1. Add show (I tested with "House")  
2. Delete show folder. e.g. /home/shows/house  
3. Restart SickGear  
4. Show does not appear on show list on homepage and the error message in log  

as step **(4)** (wrapped in **pre<sup>5</sup>** tags as shown in the above issue report tips)  
> Log:  
<pre>2014-10-19 00:25:57 INFO     MAIN :: 152831: Loading show info from database
2014-10-19 00:25:57 DB       MAIN :: sickbeard.db: SELECT * FROM tv_shows WHERE indexer_id = ? with args [152831]
2014-10-19 00:25:57 DEBUG    MAIN :: Setter sets location to /home/shows/house
2014-10-19 00:25:57 ERROR    MAIN :: There was an error creating the show in /home/shows/house: Invalid folder for the show!</pre>
Additional notes:  
Doesn't appear to be loading the show into the showlist at all
  
### Issue Report Template  
Copy and paste this template into a new issue and edit to suit..  
<pre>
# Branch: Your master or develop and your commit hash text here

_[blank line]_

Expectation | Result
------------ | -------------
Your expectation paragraph text here | Your result paragraph text here

_[blank line]_

**Steps to reproduce:**
*1)* Step to take 
*2)* Step to take
...
*n)* Step to take

_[blank line]_

Link to gist (best as they are easily deleted) or "pre" wrapped log text  

_[blank line]_

Additional notes:  
Notes such as config settings that may be helpful.
</pre>

***
