_[[mojo:|mojo]]:[[mojo.graphics|mojo.graphics]].Canvas_
##### Class Canvas
The Canvas class.

Canvas objects are used to perform rendering to either a mojo [[View]] or an 'off screen' [[Image]].

To draw to a canvas, use one of the 'Draw' methods. Drawing is affected by a number of draw states, including:

* [[Color]] - the current drawing color. This is combined with the current alpha to produce the final rendering color and alpha values.
* [[Alpha]] - the current drawing alpha level.
* [[Matrix]] - the current drawing matrix. All drawing coordinates are multiplied by this matrix before rendering.
* [[BlendMode]] - the blending mode for drawing, eg: opaque, alpha, additive, multiply.
* [[Viewport]] - the current viewport. All drawing coordinates are relative to the top-left of the viewport.
* [[Scissor]] - the current scissor rect. All rendering is clipped to the union of the viewport and the scissor rect.
* [[Font]] - The current font to use when drawing text with [[DrawText]].

Drawing does not occur immediately. Drawing commands are 'buffered' to reduce the overhead of sending lots of draw calls to the lower level graphics API. You can force all drawing commands in the buffer to actually render using [[Flush]].

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a canvas that renders to an image |

| Properties | |
|:---|:---|
| [[Alpha|Alpha]] | The current drawing alpha level. |
| [[AmbientLight|AmbientLight]] | Ambient light color for lighting mode. |
| [[BlendMode|BlendMode]] | The current drawing blend mode. |
| [[Color|Color]] | The current drawing color. |
| [[Font|Font]] | The current font for use with DrawText. |
| [[IsLighting|IsLighting]] | True if canvas is in lighting mode. _(read only)_ |
| [[LineSmoothing|LineSmoothing]] | Smoothing enabled for DrawLine. |
| [[LineWidth|LineWidth]] | The current line width for use with DrawLine. |
| [[Matrix|Matrix]] | The current drawing matrix. |
| [[OutlineColor|OutlineColor]] | The current outline color. |
| [[OutlineMode|OutlineMode]] | The current outline mode. |
| [[OutlineWidth|OutlineWidth]] | The current outline width. |
| [[PointSize|PointSize]] | The current point size for use with DrawPoint. |
| [[RenderTarget|RenderTarget]] | The current render target. _(read only)_ |
| [[Scissor|Scissor]] | The current scissor rect. |
| [[TextureFilteringEnabled|TextureFilteringEnabled]] | TODO! Texture filtering enabled state. |
| [[Viewport|Viewport]] | The current viewport. |

| Methods | |
|:---|:---|
| [[AddLight|AddLight]] | Adds a light to the canvas. |
| [[AddShadowCaster|AddShadowCaster]] | Adds a shadow caster to the canvas. |
| [[BeginLighting|BeginLighting]] | Puts the canvas into lighting mode. |
| [[Clear|Clear]] | Clears the viewport. |
| [[ClearMatrix|ClearMatrix]] | Clears the internal matrix stack and sets the drawing matrix to the identitity matrix. |
| [[CopyPixels|CopyPixels]] | Copies a rectangular region of pixels to a pixmap. |
| [[CopyPixmap|CopyPixmap]] | Copies a pixmap from the rendertarget. |
| [[DrawCircle|DrawCircle]] | Draws a circle. |
| [[DrawEllipse|DrawEllipse]] | Draws an ellipse. |
| [[DrawImage|DrawImage]] | Draws an image. |
| [[DrawLine|DrawLine]] | Draws a line. |
| [[DrawOval|DrawOval]] | Draws an oval. |
| [[DrawPoint|DrawPoint]] | Draws a point. |
| [[DrawPoly|DrawPoly]] | Draws a polygon. |
| [[DrawPolys|DrawPolys]] | Draws a sequence of polygons. |
| [[DrawPrimitives|DrawPrimitives]] | Draws a sequence of primtives. |
| [[DrawQuad|DrawQuad]] | Draws a quad. |
| [[DrawRect|DrawRect]] | Draws a rectangle. |
| [[DrawText|DrawText]] | Draws text. |
| [[DrawTriangle|DrawTriangle]] | Draws a triangle. |
| [[EndLighting|EndLighting]] | Renders lighting and ends lighting mode. |
| [[Flush|Flush]] | Flushes drawing commands. |
| [[GetPixel|GetPixel]] | Gets a pixel color. |
| [[GetPixelARGB|GetPixelARGB]] | Gets a pixel color. |
| [[PopMatrix|PopMatrix]] | Pops the drawing matrix off the internal matrix stack. |
| [[PushMatrix|PushMatrix]] | Pushes the drawing matrix onto the internal matrix stack. |
| [[Rotate|Rotate]] | Rotates the drawing matrix. |
| [[Scale|Scale]] | Scales the drawing matrix. |
| [[Translate|Translate]] | Translates the drawing matrix. |
