#### [Screen Object](https://www.w3schools.com/js/js_window_screen.asp): _The screen object contains information about the visitor's screen._

> Note: There is no public standard that applies to the screen object, but all major browsers support it.

Screen Object Properties:

| Property | Description |
| :---:    |        :--- |
| availHeight |	Returns the height of the screen (excluding the Windows Taskbar) |
|availWidth	| Returns the width of the screen (excluding the Windows Taskbar) |
|colorDepth	| Returns the bit depth of the color palette for displaying images |
|height	| Returns the total height of the screen |
|pixelDepth	| Returns the color resolution (in bits per pixel) of the screen |
|width	| Returns the total width of the screen |

#### [Promises](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise):

A Promise is a proxy for a value not necessarily known when the promise is created.
It allows you to associate handlers with an asynchronous action's eventual success value or failure reason. 

<img src="https://mdn.mozillademos.org/files/8633/promises.png" alt="">

Singel Promise «
```javascript
let myFirstPromise = new Promise(function (resolve, reject) {
    // We call resolve(...) when what we were doing async succeeded, and reject(...) when it failed.
    // In this example, we use setTimeout(...) to simulate async code.
    // In reality, you will probably be using something like XHR or an HTML5 API.
    setTimeout(function () {
        console.log('async call');
        let isValid = false;
        if (isValid) {
            resolve('Valid');
        } else {
            reject('not Valid');
        }
        resolve("Success!"); // Yay! Everything went well!
    }, 2500);
});

myFirstPromise.then(function (message) {
        // It doesn't have to be a string, but if it is only a succeed message, it probably will be.
        console.log('the user is ', message, ' « So he can login and perform actions');
        console.log("Yay! " + message);
    })
    .catch(function (message) {
        console.log('the user is ', message, ' « So he has to signup');
    })
```
Javascript Beautifiers « _{http://jsbeautifier.org/, http://codebeautify.org/jsviewer, http://www.danstools.com/javascript-beautify/}_

Multiple Promises « Promises depends on other promises « [ Ex: NodeJS - Selenium WebdriverJS ]
```javascript
let loadApplicationURL = new Promise(function (resolve, reject) {

    // Wait for Web Application to Load.
    let isLoaded = true;
    if (isLoaded) {
        resolve('Loaded');
    } else {
        reject('not Loaded');
    }
});

let getTitle = function () {
    return new Promise(function (resolve, reject) {
        resolve('Application Title : ' + document.title);
    });
}

function wait(ms) {
    var start = new Date().getTime();
    var end = start;
    while (end < start + ms) {
        end = new Date().getTime();
    }
}

let getElement = function () {
    return new Promise(function (resolve, reject) {
        var element = document.getElementsByTagName('input')[0];
        if (element != 'undefined') {
            console.log('Element found Ele : ', element);

            resolve(element);
        } else {
            console.log('Element not found ');
            reject('Element not found');
        }
    });
}
let setElementBGColor = function (element) {
    return new Promise(function (resolve, reject) {
        console.log('Element style with background color Red');
        element.style.backgroundColor = 'red';
        resolve(element);
    });
}
let sendKeysToEle = function (element) {
    return new Promise(function (resolve, reject) {
        console.log('before');
        wait(7000); //7 seconds in milliseconds
        console.log('after');

        console.log('Element inserted with innerHTML data');
        element.innerHTML = "Search Key";
        resolve();
    });
}

// Call Promises
loadApplicationURL.then(function(fromResolve) {
    console.log('Applciation ' + fromResolve);
    // independent Single Fun
    getTitle().then(function(response) {
        console.log('Promise Return MSG : ', response);
    })

    // Dependent functions : One function depends on the response of its super | parent function.
    getElement()
        .then(function(element) {
            return setElementBGColor(element);
        })
        .then(function(element) {
            return sendKeysToEle(element);
        })
        .then(function() {
            console.log("Completed Promise.");
        })

}).catch(function(fromReject) {
    console.log('Application ' + fromReject);
})
```