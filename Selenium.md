Selenium is one of the most popular automation testing framework  to automate web-applications  on java script enabled browsers.  
Selenium is designed in a way to test GUI[Elements position] and functional[entering text, on-click navigation, mouse over events… ] aspects of web application based on Application's DOM.

It's features are
* cross Browser compatibility ( Firefox, chrome, Internet Explorer, Safari, etc…)
* platform compatibility (Windows, Mac OS, Linux etc.)

Due to its existence in the open source community, it has become one of the most accepted tools among-st the testing professionals.
* it's free and open source.
* have a large user base and helping communities.

Selenium is not just a single tool or a utility, rather a package of several testing tools and for the same reason it is referred to as a Suite. Each of these tools is designed to cater different testing and test environment requirements.
* supports distributed testing.

The suite package constitutes of the following sets of tools: 

| Selenium Integrated Development Environment (IDE) | Selenium Remote Control (RC) | Selenium WebDriver leatest tool | Selenium Grid |
| :---         |     :---:      |     :---:      |          ---: |
| It is implemented as a Firefox extension, and allows you to record, edit, and debug tests.   | Selenium RC is a server that allows user to create test scripts in a desired programming language.    | WebDriver is a different tool altogether that has various advantages over Selenium RC. WebDriver directly communicates with the web browser and uses its native compatibility to automate.   | Selenium Grid is used to distribute your test execution on multiple platforms and environments concurrently.    |
| supports only Firefox   | It allows executing test scripts with a varied range of versions of Mozilla Firefox, Google Chrome, Internet Explorer and Opera.     | Same as RC    | Same as RC  |
| Selenium IDE includes the entire Selenium Core, allowing you to easily and quickly record and play back tests in the actual environment that they will run in.  | It doesn't support record and playback feature   | Same as RC   | Same as RC   |

--------------------------------------------------------------------------------
**WebDriver** doesn't require any server start before start execution. You can see that [`WebDriver`](https://github.com/Yash-777/SeleniumSource/wiki/Getting-Started) acts just as a normal Java library does: it's entirely self-contained, and you don't need to remember to start any additional processes or run any installers before using it.

```java
WebDriver driver = new FirefoxDriver();
```

--------------------------------------------------------------------------------
**Running Standalone [Selenium Server](http://selenium-release.storage.googleapis.com/index.html):**

Form [Jar Source](https://github.com/Yash-777/SeleniumSource) **Main-Class** is `org.openqa.grid.selenium.GridLauncher`

As per **`Grid Role`** class - Selenium server can run in one of the following roles:
 

> 1. **`NOT_GRID`** *[If -role option is omitted the server runs standalone not being a part of a grid]* 
> 2. **`HUB`** *[as a hub of a Selenium grid]* 
> 3. **`NODE`** *[as a node of a Selenium grid]*

--------------------------------------------------------------------------------
**NOT GRID**

 - **`RC `**[`(Selenium interface)`](https://github.com/Yash-777/SeleniumSource/blob/master/java/client/src/com/thoughtworks/selenium/Selenium.java)**`- IP:Port/selenium-server`**:

**[Selenium](https://en.wikipedia.org/wiki/Selenium_(software)) Remote Control ( [RC](http://www.seleniumhq.org/docs/05_selenium_rc.jsp#using-the-java-client-driver) ) requires server to be started before executing the test scripts.** RC server injects **Selenium core (JavaScript)** into the browser. The core (daemon process) receives commands from server by your test scripts and executes them in browser then results to your program. But cannot handle moving mouse cursors & mobile execution.
```java
    D:\> java -jar selenium-server-standalone-*.jar -host 127.0.0.1 -port 4444
```

**NOTE:** Place the browser related drivers at the location where the `selenium-server-standalone-*.jar` is available.

Java Client Driver:	
Client-Configures your browser to use the Selenium Server as an HTTP proxy and passes browser commands to server through `"/selenium-server/RemoteRunner.html?sessionId=1234"`, clients may send Driver **Command requests** to selenium server over HTTP as follows:

Code & Requests: RC Server continuously runs. we create daemon and from that communicate with browser.
```java
    Selenium daemon = new DefaultSelenium("172.16.20.156", 4464, "*firefox", "https://www.google.co.in/");
    daemon.start(); -- daemon.stop(); (OR)
    setUp("http://www.google.com/", "*firefox", 4454); selenium.windowMaximize();
```
```html    
GET:http://localhost:4454/selenium-server/driver/?cmd=open&1=https://www.google.co.in/&sessionId=9b1a232d9478497892e09cfc93cf665a
```
 - **`RC `**([`WebDriver`](http://www.seleniumhq.org/docs/03_webdriver.jsp#backing-webdriver-with-selenium)` interface)`**`- IP:Port/wd/hub/static/resource/hub.html`**:

*[RWD](https://github.com/Yash-777/SeleniumSource/wiki/RemoteWebDriver) Code & [Requests](https://advancedrestclient.com/)*:

![Not GRID](https://github.com/Yash-777/SeleniumAutomation/blob/master/NON_GRID.png?raw=true)

Start [`Selenium Server with Java Code`](http://www.testingexcellence.com/how-to-start-selenium-server-with-java-code/):
```java
import org.openqa.selenium.server.RemoteControlConfiguration;
import org.openqa.selenium.server.SeleniumServer;
import java.net.BindException;
import java.net.ServerSocket;

public class SocketServer {
	public static SeleniumServer server;
	public static void main(String[] args) throws Exception {
		startSeleniumServer();
	}
	public static void startSeleniumServer() throws Exception {
		try {
			ServerSocket serverSocket = new ServerSocket(RemoteControlConfiguration.DEFAULT_PORT);
			serverSocket.close();
			//Server not up, start it
			try {
				RemoteControlConfiguration rcc = new RemoteControlConfiguration();
				rcc.setPort(RemoteControlConfiguration.DEFAULT_PORT);
				server = new SeleniumServer(false, rcc);
			} catch (Exception e) {
				System.err.println("Could not create Selenium Server because of: " + e.getMessage());
				e.printStackTrace();
			}
			try {
				server.start();
				System.out.println("Server started");
			} catch (Exception e) {
				System.err.println("Could not start Selenium Server because of: " + e.getMessage());
				e.printStackTrace();
			}
		} catch (BindException e) {
			System.out.println("Selenium server already up, will reuse...");
		}
	}
}

```

**NOTE:** Place the browser related drivers in Class Path.

```javascript
       
    Requests:
    http://127.0.0.1:4454/wd/hub/session
    	/123...[SESSIONID]
    		/url
    		{ "url" : "http://demo.opencart.com/index.php?route=account/login" }
    
    	
    		/execute
    		{ "script" : "document.querySelectorAll( arguments[0] )[0].click();", "args" : ['input.btn'] }

```

--------------------------------------------------------------------------------

**Selenium [Grid](https://github.com/Yash-777/SeleniumSource/wiki/Grid2)** can be used to execute same or different test scripts on multiple platforms and browsers concurrently so as to achieve distributed test execution, testing under different environments and saving execution time remarkably. [ `- IP:Port/grid/console`]

**HUB** *`Grid HUB Running as a standalone server:` Hub is a central point which distributing tests on several node-machines, which are registered to it for parallel execution.*

```java
    java -jar selenium-server-standalone-2.53.0.jar -host 127.0.0.1 -port 4454 -role hub -log "D:\\HUB_Log.txt"
```
**NODE** *[RC] has to post a request to HUB in order to register with it, by this URL - `IP:Port//grid/register`.* 

```java
    java -jar selenium-server-standalone-2.53.0.jar -host 127.0.0.1 -port 4458 -role node 
    -hub http://127.0.0.1:4454/grid/register -hubHost 127.0.0.1 -hubPort 4454 
    -browser browserName=firefox,version=24.0, maxinstance=1,platform=WINDOWS7 
    -browser  browserName=chrome,version=53.0,platform=WINDOWS 
    -Dwebdriver.chrome.driver=D:\\Drivers\\chromedrivers\\2.24\\chromedriver.exe
```

`Running as a grid node:` browser Instance INFO: browserName=chrome, version=53.0, maxinstance=1, platform=WINDOWS Command Line parameters with [System Property](http://docs.oracle.com/javase/6/docs/technotes/tools/windows/java.html) values -Dproperty=value -D[chrome](http://chromedriver.storage.googleapis.com/index.html)=[driverAddress](http://chromedriver.storage.googleapis.com/) (If value is a string that contains spaces, you must enclose the string in double quotes)


