The Timeline tab has a button in the playback controls area allowing the user to change the current group:

![image](https://github.com/bp2008/ui3/assets/5639911/efe6c439-869b-4922-a78f-98ef3bb67b8b)

This script causes the button to appear on the Live View and Clips tabs too.

To learn more about ui3-local-overrides, see: [[Local Overrides Scripts and Styles]]

## ui3-local-overrides.js

``` JavaScript
$("#changeGroupButton").removeClass("showOnlyOnTimeline")
```