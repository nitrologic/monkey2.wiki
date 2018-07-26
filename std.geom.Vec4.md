_[[std:|std]]:[[std.geom|std.geom]].Vec4<T>_
##### Struct Vec4<T>
The generic Vec4 type provides support for 4 component vectors.

Unless otherwise noted, methods and operators always return a new vec4 containing the result, without modifying any parameters or 'self'.

This allows you to chain operators together easily just like 'real' expressions.

| Fields | |
|:---|:---|
| [[w|w]] | The vector w coordinate. |
| [[x|x]] | The vector x coordinate. |
| [[y|y]] | The vector y coordinate. |
| [[z|z]] | The vector z coordinate. |

| Constructors | |
|:---|:---|
| [[New|New]] |  |

| Properties | |
|:---|:---|
| [[Length|Length]] | Returns the length of the vec4. _(read only)_ |
| [[W|W]] | The Y coordinate of the vec4. |
| [[X|X]] | The X coordinate of the vec4. |
| [[XY|XY]] | The XY components as a vec2. |
| [[XYZ|XYZ]] | The XYZ components as a vec3. |
| [[Y|Y]] | The Y coordinate of the vec4. |
| [[Z|Z]] | The Y coordinate of the vec4. |

| Methods | |
|:---|:---|
| [[OpMul|Operator *]] | Multiplies the vec4 by another vec4. |
| [[OpAdd|Operator +]] | Adds the vec4 to another vec4. |
| [[OpSub|Operator -]] | Negates the vec4. |
| [[OpDiv|Operator /]] | Divides the vec4 by another vec4. |
| [[Blend|Blend]] |  |
| [[Dot|Dot]] | Returns the dot product of the vec4 with another vec4. |
| [[Normalize|Normalize]] | Normalizes the vec4. |
| [[ToString|ToString]] |  |
| [[To|Operator To]] | Converts the vec4 to a vec4 of a different type or a printable string. |
