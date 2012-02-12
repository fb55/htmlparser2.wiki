This is a simple list of modules that should be written on top of `htmlparser2``

##A better DOM
The current DOM is heavier than it needs to be. In most cases, comments, processing instructions and friends aren't necessary. Besides, text could be simply represented by strings, the wrapping object is obsolete.

The DomUtils are also not as fast as they could. Eg. IDs could be cached - the performance benefit for selecting IDs would be gigantic (we would have to check a single object instead of the whole tree!).

##A proxy handler
Sometimes, a user might want to filter the information he gets. This handler would simply duplicate all events. Other handlers might inherit from it.

##A selector handler
Often, just small portions of a page are needed. This handler would check every element that gets emitted and would call a callback when it's matched. Then, the user may assign callbacks. The handler should inherit from the proxy handler above.

The check should be based on functions, as the ones [fb55/CSSselect](https://github.com/FB55/CSSselect) returns.

##An [inliner](https://github.com/remy/inliner) port
Especially interesting for `readabilitySAX`, see [issue #14](https://github.com/FB55/readabilitySAX/issues/14).

> The port of inliner would emit all data it gets in string format (as HTML), so you could directly pipe it into an HTTP request.