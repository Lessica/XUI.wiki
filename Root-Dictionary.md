The top level of XUI `json` is a dictionary.


|Key|Type|Description|Flags|
|---|---|---|---|
|title|*String*|`title` of this view controller|Optional, Localizable|
|header|*String*|`headerView.headerText`|Optional, Localizable|
|subheader|*String*|`headerView.subheaderText`|Optional, Localizable|
|items|*Array \<Dictionary\>*|item dictionary list|\-|
|theme|*Dictionary*|[theme dictionary](https://github.com/Lessica/XUI/wiki/Theme-Dictionary)|Optional|


``` json
{
    "subheader": "Elegant App UI provided by XXTouchApp.",
    "header": "Example",
    "title": "Demo",
    "theme": {
        "tintColor": "#FFFFFF"
    },
    "items": {}
}
```
