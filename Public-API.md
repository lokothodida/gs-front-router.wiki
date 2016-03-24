Front Router can be invoked from other plugins without explicitly saving a route.

Plugins can register routes from their registration file. First check to see that
Front Router is enabled, then use `add_action` to register the route accordingly:

```php
register_plugin(
  /* */
);

// ...

// pluginIsActive is a function available from GetSimple 3.3.4+
if (pluginIsActive('front_router')) {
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
}
```

You can write lightweight (read: single file) plugins whose job is only to set up the routes for functionality existing on your installation (e.g. typing together functionality for a specific
configuration of plugins).