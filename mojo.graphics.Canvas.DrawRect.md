_[[mojo:|mojo]]:[[mojo.graphics|mojo.graphics]].[[mojo.graphics.Canvas|Canvas]].DrawRect_
##### Method DrawRect:Void( x:[[monkey:monkey.types.Float|Float]],y:[[monkey:monkey.types.Float|Float]],w:[[monkey:monkey.types.Float|Float]],h:[[monkey:monkey.types.Float|Float]] )
##### Method DrawRect:Void( rect:[[std:std.geom.Rectf|std.geom.Rectf]] )
##### Method DrawRect:Void( rect:[[std:std.geom.Rectf|std.geom.Rectf]],srcImage:[[mojo:mojo.graphics.Image|Image]] )
##### Method DrawRect:Void( x:[[monkey:monkey.types.Float|Float]],y:[[monkey:monkey.types.Float|Float]],width:[[monkey:monkey.types.Float|Float]],height:[[monkey:monkey.types.Float|Float]],srcImage:[[mojo:mojo.graphics.Image|Image]] )
##### Method DrawRect:Void( rect:[[std:std.geom.Rectf|std.geom.Rectf]],srcImage:[[mojo:mojo.graphics.Image|Image]],srcRect:[[std:std.geom.Recti|std.geom.Recti]] )
##### Method DrawRect:Void( x:[[monkey:monkey.types.Float|Float]],y:[[monkey:monkey.types.Float|Float]],width:[[monkey:monkey.types.Float|Float]],height:[[monkey:monkey.types.Float|Float]],srcImage:[[mojo:mojo.graphics.Image|Image]],srcX:[[monkey:monkey.types.Int|Int]],srcY:[[monkey:monkey.types.Int|Int]] )
##### Method DrawRect:Void( x:[[monkey:monkey.types.Float|Float]],y:[[monkey:monkey.types.Float|Float]],width:[[monkey:monkey.types.Float|Float]],height:[[monkey:monkey.types.Float|Float]],srcImage:[[mojo:mojo.graphics.Image|Image]],srcX:[[monkey:monkey.types.Int|Int]],srcY:[[monkey:monkey.types.Int|Int]],srcWidth:[[monkey:monkey.types.Int|Int]],srcHeight:[[monkey:monkey.types.Int|Int]] )
Draws a rectangle.

Draws a rectangle in the current [[Color]] using the current [[BlendMode]].

The rectangle vertex coordinates are also transform by the current [[Matrix]].
