_[[std:|std]]:[[std.time|std.time]].Time_
##### Class Time
The Time class.

The Time class represents a point in time.

Note that the current implementation of the time class only has second precision.

On some 32 bit targets, it may also be suject to the year 2038 problem:

https://en.wikipedia.org/wiki/Year_2038_problem

| Consts | |
|:---|:---|
| [[DayNames|DayNames]] |  |
| [[MonthNames|MonthNames]] |  |

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new time. |

| Properties | |
|:---|:---|
| [[Day|Day]] | Day of the month (1-31) _(read only)_ |
| [[DaylightSavings|DaylightSavings]] | True if daylight savings is in effect. _(read only)_ |
| [[Hours|Hours]] | Hours since midnight (0-23) _(read only)_ |
| [[Minutes|Minutes]] | Minutes (0-59) _(read only)_ |
| [[Month|Month]] | Month since January (0-11) _(read only)_ |
| [[Seconds|Seconds]] | Seconds (0-61) _(read only)_ |
| [[WeekDay|WeekDay]] | Week day since Sunday (0-6) _(read only)_ |
| [[Year|Year]] | Year _(read only)_ |
| [[YearDay|YearDay]] | Days since January 1 (0-365) _(read only)_ |

| Methods | |
|:---|:---|
| [[OpAdd|Operator +]] | Overloaded addition operator. |
| [[OpSub|Operator -]] | Overloaded subtraction operator. |
| [[OpCmp|Operator <=>]] | Overloaded comparison operator. |
| [[ToString|ToString]] | Converts time to a string. |
| [[To|Operator To]] | Converts time to a string. |

| Functions | |
|:---|:---|
| [[FromFileTime|FromFileTime]] | Converts a file time to a time. |
| [[Now|Now]] | Gets current time. |
| [[Parse|Parse]] | Parses a time from a string. |
