_**Sample HTML page DOM source.**_

```
	<body class='body class' >
		<div id="example">
		  <p id="p0" class="aaa"> aaa </p>
		  <p id="p1" class="aaa bbb"> aaa bbb </p>
		</div>
	</body>
```
### _Removing [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) form DOM_

```
function removeTag( nodeElement ){
    nodeElement.parentNode.removeChild( nodeElement );
}

var ele = document.getElementById("p1");
removeTag( ele );
```

### _Removing HTMLElements [attribute](https://developer.mozilla.org/en-US/docs/Web/API/Element/attributes)._

```
function removeTagAttibute( tags, attributeName ){

    var allelems = document.querySelectorAll( tags );
    for(i = 0, j = 0; i < allelems.length; i++) { 
        allelems[i].removeAttribute( attributeName );
    }
}


var specificTags = ['ARTICLE', 'INPUT']; // allTags = '*';
var attributeName = 'class'; // class, id, src, tabindex, ...
removeTagAttibute( 'body',  attributeName );
```