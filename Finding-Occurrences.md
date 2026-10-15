Enbrea.Cron provides methods for calculating the next, previous, or all matching occurrences of a schedule within a specified time interval.

All occurrence calculations use a **half-open interval** `[fromInclusive, untilExclusive)`, meaning the start is included and the end is excluded. Results are returned as UTC `DateTimeOffset` values.

## Finding the next occurrence

Use `GetNextOccurrence()` to find the earliest matching occurrence within a specified interval:

```csharp
using Enbrea.Cron;

var schedule = CronSchedule.Parse("0 9 ? * MON", "Europe/Berlin");

var from = new DateTimeOffset(2026, 10, 1, 0, 0, 0, TimeSpan.Zero);
var until = from.AddMonths(1);

DateTimeOffset? next = schedule.GetNextOccurrence(from, until);

Console.WriteLine(next?.ToString("O"));
```

This example searches for the first Monday at 09:00 Berlin local time during October 2026.

The result is:

```text
2026-10-05T07:00:00.0000000+00:00
```

If no matching occurrence exists within the specified interval, the method returns `null`.

The search never extends beyond the supplied interval.

## Finding the previous occurrence

Use `GetPreviousOccurrence()` to find the latest matching occurrence within a specified interval:

```csharp
var schedule = CronSchedule.Parse("0 9 ? * MON", "Europe/Berlin");

var from = new DateTimeOffset(2026, 10, 1, 0, 0, 0, TimeSpan.Zero);
var until = from.AddMonths(1);

DateTimeOffset? previous = schedule.GetPreviousOccurrence(from, until);

Console.WriteLine(previous?.ToString("O"));
```

This example finds the last Monday at 09:00 Berlin local time during October 2026.

The result is:

```text
2026-10-26T08:00:00.0000000+00:00
```

As with `GetNextOccurrence()`, the method returns `null` if no matching occurrence exists.

Note that `GetPreviousOccurrence()` searches backward **within the supplied interval**. It does not automatically search backward from the current time.

## Enumerating occurrences

Use `GetOccurrences()` to enumerate all matching occurrences within a specified interval:

```csharp
var schedule = CronSchedule.Parse("0 9 ? * MON", "Europe/Berlin");

var from = new DateTimeOffset(2026, 10, 1, 0, 0, 0, TimeSpan.Zero);
var until = from.AddMonths(1);

foreach (var occurrence in schedule.GetOccurrences(from, until))
{
    Console.WriteLine(occurrence.ToString("O"));
}
```

The result contains all Mondays at 09:00 Berlin local time during October 2026:

```text
2026-10-05T07:00:00.0000000+00:00
2026-10-12T07:00:00.0000000+00:00
2026-10-19T07:00:00.0000000+00:00
2026-10-26T08:00:00.0000000+00:00
```

Notice that the UTC time changes from 07:00 to 08:00 after the daylight-saving-time transition on October 25, 2026.

The returned sequence is evaluated lazily, so occurrences are calculated as they are enumerated rather than collected in advance.

## Controlling the occurrence order

By default, `GetOccurrences()` returns occurrences in ascending chronological order.

Use `CronOccurrenceOrder.Descending` to enumerate them in reverse order:

```csharp
foreach (var occurrence in schedule.GetOccurrences(
    from, until, CronOccurrenceOrder.Descending))
{
    Console.WriteLine(occurrence.ToString("O"));
}
```

The `CronOccurrenceOrder` enum supports two values:

+ `Ascending` returns occurrences from earliest to latest (default).
+ `Descending` returns occurrences from latest to earliest.

Both directions produce the same matching instants, but in reverse order.

## Working with search intervals

Occurrence searches always require a start and an end. Enbrea.Cron does not provide unbounded occurrence searches.

The interval is defined as `[fromInclusive, untilExclusive)`:

+ `fromInclusive` specifies the inclusive start of the search.
+ `untilExclusive` specifies the exclusive end of the search.

For example:

```csharp
var schedule = CronSchedule.Parse("@hourly", TimeZoneInfo.Utc);

var from = new DateTimeOffset(2026, 10, 15, 8, 0, 0, TimeSpan.Zero);
var until = new DateTimeOffset(2026, 10, 15, 11, 0, 0, TimeSpan.Zero);

foreach (var occurrence in schedule.GetOccurrences(from, until))
{
    Console.WriteLine(occurrence.ToString("O"));
}
```

The result contains occurrences at 08:00, 09:00, and 10:00 UTC. The occurrence at 11:00 UTC is excluded.

A zero-length interval returns no occurrences. An interval whose end precedes its start is invalid and causes an `ArgumentException`.

## Handling missing occurrences

Some schedules may not have any matching occurrences within a given interval.

For example, February never has a 31st day:

```csharp
var schedule = CronSchedule.Parse("0 0 31 2 ?", TimeZoneInfo.Utc);

var from = new DateTimeOffset(2026, 1, 1, 0, 0, 0, TimeSpan.Zero);
var until = new DateTimeOffset(2030, 1, 1, 0, 0, 0, TimeSpan.Zero);

var next = schedule.GetNextOccurrence(from, until);

Console.WriteLine(next == null); // true
```

In this case:

+ `GetNextOccurrence()` returns `null`.
+ `GetPreviousOccurrence()` returns `null`.
+ `GetOccurrences()` produces an empty sequence.

The library handles such expressions without requiring the caller to detect impossible calendar dates.

## Cancellation support

All occurrence search methods accept an optional `CancellationToken`.

This allows long-running occurrence calculations to be cancelled:

```csharp
using var cancellation = new CancellationTokenSource();

var schedule = CronSchedule.Parse("* * * * *", TimeZoneInfo.Utc);

var from = DateTimeOffset.UtcNow;
var until = from.AddYears(10);

foreach (var occurrence in schedule.GetOccurrences(
    from,
    until,
    CronOccurrenceOrder.Ascending,
    cancellation.Token))
{
    Console.WriteLine(occurrence.ToString("O"));
}
```

If cancellation is requested during enumeration, the operation terminates with an `OperationCanceledException`.

## Time zones and supported years

Occurrence calculations are evaluated in the schedule's configured time zone. The resulting matches are returned as UTC instants.

Daylight-saving-time transitions are handled deterministically:

+ Nonexistent local times during spring transitions are skipped.
+ Ambiguous local times during autumn transitions use only the earlier absolute instant.

Matching is restricted to supported **local calendar years 1970–2199**. Search intervals may extend beyond this range, but occurrences outside the supported local calendar years are excluded.
