This sample causes the video stream to be restarted if network delay grows beyond a specific amount.

To learn more about ui3-local-overrides, see: [[Local Overrides Scripts and Styles]]

### Put in ui3-local-overrides.js
``` js
// UI3 Local Overrides Sample - Network Delay Triggers Video Restart
var maximumDelay = 3000; // milliseconds
setInterval(function ()
{
	var h264_player = videoPlayer.GetPlayerObject();
	if (h264_player)
	{
		if (h264_player.GetNetworkDelay() > maximumDelay)
		{
			console.log("Refreshing video stream because of high network delay");
			videoPlayer.RefreshVideoStream();
		}
	}
}, 1000);
```