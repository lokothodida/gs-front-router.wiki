# Plugins Required
* [i18n Gallery](http://get-simple.info/extend/plugin/i18n-gallery/160/)

# Outcome
```
desired/path/to/gallery/$slug  -> display gallery $slug
```

# Gallery
## Route
```
desired/path/to/gallery/([a-z0-9-]+)
```

## Action
```php
<?php

return array(
  'title'   => 'Viewing gallery (' . $args[0] . ')',
  'content' => function($slug) {
    get_i18n_gallery($slug);
  }
);
```