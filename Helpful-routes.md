Below are some common routing patterns that you may find useful.

# Slugs
## Route
```
path/to/something/([a-z0-9-z]+)
```

## Action
```php
<?php

return array(
  'title' => /* */,
  'content' => function($slug) {
    // Page is path/to/something/$slug
  }
);
```

# GET parameters
## Route
```
path/to/something\?param1=(.*)
```

## Action
```php
<?php

return array(
  'title' => /* */,
  'content' => function($param1) {
    // Page is path/to/something?param1=$param1
  }
);
```

# Error Pages
## Route
```
path/to/something/(.*)
```

## Action
```php
<?php

return array(
  'title' => /* */,
  'content' => function($url) {
    // Wildcard matches everything off of path/to/something/
  }
);
```