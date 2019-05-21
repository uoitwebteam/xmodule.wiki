The `Link` class is a generic element for handling all XModule link behaviour; see the page on [XModule Links](https://xmodule-docs.modolabs.net/xmodule/links/) for more info. It has two required properties that must be supplied on creation, its path and type:

```php
use \XModule\Link;
use \XModule\Constants\LinkType;

$link = new Link("./details", LinkType::RELATIVE_PATH);
```

As demonstrated above, the link element's type must use one of the `LinkType` constants (in this case, `RELATIVE_PATH`).

Available link types include:

* RELATIVE_PATH
* EXTERNAL
* MODULE
* XMODULE
* NATIVE_PLUGIN