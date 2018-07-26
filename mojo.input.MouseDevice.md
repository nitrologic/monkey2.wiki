_[[mojo:|mojo]]:[[mojo.input|mojo.input]].MouseDevice_
##### Class MouseDevice
The MouseDevice class.

To access the mouse device, use the global [[Mouse]] constant.

The mouse device should only used after a new [[AppInstance]] is created.

| Properties | |
|:---|:---|
| [[Cursor|Cursor]] | The mouse cursor, see [[MouseCursor]] enumeration for details. |
| [[Location|Location]] | The mouse location. |
| [[PointerVisible|PointerVisible]] | Pointer visiblity state. |
| [[Wheel|Wheel]] | The mouse wheel delta value since the last app update. _(read only)_ |
| [[WheelX|WheelX]] | The mouse wheel delta x value since the last app update. _(read only)_ |
| [[WheelY|WheelY]] | The mouse wheel delta y value since the last app update. _(read only)_ |
| [[X|X]] | X coordinate of the mouse location. _(read only)_ |
| [[Y|Y]] | Y coordinate of the mouse location. _(read only)_ |

| Methods | |
|:---|:---|
| [[ButtonDown|ButtonDown]] | Checks the current up/down state of a mouse button. |
| [[ButtonPressed|ButtonPressed]] | Checks if a mouse button was pressed. |
| [[ButtonReleased|ButtonReleased]] | Checks if a mouse button was released. |
