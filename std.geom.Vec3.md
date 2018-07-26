_[[std:|std]]:[[std.geom|std.geom]].Vec3<T>_
##### Struct Vec3<T>
The generic Vec3 type provides support for 3 component vectors.

Unless otherwise noted, methods and operators always return a new vec3 containing the result, without modifying any parameters or 'self'.

This allows you to chain operators together easily just like 'real' expressions.

| Fields | |
|:---|:---|
| [[x|x]] | The vector x coordinate. |
| [[y|y]] | The vector y coordinate. |
| [[z|z]] | The vector z coordinate. |

| Constructors | |
|:---|:---|
| [[New|New]] |  |

| Properties | |
|:---|:---|
| [[Length|Length]] | Returns the length of the vec3. _(read only)_ |
| [[Pitch|Pitch]] | Returns the pitch of the vec3. _(read only)_ |
| [[X|X]] | The X coordinate of the vec3. |
| [[XY|XY]] | The XY components of the vec3 as a vec2. |
| [[XZ|XZ]] | The XZ components of the vec3 as a vec2. |
| [[Y|Y]] | The Y coordinate of the vec3. |
| [[YZ|YZ]] | The YZ components of the vec3 as a vec2. |
| [[Yaw|Yaw]] | Returns the yaw of the vec3. _(read only)_ |
| [[Z|Z]] | The X coordinate of the vec3. |

| Methods | |
|:---|:---|
| [[OpMul|Operator *]] | Multiplies the vec3 by another vec3. |
| [[OpAdd|Operator +]] | Adds the vec3 to another vec3. |
| [[OpSub|Operator -]] | Negates the vec3. |
| [[OpDiv|Operator /]] | Divides the vec3 by another vec3. |
| [[Blend|Blend]] | Blends the vec3 with another vec3. |
| [[Cross|Cross]] | Returns the cross product of the vec3 with another vec3. |
| [[Distance|Distance]] | Returns the distance of the vec to another vec3. |
| [[Dot|Dot]] | Returns the dot product of the vec3 with another vec3. |
| [[Normalize|Normalize]] | Normalizes the vec3. |
| [[To|To]] | Converts the vec3 to a vec3 of a different type or a printable string. |
