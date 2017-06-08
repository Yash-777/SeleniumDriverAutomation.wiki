#### `OPERA BROWSER`

When ever Opera Browser crashes, [Delete Auto update files](https://superuser.com/a/828493/559653) like,
```
opera_autoupdate.exe
opera_autoupdate.licenses
opera_autoupdate.version
```
	
Windows file in use unable to delete:
```cmd
C:\Program Files (x86)\Opera\28.0.1750.48_0>opera.exe --check-for-update-interval=0
```

When ever you open browser and click on About opera you can check these messages.
> Version:	28.0.1750.48
>	- Failed to download update
>	- Update checker is disabled [--check-for-update-interval=0]
>	- An error occurred while checking for updates [File unavailability - opera_autoupdate.exe]
	
[Opera crashes](http://www.opera.com/docs/changelogs/unified/1214/) whenever it checks for updates of two or more extensions at the same time.

```
Opera « more tools « Enable Developers tools [Check]
Opera « Developers tools « plug-ins - Disable all extensions.
```