Below are some common routing patterns that you may find useful.

# Slugs
Slugs are strings consisting of lowercase characters, `-` and integers. These are commonly
used for ids of different datatypes. Matching this type of string with a regular expression is straightforward:

## Route
```
path/to/something/([a-z0-9-]+)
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

# ~~GET parameters~~ (DEPRECATED since `v0.4.1`)
URL query parameters are no longer included in route matching. Fetch these parameters directly from the `$_GET` variable in your route's action.

~~You might want to have a URL with specific query parameters, e.g. `search?page=2&order=1`.
Matching on this with a regular expression requires you to specify each query parameter, and
escape the special characters (e.g. `?` and `&`).~~

## Route
```
path/to/something\?param1=(.*)   -- DEPRECATED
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

## Route
```
path/to/something\?words=(.*)\&order=(.*) -- DEPRECATED
```

## Action
```php
<?php

return array(
  'title' => /* */,
  'content' => function($words, $order) {
    // Page is path/to/something?words=$words&order=$order
  }
);
```

# Error Pages
You may want to have error pages for specific page types. For example, if a user isn't
on a valid page on your blog, you may want such a page to show a custom error message with
a link back to the main blog page.

This is easy to do by matching a wildcard to the main URL of your blog, and having this
route come *after* any other routes on the blog.

## Route
```
path/to/something/(.*)
```

## Action
```php
<?php

return array(
  'title' => /* */,
  'content' => function($errorURL) {
    // Wildcard matches everything off of path/to/something/
    // i.e. path/to/something/$errorURL was not matched by any other route
  }
);
```