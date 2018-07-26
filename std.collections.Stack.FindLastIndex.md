_[[std:|std]]:[[std.collections|std.collections]].[[std.collections.Stack|Stack<T>]].FindLastIndex_
##### Method FindLastIndex:[[monkey:monkey.types.Int|Int]]( value:T,start:[[monkey:monkey.types.Int|Int]]=0 )
Finds the index of the last matching value in the stack.

In debug builds, a runtime error will occur if `start` is less than 0 or greater than the length of the stack.

| Parameters |    |
|:-----------|:---|
| `value` | value The value to find. |
| `start` | start The starting index for the search. |
