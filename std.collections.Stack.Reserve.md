_[[std:|std]]:[[std.collections|std.collections]].[[std.collections.Stack|Stack<T>]].Reserve_
##### Method Reserve:Void( capacity:[[monkey:monkey.types.Int|Int]] )
Reserves stack storage capacity.

The capacity of a stack is the number of values it can contain before memory needs to be reallocated to store more values.

If a stack's length equals its capacity, then the next Add, Insert or Push operation will need to allocate more memory to 'grow' the stack.

You don't normally need to worry about stack capacity, but it can be useful to use [[Reserve]] to preallocate stack storage if you know in advance
how many values a stack is likely to contain, in order to prevent the overhead of excessive memory allocation.

| Parameters |    |
|:-----------|:---|
| `capacity` | capacity The new capacity. |
