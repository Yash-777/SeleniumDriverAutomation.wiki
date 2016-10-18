### [Trim](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim) - Removing Leading and Trailing White Spaces & Replacing spaces with single spaces.

_Removing and Replacing Spaces with some Character by using [RegExp](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/RegExp). [samples Left:{/^[\s]+/g} Right:{/\s+$/g} Trim:{/^\s+|\s+$/g} - use {\\. , \\|} instead of {. , |} directly as a RegExp]_

_The RegExp constructor creates a regular expression object for matching text with a pattern._

**Syntax**

_Literal and constructor notations are possible:_
```
/pattern/flags
new RegExp(pattern[, flags])

new RegExp('ab+c', 'i');
new RegExp(/ab+c/, 'i');
```

flags
If specified, flags can have any combination of the following values:

	g « global match; find all matches rather than stopping after the first match
	i « ignore case
	m « multiline; treat beginning and end characters (^ and $) as working over multiple lines (i.e., match the beginning or end of each line (delimited by \n or \r), not only the very beginning or end of the whole input string)
	u « unicode; treat pattern as a sequence of Unicode code points
	y « sticky; matches only from the index indicated by the last Index property of this regular expression in the target string (and does not attempt to match from any later indexes).

_Example Code Snippet:_
```
var trim = str.replace(/^\s+|\s+$/g, '')

var str = ' \r \t \n Remove \n leading and \t trailing white spaces \r \t \n ';
String.prototype.singleSpace = function( ) {
    return this.replace( new RegExp(/^[\s]+$/, 'gm'), '' ).replace( new RegExp('\\s+', 'gm'), ' ' );
}
console.log('Single Space B/W Words :'+str.singleSpace().toUpperCase()+"~" );

String.prototype.trimLR = function () {  
    return this.replace(/^\s+|\s+$/g,'');  
};  


console.log("Trim:"+str.trim());
console.log("TrimLR:"+str.trimLR());
/*O/P:
 Trim:Remove 
 leading and 	 trailing white spaces 

 TrimLR:Remove 
 leading and 	 trailing white spaces*/
```

### Reserved characters in HTML must be replaced with character [entities](https://dev.w3.org/html5/html-author/charref). [&, &amp]

_[Character entity references in HTML](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references#Character_entity_references_in_HTML): Test the below code snippet on this Application URL:_
```
var element = document.evaluate('//table[@class="w3-table-all notranslate"]/tbody/tr[5]/td', window.document, null, 9, null ).singleNodeValue;
console.log('HTML:', element.innerHTML);
var JS = (element.innerHTML).replace('&amp;', '&');
console.log(JS);
```
