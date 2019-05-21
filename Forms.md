XModule form elements have their own namespace, `\XModule\Forms` – apart for the [`Form`](form) element itself, which lives with the rest of the `\XModule` namespace elements. All form elements must go inside a parent `Form` element.

All form elements inherit from the `FormElement` class, which gives them an input type and label. Additionally, some inherit from the `FormControl` class, which gives the input some additional properties, like a `name` attribute.

See the page on [XModule forms](https://xmodule-docs.modolabs.net/forms/) for more details.