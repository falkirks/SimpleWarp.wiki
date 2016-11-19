Since the beginning of time, some plugin developers have saved their config files when their plugin was disabled. This makes sense because it involves less IO operations for plugins whose config would change really frequently. However, as PocketMine has evolved, it no longer guarantees that `onDisable` will be called. That means a plugin might not even know it's being disabled. 

When SimpleWarp was created, PocketMine did call `onDisable` in most cases. This was why I added `storage-mode=0`. It means that your warps will be saved whenever the plugin is told that it is about to be disabled. The problem is, PocketMine stopped telling SimpleWarp when it was being disabled. Which seems silly, but there are reasons behind this which involve issues with PocketMine memory consumption and failing to cleanup after it closes.

So as it stands, `storage-mode=0` will only save your warps if you run `reload`, disable SimpleWarp directly, or if you somehow get PocketMine to shutdown gracefully (which is possible, just unlikely).

Possible courses of action
* Set your `storage-mode` to `1` or `2`.
* Make sure to run `reload` when you make changes to your warps.

Do *not* report this issue!