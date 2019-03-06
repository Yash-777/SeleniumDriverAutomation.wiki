> `UNEXPECTED_ALERT_BEHAVIOUR.IGNORE` is not supported by GeckoDriver.

```java
String firefoxVersion = "55", FF_DriverPack = "v0.19.0";
capabilities.setCapability(CapabilityType.UNEXPECTED_ALERT_BEHAVIOUR, 
                           UnexpectedAlertBehaviour.IGNORE);
```

Exception:
```
org.openqa.selenium.InvalidArgumentException:
    ignore was not a valid `unhandledPromptBehavior` value.

//unhandledPromptBehavior was not a the name of a known capability or a valid extension capability
```


Issue commented by [`Yash-777`](https://github.com/mozilla/geckodriver/issues/617#issuecomment-331165964) - Bug [1264259](https://bugzilla.mozilla.org/show_bug.cgi?id=1264259)
```java
DesiredCapabilities capabilities = new DesiredCapabilities();
capabilities.setCapability(CapabilityType.UNEXPECTED_ALERT_BEHAVIOUR,
	                   UnexpectedAlertBehaviour.DISMISS);
```

---

> `driver.close()` issue [`966`](https://github.com/mozilla/geckodriver/issues/966).
```
org.openqa.selenium.SessionNotCreatedException: Tried to run command without establishing a connection
Build info: version: '3.5.1'
```
Solution:
```java
boolean isGechoDriver = true;

if (!isGechoDriver) {
    driver.close();
}
driver.quit();
```

---

> `driver.manage().window().maximize();` works incorrectly in Firefox gecko driver; issue [`993`](https://github.com/mozilla/geckodriver/issues/993)

Solution:
```java
if (!isGechoDriver) {
    driver.manage().window().maximize();
}
```

---

While signing `selenium-3` jar we have faced some problem. To overcome this, we need to remove duplicate files in jar and then we need to sign the jar file.