_[[mojo:|mojo]]:[[mojo.app|mojo.app]].View_
##### Class View
The View class.

| Fields | |
|:---|:---|
| [[Activated|Activated]] | Invoked when a view becomes visible and active. |
| [[Deactivated|Deactivated]] | Invoked when a view is no longer visible or active. |

| Constructors | |
|:---|:---|
| [[New|New]] |  |

| Properties | |
|:---|:---|
| [[AcceptsKeyEvents|AcceptsKeyEvents]] | Whether the view accepts key events. |
| [[AcceptsMouseEvents|AcceptsMouseEvents]] | Whether the view accepts mouse events. |
| [[Active|Active]] | View active state. _(read only)_ |
| [[ClipRect|ClipRect]] | View clip rect. _(read only)_ |
| [[Enabled|Enabled]] | View enabled state. |
| [[Frame|Frame]] | View frame rect. |
| [[Gravity|Gravity]] | Gravity for floating views. |
| [[Height|Height]] | Height of the view content rect. _(read only)_ |
| [[Layout|Layout]] | Layout mode. |
| [[MaxSize|MaxSize]] | Maximum view size. |
| [[MinSize|MinSize]] | Minimum view size. |
| [[MouseLocation|MouseLocation]] | Mouse location relative to the view. _(read only)_ |
| [[Parent|Parent]] | The parent view of this view. _(read only)_ |
| [[Rect|Rect]] | View content rect. _(read only)_ |
| [[RenderStyle|RenderStyle]] | View render style. _(read only)_ |
| [[Style|Style]] | View style. |
| [[StyleState|StyleState]] | View style state. |
| [[Visible|Visible]] | View visibility state. |
| [[Width|Width]] | Width of the view content rect. _(read only)_ |
| [[Window|Window]] | The Window this view is attached to, if any. _(read only)_ |

| Methods | |
|:---|:---|
| [[AddChildView|AddChildView]] | Adds a child view to this view. |
| [[GetStyle|GetStyle]] | Gets a style. |
| [[IsChildOf|IsChildOf]] | Checks if the view is a child of another view. |
| [[MakeKeyView|MakeKeyView]] | Makes this view the key view. |
| [[MeasureLayoutSize|MeasureLayoutSize]] |  |
| [[RemoveChildView|RemoveChildView]] | Removes a child view from this view. |
| [[SendKeyEvent|SendKeyEvent]] | Sends a key event to the view. |
| [[SendMouseEvent|SendMouseEvent]] | Sends a mouse event to the view. |
| [[TransformPointFromView|TransformPointFromView]] | Transforms a point from another view. |
| [[TransformPointToView|TransformPointToView]] | Transforms a point to another view. |
| [[TransformRectFromView|TransformRectFromView]] | Transforms a rect from another view. |
| [[TransformRectToView|TransformRectToView]] | Transforms a rect to another view. |
| [[TransformWindowPointToView|TransformWindowPointToView]] | Transforms a point in window coordinates to view coordinates. |

| Protected properties | |
|:---|:---|
| [[LayoutSize|LayoutSize]] | MeasuredSize plus the current [[RenderStyle]] bounds size. _(read only)_ |
| [[MeasuredSize|MeasuredSize]] | The last size returned by OnMeasure. _(read only)_ |
| [[StyleBounds|StyleBounds]] | The current [[RenderStyle]] bounds rect. _(read only)_ |

| Protected methods | |
|:---|:---|
| [[OnKeyEvent|OnKeyEvent]] | Keyboard event handler. |
| [[OnKeyViewChanged|OnKeyViewChanged]] | Called when the key view changes. |
| [[OnLayout|OnLayout]] | Called during layout when the view needs to update its child views. |
| [[OnMeasure|OnMeasure]] | Called during layout to measure the view. |
| [[OnMouseEvent|OnMouseEvent]] | Mouse event handler. |
| [[OnRender|OnRender]] | Called when the view needs to render itself. |
| [[OnThemeChanged|OnThemeChanged]] | Called during layout if theme has changed. |
| [[OnValidateStyle|OnValidateStyle]] | Called during layout if [[Style]] or [[StyleState]] have changed. |
