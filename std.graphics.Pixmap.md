_[[std:|std]]:[[std.graphics|std.graphics]].Pixmap_
##### Class Pixmap Extends [[std:std.resource.Resource|Resource]]
Pixmaps allow you to store and manipulate rectangular blocks of pixel data.

A pixmap contains a block of memory used to store a rectangular array of pixels.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new pixmap. |

| Properties | |
|:---|:---|
| [[Data|Data]] | The raw pixmap data. _(read only)_ |
| [[Depth|Depth]] | The pixmap depth. _(read only)_ |
| [[Format|Format]] | The pixmap format. _(read only)_ |
| [[HasAlpha|HasAlpha]] | True if pixmap format includes alpha. _(read only)_ |
| [[Height|Height]] | The pixmap height. _(read only)_ |
| [[Pitch|Pitch]] | The pixmap pitch. _(read only)_ |
| [[Size|Size]] | The width and height of the pixmap. _(read only)_ |
| [[Width|Width]] | The pixmap width. _(read only)_ |

| Methods | |
|:---|:---|
| [[Clear|Clear]] | Clears the pixmap to a given color. |
| [[ClearARGB|ClearARGB]] | Clears the pixmap to an ARGB color. |
| [[Convert|Convert]] | Converts the pixmap to a different format. |
| [[Copy|Copy]] | Creates a copy of the pixmap. |
| [[FlipY|FlipY]] | Flips the pixmap on the Y axis. |
| [[GetPixel|GetPixel]] | Gets the color of a pixel. |
| [[GetPixelARGB|GetPixelARGB]] | Gets the ARGB color of a pixel. |
| [[Paste|Paste]] | Paste a pixmap to the pixmap. |
| [[PixelPtr|PixelPtr]] | Gets a pointer to a pixel in the pixmap. |
| [[PremultiplyAlpha|PremultiplyAlpha]] | Premultiply pixmap r,g,b components by alpha. |
| [[Save|Save]] | Saves the pixmap to a file. |
| [[SetPixel|SetPixel]] | Sets a pixel to a color. |
| [[SetPixelARGB|SetPixelARGB]] | Sets a pixel to an ARGB color. |
| [[Window|Window]] | Returns a rectangular window into the pixmap. |

| Functions | |
|:---|:---|
| [[Load|Load]] | Loads a pixmap from a file. |
