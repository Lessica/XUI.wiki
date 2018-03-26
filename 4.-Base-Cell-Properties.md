|Key|Type|Description|Flags|
|---|---|---|---|
|cell|*String*|cell type|Required|
|label|*String*|`cell.textLabel.text`|Optional, Localizable|
|defaults|*String*|configuration identifier|Optional|
|key|*String*|configuration key|Required, `defaults != nil`|
|value|*Any?*|configuration value|Optional|
|default|*String*|configuration default value|Optional|
|icon|*String*|`cell.imageView.image(named:)`|Optional|
|readonly|*Boolean*|readonly state|Optional|
|height|*Number*|custom height of cell|Optional|

**If `value == nil`, then `value = default`.**
