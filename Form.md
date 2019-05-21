The `Form` element itself serves as a container for all form elements, and additionally, a [few other non-form elements](https://xmodule-docs.modolabs.net/appendix/supported_child_elements/) as well. Its only required property is the URL to which the form submits, i.e. the form's `action` attribute.

It is similar in function to the `Container` element, in that it holds an array of items (in this case, form elements) as its content under an `items` property:

```php
use \XModule\Form;
use \XModule\Forms\Text;

$form = new Form("./submit");
$firstname = new Text("First name", "name_first");
$lastname = new Text("Last name", "name_last");

$form->setItems([$firstname, $lastname]);

// or one at a time...
$firstname = new Text("First name", "name_first");
$form->addItem($firstname);
$lastname = new Text("Last name", "name_last");
$form->addItem($lastname);
```