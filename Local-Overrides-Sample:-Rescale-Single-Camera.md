This sample demonstrates how to change the video resolution in a camera's metadata, causing it to be rendered at a different aspect ratio.  **Affects Live view only.**

This sample requires the Digital Zoom setting "At 1x zoom, match resolution of:" to be set to "Camera", which is the default value.

**This sample works best with UI3-141 or newer.**

To learn more about ui3-local-overrides, see: [[Local Overrides Scripts and Styles]]

## ui3-local-overrides.js

``` JavaScript
// This sample demonstrates how to change the video resolution in a camera's metadata, causing it to be rendered at a different aspect ratio.
// This sample requires the Digital Zoom setting "At 1x zoom, match resolution of:" to be set to "Camera", which is the default value.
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
```