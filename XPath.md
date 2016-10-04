### _[Introduction to using XPath in JavaScript](https://developer.mozilla.org/en/docs/Introduction_to_using_XPath_in_JavaScript)_

[XPath](https://developer.mozilla.org/en-US/docs/Web/XPath) stands for XML Path Language. XPath/locator is a way of addressing an element by navigating through the Tree structure.


_**document.[evaluate](https://developer.mozilla.org/en-US/docs/Web/API/Document/evaluate)(String [xpathExpression](https://developer.mozilla.org/en-US/docs/Web/API/XPathExpression))**_

_xpathExpression - DOM Address:_
 1. _Absolute Path(/)  - From the root HTML element, by navigating through the Tree structure. `/html/body/div[5]/div[4]`_ 
 2. _Relative Path(//) - Unique address in DOM, parts of an XML document. `//*[@id="js-repo-pjax-container"]/div[1]/div[1]/h1/strong/a`_

_This method evaluates XPath expressions against an XML based document (including HTML documents), and returns a XPathResult object, which can be a single node or a set of nodes._

```
var xpathResult = document.evaluate(
									 xpathExpression, 
									 contextNode, 
									 namespaceResolver, 
									 resultType, 
									 result
									);
```

### _HTMLElement XPath:_

```
var htmlelement = document.getElementsByTagName('div')[20];
HTMLElement_XPath(htmlelement);
HTMLElement_RelativeXPath(htmlelement);
```
 * Absolute XPath (/): `Ex: /html/body/DIV[5]/DIV[1]/DIV[1]`
```
function HTMLElement_XPath(element) {
    if (element.tagName == 'HTML')    return '/html';
    if (element===document.body)      return '/html/body';

    // calculate position among siblings
    var position = 0;
    // Gets all siblings of that element.
    var siblings = element.parentNode.childNodes;
    for (var i = 0; i < siblings.length; i++) {
        var sibling = siblings[i];
        // Check Siblink with our element if match then recursively call for its parent element.
        if (sibling === element)  return HTMLElement_XPath(element.parentNode)+'/'+element.tagName+'['+(position+1)+']';

       // if it is a siblink & element-node then only increments position. 
        var type = sibling.nodeType;
        if (type === 1 && sibling.tagName === element.tagName)            position++;
    }
}
```
 * Relative XPath (//) :

```
function HTMLElement_RelativeXPath(element) {

}
```

#### _[MouseEvent](https://developer.mozilla.org/en/docs/Web/API/MouseEvent) + [KeyboardEvent](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) XPath:_

_The MouseEvent interface represents events that occur due to the user interacting with a pointing device (such as a mouse). MouseEvent derives from UIEvent, which in turn derives from Event. Common events [list](http://javascript.info/tutorial/mouse-events) _


_KeyboardEvent objects describe a user interaction with the keyboard. Each [event](http://javascript.info/tutorial/keyboard-events) describes a key; the event type (keydown, keypress, or keyup) identifies what kind of activity was performed._

```
var eventXPath = '';
function MouseEvent_XPath(e) {      
    event = e.target || e.srcElement ||e.originalTarget;

    for ( var xpathEle = ''; event && event.nodeType == 1; event = event.parentNode ) {
        if ( event.tagName == 'HTML' || event.tagName == 'html' ) {
            eventXPath = '//html'+xpathEle;         break;
        }     
        if ( event.tagName == 'BODY' || event.tagName == 'body' ) {
            eventXPath = '//html/body'+xpathEle;    break;
        }     

        // calculate position among siblings
        var position = 0;
        // Gets all siblings of that event.
        var siblings = event.parentNode.children;
        for (var i = 0; i < siblings.length; i++) {
            var sibling = siblings[i];
        // Check Sibling with our event if match then recursively call for its parent event.
            if (sibling === event)  xpathEle = "/"+event.tagName+'['+(position+1)+']'+xpathEle;

           // if it is a sibling with same tagName then only increments position. 
            if (sibling.tagName === event.tagName)            position++;
        }
    }
}
```