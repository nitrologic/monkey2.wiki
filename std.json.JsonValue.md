_[[std:|std]]:[[std.json|std.json]].JsonValue_
##### Class JsonValue
JsonValue class.

This is base class of all JsonValue types.

| Consts | |
|:---|:---|
| [[NullValue|NullValue]] |  |

| Properties | |
|:---|:---|
| [[IsArray|IsArray]] | True if value is an array. _(read only)_ |
| [[IsBool|IsBool]] | True if value is a bool. _(read only)_ |
| [[IsNull|IsNull]] | True if value is null. _(read only)_ |
| [[IsNumber|IsNumber]] | True if value is a number. _(read only)_ |
| [[IsObject|IsObject]] | True if value is an object. _(read only)_ |
| [[IsString|IsString]] | True if value is a string. _(read only)_ |

| Methods | |
|:---|:---|
| [[Save|Save]] | Saves the value as a JSON string to a file. |
| [[ToArray|ToArray]] | Gets array value. |
| [[ToBool|ToBool]] | Gets bool value. |
| [[ToJson|ToJson]] | Converts the value to a JSON string. |
| [[ToNumber|ToNumber]] | Gets number value. |
| [[ToObject|ToObject]] | Gets object value. |
| [[ToString|ToString]] | Gets string value. |

| Functions | |
|:---|:---|
| [[Load|Load]] | Load the value from a JSON string stored in a file. |
| [[Parse|Parse]] | Creates a JSONValue from a JSON string. |
