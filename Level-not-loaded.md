This error will sometimes present itself when SimpleWarp can't locate the level a warp is setup on.

There are two main causes
* You deleted your world.
* You changed the name of your world.

If you deleted the world, then delete the warps as well.

If you changed the name of your world, go into the warps.yml file and change the world names to the new one (do this while the server is off).

--
I understand this behaviour isn't nice, but do *not* create an issue about this. I can't solve it.

There are three (easy) ways to track worlds: name, folder name, and id.

* Name will break if you rename your world.
* Folder name will break if you change the name of the folder.
* id will break if the world are loaded in a different order.

None of these will work in all scenarios.