This analyzer implements the interface [IHttpListener](https://portswigger.net/burp/extender/api/burp/ihttplistener.html) of the 
[Burp Suite Extender API](https://portswigger.net/Burp/extender/api/index.html). Thereby, it executes the current 
Python script after each response was received by Burp. Thus, if a request times out, then the Python script is not 
called for this request/response pair, and, as a result, this analyzer might not deliver complete results. Use this 
analyzer to gather on-the-fly intelligence from requests or responses that are currently sent or received (e.g., sent or 
received by Burp's Intruder for example).
