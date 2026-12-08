This script adds a context menu item to the clip/alert list tiles which lets you open that item's time on the timeline tab.

To learn more about ui3-local-overrides, see: [[Local Overrides Scripts and Styles]]

## ui3-local-overrides.js

``` JavaScript
// Adds "Visit in timeline" to the alert/clip list context menu.
(function ()
{
	var rightClickedRecId = null;
	var originalContextMenu = $.fn.contextmenu;
	$.fn.contextmenu = function (options)
	{
		if (options && options.alias === "cmroot_cliplist" && !options.visitInTimelineAdded && options.items)
		{
			options.visitInTimelineAdded = true;

			// Remember which tile was right-clicked (there may be multiple selected).
			var originalOnContextMenu = options.onContextMenu;
			options.onContextMenu = function (e)
			{
				rightClickedRecId = e.currentTarget.id.substr(1);
				return originalOnContextMenu ? originalOnContextMenu.apply(this, arguments) : true;
			};

			var item = {
				text: "Visit in timeline", icon: "#svg_mio_clock", iconClass: "noflip", alias: "visitintimeline", action: function ()
				{
					var clipData = rightClickedRecId ? clipLoader.GetClipFromId(rightClickedRecId) : null;
					if (!clipData)
					{
						toaster.Warning("Unable to find the clicked alert or clip.");
						return;
					}
					// clipData.date is the start of the clip, or for an alert, the moment the alert begins.
					var startMs = clipData.date.getTime();
					if (currentPrimaryTab !== "timeline")
						$("#topbar_tab_timeline").click();
					clipTimeline.seekTo(startMs);
				}
			};

			// Insert after "Copy clip URL" (or at the end if that item isn't found).
			var insertAt = options.items.length;
			for (var i = 0; i < options.items.length; i++)
				if (options.items[i] && options.items[i].alias === "copyurl")
				{
					insertAt = i + 1;
					break;
				}
			options.items.splice(insertAt, 0, item);
		}
		return originalContextMenu.apply(this, arguments);
	};
})();
```