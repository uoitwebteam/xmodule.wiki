Some XModule elements, like the list and container element, accept _Ajax_ content in place of their regular static content; see the page on [Ajax Content](https://xmodule-docs.modolabs.net/xmodule/ajax/) for more details. In these cases, it is necessary to provide an `AjaxContent` instance for the element's content.

The `AjaxContent` class requires a path argument, which points to the relative URL that will supply the "inner" content:

```php
use \XModule\Container;
use \XModule\Shared\AjaxContent;

$container = new Container();
$ajaxcontent = new AjaxContent("./details?region_content=true");

$container->setContent($ajaxcontent);
```

When using Ajax content instead of regular content, remember to use the `setContent` method (like above) and just supply a single `AjaxContent` item instead of an array of elements like you'd normally supply. This is because the array of items will be supplied as the `regionContent` of the XModule that provides the inner Ajax content:

```php
// ./details?region_content=true

use \XModule\Base\XModule;
use \XModule\Heading;
use \XModule\Image;

$xmodule = new XModule();
$heading = new Heading("Cat travels via Ajax");
$image = new Image("https://placekitten.com/200/300");

$xmodule->setRegionContent([$heading, $image]);
```

In the above examples, the rendered output (after a call to `json_encode($xmodule->render())`) would look like the following:

__Example 1__

```json
{
  "metadata": {
    "version": "1"
  },
  "content": [
    {
      "elementType": "container",
      "content": {
        "ajaxRelativePath": "./details?region_content=true"
      }
    }
  ]
}
```

__Example 2__

```json
{
  "metadata": {
    "version": "1"
  },
  "regionContent": [
    {
      "elementType": "heading",
      "title": "Cat travels via Ajax"
    },
    {
      "elementType": "image",
      "url": "https://placekitten.com/200/300"
    }
  ]
}
```