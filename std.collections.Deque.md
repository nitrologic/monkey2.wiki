_[[std:|std]]:[[std.collections|std.collections]].Deque<T>_
##### Class Deque<T> Implements [[std:std.collections.IContainer|IContainer]]<T>
The Deque class.

A deque is a 'double ended queue' (usually pronounced 'deck').

You can efficiently add items to either end of a deque using [[AddFirst]] and [[AddLast]], and remove items using [[RemoveFirst]] and [[RemoveLast]].

Deques implement the [[IContainer]] interface so can be used with Eachin loops.

Note that you should NOT modify a deque while iterating through it with an eachin loop. Doing so while cause a 'concurrent deque modification' runtime error in debug mode. Please see [[IContainer]] for more information.

| Structs | |
|:---|:---|
| [[Iterator|Iterator]] | The Deque.Iterator struct. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new deque. |

| Properties | |
|:---|:---|
| [[Capacity|Capacity]] | Gets the storage capacity of the deque. _(read only)_ |
| [[Data|Data]] | Gets the underlying array used by the deque. _(read only)_ |
| [[Empty|Empty]] | True if deque is empty. _(read only)_ |
| [[Length|Length]] | Gets the number of values in the deque. _(read only)_ |

| Methods | |
|:---|:---|
| [[AddFirst|AddFirst]] | Adds a value at the start of the deque. |
| [[AddLast|AddLast]] | Adds a value at the end of the deque. |
| [[All|All]] | Gets an iterator for visiting deque values. |
| [[Clear|Clear]] | Clears the deque. |
| [[First|First]] | Returns the first value in the deque. |
| [[Get|Get]] |  |
| [[Last|Last]] | Returns the last value in the deque. |
| [[PopFirst|PopFirst]] | (Deprecated: use [[RemoveFirst]].) |
| [[PopLast|PopLast]] | (Deprecated: use [[RemoveLast]].) |
| [[PushFirst|PushFirst]] | (Deprecated: Use [[AddFirst]]) |
| [[PushLast|PushLast]] | (Deprecated: Use [[AddLast]]) |
| [[RemoveFirst|RemoveFirst]] | Removes and returns the first value in a deque. |
| [[RemoveLast|RemoveLast]] | Removes and returns the last value in a deque. |
| [[Reserve|Reserve]] | Reserves deque storage capacity. |
| [[Set|Set]] |  |
| [[ToArray|ToArray]] | Converts the deque to an array. |
| [[OpIdx|Operator []]] |  |
| [[OpIdxeq|Operator []=]] |  |
