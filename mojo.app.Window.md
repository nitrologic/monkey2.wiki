_[[mojo:|mojo]]:[[mojo.app|mojo.app]].Window_
##### Class Window Extends [[mojo:mojo.app.View|View]]
The Window class.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new window. |

| Properties | |
|:---|:---|
| [[CanRender|CanRender]] |  _(read only)_ |
| [[ClearColor|ClearColor]] | The window clear color. |
| [[ClearEnabled|ClearEnabled]] | True if window clearing is enabled. |
| [[ContentView|ContentView]] | Window content view. |
| [[Fullscreen|Fullscreen]] | Window fullscreen state. |
| [[Maximized|Maximized]] | Window maximized state. _(read only)_ |
| [[Minimized|Minimized]] | Window minimized state. _(read only)_ |
| [[SwapAsync|SwapAsync]] |  |
| [[SwapInterval|SwapInterval]] | The window swap interval. |
| [[Title|Title]] | The window title text. |

| Methods | |
|:---|:---|
| [[BeginFullscreen|BeginFullscreen]] | Switches window to fullscreen mode. |
| [[ClearWindow|ClearWindow]] | Clear the window directly. |
| [[EndFullscreen|EndFullscreen]] | Ends fullscreen mode. |
| [[Maximize|Maximize]] | Maximizes the window. |
| [[Minimize|Minimize]] | Minimizes the window. |
| [[ResizeWindow|ResizeWindow]] |  |
| [[Restore|Restore]] | Restores the window. |

| Protected methods | |
|:---|:---|
| [[OnCreateWindow|OnCreateWindow]] | Called once after a Window has been created. |
| [[OnThemeChanged|OnThemeChanged]] | Theme changed handler. |
| [[OnTouchEvent|OnTouchEvent]] | Touch event handler. |
| [[OnWindowEvent|OnWindowEvent]] | Window event handler. |
