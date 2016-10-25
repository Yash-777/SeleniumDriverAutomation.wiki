### Adding Node | Element:
_Adding an element-Node to a DOM tree at a specified position or last to a Specified Element as a ChildNode._

_Using any these Functions:_
>  * _Element.[**`insertAdjacentHTML()`**](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentHTML): This method parses the specified text as HTML or XML and inserts the resulting nodes into the DOM tree at a specified position._

> Syntax:
> ```
> element.insertAdjacentHTML(position, text);
> ```
> _Visualization of position names_
> ```
> <!-- beforebegin -->
> <p>
>   <!-- afterbegin -->
>   foo
>   <!-- beforeend -->
> </p>
> <!-- afterend -->
> ```


 * _Node.[**`appendChild()`**](https://developer.mozilla.org/en-US/docs/Web/API/Node/appendChild): This method adds a node to the **`end`** of the list of children of a specified parent node._ 

Syntax:
```
var aChild = element.appendChild(aChild);
```

 * _Node.[**`insertBefore()`**](https://developer.mozilla.org/en-US/docs/Web/API/Node/insertBefore): This method inserts the specified node before the reference node as a child of the current node._

Syntax:
```
var insertedNode = parentNode.insertBefore(newNode, referenceNode);
```

> [**`Example :`**](http://stackoverflow.com/a/33669996/5081877)

```
function insertHTML_ByXPath( xpath, position, newElement) {
    var element = document.evaluate(xpath, window.document, null, 9, null ).singleNodeValue;
    element.insertAdjacentHTML(position, newElement);
    element.style='border:3px solid orange';
}

var xpath_DOMElement = '//*[@id="js-repo-pjax-container"]/div[1]/div[1]/h1/strong/a';
var childHTML = '<div id="Yash">My <B>\"Repository\"</B></div>';
var position = 'beforeend';
insertHTML_ByXPath(xpath_DOMElement, position, childHTML);
```

### Adding Attribute to an Element:

_Element.[setAttribute](https://developer.mozilla.org/en/docs/Web/API/Element/setAttribute)(): Adds a new attribute or changes the value of an existing attribute on the specified element._

_`Syntax & Example` to [disable](https://www.w3.org/TR/1999/REC-html401-19991224/interact/forms.html#adef-disabled) a button: The following elements support the disabled attribute: BUTTON, INPUT, OPTGROUP, OPTION, SELECT, and TEXTAREA._
```
element.setAttribute(name, value);

HTML « <button>Hello World</button>

var b = document.querySelector("button");
b.setAttribute("disabled", "disabled"); // true | false | disabled 

b.removeAttribute("disabled"); // b.disabled=false;
```
