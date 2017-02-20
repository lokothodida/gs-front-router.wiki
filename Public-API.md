# Actions/Hooks
| Hook ID | Description | Support |
|---|---|---|
|`front-route`| Called when front router is running through the routes (saved and registered) | 0.1+ |

# Methods
### `addFrontRoute(string $route, function $action)`
Adds a front route with a given `$route` and `$action`. Use with the `front-route` hook
during plugin registration to register the route.

```php
// your_plugin.php

// ...
register_plugin(
  /* */
);

// ...

add_action('front-route', 'addFrontRoute', array(
  // Route
  'your/desired/regex/route/(.*)',

  // Action
  // Parameters passed are the same as the ones passed to the 'content' action
  function($url) {
    return array(
      'title'   => 'Your Desired Page Title',
      'content' => function($url) {
        echo 'You are on your/desired/regex/route/' . $url;
      }
    );
  }
));
```

You can write lightweight (read: [single file](https://github.com/lokothodida/gs-front-router/tree/master/front_router/examples)) plugins whose job is only to set up the routes for functionality existing on your installation (e.g. tying together functionality for a specific
configuration of plugins).

See [Action Options](Action-Options) for more information about the properties that actions can have.