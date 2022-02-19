In contrast to the [Proxy History Analyzer](Proxy-History-Analyzers) or [Site Map Analyzers](Site-Map-Analyzers),
this analyzer only processes request/response items that were sent via Burp Suite's context menu item `Extensions`.

In technical terms, this analyzer implements the interfaces `IContextMenuFactory` and `IContextMenuInvocation` of the 
[Burp Suite Extender API](https://portswigger.net/Burp/extender/api/index.html). As a result, any HTTP request/response 
items can be sent to these analyzers via Burp Suite's context menu item `Extensions`.