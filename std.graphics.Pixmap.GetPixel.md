_[[std:|std]]:[[std.graphics|std.graphics]].[[std.graphics.Pixmap|Pixmap]].GetPixel_
##### Method GetPixel:[[std:std.graphics.Color|Color]]( x:[[monkey:monkey.types.Int|Int]],y:[[monkey:monkey.types.Int|Int]] )
Gets the color of a pixel.

Gets the pixel at `x`, `y` and returns it in ARGB format.

In debug builds, a runtime error will occur if the pixel coordinates lie outside of the pixmap area.

| Parameters |    |
|:-----------|:---|
| `x` | x The x coordinate of the pixel. |
| `y` | y The y coordinate of the pixel. |
