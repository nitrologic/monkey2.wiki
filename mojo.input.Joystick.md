_[[mojo:|mojo]]:[[mojo.input|mojo.input]].Joystick_
##### Class Joystick
The Joystick class.

| Properties | |
|:---|:---|
| [[Attached|Attached]] | True if joystick is currently attached. _(read only)_ |
| [[GUID|GUID]] | Joystick GUID. _(read only)_ |
| [[Name|Name]] | Joystick device name. _(read only)_ |
| [[NumAxes|NumAxes]] | The number of axes supported by the joystick. _(read only)_ |
| [[NumBalls|NumBalls]] | The number of balls upported by the joystick. _(read only)_ |
| [[NumButtons|NumButtons]] | The number of buttons supported by the joystick. _(read only)_ |
| [[NumHats|NumHats]] | The number of hats supported by the joystick. _(read only)_ |

| Methods | |
|:---|:---|
| [[ButtonDown|ButtonDown]] | Gets button up/down state. |
| [[ButtonPressed|ButtonPressed]] | Checks if a button has been pressed. |
| [[Close|Close]] | Closes the joystick. |
| [[GetAxis|GetAxis]] | Gets joystick axis value and returns a result in the range -1 to 1. |
| [[GetBall|GetBall]] | Gets joystick ball value. |
| [[GetHat|GetHat]] | Gets joystick hat value. |

| Functions | |
|:---|:---|
| [[NumJoysticks|NumJoysticks]] | Gets the number of attached joysticks. |
| [[Open|Open]] | Opens a joystick if possible. |
