
### _Injecting JS into Web Application, So that the web browser's JavaScript engine will execute it :_

 * _We are going to inject JavaScript into browsers application, So that it get interpreted by browsers at client side. JavaScript injection techniques are:_
 
 1 . As a String.

 2 . As a File from Server.

 
### _As a String :_

_If we want to inject JS File as a String. First we need get file content to a String variable and then we can inject the string js to an application by using **[JavascriptExecutor](https://github.com/Yash-777/SeleniumSource/blob/master/java/client/src/org/openqa/selenium/JavascriptExecutor.java)** interface methods. like, executeScript(String script, Object... args), executeAsyncScript(String script, Object... args)._

### _Read file data to a String Variable._
```
Scanner sc = null;
try {
	sc = new Scanner(new FileInputStream(new File("injectingToDOM.js")));
} catch (FileNotFoundException e) {
	e.printStackTrace();
}

String inject = ""; 
while (sc.hasNext()) {
	String[] s = sc.next().split("\r\n");
	
	for (int i = 0; i < s.length; i++) {
		inject += s[i];
		inject += " ";
	}
}
```

_executeScript() : If the script has a return value, then it will return One of these Boolean, Long, String, List or WebElement. Or null._
```
((JavascriptExecutor) driver).executeScript("return document.title;");

WebElement element = driver.findElement(By.id("foo"));
String name = (String) ((JavascriptExecutor) driver).executeScript("return arguments[0].tagName", element);
```

_JavaScript file:_
```
injectingToDOM.js
-----------------
	var dimensions = {
		json : {'Left' : '0', 'Top' : '0'},

		position : function( element ) {
			dimensions.json.Left = element.getBoundingClientRect().left;
			dimensions.json.Top  = element.getBoundingClientRect().top;

			return dimensions.json;
		}
	};
	return dimensions.position(arguments[0]);

JAVA
----
	Object name = ((JavascriptExecutor) driver).executeScript(inject, "document.querySelector( '.url' )");
        // From browser console « console.log('JSON :', dimensions.position( document.querySelector( '.url' ) ));
```

**_NOTE :_** _If you are passing JS-File as String to executeScript(). Then don't use any comments in between JavaScript code, remove all commented data. because we are sending js file data in single line._

### _As a File from Server_

_To add external script file to a browser web application. we are creating a '[Script Element](https://developer.mozilla.org/en/docs/Web/HTML/Element/script)' and specifing its source to location of file over server, by this the web application/site loads a script file. In script file if we add any function to the document then we can access through document object. `document.ourFunction() - serverJS.js`_

```
serverJS.js
-----------
	document.ourFunction =  function( serverJS ){
		var getHeadTag		=	document.getElementsByTagName('head')[0]; 
		var newScriptTag	=	document.createElement('script'); 
		newScriptTag.type	=	'text/javascript'; 
		newScriptTag.src	=	serverJS;
		// adding <script> to the end of <head> tag.
		getHeadTag.appendChild(newScriptTag);
	}
	// document.ourFunction('http://localhost:8088/WebApplication/serverJS.js');

JAVA
----
	jse.executeScript("document.ourFunction('http://localhost:8088/WebApplication/serverJS.js')");
```