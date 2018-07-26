_[[std:|std]]:[[std.geom|std.geom]].Vec2<T>_
##### Struct Vec2<T>
The generic Vec2 type provides support for 2 component vectors.

Unless otherwise noted, methods and operators always return a new vec2 containing the result, without modifying any parameters or 'self'.

This allows you to chain operators together easily just like 'real' expressions.

| Fields | |
|:---|:---|
| [[x|x]] | Vector x coordinate. |
| [[y|y]] | Vector y coodinate. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new vector. |

| Properties | |
|:---|:---|
| [[Length|Length]] | The length of the vector. _(read only)_ |
| [[Normal|Normal]] | The normal to the vector. _(read only)_ |
| [[X|X]] | The X coordinate of the vector. |
| [[Y|Y]] | The Y coordinate of the vector. |

| Methods | |
|:---|:---|
| [[OpMul|Operator *]] | Multiplies the vector by another vector. |
| [[OpAdd|Operator +]] | Adds another vector to the vector. |
| [[OpSub|Operator -]] | Negates the vector. |
| [[OpDiv|Operator /]] | Divides the vector by another vector. |
| [[Blend|Blend]] | Blends the vector with another vector. |
| [[Distance|Distance]] | Computes the distance from this vector to another. |
| [[Dot|Dot]] | Computes the dot product of the vector with another vector. |
| [[Normalize|Normalize]] | Normalizes the vector. |
| [[To|Operator To]] | Converts the vector to a vector of a different type or a printable string. |
