_[[std:|std]]:[[std.geom|std.geom]].Rect<T>_
##### Struct Rect<T>
The Rect class provides support for manipulating rectangular regions.

| Fields | |
|:---|:---|
| [[max|max]] | Maximum rect coordinates. |
| [[min|min]] | Minimum rect coordinates. |

| Constructors | |
|:---|:---|
| [[New|New]] |  |

| Properties | |
|:---|:---|
| [[Bottom|Bottom]] | The maximum X coordinate. |
| [[BottomLeft|BottomLeft]] | The bottom-left of the rect. |
| [[BottomRight|BottomRight]] | The bottom-right of the rect. |
| [[Center|Center]] | The center of the rect. _(read only)_ |
| [[Empty|Empty]] | True if Right\<=Left or Bottom\<=Top. _(read only)_ |
| [[Height|Height]] | The height of the rect. _(read only)_ |
| [[Left|Left]] | The minimum X coordinate. |
| [[Origin|Origin]] | The top-left of the rect. |
| [[Right|Right]] | The maximum X coordinate. |
| [[Size|Size]] | The width and height of the rect. |
| [[Top|Top]] | The minimum Y coordinate. |
| [[TopLeft|TopLeft]] | The top-left of the rect. |
| [[TopRight|TopRight]] | The top-right of the rect. |
| [[Width|Width]] | The width of the rect. _(read only)_ |
| [[X|X]] | The minimum X coordinate. |
| [[Y|Y]] | The minimum Y coordinate. |

| Methods | |
|:---|:---|
| [[OpAnd|Operator &]] | Computes the intersection of the rect with another rect and returns the result. |
| [[OpAndeq|Operator &=]] | Intersects the rect with another rect. |
| [[OpMul|Operator *]] | Multiples the rect by a vector and returns the result. |
| [[OpMuleq|Operator *=]] | Multiples the rect by a vector. |
| [[OpAdd|Operator +]] | Adds another rect to the rect and returns the result. |
| [[OpAddeq|Operator +=]] | Adds another rect to the rect. |
| [[OpSub|Operator -]] | Subtracts another rect from the rect and returns the result. |
| [[OpSubeq|Operator -=]] | Subtracts another rect from the rect. |
| [[OpDiv|Operator /]] | Divides the rect by a vector and returns the result. |
| [[OpDiveq|Operator /=]] | Divides the rect by a vector. |
| [[Centered|Centered]] | Gets the rect centered within another rect. |
| [[Contains|Contains]] | Checks if the rect contains a vector or another rect. |
| [[Intersects|Intersects]] | Checks if the rect intersects another rect. |
| [[ToString|ToString]] | Gets a string describing the rect. |
| [[To|Operator To]] | Converts the rect to a rect of a different type |
| [[OpOr|Operator |]] | Computes the union of the rest with another rect and returns the result. |
| [[OpOreq|Operator |=]] | Unions the rect with another rect. |
