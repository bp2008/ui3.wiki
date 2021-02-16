This sample demonstrates how to change the video resolution in a camera's metadata, causing it to be rendered at a different aspect ratio.  The example code adjusts clips and cameras with resolution `960x1080` to make them render at `1920x1080`.  The example code also shows how to override the resolution based on a camera's short name.

This sample requires the Digital Zoom setting "At 1x zoom, match resolution of:" to be set to "Camera", which is the default value.

**This sample works best with UI3-141 or newer.**

Caveats:
* Does not affect all UI elements that display imagery, only the main video player.

To learn more about ui3-local-overrides, see: [[Local Overrides Scripts and Styles]]

## ui3-local-overrides.js

``` JavaScript
// This sample demonstrates how to change the video resolution in a camera's metadata, causing it to be rendered at a different aspect ratio.
// The example code adjusts clips and cameras with resolution 960x1080 to make them render at 1920x1080.
// The example code also shows how to override the resolution based on a camera's short name.
// This sample requires the Digital Zoom setting "At 1x zoom, match resolution of:" to be set to "Camera", which is the default value.
// This sample works best with UI3-141 or newer.

// Adjust camera metadata
BI_CustomEvent.AddListener("CameraListLoaded", function (lastResponse)
{
	var allCams = lastResponse.data;
	for (var i = 0; i < allCams.length; i++)
	{
		var cam = allCams[i];

		if (cam.width === 960 && cam.height === 1080)
		{
			cam.width = 1920;
		}

		if (cam.optionValue === "porcha")
		{
			cam.width = 640;
			cam.height = 480;
		}
	}
});

// Adjust clip metadata
BI_CustomEvent.AddListener("ClipList_Loaded", function (lastResponse)
{
	var allClips = clipLoader.GetClips();
	for (var i = 0; i < allClips.length; i++)
	{
		var clip = allClips[i];

		var res = ClipRes(clip.res);
		if (res.valid && res.width === 960 && res.height === 1080)
		{
			clip.res = "1920x1080";
		}
		
		if (clip.camera === "porcha")
		{
			clip.res = "640x480";
		}
	}
});
```