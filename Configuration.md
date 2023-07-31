## Root Level Configuration

|Field|Type|Required|Default|Description|
|----|----|----|----|----|
|`publisherCode`|`string`|**X**|Empty String|The code of the publisher you are ordering from|
|`jwtToken`|`string`|**X**|Empty String|The JWT Token you receive from the Authentication API|
|`argStyleSheet`|`string or style sheet object`||CDS stylesheet|This takes either a styesheet object or a string with all the styles in, this can be used to customise the look and feel of the widget, by default it will use the CDS stylesheet|
|`pushDirectToAdvantage`|`bool`||false|Defaults to false, setting this as true will attempt to push the order you supplied to advantage, any errors will be return to you to deal with, Card errors will be dealt with by the widget.|



