_work in progress_

We follow [git flow] (http://nvie.com/posts/a-successful-git-branching-model/) methods for pushing code to SickGear

1. Use feature branches i.e. feature/FancyNewFeature (e.g. feature/Theme_Picker)

2. Always comment the commit that you PR thoroughly...
    * too vague... `"Fix searchtvdb api command"`
    * better... `"Fix invalid responses when using sickbeard.searchtvdb api command."`
    because it shows the error addressed and how/where to trigger error

3. Simple code conventions to use...
    * spaces and tabs for any python line = 4 space per indent,
    * spaces and tabs for any line starting with html or css = 1 tab character per indent
    * pull cheetah lines to the left then use normal indents, avoid inline indentation with html
    * single quotes for language code except \n, in which case separate like `var = 'text' + "\n"`
    * double quotes within html, the previous point will avoid the use of `"\"test\""`

4. Always supply a CLEAR explanation of what your PR does (not all testers read code)

5. Always supply a CLEAR explanation of how it can be tested (not all testers read code)

6. Always submit PRs that are [squashed](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request) and [rebased](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request) against the **latest** develop branch code

7. Update the Changelog.md file to describe (in layman terms) what your PR achieves that differs from the current master branch release, please add text at the end of the top section.

Be aware that if we feel your PR isn't mature enough to be included into SickGear or doesn't fit our ideology it may be rejected. If you are unsure about if your changes to SickGear would be accepted, feel free to ask one of the devs before you start coding.

Happy coding :)