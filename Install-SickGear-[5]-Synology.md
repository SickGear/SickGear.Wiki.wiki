**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | > [Install Guides](Installation-Instructions) <

## Synology 5 and 6 : SickGear Install Guide
1. Open the Package Center

2. Go to Settings > General

3. Change the Trust Level to Any Publisher

4. Install Python (not Python 3)

5. Install Git

6. Install using Sickbeard-Custom but with the following options:

    ```
    Fork URL: git://github.com/SickGear/SickGear.git
    Fork branch: master
    ```

***

Note: A user reported inability to switch branch using the SG config/adv page (they may not have received updates too). If you find this true for you, [follow the steps here](Frequently-Answered-Questions#switch_branch-error) to fix up your local install.
