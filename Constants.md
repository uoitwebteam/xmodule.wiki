Some XModule properties, such as the `actionType` property of the [`LinkButton`](https://xmodule-docs.modolabs.net/elements/link_button/) element, require one of a specific set of string values (like an "enum" type) – in this case, `constructive`, `destructive`, and `emphasized` are the allowed choices. To reduce the potential for errors and duplication caused by 'magic' string values, all enum-type values take __class constants__ named after their respective value.

All constants originate from the `\XModule\Constants` namespace and use SNAKE_CASE for their naming:

```php
use \XModule\LinkButton;
use \XModule\Constants\ActionType;

$linkbutton = new LinkButton([
  "title" => "Destroy Things",
  "actionType" => ActionType::DESTRUCTIVE
]);
```

This allows IDEs and tooling to offer autocomplete suggestions for enum values, and also throws errors for invalid/disallowed values at runtime:

```php
$linkbutton = new LinkButton([
  "title" => "Destroy Things",
  "actionType" => "dstructiveWithTypo"
]);

// !!! ERROR: invalid actionType "dstructiveWithTypo" provided for link button
```

Supported constants include:

* AccessoryIconPosition
* ActionType
* BrowserType
* ButtonType
* DisclosureIcon
* ElementType
* Enum
* Height
* Icon
* InputType
* LinkType
* Margins
* Position
* PostType
* Size
* Spacing
* TabType
* Target