**_List of [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction) Elements:_**

_The DOM is a programming interface for HTML and XML documents, which represents a document as a tree structure._
_The HTML document gets [rendered](rendered http://taligarsiel.com/Projects/howbrowserswork1.htm)from browser engine as a Web-Page on the browser's window._

![HTML Tree Structure](https://developer.mozilla.org/@api/deki/files/837/=Sample2d.jpg)

_**[DOM Nodes](http://javascript.info/tutorial/dom-nodes)**: The idea of DOM is that every node is an object._
```
var nodes = document.querySelectorAll( '*' ); // for all elements in a page.
console.log('Object Type : ', typeof(nodes) );
```
_**[Searching elements](http://javascript.info/tutorial/searching-elements-dom) in DOM:**_

 * document.[all](https://msdn.microsoft.com/en-us/library/ms537434(v=vs.85).aspx) is a proprietary Microsoft extension to the W3C standard. Which returns collection of HTML elements:
```
function typeOfVar (obj) {
      return {}.toString.call(obj).split(' ')[1].slice(0, -1).toLowerCase();
}
console.log('Return type: ', typeOfVar (document.all)); // Return type:  htmlallcollection
```

 * document.[getElementById( id )](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById):

_The id global attribute defines a unique identifier (ID) which must be unique in the whole document. Which return the first occurred element as an object (html element) from the document tree._
```
var elem = document.getElementById("js-repo-pjax-container");
if(elem != null) elem.style.color = 'green';

function uniqueDOMID(){
	var elms = document.body.querySelectorAll('*[id]'), ids = new Array();
	for (var i = 0, len = elms.length; i < len; i++) {
		var string = Array.prototype.slice.call(ids).join("~");
		if (string.indexOf("~"+elms[i].id+"~") == -1) {
			ids.push(elms[i].id);
		} else {
			console.log('Multiple IDs #' + elms[i].id);
		}
	}
}
```

 * document/node.[getElementsByTagName( element-Name )](https://developer.mozilla.org/en-US/docs/Web/API/Element/getElementsByTagName): 
_If you specify any element-Name then it will return all similar tags from the document tree as an array-like object of all child elements ([HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection)). You can use the special string "*" represents get all elements,_

_*Note*: getElementsByTagName can be called on a document, but also on a DOM element._
```
var similarTags = document.getElementsByTagName('body'); // For all Tags use '*'
console.log('First Tag : ', similarTags[0]);

var htmlelements_element = similarTags[0].getElementsByTagName('div')[0];
console.log('Dom Elements Element : ', htmlelements_element);
```

 * document.[getElementsByName(String name)](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByName):
_Returns a nodelist collection with a given name from the document._
```
var nameElem = document.getElementsByName('twitter:card');
console.log('Node List collection : ', nameElem );
console.log('Object Type : ', typeOfVar(nameElem) ); // Elements :  nodelist
console.log('Object Type : ', typeof(nameElem) ); // Elements :  object
```

