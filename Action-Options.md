# Actions
Actions are functions that return an array of information. This information will modify the page's content in the event of a successful route match. For example:

```php
// Route
test
```
```php
// Action
<?php
return array(
  'title'   => 'Test'
  'content' => 'Test page',
);
```

# Options
## `title`
* **Type**: `string`
* **Optional**

The page title. If it matches an existing page it will use that title. Otherwise it will have the 404 error title.

## `content`
* **Type**: `string|function`
* **Mandatory**

The content to be displayed. If it is a string, the page content will just be the string. If it is a function, the router will execute the function, and pass the matched strings as arguments. The `echo`ed output will be buffered into a string and used for the new page content.

```php
// Route
test/([a-z0-9-]+)

// Action
<?php

return array(
  'title'   => 'Test with example slug',
  'content' => function($slug) {
    echo 'You are currently on page ' . $slug;
  }
);
```

## `template`
* **Type**: `string`
* **Optional**

The template file for the active theme, which renders the rest of the page. This defaults to `template.php`.

# REST

The following properties are to be used for RESTful API services. These will completely overwrite the original page's HTML output (draft for v0.5.0). 

## `type`
* **Type**: `string`
* **Optional**

Specify the output type of your API's endpoint (e.g. `json`).

## `method`
* **Type**: `string`
* **Optional**

Specify the response type (e.g. `get`, `post`). If the response type does not match this, the route will fail.