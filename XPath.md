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
