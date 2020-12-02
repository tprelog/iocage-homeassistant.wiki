:see_no_evil: **Don't look here -- This page is temporary** :warning:

**version 5** in progress... this page is here so I can start making notes on things I usually don't mention.
- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->

## TODO: about_version
  - try to use some versioning
  - explain what the versioning means!

:warning: **WIP** - _**Details on this page are incomplete and subject to change!**_

# Plugin versions

example `5.0.201201`

`5` = plugin major
`0` = plugin minor
`201201` plugin date (year month day)

plugin major = breaking changes or manual intervention is required, possibly including a fresh install

plugin minor = changes to the plugin that may cause disruption or require intervention, but can mostly be handled automagically during Plugin > UPDATE. This could also include cases of manual intervention that require minimal effort of the part of the user. For example, if a file location, or answer to a yes/no type of question, needs to be provided.

plugin date = I think, on your NAS, this will always be set to the date you installed or last updated the plugin. This should serve as reference to which version of overlay files are currently using. Files in the overlay should be able to be updated at anytime, without any disruptions. Updating files in the overlay should not require a full Plugin > UPDATE. If an update to a file in the overlay can not be made without disruptions, plugin minor, or plugin major should be bumped accordingly.

At some point, files in the overlay should be given their own versions to indicate when they should be updated, for example to fix a bug.

Commits for minor issues like white space changes, rearranging, changing, or updating things without any significant change to the code it's self will only be tracked by commit and reference to the date. Some examples of these changes would include, adding or removing blank lines or spaces, updating comments, correcting spelling errors, or other changes to the code that have no real effect on it's actual function, such as adding or removing a line to `echo "some message"`, unless the change is being made to fix a bug, in which case, _to be continued..._

_I think_ it would work, to tag certain plugin dates as a point release on GitHub. Then, the point release on GitHub will only be bumped when files in the overlay should be updated, for example to fix a bug or add new functionality that does not require a full  Plugin > UPDATE.

Im thinking, the tagged point release on GitHub could be used by a simple shell script and command line sensor in Home Assistant, to track if there is an update for the plugin available. In theory, a point release update to the plugin, could be triggered right from Home Assistant. At very least, we could use the console menu.