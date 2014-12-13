**SickGear Wiki**: [[Home]] | [Reporting Issues]([How-to]-Report-Issues) | [Frequently Answered Questions](Frequently-Answered-Questions) | [Install Guides](Installation-Instructions)

Document Dated: 13 Dec 2014

We follow [git flow] (http://nvie.com/posts/a-successful-git-branching-model/) methods for pushing code to SickGear

1. For branch names, use CamelCased "feature/FancyNewFeature" (e.g. feature/ThemePicker)

2. Use the present tense when writing messages and changelog
<table>
<THEAD>
<tr>
    <th>Use</th>
    <th>Instead of</th>
    <th>Usage</th>
</tr>
</THEAD>
<TBODY>
<tr>
    <td><i>Add</i></td>
    <td><del>Added</del></td>
    <td>Add a new feature, behaviour</td>
</tr>
<tr>
    <td><i>Change</i></td>
    <td><del>Changed</del></td>
    <td>A change to general behaviour or appearance</td>
</tr>
<tr>
    <td><i>Port</i></td>
    <td><del>Ported</del></td>
    <td>Code port from another repo</td>
</tr>
<tr>
    <td><i>Update</i></td>
    <td><del>Updated</del></td>
    <td><b>Only</b> for a library update</td>
</tr>
<tr>
    <td><i>Remove</i></td>
    <td><del>Removed</del></td>
    <td></td>
</tr>
</TBODY>
<TFOOT>
<tr>
    <th colspan=3>Reason: a commit has an action when applied...<br />
    e.g. commit 123 will change, not commit 123 will changed</th>
</tr>
</TFOOT>
</table>
    
3. Thoroughly comment the commit message (commit "amend" until you are happy)...
    * too vague... `"Fix searchtvdb api command"`
    * better... `"Fix invalid responses when using sickbeard.searchtvdb api command."`
    because it shows the error addressed and how/where to view the result

4. Code conventions...
    * tabs for indents on any line that starts with html, css, or javascript (i.e. 1 tab character per indent)
    * spaces for indents on any python line (i.e. 4 space per indent)
    * cheetah lines should be pulled to the left, then use regular python indents
    * single quotes for language code except \n, in which case separate like `var = 'text' + "\n"`
    * double quotes within html, the previous point will avoid the use of `"\"test\""`

5. Always submit PRs (a) [squashed](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request#squash-your-changes-optional) and (b) [rebased](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request) against the **latest** develop branch

6. Always supply a clear explanation in the PR of what it changes (not all testers understand code)

7. Always supply clear guidance in the PR how to test for your change (not all testers understand code)

8. Update the file CHANGES.md to describe (in layman terms) what your PR achieves that differs from the current master branch release, please add text at the end of the top section

Please appreciate that your PR may be rejected if we feel it isn't mature enough or doesn't fit our ideology to be included into SickGear. If you are unsure about if your changes would be accepted to SickGear, do feel free to ask one of the devs before you start coding.

Happy coding :)