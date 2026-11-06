The `CronSchedule` class represents an immutable combination of a `CronExpression` and a time zone. It provides the functionality required to evaluate cron expressions against actual instants while accounting for local calendar rules and daylight-saving-time transitions.

Unlike a `CronExpression`, which is independent of time zones, a `CronSchedule` always requires an explicit time zone.

## Creating a schedule

Use the `CronSchedule` constructor to combine an existing cron expression with a `TimeZoneInfo`:

```csharp
using Enbrea.Cron;

var expression = CronExpression.Parse("30 8 * * MON-FRI");
var schedule = new CronSchedule(expression, TimeZoneInfo.Utc);
```

This schedule represents 08:30 every Monday through Friday in UTC.

The expression and time zone are available through the read-only `Expression` and `TimeZone` properties:

```csharp
Console.WriteLine(schedule.Expression);
Console.WriteLine(schedule.TimeZone.Id);
```

## Parsing a schedule

For convenience, `CronSchedule.Parse()` combines expression parsing and schedule creation in a single operation.

You can specify either a `TimeZoneInfo` instance or a time-zone identifier:

```csharp
var berlin = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");
var utc = CronSchedule.Parse("@daily", TimeZoneInfo.Utc);
```

The first example represents 08:30 every weekday in Berlin local time. The second represents midnight every day in UTC.

Time-zone identifiers are resolved using `TimeZoneInfo.FindSystemTimeZoneById()` and must be resolvable in the target environment.

## Parsing without exceptions

When processing user input or configuration values, use `CronSchedule.TryParse()` to handle invalid cron expressions without throwing a syntax exception:

```csharp
if (CronSchedule.TryParse("30 8 * * MON-FRI", TimeZoneInfo.Utc, out var schedule))
{
    Console.WriteLine("Valid schedule.");
    Console.WriteLine(schedule.TimeZone.Id);
}
else
{
    Console.WriteLine("Invalid schedule.");
}
```

If parsing succeeds, the method returns `true` and provides the created schedule. Otherwise, it returns `false` and sets the output parameter to `null`.

An overload accepting a time-zone identifier is also available:

```csharp
if (CronSchedule.TryParse("@daily", "Europe/Berlin", out var schedule))
{
    Console.WriteLine(schedule.Expression);
}
```

This overload also returns `false` when the time-zone identifier cannot be resolved. Null or empty time-zone identifiers are considered invalid arguments and throw an exception.

## Working with time zones

The time zone determines how the local times defined by a cron expression are mapped to absolute instants.

For example, the same expression can represent different UTC instants depending on the configured time zone:

```csharp
var expression = CronExpression.Parse("30 8 * * *");

var utc = new CronSchedule(expression, TimeZoneInfo.Utc);
var berlin = CronSchedule.Parse("30 8 * * *", "Europe/Berlin");
```

Both schedules represent 08:30 every day, but their actual execution instants differ.

For Berlin, the UTC equivalent changes depending on daylight-saving time:

+ During standard time (UTC+01:00), 08:30 corresponds to 07:30 UTC.
+ During daylight-saving time (UTC+02:00), 08:30 corresponds to 06:30 UTC.

Enbrea.Cron automatically applies the configured time zone's conversion rules when evaluating schedules.

See [[Time Zones and Daylight Saving Time]] for details about nonexistent and ambiguous local times.

## Matching an instant

Once a schedule has been created, use `IsMatch()` to determine whether an absolute instant satisfies the recurrence rule:

```csharp
var schedule = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");

var instant = new DateTimeOffset(2026, 10, 15, 6, 30, 0, TimeSpan.Zero);

Console.WriteLine(schedule.IsMatch(instant)); // true
```

The supplied `DateTimeOffset` represents an absolute instant. Enbrea.Cron converts it to the configured time zone before evaluating the recurrence rule.

See [[Matching Instants]] for more examples.

## Finding occurrences

A schedule can also calculate matching occurrences within a specified time interval:

```csharp
var schedule = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");

var from = new DateTimeOffset(2026, 10, 1, 0, 0, 0, TimeSpan.Zero);
var until = from.AddMonths(1);

var next = schedule.GetNextOccurrence(from, until);

Console.WriteLine(next?.ToString("O"));
```

All occurrences are returned as UTC instants. Search intervals are inclusive at the start and exclusive at the end: `[fromInclusive, untilExclusive)`.

See [[Finding Occurrences]] for next, previous, and enumerated occurrence calculations.

## Describing schedules

The optional `Enbrea.Cron.Descriptor` package can describe a schedule in a chosen language, including its configured time zone and relative previous and next occurrences. For reproducible output, pass a `ReferenceTimeUtc` through `CronDescriptorOptions`.

See [[Human Readable Descriptions]] for installation, examples, and limitations.

## Persisting schedules

`CronSchedule` does not provide built-in persistence or serialization functionality. To store a schedule, persist its cron expression and time-zone identifier separately.

For example:

```csharp
var schedule = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");

// Values to persist
var expressionText = schedule.Expression.ToString();
var timeZoneId = schedule.TimeZone.Id;
```

The stored values can later be used to reconstruct the schedule:

```csharp
var restored = CronSchedule.Parse(expressionText, timeZoneId);
```

Using canonical expression strings and stable time-zone identifiers makes schedules straightforward to store in configuration files or databases.

For details about expression normalization, see [[Canonical Expressions and Time Slots]].
