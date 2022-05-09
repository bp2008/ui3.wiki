This script makes it so that 3D Positioning mode gets enabled automatically whenever switching to a PTZ camera that supports it.

To learn more about ui3-local-overrides, see: [[Local Overrides Scripts and Styles]]

## ui3-local-overrides.js
```js
BI_CustomEvent.AddListener("OpenVideo", function (loading)
{
	relativePTZ.enable3dPositioning();
});
```