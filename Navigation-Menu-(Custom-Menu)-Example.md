# Plugins Required
* [Custom Menu](https://github.com/lokothodida/gs-custom-menu)

# Outcome
```
some/desired/path/$menuId  -> display the custom menu with id $menuId
```

This is useful for dynamically generating pages for your custom menus, and is likely to
be used in aid of something else (e.g. creating a custom navigation structure for your
[Catalog](Catalog-(i18n-Special-Pages)-Example)).

# Menu
## Route
```
some/desired/path/([a-z0-9]+)
```

## Action
```php
<?php

return array(
  'title'   => /* */,
  'content' => function($slug) {
    get_custom_menu($slug);
  }
);
```