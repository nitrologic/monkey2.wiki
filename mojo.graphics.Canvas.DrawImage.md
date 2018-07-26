_[[mojo:|mojo]]:[[mojo.graphics|mojo.graphics]].[[mojo.graphics.Canvas|Canvas]].DrawImage_
##### Method DrawImage:Void( image:[[mojo:mojo.graphics.Image|Image]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]] )
##### Method DrawImage:Void( image:[[mojo:mojo.graphics.Image|Image]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]],rz:[[monkey:monkey.types.Float|Float]] )
##### Method DrawImage:Void( image:[[mojo:mojo.graphics.Image|Image]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]],rz:[[monkey:monkey.types.Float|Float]],sx:[[monkey:monkey.types.Float|Float]],sy:[[monkey:monkey.types.Float|Float]] )
##### Method DrawImage:Void( image:[[mojo:mojo.graphics.Image|Image]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]] )
##### Method DrawImage:Void( image:[[mojo:mojo.graphics.Image|Image]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]],rz:[[monkey:monkey.types.Float|Float]] )
##### Method DrawImage:Void( image:[[mojo:mojo.graphics.Image|Image]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]],rz:[[monkey:monkey.types.Float|Float]],sv:[[std:std.geom.Vec2f|std.geom.Vec2f]] )
Draws an image.

Draws an image using the current [[Color]], [[BlendMode]] and [[Matrix]].

| Parameters |    |
|:-----------|:---|
| `tx` | tx X coordinate to draw image at. |
| `ty` | ty Y coordinate to draw image at. |
| `tv` | tv X/Y coordinates to draw image at. |
| `rz` | rz Rotation angle, in radians, for drawing. |
| `sx` | sx X axis scale factor for drawing. |
| `sy` | sy Y axis scale factor for drawing. |
| `sv` | sv X/Y scale factor for drawing. |
