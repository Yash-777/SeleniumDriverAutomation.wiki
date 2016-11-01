### JavaScript Popup Boxes for [User interaction](http://javascript.info/tutorial/user-interaction-alert-prompt-and-confirm)

_Type of Popup Boxes are:_
* alert
* confirm
* prompt

**NOTE** « _JavaScript Popup Boxes like alert,confirm & prompt windows which halt's the execution of JavaScript until the dialog box is closed. The main purpose is to make sure the information comes from user but not from the script._

* **`Alert:`** _The Window.[alert()](https://developer.mozilla.org/en-US/docs/Web/API/Window/alert) method displays an alert dialog with the optional specified content and an OK button._

_Syntax:_
```
var message = 'Hello world!';
window.alert(message);
```
![Alert Box](https://developer.mozilla.org/files/130/AlertHelloWorld.png)

* **`Confirm:`** _The Window.[confirm()](https://developer.mozilla.org/en-US/docs/Web/API/Window/confirm) method displays a modal dialog with an optional message and two buttons, OK and Cancel._

_Syntax:_
```
var message = "Do you really want to leave?";
var isVlaueOK = window.confirm(message);

if ( isVlaueOK ) { 
  window.open("exit.html", "Thanks for Visiting!");
}
```
![Confirmation Box](https://mdn.mozillademos.org/files/7163/firefoxcomfirmdialog_zpsf00ec381.png)

* **`Prompt:`** _The Window.[prompt()](https://developer.mozilla.org/en-US/docs/Web/API/Window/prompt) displays a dialog with an optional message prompting the user to input some text._

_Syntax:_
```
var message = "What's your sign?", defaultVal = 'scorpio';
var userMessage = window.prompt(message, defaultVal);

if ( userMessage.toLowerCase() == "scorpio" ) {
  alert("Wow! I'm a Scorpio too!");
}
```
![Prompt Box](https://mdn.mozillademos.org/files/11303/prompt.png)

> _Example code to verify the JavaScript-code gets blocked when an JavaScript Popup Boxes are active._

```
var i = 1, t;
function sleep(delay) {
	t = setTimeout("flow()",delay);
}
function flow(){
	switch(i){ 
		case 0: clearTimeout(t); break;
		default : console.log('Running : '+ (i++) );

		sleep(1000 * 2);
		if(i === 10) { i = -1; }
	}
}

flow();
```

**Note** « _By using Selenium framework we can handle these Popup Boxes._

### [Browser dialog window](http://www.seleniumeasy.com/selenium-tutorials/how-to-handle-authentication-popup-in-selenium-webdriver) for Authentication using Tomcat.

> _Selenium [Headers](http://sqa.stackexchange.com/q/12892/14385) for authenticating and [tomcat example](http://www.avajava.com/tutorials/lessons/how-do-i-use-basic-authentication-with-tomcat.html)_
```
driver.get("http://username:password@google.com/")
```