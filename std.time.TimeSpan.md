_[[std:|std]]:[[std.time|std.time]].TimeSpan_
##### Struct TimeSpan
TimeSpan class.

A time span represents the difference between 2 times. A time span can also be thought of as 'duration' or 'interval'.

Time spans are produced by subtracting times, and can be added to times to produce new times that are 'in the future' or 'in the past'.

Internally, a timespan is represented by a single signed 64 bit ticks value. A tick is 1 ten millionth of a second.

| Consts | |
|:---|:---|
| [[TicksPerDay|TicksPerDay]] |  |
| [[TicksPerHour|TicksPerHour]] |  |
| [[TicksPerMillisec|TicksPerMillisec]] |  |
| [[TicksPerMinute|TicksPerMinute]] |  |
| [[TicksPerSecond|TicksPerSecond]] |  |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new TimeSpan |

| Properties | |
|:---|:---|
| [[Days|Days]] | Days in the time span. _(read only)_ |
| [[Hours|Hours]] | Hours in the time span. _(read only)_ |
| [[Millisecs|Millisecs]] | Millisecs in the time span. _(read only)_ |
| [[Minutes|Minutes]] | Minutes in the time span. _(read only)_ |
| [[Seconds|Seconds]] | Seconds in the time span. _(read only)_ |
| [[Ticks|Ticks]] | Ticks in the time span. _(read only)_ |
| [[TotalDays|TotalDays]] | Total days in the time span. _(read only)_ |
| [[TotalHours|TotalHours]] | Total hours in the time span. _(read only)_ |
| [[TotalMillisecs|TotalMillisecs]] | Total milliseconds in the time span. _(read only)_ |
| [[TotalMinutes|TotalMinutes]] | Total minutes in the time span. _(read only)_ |
| [[TotalSeconds|TotalSeconds]] | Total seconds in the time span. _(read only)_ |

| Methods | |
|:---|:---|
| [[To|Operator To]] | Converts the time span to a string. |
