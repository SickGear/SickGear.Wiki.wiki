**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | [Install Guides](Installation-Instructions)

####Episode Status#

SickGear uses a variety of episode status types to manage TV shows which can affect:  
* _Wanted_ state
* _Downloaded_ state
* Individual episode count (**\#this\#** / \## episodes downloaded) in the web ui footer
* Total episode count ( \## / **\#this\#** episodes downloaded) in the web ui footer

#####Status Types#

The status types reflect the stage and state of a particular episode:  

* **Archived**
    * this status can be preferred over _Skipped_/_Ignored_ to mark an episode positively (i.e. perhaps the episode was already viewed or the episode file deleted/moved)
    * is plus one toward the individual episode count
    * is included in total episode count and progress bars  
* **Skipped**
    * the episode file does not exist
    * marks the episode as one to perhaps change to status _Wanted_
    * must be manually changed to status _Wanted_ in order to search/download
    * does not count toward individual episode count
    * is included in total episode count and progress bars (except for Specials)  
* **Ignored**
    * excludes the episode from stat counts
    * marks the episode as one that you will not want
    * does not count toward individual episode count
    * is **not** included in total episode count or progress bars
* **Wanted**
    * is wanted and is not downloaded
    * does not count toward individual episode count
    * is included in total episode count  
* **Snatched**
    * is wanted, has been found and sent to your download client
    * does not count toward individual episode count
    * is included in total episode count and progress bars  
* **Downloaded (Quality)**
    * has completed download and/or has been post processed
    * is plus one toward the individual episode count
    * is included in total episode count
    * an episode file can be "Low" or "Best" quality
        * "Low" is shown by shading the episode row **pink** when a selected higher quality  in the "Custom" -> "Initial" and "Upgrade to" lists is still being targetted
        * "Best" is shown by shading the episode row **green** when an episode file matches a preset "Quality" target, or the _highest_ desired quality selection of the "Custom" -> "Upgrade to" lists  
* **Failed**
    * has been snatched but failed to download
    * marks the episode as one to try for an alternative release

***