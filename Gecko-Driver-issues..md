> `UNEXPECTED_ALERT_BEHAVIOUR.IGNORE` is not supported by GeckoDriver.

Issue commented by [`Yash-777`](https://github.com/mozilla/geckodriver/issues/617#issuecomment-331165964) - Bug [1264259](https://bugzilla.mozilla.org/show_bug.cgi?id=1264259)
```java
DesiredCapabilities capabilities = new DesiredCapabilities();
capabilities.setCapability(CapabilityType.UNEXPECTED_ALERT_BEHAVIOUR,
	                   UnexpectedAlertBehaviour.DISMISS);

//org.openqa.selenium.InvalidArgumentException: 
//unhandledPromptBehavior was not a the name of a known capability or a valid extension capability
```

---

While signing `selenium-3` jar we have faced some problem. To overcome this, we need to remove duplicate files in jar and then we need to sign the jar file.