## Webstats Installation

1. Download the webstats [__here__](http://mc.yannici.de/BedwarsRel/downloads/bedwars-reloaded-webstats.zip)!
2. Upload the `webstats` folder to your webspace.
3. Open the `config.inc.php` in the `includes` folder and insert you database settings and the correct path to the webstats folder on your webspace!
4. Follow the __Webstats Integration__ OR __Webstats Extrasite__ instruction.  
Or you can use the [__API__](https://github.com/Yannici/bedwars-reloaded-webstats/wiki/API) for own styling or coding, too!

### Webstats Integration

__Insert the following code to an existing webpage__  
Be sure you edit the path if needed!
```php
<?php 
require_once('./webstats/bedwarsrel-webstats.php');
$webstats = new BedwarsWebstats();
$webstats->view(false);
?>
```

### Webstats Extrasite

__You just have to upload the folder to a webspace__  
Then you can open eg. [http://yoursite.com/webstats/index.php](http://yoursite.com/webstats/index.php) and watch the cool webstats :)