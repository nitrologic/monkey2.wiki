_[[std:|std]]:[[std.collections|std.collections]].[[std.collections.Stack|Stack<T>]].Capacity_
##### Property Capacity:[[monkey:monkey.types.Int|Int]]
Gets the storage capacity of the stack.

The capacity of a stack is the number of values it can contain before memory needs to be reallocated to store more values.

If a stack's length equals its capacity, then the next Add or Insert operation will need to allocate more memory to 'grow' the stack.

You don't normally need to worry about stack capacity, but it can be useful to use [[Reserve]] to preallocate stack storage if you know in advance
how many values a stack is likely to contain, in order to prevent the overhead of excessive memory allocation.
