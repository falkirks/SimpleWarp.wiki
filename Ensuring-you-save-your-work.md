**In version `3.2.0` and onwards, this is no longer needed, warps will automatically save themselves when you change data inside them.**

In order to ensure your change to a warp is saved, you must set that warp in the `WarpManager`.

Like this

```php
$warp->setPublic()
$warpManager[$warp->getName()] = $warp;
```