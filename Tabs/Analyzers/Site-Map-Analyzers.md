This analyzer executes the currently selected Python script on all request/response item, which are stored in
Burp Suite's [Site Map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map)
(see Burp Suite tab [Target](https://portswigger.net/burp/documentation/desktop/tools/target) > tab
[Site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map)) by using the API method
`IBurpExtenderCallbacks.getSiteMap(null)`.

Use this analyzer to gather intelligence based on all data Burp Suite has gathered about the application.
