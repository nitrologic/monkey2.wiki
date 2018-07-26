_[[std:|std]]:[[std.resource|std.resource]].[[std.resource.Resource|Resource]].OnDiscard_
##### Method OnDiscard:Void(  )
The OnDiscard method.

This is where subclasses should place their actual discard code.

This method will be invoked the first time Resource.Discard() is invoked.

This method will only ever be invoked at most once during the lifetime of a resource.
