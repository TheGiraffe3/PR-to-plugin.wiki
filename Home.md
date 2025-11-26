_Note: GitHub only allows logged in users to open issues. To use this tool, you must have a GitHub account._<br>

To use this tool, first find a pull request with the "content" label on the [main Endless Sky repository](https://github.com/endless-sky/endless-sky/pulls?q=is%3Apr+is%3Aopen+label%3Acontent).<br>
Take the pull request number (the number at the end of the URL; for example, if you want the Avgi PR your number would be 9172) and make sure that a plugin with that number does not already exist on the [releases page](https://github.com/TheGiraffe3/PR-to-plugin/releases/tag/latest). If it does not, [create a new issue on this repository](https://github.com/TheGiraffe3/PR-to-plugin/issues/new?template=PluginRequest.yml).<br>
Put the pull request number in the field that asks for the pull request number, and click the "Create" button.<br>
After a minute or so (more if the pull request is large) the issue will be automatically closed. You can download the plugin file on the [releases page](https://github.com/TheGiraffe3/PR-to-plugin/releases/tag/latest).
If you wish to update a plugin that you generated, reopen the issue. The script should update the plugin to the latest version of the PR.

_If you are unfamiliar with installing plugins, read this section. It assumes you are on the latest stable release of Endless Sky._<br>
Install the plugin in your plugins folder. To find this, go to the plugins menu in your preferences and click the "Open Plugins" button.<br>
Download the .zip file (in the format `PR-<your-number>`) with the plugin you want and move it into the plugins folder.<br>
Launch the game, and the content should be available to playtest.<br>

You may get warnings about duplicate mission definitions. The script that parses the pull requests copies the whole contents of any file that has been changed.