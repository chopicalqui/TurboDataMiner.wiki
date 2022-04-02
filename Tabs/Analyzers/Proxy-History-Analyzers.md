This analyzer executes the currently selected Python script on all request/response items, which are stored in
Burp Suite's [Proxy History](https://portswigger.net/burp/documentation/desktop/tools/proxy/history)
(see Burp Suite tab [Proxy](https://portswigger.net/burp/documentation/desktop/tools/proxy) > tab
[HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/history)) by using the API method `IBurpExtenderCallbacks.getProxyHistory()`.

Use this analyzer to gather intelligence based on the data already requested through the Burp Suite proxy.
