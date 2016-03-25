Examples of routes are welcomed on this wiki. If you have used the Front Router to achieve
some functionality with GetSimple, this wiki is a great place to document it for future reference.

When giving examples, specify what the routes are meant to do, the routing URLs and the
actions.

Below is a template for contributing an example:

# Example name
## Outcome
```
route1/this/route -> does this action
route2/that/route -> does that action
...
```

## Route 1
### Route
```
route1/this/route
```

### Action
```php
<?php

return array(
  'title'   => /* */,
  'content' => function() {
  }
);
```

## Route 2
### Route
```
route2/that/route
```

### Action
```php
<?php

return array(
  'title'   => /* */,
  'content' => function() {
  }
);
```