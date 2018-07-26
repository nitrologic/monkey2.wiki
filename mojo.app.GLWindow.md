_[[mojo:|mojo]]:[[mojo.app|mojo.app]].GLWindow_
##### Class GLWindow Extends [[mojo:mojo.app.Window|Window]]

| Constructors | |
|:---|:---|
| [[New|New]] |  |

| Methods | |
|:---|:---|
| [[BeginGL|BeginGL]] | Switches from shared GL context to private GL context. |
| [[EndGL|EndGL]] | Switches from private GL back to shared GL context. |

| Protected methods | |
|:---|:---|
| [[OnRender|OnRender]] | Override this method with your mojo rendering code. |
| [[OnRenderGL|OnRenderGL]] | Override this method with your custom GL rendering code. |
