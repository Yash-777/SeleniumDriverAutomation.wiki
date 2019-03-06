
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

> org.openqa.selenium.InvalidArgumentException: ignore was not a valid `unhandledPromptBehavior` value. issue [`671`](https://github.com/mozilla/geckodriver/issues/617)

```java
String firefoxVersion = "55", FF_DriverPack = "v0.19.0";
capabilities.setCapability(CapabilityType.UNEXPECTED_ALERT_BEHAVIOUR, 
                           UnexpectedAlertBehaviour.IGNORE);
```
