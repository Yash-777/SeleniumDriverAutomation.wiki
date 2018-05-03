A [browser extension](https://developer.chrome.com/extensions) is a plug-in that extends the functionality of a web browser with additional features, modify web pages, and integrate your browser with the other services you use. They are built on web technologies such as HTML, JavaScript, and CSS.

Each extension has the following files:

 * A manifest file
 * One or more HTML files (unless the extension is a theme)
 * Optional: One or more JavaScript files
 * Optional: Any other files your extension needs—for example, image files

[Webstore Hosting and Updating](https://developer.chrome.com/extensions/hosting)<br />
All extensions are distributed to users as a special ZIP file with a .crx suffix. Extensions hosted in the Chrome Web Store are uploaded through the Developer Dashboard as .zip files. The publishing process automatically converts the .zip into a .crx file.

<br />User interfaces should be minimal and have intent.
<br />They can range from a **simple icon**, such as the Google Mail Checker extension. ![](https://developer.chrome.com/static/images/index/gmail-small.png)

Image Icons Sample CDNS:
 * ![stackoverflow](https://cdn.sstatic.net/Sites/stackoverflow/img/favicon.ico 'stackoverflow')
 * ![github](https://assets-cdn.github.com/favicon.ico 'github')

<br />CHROME « Extension files are zipped into a single [.crx package](http://crxextractor.com/) that the user downloads and installs. This means extensions do not depend on content from the web, unlike ordinary web apps.

 * [Manifest File Format](https://developer.chrome.com/extensions/manifest)
_Every extension has a JSON-formatted manifest file, named `manifest.json`, that provides important information._


```json
{
  "name" : "My Extension with Table of data",
  "short_name": "My Extension",
  "default_locale": "en",
  "description": "__MSG_application_description__",
  "homepage_url": "http://www.webclipdrop.io",
  "icons": {
    "48": "icon_48.png",
    "128": "icon_128.png"
  },
  "version": "1.0",
  "manifest_version": 2,
  "minimum_chrome_version": "57",
    "update_url": "http://*.google.com/service/update2/crx",

  "browser_action": {
    "default_icon": {
      "19": "images/icon-19.png",
      "38": "images/icon-38.png"
    },
    "default_title": "Text for chrome™",
    "default_popup" : "/pathFolder/mypopup.html"
  },
   
  "background": {
    "page": "html/background.html",
    "persistent": false,
    "scripts": ["background.js"]
  },
  "options_page": "html/options.html",
  "permissions": [
    "storage", "unlimitedStorage",
    "webRequest", "webRequestBlocking",
    "contextMenus", "tabs", "tts", "activeTab",
    "identity",
    "notifications",
    "downloads", "\u003Call_urls>",
    "<all_urls>", "http://*/", "https://*/"
  ],
  // web_accessible_resources: Resources inside of packages using manifest_version 2 or above are blocked by default, 
  // and must be 'whitelisted' for use via this property. When an extension uses the 'webRequest' or 'declarativeWebRequest' 
  // APIs to redirect a public resource request to a resource that is not web accessible, such request is also blocked.
  "web_accessible_resources": [
    "/src/*",
    "/bower_components/*",
    "/images/*",
    "/pathFolder/*"
  ],
  "content_scripts": [
    {
      "matches": ["http://*/*", "https://*/*", "\u003Call_urls>"],
      "js": [ "scripts/lib/jquery.min.js", "scripts/common/options.js", "scripts/common/utils.js",
              "lib/utils.js", "lib/vue.js", "content/content.js", "lib/xpath.js"
            ],
      "css": ["content/content.css"],
      "run_at": "document_start (or) document_end"
    }
  ],
  // "content_security_policy": "script-src 'self'; object-src 'self'",
  "content_security_policy":
    "script-src 'self' http://localhost:9000 https://maps-staging.webclipdrop.io/ 'unsafe-eval'; object-src 'self' http://localhost:9000 https://staging.webclipdrop.io",
  "incognito": "spanning"
}
```
[Web APIs](https://developer.chrome.com/extensions/api_other)<br />
In addition to the `chrome.* APIs`, extensions can use all the APIs that the browser provides to web pages and apps. If the browser doesn't support an API you want to use, you can bundle additional API libraries into your extension.

Here's a sampling of the APIs that extensions can use:
<br />
Standard [**JavaScript APIs**](https://developer.chrome.com/extensions/api_index) « Chrome provides extensions with many special-purpose APIs like chrome.runtime and chrome.alarms to use with permissions key.
<br />
**XMLHttpRequest** « Use XMLHttpRequest to request data from one or more servers. The permissions field of the manifest specifies which hosts the extension can send requests to.
< br />
**V8 APIs, such as JSON** « Because JSON is in V8, you don't need to include a JSON library to use JSON functions.
<br />
**APIs in bundled libraries** « If you want to use a library that the browser doesn't provide (for example, jQuery), you can bundle that library's JavaScript files with your extension. Bundled libraries work in extensions just as they do in other web pages.
<br />
**HTML5 and other emerging APIs** « Google Chrome supports HTML5 features, along with other emerging APIs. Here are some of the APIs you can use:
 * audio, application cache, canvas, geolocation, local storage ..,

----

 * `chrome-extension://` to see list of used extension by the user.
 <br /> `C:\Users\{user}\AppData\Local\Google\Chrome\User Data\Default\Extensions`
 <br /> `c:\Program Files (x86)\Google\Chrome\Application\<VERSION>\Extensions\`
 * `chrome://version/` to get browser proile.

-----

Referenced Extensions:
 * [WebClipDrop - Capture Data & Fill Forms Easy](https://www.webclipdrop.io/)

-----

Browser speed test « A browser speed test is a computer benchmark that scores the performance of a web browser, by measuring the browser's efficiency in completing a predefined list of tasks.
<br />
[`SunSpider`](https://webkit.org/perf/sunspider/sunspider.html) is a benchmark suite that aims to measure JavaScript performance on tasks relevant to the current and near future use of JavaScript in the real world, such as encryption and text manipulation. The suite further attempts to be balanced and statistically sound

SunSpider is no longer maintained. We recommend [JetStream](http://browserbench.org/JetStream/), which tests the JavaScript techniques used by advanced web applications.