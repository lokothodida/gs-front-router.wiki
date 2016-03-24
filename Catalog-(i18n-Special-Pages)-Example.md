# Plugins Required
* [i18n Search](http://get-simple.info/extend/plugin/i18n-search/82/)
* [i18n Special Pages](http://get-simple.info/extend/plugin/i18n-special-pages/319/)

# Outcome
If you have set up a `catalog` Special Page type with the i18n Special Pages plugin
(in conjunction with i18n Search). To ensure that the item IDs don't conflict with
existing pages, you may wish to prefix your catalog item entries (e.g. `catalog-`).
At the same time, you might not want this prefixing to negatively impact the URL
structure of your catalog. Furthermore, you may want to show all items from a specific
category, or the results of a search:

```
catalog/category/$category    -> show items from $category
catalog/item/$item            -> show item with id catalog-$item
catalog/search                -> show search page for catalog
catalog/search?words=$query   -> show search results for a given $query
catalog/*                     -> error page for catalog
```

You can do this with the following routes:

# Category
## Route
```
catalog/category/([a-z0-9-]+)
```

## Action
```html+php
<?php

return array(
  // Page Title
  'title'   => 'Catalog (Category ' . $args[0] . ')',

  // Page Content
  'content' => function($category) {
    get_i18n_search_results(array(
      'tags' => array(
        '_special_catalog',
        $category,
      ),
    ));
  }
);
```

# Search Form
## Route
```
catalog/search
```

## Action
```html+php
<?php

return array(
  // Page Title
  'title'   => 'Search Catalog',

  // Page Content
  'content' => function() {
    get_i18n_search_form(array(
      'slug' => 'catalog/search'
    ));
  }
);
```

# Search Results
## Route
```
catalog/search?words=(.*)
```

## Action
```html+php
<?php

return array(
  // Page Title
  'title'   => 'Catalog Search "' . $args[0] . '"',

  // Page Content
  'content' => function($words) {
    get_i18n_search_results(array(
      'words' => $words,
    ));
  }
);
```

# Error
## Route
```
catalog/(.*)
```

## Action
```html+php
<?php

return array(
  // Page Title
  'title'   => 'Catalog page not found',

  // Page Content
  'content' => function($url) {
    echo '<p>Sorry, but this page does not exist in the catalog!</p>';
    echo '<p><a href="/catalog">Back</a></p>';
  }
);
```