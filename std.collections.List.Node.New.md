_[[std:|std]]:[[std.collections|std.collections]].[[std.collections.List|List<T>]].[[std.collections.List.Node|Node]].New_
##### Method New:Void( value:T )
##### Method New:Void( value:T,succ:[[std:std.collections.List|List]]<T>.[[std:std.collections.List.Node|Node]] )
Creates a new node not in any list.
Creates a new node with the given successor node.

Warning! No error checking is performed!

This method should not be used while iterating over the list containing `succ`.
