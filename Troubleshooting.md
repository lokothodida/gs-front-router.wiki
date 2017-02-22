# My route isn't working!
Check to see that:

* The regular expression for the route is correct and well formed. Remember that forward-slashes should not be escaped.
* Any capture expressions have brackets, e.g. `user/([a-z0-9-])` will work, but user/[a-z0-9-]` will not
* Your action starts with `<?php`.
* (If you want a RESTful API) your `callback` must return a `type` parameter.