If you have set up a `blog` Special Page type with the i18n Special Pages plugin
(in conjunction with i18n Search), you may want to have the following URLs do the
following actions:

```
blog/archive/yyyy    -> show blog entries from the year yyyy
blog/archive/yyyy/mm -> show blog entries from the month mm in year yyyy
blog/*               -> error page for blog
```

You can do this with the following routes:

### Year Archive
```
blog/archive/([0-9]{4})
```

```html+php
<?php

$year = $args[0];

return array(
  // Page Title
  'title'   => 'Blog Entries from ' . $year,

  // Page Content
  'content' => function($year) {
    get_i18n_search_results(array(
      'tags' => array(      // search for tags corresponding to
        '_special_blog',    // special blog pages
        '_cre_' . $year,    // created in $year
        // More information about tag searching here:
        // http://mvlcek.bplaced.net/get-simple/i18nsearch
      ),
    ));
  }
);
```
### Month Archive
```
blog/archive/([0-9]{4})/([0-9]{2})
```

```html+php
<?php

$year  = $args[0];
$month = $args[1];

return array(
  // Page Title
  'title'   => 'Blog Entries from ' . $year . '/' . $month,

  // Page Content
  'content' => function($year, $month) {
    get_i18n_search_results(array(
      'tags' => array(
        '_special_blog',
        '_cre_' . $year . $month
      ),
    ));
  }
);
```

### Error
```
blog/(.*)
```

```html+php
<?php

return array(
  // Page Title
  'title'   => 'Blog entry not found!',

  // Page Content
  'content' => function($url) {
    echo '<p>Sorry, the url ' . $url . ' is not a valid page in this blog!</p>';
    echo '<p><a href="/blog">Back</a></p>';
  }
);
```