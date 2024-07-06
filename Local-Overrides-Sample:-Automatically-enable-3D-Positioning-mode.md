This script makes it so that 3D Positioning mode gets enabled automatically whenever switching to a PTZ camera that supports it.

**Bugfix 2024-07-06: 3D positioning is no longer enabled for group streams (which interfered with opening PTZ cameras by clicking)**

To learn more about ui3-local-overrides, see: [[Local Overrides Scripts and Styles]]

## ui3-local-overrides.js
```js
BI_CustomEvent.AddListener("OpenVideo", function (loading)
{
	if (loading && (!loading.isGroup || loading.isFakeGroup))
		relativePTZ.enable3dPositioning();
});
```