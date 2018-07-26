_[[std:|std]]:[[std.collections|std.collections]].[[std.collections.Stack|Stack<T>]].Operator []=_
##### Operator []=:Void( index:[[monkey:monkey.types.Int|Int]],value:T )
Sets the value of a stack element.

In debug builds, a runtime error will occur if `index` is less than 0, or greater than or equal to the length of the stack.

| Parameters |    |
|:-----------|:---|
| `index` | index The index of the element to set. |
| `value` | value The value to set. |
