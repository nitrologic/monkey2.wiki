_[[std:|std]]:[[std.graphics|std.graphics]].[[std.graphics.Pixmap|Pixmap]].Window_
##### Method Window:[[std:std.graphics.Pixmap|Pixmap]]( x:[[monkey:monkey.types.Int|Int]],y:[[monkey:monkey.types.Int|Int]],width:[[monkey:monkey.types.Int|Int]],height:[[monkey:monkey.types.Int|Int]] )
Returns a rectangular window into the pixmap.

In debug builds, a runtime error will occur if the rectangle lies outside of the pixmap area.

| Parameters |    |
|:-----------|:---|
| `x` | x The x coordinate of the top left of the rectangle. |
| `y` | y The y coordinate of the top left of the rectangle. |
| `width` | width The width of the rectangle. |
| `height` | height The height of the rectangle. |
