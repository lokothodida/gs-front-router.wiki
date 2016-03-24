If you have set up a `blog` Special Page type with the Special Pages plugin, you
may want to have the following URLs do the follwing actions:

```
blog/archive/yyyy    -> show blog entries from the year yyyy
blog/archive/yyyy/mm -> show blog entries from the month mmm in year yyyy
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
      'tags' => array('_special_blog', '_cre_' . $year),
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
$month = $args[0];

return array(
  // Page Title
  'title'   => 'Blog Entries from ' . $year . '/' . $month,

  // Page Content
  'content' => function($year, $month) {
    get_i18n_search_results(array(
      'tags' => array('_special_blog', '_cre_' . $year . $month),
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
    ?>
    <p>Sorry, the url <?php echo $url; ?> is not a valid page in this blog!</p>
    <p><a href="/blog">Back</a></p>
    <?php
  }
);
```