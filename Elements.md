All elements inherit from the base `Element` class, which takes care of setting the element's `elementType` property for you.

All classes are a direct representation of their name in Modo Labs' [XModule documentation](https://xmodule-docs.modolabs.net) stylized in PascalCase; for instance, the class for a button container element is called `ButtonContainer`. __The only exception is the XModule [list element](https://xmodule-docs.modolabs.net/elements/list/), which is called `LinkList` due to a conflict with PHP's native `List` class.__

To use an element, create a `new` instance of its class:

```php
use \XModule\LinkButton;

$linkbutton = new LinkButton();
```

The classes have properties that are direct representations of the element's properties in the [XModule docs](https://xmodule-docs.modolabs.net). For example, a [`LinkButton`](https://xmodule-docs.modolabs.net/elements/link_button/) class will have a `disabled` property which receives a boolean value. __These values are accessible via "getter/setter" methods with names that follow a format of `get{PropertyName}`/`set{PropertyName}`:__

```php
$linkbutton->setDisabled(true);
```

Elements with required properties must take their requirements as arguments in the constructor. For instance, the [`Heading`](https://xmodule-docs.modolabs.net/elements/heading/) element has a required `title` property, therefore its title must be declared when the new instance is created. Optional properties, such as its `description` or `id`, can also be set inside an options array during creation for convenience:

```php
use \XModule\Heading;

$heading = new Heading("Songs About Cats");

// or with optional properties...
$heading = new Heading("Songs About Cats", [
  "id" => "cat_songs",
  "description" => "Look at all the tunes about these amazing creatures!"
]);
```

All properties, required or optional, can either be set immediately on creation or at a later time using getter/setters (as in the first example):

```php
$heading->setId("cat_songs");
$heading->setDescription("Look at all the tunes about these amazing creatures!");
```

Some elements take other elements for their properties. For example, the [`LinkList`](https://xmodule-docs.modolabs.net/elements/list/) element takes an array of `LinkListItem` elements for its `items` property. In this case, it's recommended to create the "inner" items first and then add them to the parent as you work your way up:

```php
use \XModule\LinkList;
use \XModule\LinkListItem;

$listitems = [
  new LinkListItem(["heading" => "Cashmere Cat - Mirror Maru"]),
  new LinkListItem(["heading" => "deadmau5 - 50 something cats"]),
  new LinkListItem(["heading" => "Squarepusher - Hello Meow"])
];
$list = new LinkList(["items" => $listitems]);
```

Properties whose values are arrays (such as `items` or `cells`) also offer an `add{PropertyName}` method on their parent class for adding single items imperatively:

```php
$listitem = new LinkListItem(["heading" => "Cashmere Cat - Mirror Maru"]);
$list->addItem($listitem);
```