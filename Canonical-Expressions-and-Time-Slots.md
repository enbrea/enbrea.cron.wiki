Enbrea.Cron provides methods for obtaining the canonical representation of a cron expression and normalizing absolute instants to UTC time slots.

The `CronExpression.ToString()` method returns a normalized textual representation, while `CronExpression.GetSlotUtc()` determines the beginning of the UTC minute or second slot containing an instant.

## Canonical expressions

Use `ToString()` to obtain the canonical textual representation of a parsed cron expression:

```csharp
using Enbrea.Cron;

var expression = CronExpression.Parse("@daily");

Console.WriteLine(expression.ToString()); // 0 0 * * *
```

During parsing, Enbrea.Cron normalizes the expression. The original spelling of macros, symbolic weekday and month names, and whitespace is not retained.

For example, symbolic weekday names are converted to numeric representations:

```csharp
var expression = CronExpression.Parse("30 8 * * MON-FRI");

Console.WriteLine(expression.ToString()); // 30 8 * * 1-5
```

The canonical representation is useful for logging, diagnostics, and storing recurrence rules in a consistent format.

### Working with macros

Predefined macros are expanded into their equivalent cron expressions during parsing:

```csharp
var minutely = CronExpression.Parse("@minutely");
var hourly = CronExpression.Parse("@hourly");
var daily = CronExpression.Parse("@daily");
var weekdays = CronExpression.Parse("@weekdays");
var weekends = CronExpression.Parse("@weekends");
var weekly = CronExpression.Parse("@weekly");

Console.WriteLine(minutely.ToString()); // * * * * *
Console.WriteLine(hourly.ToString());   // 0 * * * *
Console.WriteLine(daily.ToString());    // 0 0 * * *
Console.WriteLine(weekdays.ToString()); // 0 0 * * 1-5
Console.WriteLine(weekends.ToString()); // 0 0 * * 6,7
Console.WriteLine(weekly.ToString());   // 0 0 * * 0
```

Although macros provide a convenient way to specify common recurrences, their original names are not preserved in the canonical representation.

See [[Cron Syntax]] for the complete list of supported macros and operators.

## Canonical UTC time slots

Use `CronExpression.GetSlotUtc()` to determine the beginning of the canonical UTC slot containing a given instant.

The slot precision depends on the expression format:

+ **5 fields** = minute precision.
+ **6 fields** = second precision.
+ **7 fields** = second precision.

The method rounds the supplied instant down to the corresponding UTC slot boundary.

### Minute precision

Five-field expressions operate with minute-level precision. The seconds and fractional seconds of the supplied instant are discarded:

```csharp
var expression = CronExpression.Parse("* * * * *");

var instant = new DateTimeOffset(2026, 10, 14, 12, 34, 56, TimeSpan.Zero);

var slot = expression.GetSlotUtc(instant);

Console.WriteLine(slot.ToString("O")); // 2026-10-14T12:34:00.0000000+00:00
```

The resulting slot starts at 12:34:00 UTC, regardless of the original seconds.

### Second precision

Six- and seven-field expressions operate with second-level precision. Only fractional seconds are discarded:

```csharp
var expression = CronExpression.Parse("* * * * * *");

var instant = new DateTimeOffset(2026, 10, 14, 12, 34, 56, TimeSpan.Zero);

var slot = expression.GetSlotUtc(instant);

Console.WriteLine(slot.ToString("O")); // 2026-10-14T12:34:56.0000000+00:00
```

For an instant containing fractional seconds, the value is rounded down to the beginning of the second:

```csharp
var instant = new DateTimeOffset(2026, 10, 14, 12, 34, 56, 789, TimeSpan.Zero);

var slot = expression.GetSlotUtc(instant);

Console.WriteLine(slot.ToString("O")); // 2026-10-14T12:34:56.0000000+00:00
```

## Independence from UTC offsets

`GetSlotUtc()` always operates on absolute instants and returns UTC values.

The original UTC offset of the supplied `DateTimeOffset` does not affect the result. Two values representing the same instant produce identical slots.

For example:

```csharp
var expression = CronExpression.Parse("* * * * *");

var first = new DateTimeOffset(2026, 10, 14, 12, 34, 56, TimeSpan.Zero);
var second = new DateTimeOffset(2026, 10, 14, 14, 34, 56, TimeSpan.FromHours(2));

var firstSlot = expression.GetSlotUtc(first);
var secondSlot = expression.GetSlotUtc(second);

Console.WriteLine(firstSlot == secondSlot); // true
```

Both inputs represent the same absolute instant, so they produce the same canonical UTC minute slot.

## Slot normalization versus schedule matching

`GetSlotUtc()` normalizes an instant to a UTC slot boundary. It does **not** determine whether the instant satisfies the recurrence rule.

For example:

```csharp
var expression = CronExpression.Parse("30 8 * * *");

var instant = new DateTimeOffset(2026, 10, 14, 12, 34, 56, TimeSpan.Zero);

var slot = expression.GetSlotUtc(instant);

Console.WriteLine(slot.ToString("O")); // 2026-10-14T12:34:00.0000000+00:00
```

Although the expression specifies 08:30 every day, the method returns the UTC minute containing the supplied instant without evaluating the recurrence.

To determine whether an instant matches a cron rule, create a `CronSchedule` and use `IsMatch()`:

```csharp
var schedule = new CronSchedule(expression, TimeZoneInfo.Utc);

var matches = schedule.IsMatch(instant);

Console.WriteLine(matches); // false
```

Similarly, use `GetNextOccurrence()`, `GetPreviousOccurrence()`, or `GetOccurrences()` to calculate matching instants within a specified interval.
