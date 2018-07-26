_[[mojo:|mojo]]:[[mojo.graphics|mojo.graphics]].[[mojo.graphics.Canvas|Canvas]].AddLight_
##### Method AddLight:Void( light:[[mojo:mojo.graphics.Image|Image]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]] )
##### Method AddLight:Void( light:[[mojo:mojo.graphics.Image|Image]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]],rz:[[monkey:monkey.types.Float|Float]] )
##### Method AddLight:Void( light:[[mojo:mojo.graphics.Image|Image]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]],rz:[[monkey:monkey.types.Float|Float]],sx:[[monkey:monkey.types.Float|Float]],sy:[[monkey:monkey.types.Float|Float]] )
##### Method AddLight:Void( light:[[mojo:mojo.graphics.Image|Image]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]] )
##### Method AddLight:Void( light:[[mojo:mojo.graphics.Image|Image]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]],rz:[[monkey:monkey.types.Float|Float]] )
##### Method AddLight:Void( light:[[mojo:mojo.graphics.Image|Image]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]],rz:[[monkey:monkey.types.Float|Float]],sv:[[std:std.geom.Vec2f|std.geom.Vec2f]] )
Adds a light to the canvas.

This method must only be called while the canvas is in lighting mode, ie: between calls to [[BeginLighting]] and [[EndLighting]].
