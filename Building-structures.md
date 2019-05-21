To compile your elements into an XModule that can be rendered, they need to be added to a parent `XModule` class (such as the one created in ["The XModule class"](../the-xmodule-class)) after they've been configured:

```php
$xmodule->setContent([$heading, $list]);

// or one by one...
$xmodule->addContent($heading);
$xmodule->addContent($list);
```

The above example illustrates adding `content` to an XModule; the same pattern can be followed to create an XModule that instead features `regionContent`, i.e. for use as the result of an Ajax-loaded element, like a list whose items are dynamic:

```php
$xmodule->setRegionContent($listitems);

// or one by one...
$xmodule->addRegionContent($listitem1);
$xmodule->addRegionContent($listitem2);
```

To expose a "final" view of your XModule (i.e. for sending as JSON from your API), you'll need to call your module's `render` method after configuring all elements/properties/content. This collapses all its properties into a single, flat representation that respects the XModule API footprint. __Keep in mind that this representation is still a PHP array – you'll need to `json_encode` the result before sending it anywhere:__

```php
$rendered = $xmodule->render();
echo json_encode($rendered);

// or in one line...
echo json_encode($xmodule->render());
```