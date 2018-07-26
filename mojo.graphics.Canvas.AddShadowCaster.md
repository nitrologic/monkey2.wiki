_[[mojo:|mojo]]:[[mojo.graphics|mojo.graphics]].[[mojo.graphics.Canvas|Canvas]].AddShadowCaster_
##### Method AddShadowCaster:Void( caster:[[mojo:mojo.graphics.ShadowCaster|ShadowCaster]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]] )
##### Method AddShadowCaster:Void( caster:[[mojo:mojo.graphics.ShadowCaster|ShadowCaster]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]],rz:[[monkey:monkey.types.Float|Float]] )
##### Method AddShadowCaster:Void( caster:[[mojo:mojo.graphics.ShadowCaster|ShadowCaster]],tx:[[monkey:monkey.types.Float|Float]],ty:[[monkey:monkey.types.Float|Float]],rz:[[monkey:monkey.types.Float|Float]],sx:[[monkey:monkey.types.Float|Float]],sy:[[monkey:monkey.types.Float|Float]] )
##### Method AddShadowCaster:Void( caster:[[mojo:mojo.graphics.ShadowCaster|ShadowCaster]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]] )
##### Method AddShadowCaster:Void( caster:[[mojo:mojo.graphics.ShadowCaster|ShadowCaster]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]],rz:[[monkey:monkey.types.Float|Float]] )
##### Method AddShadowCaster:Void( caster:[[mojo:mojo.graphics.ShadowCaster|ShadowCaster]],tv:[[std:std.geom.Vec2f|std.geom.Vec2f]],rz:[[monkey:monkey.types.Float|Float]],sv:[[std:std.geom.Vec2f|std.geom.Vec2f]] )
Adds a shadow caster to the canvas.

This method must only be called while the canvas is in lighting mode, ie: between calls to [[BeginLighting]] and [[EndLighting]].
