* Login UI
  * on login complete

    send using `window.chrome.webview.postMessage(JSON.stringify(jsonObj))`

    ```
    var jsonObj = {
       action: "login_complete",
       email: "aaa@gmail.com",
       uuid: "1234dfas12313"
    }
    ```
* Contacts List UI
  * on call button is cliked

    send using `window.chrome.webview.postMessage(JSON.stringify(jsonObj))`
    ```
    var jsonObj = {
            action: "call",
            email: "aaa@gmail.com",
            uuid: "dkjflkaj3294802"
        }
    ```