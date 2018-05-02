A [browser extension](https://developer.chrome.com/extensions) is a plug-in that extends the functionality of a web browser with additional features, modify web pages, and integrate your browser with the other services you use. They are built on web technologies such as HTML, JavaScript, and CSS.
<br />User interfaces should be minimal and have intent.
<br />They can range from a **simple icon**, such as the Google Mail Checker extension. ![](https://developer.chrome.com/static/images/index/gmail-small.png)

<br />CHROME « Extension files are zipped into a single [.crx package]() that the user downloads and installs. This means extensions do not depend on content from the web, unlike ordinary web apps.

 * [Manifest File Format](https://developer.chrome.com/extensions/manifest)
_Every extension has a JSON-formatted manifest file, named `manifest.json`, that provides important information._


```json
{
  "name" : "My Extension",
  "description": "This is the short description about m",
  "icons": {
    "48": "icon_48.png",
      "128": "icon_128.png"
  },
  "version": "1.0",
  "manifest_version": 2,
    "update_url": "http://*.google.com/service/update2/crx",

   "browser_action": {
      "default_icon": "icon_128.png",
      "default_title": "Text for chrome™",
      "default_popup" : "/pathFolder/mypopup.html"
   },
   
   "background": {
      "page": "html/background.html"
   },
   "options_page": "html/options.html",
   "permissions": [ "contextMenus", "tabs", "webRequest", "webRequestBlocking", "http://*/*", "https://*/*", "tts" ],
   
   "content_scripts": [ {
      "js": [ "scripts/lib/jquery.min.js", "scripts/common/options.js", "scripts/common/utils.js",  ],
      "matches": [ "\u003Call_urls>" ]
   } ],
}
```