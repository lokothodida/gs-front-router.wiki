# Plugins Required
* [External Commenting](http://get-simple.info/extend/plugin/external-commenting/73/)

# Outcome
```
topics/$slug/view   -> view the disqus comments for the page $slug
```

# Comments
## Route
```
topics/([a-z0-9-]+)/view
```

## Action
```php
<?php

return array(
  'title'   => 'Viewing comments for page ' . $args[0],
  'content' => function($slug) {
    get_external_comments($slug);
  }
);
```