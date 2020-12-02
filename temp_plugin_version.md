:see_no_evil: **Don't look here -- This page is temporary** :warning:

**version 5** in progress... this page is here so I can start making notes on things I usually don't mention.
- If you care, feel free to open an issue with any feed back, suggestions or questions.

---
<!-- markdownlint-disable MD001 -->

## TODO: vs_code
  - try to use some versioning
  - explain what the versioning means!

5.0.201201

5 = plugin major
0 = plugin minor
201201 plugin date

plugin major = breaking changes or manual intervention is required, possibly including a fresh install

plugin minor = changes to the overall structure of the plugin, that can be handled automagically during Plugin > UPDATE

plugin date = at first, this will simply be set to the date you installed or last updated the plugin. This should at least serve as reference to which files are in the overlay. Files in the overlay should be able to be updated at anytime, without any disruptions. Updating files in the overlay should not require a full Plugin > UPDATE. 

If an update to a file in the overlay can not be made without disruptions, plugin minor, or in extreme cases, plugin major should be bumped.

At some point, files in the overlay should be given their own versions to indicate when they should be updated, for example to fix a bug.

Commits for minor issues like white space changes, rearranging, changing, or updating things without any significant change to the code it's self will only be tracked by commit and reference to the date. Some examples of these changes would include, adding or removing blank lines or spaces, updating comments, correcting spelling errors, or other changes to the code that have no real effect on it's actual function, such as adding or removing a line to `echo "some message"`, unless the change is being made to fix a bug, in which case, _to be continued..._

_I think_, the goal should be to eventually attach the plugin date as a point release to plugin minor. At that time, the plugin minor will only be bumped when files in the overlay should be updated, for example to fix a bug or add new functionality that does not require a full  Plugin > UPDATE