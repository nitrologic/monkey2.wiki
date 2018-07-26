_[[mojo3d:|mojo3d]]:[[mojo3d|mojo3d]].Camera_
##### Class Camera Extends [[mojo3d:mojo3d.Entity|Entity]]
The Camera class.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new camera. |

| Properties | |
|:---|:---|
| [[Aspect|Aspect]] | Aspect ratio. _(read only)_ |
| [[FOV|FOV]] | Vertical field of view in degrees. |
| [[Far|Far]] | Far clip plane distance. |
| [[Near|Near]] | Near clip plane distance. |
| [[ProjectionMatrix|ProjectionMatrix]] | The projection matrix. |
| [[View|View]] | View camera is tracking. |
| [[Viewport|Viewport]] | Viewport. |

| Methods | |
|:---|:---|
| [[Copy|Copy]] | Copies the camera. |
| [[MousePick|MousePick]] |  |
| [[Pick|Pick]] |  |
| [[ProjectToViewport|ProjectToViewport]] | Converts a point from world coordinates to viewport coordinates. |
| [[Render|Render]] | Renders the camera to a canvas. |
| [[UnprojectFromViewport|UnprojectFromViewport]] | Converts a point from viewport coordinates to world coordinates. |
