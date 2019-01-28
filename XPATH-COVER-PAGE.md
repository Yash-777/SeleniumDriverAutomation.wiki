### [XPATH COVER PAGE](https://www.w3.org/TR/xpath/all/#function-normalize-space)

> XML Path Language (XPath) Version 1.0

XPath is a language for addressing parts of an XML document, designed to be used by both XSLT and XPointer.

#### `starts-with`, `ends-with` and `contains` with some value.

> [`Function: number string-length(string?)`](https://www.w3.org/TR/1999/REC-xpath-19991116/#function-string-length)

The function ends-with() is not defined for XPath 1.0 but only for XPath 2.0 and XQuery.<sup>[Stack Post](https://stackoverflow.com/a/26217115/5081877)</sup>

```javascript
// $str2 = substring($str1, string-length($str1)- string-length($str2) +1)

var innerTextValue = "Yash";
var path =
    "//a[ starts-with(., innerTextValue) and innerTextValue = "+
     "substring(., string-length(.)- string-length(innerTextValue) +1) ]";
```

> [`Function: string normalize-space(string?)`](https://www.w3.org/TR/1999/REC-xpath-19991116/#function-normalize-space)
<sup>[Stack Post](https://stackoverflow.com/a/24368657/5081877)</sup>
```javascript
var path = '//' + e.tagName.toLowerCase() +"[normalize-space(.) = '" + str + "']";
```