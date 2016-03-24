# Plugins Required
* [i18n Search](http://get-simple.info/extend/plugin/i18n-search/82/)
* [i18n Special Pages](http://get-simple.info/extend/plugin/i18n-special-pages/319/)

# Outcome
If you have set up a `blog` Special Page type with the i18n Special Pages plugin
(in conjunction with i18n Search), you may want to have the following URLs do the
following actions:

```
blog/archive/yyyy    -> show blog entries from the year yyyy
blog/archive/yyyy/mm -> show blog entries from the month mm in year yyyy
blog/*               -> error page for blog
```

You can do this with the following routes:

# Year Archive
## Route
```
blog/archive/([0-9]{4})
```

## Action
```html+php
<?php

return array(
  // Page Title
  'title'   => 'Blog entries from ' . $args[0],

  // Page Content
  'content' => function($year) {
    get_i18n_search_results(array(
      'tags' => array(       // search for tags corresponding to
        '_special_blog',     // special blog pages
        '_cre_' . $year,     // created in $year
        // More information about tag searching here:
        // http://mvlcek.bplaced.net/get-simple/i18nsearch
      ),
      'order'     => '-creDate', // latest entry first
      'max'       => 999,        // show all entries
      'NOT_FOUND' => 'No blog entries from ' . $year . ' found.',
    ));
  }
);
```
# Month Archive
## Route
```
blog/archive/([0-9]{4})/([0-9]{2})
```

## Action
```html+php
<?php

return array(
  // Page Title
  'title'   => 'Blog entries from ' . $args[0] . '/' . $args[1],

  // Page Content
  'content' => function($year, $month) {
    get_i18n_search_results(array(
      'tags' => array(
        '_special_blog',
        '_cre_' . $year . $month
      ),
      'order'     => '-creDate',
      'max'       => 999,
      'NOT_FOUND' => 'No blog entries from ' . $year . '/' . $month . ' found',
    ));
  }
);
```

# Error
## Route
```
blog/(.+)
```

## Action
```html+php
<?php

return array(
  // Page Title
  'title'   => 'Blog page not found!',

  // Page Content
  'content' => function($url) {
    echo '<p>Sorry, the url ' . $url . ' is not a valid page in this blog!</p>';
    echo '<p><a href="/blog">Back</a></p>';
  }
);
```