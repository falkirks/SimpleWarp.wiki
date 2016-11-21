*Metadata is an experimental feature. It may be modified in future releases.*

After reading the discussion at https://forums.pmmp.gq/threads/how-can-we-encourage-developers-to-build-plugins-based-on-other-plugins.101 I decided there was more I could do to make SimpleWarp easy to work with. When building extensions for SimpleWarp, you usually have to save some data that corresponds to specific warps. Maybe you will want to save the coordinates of a portal for a specific warp or a the name of an owner of a warp. It is a lot of work to create your own config file to manage this. 

So I added metadata to warps! Tada!

```php 
$api = SimpleWarpApi::getInstance($this);
$warp = $api->getWarp("test");
$api->setMetadata($warp, "name", 1891);
$api->getMetadata($warp, "name"); //1891
```


### Persistence 
Data can be persisted when the servers closed, but it isn't by default. Server owners will have to edit the `config.yml` to enable persistence. You can easily check if data is being persisted. 

**WARNING: If storage-mode is set to 2 and saving is disabled, you will get no functionality.**

```php
$api->isMetadataSaved(); //returns true if data is saved
```

### Using prefixes
It is *highly* recommend to use a prefix when setting key names. This means there will be no collisions with data from other plugins. You can use a builtin method to generate keys with prefixes.

```php
$api->getSafeMetadataName($plugin, "key") // returns "pluginname-key
``` 
