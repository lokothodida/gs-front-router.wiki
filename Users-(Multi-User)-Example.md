# Plugins Required
* [Multi User](http://get-simple.info/extend/plugin/multi-user/133/)

# Outcome
```
users        -> list of users on the site
users/$user  -> profile of $user
```

# User List
## Route
```
users
```

## Action
```php
<?php

return array(
  'title'   => 'View Users',
  'content' => function() {
    // Get user files
    $dir   = GSUSERSPATH . '*.xml';
    $files = glob($dir);
    
    // Display user ids
    echo '<ul>';
    
    foreach ($files as $file) {
      $user = basename($file, '.xml');
      echo '<li><a href="/users/' . $user . '">' . $user . '</a></li>';
    }
    
    echo '</ul>';
  }
);
```

# User Profile
## Route
```
users/([a-z0-9-]+)
```

## Action
```php
<?php
// Get the file for the user
$username = $args[0];
$file = GSUSERSPATH . $username . '.xml';

if (file_exists($file)) {
  // User exists:
  return array(
    'title'   => 'Viewing profile of ' . $username,
    'content' => function() use ($file) {
      $xml   = simplexml_load_file($file);
      $name  = $xml->NAME;
      $email = $xml->EMAIL;
      $bio   = $xml->USERSBIO;
      
      // Display the profile
      echo '<h2>Display Name</h2><p>' . $name . '</p>';
      echo '<h2>Email</h2><p><a href="mailto:' . $email . '">' . $email . '</a></p>';
      echo '<h2>Bio</h2>' . $bio;
      echo '<p><a href="/users">Back to user list</a></p>';
    }
  );
} else {
  // User not found!
  return array(
    'title' => 'User doesn\'t exist',
    'content' => function($id) {
      echo '<p>No user with the id ' . $id . ' exists!</p>';
      echo '<p><a href="/users">Back to user list</a></p>';
    } 
  );
}
```