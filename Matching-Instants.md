Enbrea.Cron provides the `CronSchedule.IsMatch()` method to determine whether a specific instant satisfies a cron recurrence rule in the schedule's configured time zone.

Unlike occurrence enumeration, which searches for matching instants within an interval, `IsMatch()` evaluates a single `DateTimeOffset` value and returns a boolean result.

## Matching an instant

Use `IsMatch()` to check whether an absolute instant matches a schedule:

```csharp
using Enbrea.Cron;

var schedule = CronSchedule.Parse("0 9 ? * MON", "Europe/Berlin");

var instant = new DateTimeOffset(2026, 10, 5, 7, 0, 0, TimeSpan.Zero);

bool matches = schedule.IsMatch(instant);

Console.WriteLine(matches); // true
```

The expression represents 09:00 every Monday in Berlin local time.

On October 5, 2026, Berlin observes daylight-saving time (UTC+02:00). Therefore, 07:00 UTC corresponds to 09:00 in Berlin, and the instant matches the schedule.

An instant that does not satisfy the recurrence rule returns `false`:

```csharp
var instant = new DateTimeOffset(2026, 10, 5, 8, 0, 0, TimeSpan.Zero);

Console.WriteLine(schedule.IsMatch(instant)); // false
```

## Working with different UTC offsets

A `DateTimeOffset` represents an absolute instant together with an offset from UTC. The offset of the supplied value does not determine the schedule's time zone.

Enbrea.Cron evaluates the instant using the `TimeZoneInfo` configured for the schedule.

For example, these values represent the same absolute instant:

```csharp
var first = new DateTimeOffset(2026, 10, 5, 7, 0, 0, TimeSpan.Zero);
var second = new DateTimeOffset(2026, 10, 5, 9, 0, 0, TimeSpan.FromHours(2));

Console.WriteLine(schedule.IsMatch(first));  // true
Console.WriteLine(schedule.IsMatch(second)); // true
```

Both correspond to 09:00 in Berlin and therefore produce the same result.

This behavior ensures that matching is independent of the original UTC offset used to represent an instant.

## Matching precision

The precision of a cron expression depends on the number of fields it contains.

+ **5 fields** — minute precision, with seconds implicitly set to zero.
+ **6 fields** — explicitly includes seconds.
+ **7 fields** — includes seconds and a year.

For example, consider a five-field expression that matches every day at 08:30:

```csharp
var schedule = CronSchedule.Parse("30 8 * * *", TimeZoneInfo.Utc);

var exact = new DateTimeOffset(2026, 10, 15, 8, 30, 0, TimeSpan.Zero);
var withSeconds = new DateTimeOffset(2026, 10, 15, 8, 30, 15, TimeSpan.Zero);

Console.WriteLine(schedule.IsMatch(exact));       // true
Console.WriteLine(schedule.IsMatch(withSeconds)); // false
```

For second-level precision, use a six-field expression:

```csharp
var schedule = CronSchedule.Parse("15 30 8 * * *", TimeZoneInfo.Utc);

var instant = new DateTimeOffset(2026, 10, 15, 8, 30, 15, TimeSpan.Zero);

Console.WriteLine(schedule.IsMatch(instant)); // true
```

The seconds field allows expressions to match specific seconds within a minute.

## Matching across time zones

The same cron expression can match different absolute instants depending on the configured time zone.

For example:

```csharp
var expression = CronExpression.Parse("30 8 * * *");

var utcSchedule = new CronSchedule(expression, TimeZoneInfo.Utc);
var berlinSchedule = CronSchedule.Parse("30 8 * * *", "Europe/Berlin");

var instant = new DateTimeOffset(2026, 10, 15, 8, 30, 0, TimeSpan.Zero);

Console.WriteLine(utcSchedule.IsMatch(instant));    // true
Console.WriteLine(berlinSchedule.IsMatch(instant)); // false
```

The instant corresponds to 08:30 UTC but 10:30 in Berlin, where daylight-saving time is still in effect.

Each schedule interprets the expression in its own configured time zone.

## Daylight-saving-time transitions

`IsMatch()` follows the same deterministic daylight-saving-time policy as occurrence enumeration.

During spring transitions, nonexistent local times are skipped. During autumn transitions, ambiguous local times are resolved by selecting only the earlier absolute instant.

For example, on October 25, 2026, the local time 02:30 occurs twice in Berlin:

```csharp
var schedule = CronSchedule.Parse("30 2 * * *", "Europe/Berlin");

var earlier = new DateTimeOffset(2026, 10, 25, 0, 30, 0, TimeSpan.Zero);
var later = new DateTimeOffset(2026, 10, 25, 1, 30, 0, TimeSpan.Zero);

Console.WriteLine(schedule.IsMatch(earlier)); // true
Console.WriteLine(schedule.IsMatch(later));   // false
```

Although both instants correspond to 02:30 local time, only the earlier occurrence is considered a match.

See [[Time Zones and Daylight Saving Time]] for more details.

## Supported calendar years

Enbrea.Cron supports local calendar years from `1970` through `2199`.

When an instant falls outside this supported range in the schedule's configured time zone, `IsMatch()` returns `false`.

## Canonical UTC slots

The `CronExpression.GetSlotUtc()` method returns the canonical UTC minute or second slot containing an instant, depending on the expression's precision.

For example:

```csharp
var expression = CronExpression.Parse("30 8 * * *");

var instant = new DateTimeOffset(2026, 10, 15, 8, 30, 45, TimeSpan.Zero);

var slot = expression.GetSlotUtc(instant);

Console.WriteLine(slot.ToString("O"));
// 2026-10-15T08:30:00.0000000+00:00
```

This operation normalizes an instant to a UTC slot. It does not evaluate whether that slot matches the cron expression.

For details, see [[Canonical Expressions and Time Slots]].
