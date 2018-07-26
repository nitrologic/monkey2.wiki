_[[mojo:|mojo]]:[[mojo.app|mojo.app]].[[mojo.app.AppInstance|AppInstance]].MouseEventFilter_
##### Field MouseEventFilter:Void([[mojo:mojo.app.MouseEvent|MouseEvent]])
MouseEvent filter.

To prevent the event from being sent to a view, a filter can eat the event using [[Event.Eat]].

Filter functions should check if the event has already been 'eaten' by checking the event's [[Event.Eaten]] property before processing the event.
