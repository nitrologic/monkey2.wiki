_[[std:|std]]:[[std.collections|std.collections]].List<T>_
##### Class List<T> Implements [[std:std.collections.IContainer|IContainer]]<T>
The List class provides support for linked lists.

A linked list is a container style data structure that provides efficient support for the addition, removal and sequential traversal of objects.

A linked list works by connecting elements together with 'next' and 'previous' references, making it very efficient to get from one element to the next, but not so efficient for accessing arbitrary elements.

This connection between elements is achieved using separate Node objects (there is one per element) which contain references to the next and previous nodes in the list, as well as the actual object managed by the node.

Lists implements the [[IContainer]] interface so can be used with Eachin loops.

| Structs | |
|:---|:---|
| [[BackwardsIterator|BackwardsIterator]] | The List.BackwardsIterator struct. |
| [[Iterator|Iterator]] | The List.Iterator struct. |

| Classes | |
|:---|:---|
| [[Node|Node]] | The List.Node class. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new list. |

| Properties | |
|:---|:---|
| [[Empty|Empty]] | Checks whether the list is empty. _(read only)_ |
| [[First|First]] | Gets the first value in the list. _(read only)_ |
| [[Last|Last]] | Gets the last value in the list _(read only)_ |

| Methods | |
|:---|:---|
| [[Add|Add]] | Adds a value to the end of the list. |
| [[AddAll|AddAll]] | Adds all values in an array or container to the end of the list. |
| [[AddFirst|AddFirst]] | Adds a value to the start of the list. |
| [[AddLast|AddLast]] | Adds a value to the end of the list. |
| [[All|All]] | Gets an iterator for visiting list values. |
| [[Backwards|Backwards]] | Gets an iterator for visiting list values in reverse order. |
| [[Clear|Clear]] | Removes all values from the list. |
| [[Count|Count]] | Counts the number of values in the list. |
| [[FindLastNode|FindLastNode]] | Finds the last node in the list containing a value. |
| [[FindNode|FindNode]] | Finds the first node in the list containing a value. |
| [[FirstNode|FirstNode]] | Gets the first node in the list. |
| [[HeadNode|HeadNode]] | Gets the head node of the list. |
| [[Join|Join]] | Joins the values in the string list. |
| [[LastNode|LastNode]] | Gets the last node in the list. |
| [[Remove|Remove]] | Removes the first value in the list equal to a given value. |
| [[RemoveEach|RemoveEach]] | Removes all values in the list equal to a given value. |
| [[RemoveFirst|RemoveFirst]] | Removes and returns the first value in the list. |
| [[RemoveIf|RemoveIf]] | Removes all values in the list that fulfill a condition. |
| [[RemoveLast|RemoveLast]] | Removes the last value in the list equal to a given value. |
| [[Sort|Sort]] | Sorts the list. |
| [[ToArray|ToArray]] | Converts the list to an array. |
