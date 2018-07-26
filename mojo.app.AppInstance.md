_[[mojo:|mojo]]:[[mojo.app|mojo.app]].AppInstance_
##### Class AppInstance
The AppInstance class.

The AppInstance class is mainly reponsible for running the app 'event loop', but also provides several utility functions for managing the application.

A global instance of the AppInstance class is stored in the [[App]] global variable, so you can use any member of the AppInstance simply by prefixing it with 'App.', eg: App.MilliSecs

There are a number of config settings that can be used to control app behaviour. See [[std:std.filesystem.SetConfig|SetConfig]] for more information about config settings.

| Config setting		  			| Possible values					| Default value
|:----------------------------------|:----------------------------------|:-------------
| "MOJO\_OPENGL\_PROFILE"			| "es", "compatibility" or "core" 	| "compatibility" on macos and linux, "es" on all other targets. Uses 'Angle' for es support on windows.
| "MOJO\_OPENGL\_VERSION\_MAJOR"	| Open gl major version				| 2
| "MOJO\_OPENGL\_VERSION\_MINOR"	| Open gl minor version				| 0
| "MOJO\_COLOR\_BUFFER\_BITS"		| Minimum color bit depth			| 8
| "MOJO\_DEPTH\_BUFFER\_BITS"		| Minimum depth buffer bit depth	| 0
| "MOJO\_STENCIL\_BUFFER\_BITS"		| Minimum stencil buffer bit depth	| 0

| Fields | |
|:---|:---|
| [[Activated|Activated]] | Invoked when app is activated. |
| [[Deactivated|Deactivated]] | Invoked when app is deactivated. |
| [[FileDropped|FileDropped]] | Invoked when a file is dropped on an app window. |
| [[Idle|Idle]] | Invoked when the app becomes idle. |
| [[KeyEventFilter|KeyEventFilter]] | Key event filter. |
| [[MouseEventFilter|MouseEventFilter]] | MouseEvent filter. |
| [[SdlEventFilter|SdlEventFilter]] | Raw SDL_Event filter. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new app instance. |

| Properties | |
|:---|:---|
| [[Active|Active]] | True if app is active. _(read only)_ |
| [[ActiveWindow|ActiveWindow]] | The currently active window. _(read only)_ |
| [[ClipboardText|ClipboardText]] | Clipboard text. |
| [[ClipboardTextEmpty|ClipboardTextEmpty]] | True if clipboard text is empty. _(read only)_ |
| [[DefaultFont|DefaultFont]] | Fallback font. _(read only)_ |
| [[DesktopMode|DesktopMode]] | The desktop display mode. _(read only)_ |
| [[DesktopSize|DesktopSize]] | The desktop size. _(read only)_ |
| [[FPS|FPS]] | Approximate frames per second rendering rate. _(read only)_ |
| [[HoverView|HoverView]] | The current hover view. _(read only)_ |
| [[KeyView|KeyView]] | The current key view. |
| [[Millisecs|Millisecs]] | Number of milliseconds app has been running. _(read only)_ |
| [[MouseLocation|MouseLocation]] | Mouse location relative to the active window. _(read only)_ |
| [[MouseView|MouseView]] | The current mouse view. _(read only)_ |
| [[Theme|Theme]] | The current theme. _(read only)_ |

| Methods | |
|:---|:---|
| [[BeginModal|BeginModal]] | Puts app into modal mode. |
| [[EndModal|EndModal]] | Exits app from modal mode. |
| [[EnumDisplayModes|EnumDisplayModes]] | Enumerate the available display modes |
| [[RequestRender|RequestRender]] | Request that the app render itself. |
| [[ResetPolledInput|ResetPolledInput]] | Resets polled mouse and keyboard devices. |
| [[Run|Run]] | Run the app. |
| [[Sleep|Sleep]] | Puts the app to sleep. |
| [[Terminate|Terminate]] | Terminate the app. |
