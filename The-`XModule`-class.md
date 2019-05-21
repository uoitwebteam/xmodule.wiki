### The `XModule` class

The `XModule` class serves as a parent container for all elements. Generally, it just contains a version number (for the XModule version) and a `content` array containing the elements of the module.

To create a new XModule, create a `new` instance of its class; the default version is `1` if left with no parameters:

```php
use \XModule\Base\XModule;
$xmodule = new XModule();

// or without namespaces...
$xmodule = new \XModule\Base\XModule();
```