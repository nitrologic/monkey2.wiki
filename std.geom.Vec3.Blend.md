_[[std:|std]]:[[std.geom|std.geom]].[[std.geom.Vec3|Vec3<T>]].Blend_
##### Method Blend:[[std:std.geom.Vec3|Vec3]]<T>( v:[[std:std.geom.Vec3|Vec3]]<T>,alpha:[[monkey:monkey.types.Double|Double]] )
Blends the vec3 with another vec3.

Components are linearly blended using `alpha` as a weighting factor.

If alpha is 0, self is returned.

If alpha is 1, `v` is returned.
