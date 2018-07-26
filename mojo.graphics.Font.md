_[[mojo:|mojo]]:[[mojo.graphics|mojo.graphics]].Font_
##### Class Font Extends [[std:std.resource.Resource|std.resource.Resource]]
The Font class.

Fonts are used when drawing text to a canvas using [[Canvas.DrawText]].

To load a font, use the [[Font.Load]] function. Fonts should be in .otf, .ttf or .fon format.

Once a font is loaded it can be used with a canvas via the [[Canvas.Font]] property.

| Properties | |
|:---|:---|
| [[FirstChar|FirstChar]] | The first character in the font. _(read only)_ |
| [[Height|Height]] | The font height in pixels. _(read only)_ |
| [[NumChars|NumChars]] | The number of characters in the font. _(read only)_ |

| Methods | |
|:---|:---|
| [[GetGlyph|GetGlyph]] | Gets the glyph for a character. |
| [[GetGlyphPage|GetGlyphPage]] | Gets the glyph page for a character. |
| [[GetKerning|GetKerning]] | Gets the kerning between 2 characters. |
| [[TextWidth|TextWidth]] | Measures the width of some text when rendered by the font. |

| Functions | |
|:---|:---|
| [[Load|Load]] | Loads a font from a file. |
