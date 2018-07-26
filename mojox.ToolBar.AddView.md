_[[mojox:|mojox]]:[[mojox|mojox]].[[mojox.ToolBar|ToolBar]].AddView_
##### Method AddView:Void( view:[[mojo:mojo.app.View|mojo.app.View]] )
##### Method AddView:Void( view:[[mojo:mojo.app.View|mojo.app.View]],location:[[monkey:monkey.types.String|String]] )
##### Method AddView:Void( view:[[mojo:mojo.app.View|mojo.app.View]],location:[[monkey:monkey.types.String|String]],size:[[monkey:monkey.types.String|String]] )
##### Method AddView:Void( view:[[mojo:mojo.app.View|mojo.app.View]],location:[[monkey:monkey.types.String|String]],size:[[monkey:monkey.types.String|String]],resizable:[[monkey:monkey.types.Bool|Bool]] )
Adds a view to the tool bar.
Adds a view.

`location` should be one of "left", "right", "top", "bottom".

`size` can be either an integer number of pixels or a percentage. If no size is specified, the view's layout size is used.

If `resizable` is true, the view can be resizable. Note: this must be used with `size` set to a non-0 integer.
