_[[std:|std]]:[[std.collections|std.collections]].[[std.collections.Stack|Stack<T>]].Erase_
##### Method Erase:Void( index:[[monkey:monkey.types.Int|Int]] )
##### Method Erase:Void( index1:[[monkey:monkey.types.Int|Int]],index2:[[monkey:monkey.types.Int|Int]] )
Erases an element at an index in the stack.

In debug builds, a runtime error will occur if `index` is less than 0 or greater than the stack length.

if `index` is equal to the stack length, the operation has no effect.

Erases a range of elements in the stack.

If debug builds, a runtime error will occur if either index is less than 0 or greater than the stack length, or if index2 is less than index1.

The number of elements actually erased is `index2`-`index1`.

| Parameters |    |
|:-----------|:---|
| `index` | index The index of the element to erase. |
| `index1` | index1 The index of the first element to erase. |
| `index2` | index2 The index of the last+1 element to erase. |
