The top level of XUI `json` is a dictionary.


|Key|Type|Description|Flags|
|---|---|---|---|
|title|*String*|`title` of this view controller|Optional, Localizable|
|header|*String*|text displayed in the header view|Optional, Localizable|
|subheader|*String*|subtitle displayed in the header view|Optional, Localizable|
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
