_[[std:|std]]:[[std.collections|std.collections]].Stack<T>_
##### Class Stack<T> Implements [[std:std.collections.IContainer|IContainer]]<T>
The Stack class provides suport for dynamic arrays.

A stack is an 'array like' container that grows dynamically as necessary.

It is very cheap to add values to the end of a stack, but insertion or removal of values requires higher indexed values to be 'shifted' up or down so is slower.

Stacks implement the [[IContainer]] interface so can be used with Eachin loops.

| Structs | |
|:---|:---|
| [[BackwardsIterator|BackwardsIterator]] | The Stack.BackwardsIterator struct. |
| [[Iterator|Iterator]] | The Stack.Iterator struct. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new stack. |

| Properties | |
|:---|:---|
| [[Capacity|Capacity]] | Gets the storage capacity of the stack. _(read only)_ |
| [[Data|Data]] | Gets the underlying array used by the stack. _(read only)_ |
| [[Empty|Empty]] | Checks if the stack is empty. _(read only)_ |
| [[Length|Length]] | Gets the number of values in the stack. _(read only)_ |
| [[Top|Top]] | Gets the top element of the stack _(read only)_ |

| Methods | |
|:---|:---|
| [[Add|Add]] | Adds a value to the end of the stack. |
| [[AddAll|AddAll]] | Adds the values in an array or container to the end of the stack. |
| [[All|All]] | Gets an iterator for visiting stack values. |
| [[Append|Append]] | (Deprecated: Use [[AddAll]].) |
| [[Backwards|Backwards]] | Gets an iterator for visiting stack values in reverse order. |
| [[Clear|Clear]] | Clears the stack. |
| [[Compact|Compact]] | Compacts the stack |
| [[Contains|Contains]] | Checks if the stack contains a value. |
| [[Erase|Erase]] | Erases an element at an index in the stack. |
| [[FindIndex|FindIndex]] | Finds the index of the first matching value in the stack. |
| [[FindLastIndex|FindLastIndex]] | Finds the index of the last matching value in the stack. |
| [[Get|Get]] | Gets the value of a stack element. |
| [[Insert|Insert]] | Inserts a value at an index in the stack. |
| [[Join|Join]] | Joins the values in a string stack. |
| [[Pop|Pop]] | Pops the top element off the stack and returns it. |
| [[Push|Push]] | Pushes a value on the stack. |
| [[Remove|Remove]] | Finds and removes the first matching value from the stack. |
| [[RemoveEach|RemoveEach]] | Finds and removes each matching value from the stack. |
| [[RemoveIf|RemoveIf]] | Removes all values int the stack that fulfill a condition. |
| [[RemoveLast|RemoveLast]] | Finds and removes the last matching value from the stack. |
| [[Reserve|Reserve]] | Reserves stack storage capacity. |
| [[Resize|Resize]] | Resizes the stack. |
| [[Set|Set]] | Sets the value of a stack element. |
| [[Slice|Slice]] | Returns a range of elements from the stack. |
| [[Sort|Sort]] | Sorts the stack. |
| [[Swap|Swap]] | Swaps 2 elements in the stack, or 2 stacks. |
| [[ToArray|ToArray]] | Converts the stack to an array. |
| [[OpIdx|Operator []]] | Gets the value of a stack element. |
| [[OpIdxeq|Operator []=]] | Sets the value of a stack element. |
