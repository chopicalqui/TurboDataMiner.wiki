In contrast to the [Proxy History Analyzer](Proxy-History-Analyzers) or [Site Map Analyzers](Site-Map-Analyzers),
this analyzer only processes request/response items that were sent via Burp Suite's context menu item `Extensions`.

The following figure shows that currently the following Context Menu Analyzer scripts are loaded:
- Active Scan Selected Parameters
- XSS Polygot (Sniper)

[[https://github.com/chopicalqui/TurboDataMiner/blob/master/media/context-menu-analyzer-context-menu.png|alt=Not yet released]]

The implementation of the two analyzers is documented in the following figure. Note that the analyzers' tab name
corresponds to the context menu item names shown in the previous figure.

[[https://github.com/chopicalqui/TurboDataMiner/blob/master/media/context-menu-analyzer-example-script.png|alt=Not yet released]]

In technical terms, this analyzer implements the interfaces
[IContextMenuFactory](https://portswigger.net/burp/extender/api/burp/icontextmenufactory.html) and
[IContextMenuInvocation](https://portswigger.net/burp/extender/api/burp/icontextmenuinvocation.html) of the 
[Burp Suite Extender API](https://portswigger.net/Burp/extender/api/index.html). As a result, any HTTP request/response 
items can be sent to these analyzers via Burp Suite's context menu item `Extensions`.
