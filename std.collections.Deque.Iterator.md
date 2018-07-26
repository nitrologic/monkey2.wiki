_[[std:|std]]:[[std.collections|std.collections]].[[std.collections.Deque|Deque<T>]].Iterator_
##### Struct Iterator Implements [[std:std.collections.IIterator|IIterator]]<T>
The Deque.Iterator struct.

| Properties | |
|:---|:---|
| [[AtEnd|AtEnd]] | Checks if the iterator has reached the end of the deque. _(read only)_ |
| [[Current|Current]] | The value currently pointed to by the iterator. |

| Methods | |
|:---|:---|
| [[Bump|Bump]] | Bumps the iterator so it points to the next value in the deqeue. |
| [[Erase|Erase]] |  |
| [[Insert|Insert]] | Safely inserts a value before the value pointed to by the iterator. |
