_[[mojo:|mojo]]:[[mojo.app|mojo.app]].[[mojo.app.Theme|Theme]].OpenSkin_
##### Method OpenSkin:[[mojo:mojo.app.Skin|Skin]]( path:[[monkey:monkey.types.String|String]] )
Loads a skin from a file.

If `file` is an absolute path, this method is effectively the same as calling [[Skin.Load]].

If `file` is not an absolute path, the skin is searched for in the following locations:

* The theme directory.

* The asset::images/ directory.
