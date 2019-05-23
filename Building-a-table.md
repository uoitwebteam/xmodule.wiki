Rendering a table is a common layout task. Often we'll need to operate on a large set of data – usually an array – to create a cascade of rows with cells.

Take for example the following JSON array of 'person' objects:

```json
[
  {
    "id": 1,
    "name": "Jane Goodall",
    "rsvp": false
  },
  {
    "id": 2,
    "name": "Ada Lovelace",
    "rsvp": true
  },
  {
    "id": 2,
    "name": "Marie Curie",
    "rsvp": true
  }
]
```

We can create an XModule `Table` element from this array by using PHP's `array_map()` function to iteratively transform it. The properties of each of object become the row's `cells`, each object becomes one of the `rows`, and finally the rows are added to a table with the appropriate headings.

Below is an example that demonstrates how such as structure might be achieved, as well as use of the shared `Link` element in order to make the table rows linkable.

## Imports

First we import the needed elements – the base, the table elements, and link elements:

```php
// base container
use \XModule\Base\XModule;

// table parts
use \XModule\Table;
use \XModule\TableCell;
use \XModule\TableRow;
use \XModule\TableColumnOption;

// link and type constant
use \XModule\Shared\Link;
use \XModule\Constants\LinkType;
```

## Initialization and data parsing

The first thing we'll need to create is a new `XModule` container for our table:

```php
$xmodule = new XModule();
```

Assuming the raw JSON data is already stored in a variable called `$json`, we'll need to decode it into a PHP-readable format – in this case, an associative array:

```php
$data = json_decode($json, true);
```

## Transform array into table rows with cells

Next, the array of person objects stored in the `$data` variable will need to be transformed into an array of `TableRow` instances. We can use `array_map()` to walk along the array and return something new for each array item:

```php
$rows = array_map(function ($person) {
  // ...
}, $data)
```

Inside the `array_map()` callback function, we can extract the needed parts from each object and assign them to a `Link` and `TableCell`s:

```php
// ...function ($person) {
  $id = $person["id"];
  $link = new Link("./person/$id", LinkType::RELATIVE_PATH);
  $cells = [
    new \XModule\TableCell(["title" => $id]),
    new \XModule\TableCell(["title" => $person["name"]]),
    new \XModule\TableCell(["title" => $person["rsvp"] ?: "Yes" : "No"])
  ];
// ...}
```

Finally, we can assign the link and cells to a new `TableRow` instance and return it as the replacement array item:

```php
// ...function ($person) {
  $row = new \XModule\TableRow([
    "cells" => $cells,
    "link" => $link
  ]);
  // !!! important – return the replacement array item
  return $row;
// ...}
```

## Add rows to table with column headings

To display the rows, we'll need a `Table` element to hold them. This is where we can use `TableColumnOption` elements to define the table's header row, as well as optionally give the table some heading text:

```php
$table = new \XModule\Table([
  "heading" => "Science Party guest list",
  "columnOptions" => [
    new \XModule\TableColumnOption(["header" => "ID"]),
    new \XModule\TableColumnOption(["header" => "Name"]),
    new \XModule\TableColumnOption(["header" => "Has RSVP?"])
  ],
  "rows" => $rows
]);
```

## Add table to module and render

Last but not least, the table must be added to the `XModule` instance:

```php
$xmodule->addContent($table);
// or...
// $xmodule->setContent([ $table ]);
```

To return a final JSON-encoded version of your XModule, be sure to call the `XModule` element's `render()` method to flatten its properties:

```php
echo json_encode($xmodule->render());
```

### Full example

```php
/**
 * Imports
 */
use \XModule\Base\XModule;
use \XModule\Table;
use \XModule\TableCell;
use \XModule\TableRow;
use \XModule\TableColumnOption;
use \XModule\Shared\Link;
use \XModule\Constants\LinkType;

/**
 * Initialization and data parsing
 */
$xmodule = new XModule();

$data = json_decode($json, true);

/**
 * Transform array into table rows with cells
 */
$rows = array_map(function ($person) {
  $id = $person["id"];
  $link = new Link("./person/$id", LinkType::RELATIVE_PATH);
  $cells = [
    new \XModule\TableCell(["title" => $id]),
    new \XModule\TableCell(["title" => $person["name"]]),
    new \XModule\TableCell(["title" => $person["rsvp"] ?: "Yes" : "No"])
  ];
  $row = new \XModule\TableRow([
    "cells" => $cells,
    "link" => $link
  ]);
  return $row;
}, $data);

/**
 * Add rows to table with column headings
 */
$table = new \XModule\Table([
  "heading" => "Science Party guest list",
  "columnOptions" => [
    new \XModule\TableColumnOption(["header" => "ID"]),
    new \XModule\TableColumnOption(["header" => "Name"]),
    new \XModule\TableColumnOption(["header" => "Has RSVP?"])
  ],
  "rows" => $rows
]);

/**
 * Add table to module and render
 */
$xmodule->addContent($table);

echo json_encode($xmodule->render());
```

### Result:

```json
{
  "metadata": {
    "version": "1"
  },
  "content": [{
    "elementType": "table",
    "heading": "Science Party guest list",
    "columnOptions": [{
        "header": "ID"
      },
      {
        "header": "Name"
      },
      {
        "header": "Has RSVP?"
      }
    ],
    "rows": [{
        "link": {
          "relativePath": "./person/1"
        },
        "cells": [{
            "title": "1"
          },
          {
            "title": "Jane Goodall"
          },
          {
            "title": "No"
          }
        ]
      },
      {
        "link": {
          "relativePath": "./person/2"
        },
        "cells": [{
            "title": "2"
          },
          {
            "title": "Ada Lovelace"
          },
          {
            "title": "Yes"
          }
        ]
      },
      {
        "link": {
          "relativePath": "./person/2"
        },
        "cells": [{
            "title": "2"
          },
          {
            "title": "Marie Curie"
          },
          {
            "title": "Yes"
          }
        ]
      }
    ]
  }]
}
```