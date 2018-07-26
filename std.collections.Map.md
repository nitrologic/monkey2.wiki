_[[std:|std]]:[[std.collections|std.collections]].Map<K,V>_
##### Class Map<K,V>
The Map class provides support for associative maps.

A map is a container style object that provides a mechanism for associating 'key' objects with 'value' objects.
This is done using an internal node object that contains a reference to both a key and a value, along with information about the node'
s location within the map.

Each key in a map occurs exactly once - a map cannot contain multiple equivalent keys.

Maps can handle inserting, removing and finding keys in 'O(log2)' time. That is, the time needed to insert, remove or find a key is proportional to log2 of the number of items in the map.

| Structs | |
|:---|:---|
| [[Iterator|Iterator]] |  |
| [[KeyIterator|KeyIterator]] |  |
| [[MapKeys|MapKeys]] |  |
| [[MapValues|MapValues]] |  |
| [[ValueIterator|ValueIterator]] |  |

| Classes | |
|:---|:---|
| [[Node|Node]] | The map Node class. |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new empty map. |

| Properties | |
|:---|:---|
| [[Empty|Empty]] | Checks if the map is empty. _(read only)_ |
| [[Keys|Keys]] | Gets a view of the map's keys. _(read only)_ |
| [[Values|Values]] | Gets a view of the map's values. _(read only)_ |

| Methods | |
|:---|:---|
| [[Add|Add]] | Adds a new key/value pair to a map. |
| [[All|All]] | Gets a node iterator. |
| [[Clear|Clear]] | Removes all keys from the map. |
| [[Contains|Contains]] | Checks if the map contains a given key. |
| [[Copy|Copy]] |  |
| [[Count|Count]] | Gets the number of keys in the map. |
| [[Get|Get]] | Gets the value associated with a key in the map. |
| [[Remove|Remove]] | Removes a key from the map. |
| [[Set|Set]] | Sets the value associated with a key in the map. |
| [[Update|Update]] | Updates the value associated with a key in the map. |
| [[OpIdx|Operator []]] | Gets the value associated with a key in the map. |
| [[OpIdxeq|Operator []=]] | Sets the value associated with a key in the map. |
