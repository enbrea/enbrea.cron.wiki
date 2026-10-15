Enbrea.Cron provides time-zone-aware recurrence calculations using the .NET [TimeZoneInfo](https://learn.microsoft.com/dotnet/api/system.timezoneinfo) class. It ensures that cron expressions are evaluated according to local calendar rules while returning absolute instants in UTC.

A `CronExpression` is independent of time zones. A `CronSchedule` combines an expression with a required time zone and applies the appropriate conversion rules when matching or calculating occurrences.

## Configuring a time zone

Specify a time zone when creating a schedule:

```csharp
using Enbrea.Cron;

var schedule = CronSchedule.Parse("30 2 * * *", "Europe/Berlin");
```

This schedule represents 02:30 every day in Berlin local time.

Time-zone identifiers are resolved through .NET `TimeZoneInfo` on the host platform. You can also supply an existing `TimeZoneInfo` instance:

```csharp
var timeZone = TimeZoneInfo.FindSystemTimeZoneById("Europe/Berlin");
var schedule = CronSchedule.Parse("30 2 * * *", timeZone);
```

For schedules that do not require local time-zone conversions, use `TimeZoneInfo.Utc`:

```csharp
var schedule = CronSchedule.Parse("@daily", TimeZoneInfo.Utc);
```

## Local times and UTC instants

Cron expressions describe local calendar times. The corresponding UTC instant depends on the configured time zone and its offset at that date.

For example, a schedule for 08:30 in Berlin produces different UTC instants throughout the year:

+ During standard time (UTC+01:00), 08:30 corresponds to 07:30 UTC.
+ During daylight-saving time (UTC+02:00), 08:30 corresponds to 06:30 UTC.

Enbrea.Cron automatically accounts for these differences when evaluating schedules.

Daylight-saving-time transitions introduce two special cases: nonexistent local times in spring and ambiguous local times in autumn.

## Spring transition: nonexistent local times

When daylight saving starts, clocks move forward, causing certain local times to be skipped.

In `Europe/Berlin`, the clocks move from 02:00 to 03:00 on March 29, 2026. Therefore, local times between 02:00 and 02:59 do not exist on that date.

Consider a schedule for 02:30 every day:

```csharp
var schedule = CronSchedule.Parse("30 2 * * *", "Europe/Berlin");
```

Enbrea.Cron **skips nonexistent local times** instead of shifting them to a different time.

For example:

Local date | Scheduled local time | UTC occurrence
---------- | -------------------- | --------------
2026-03-28 | 02:30                | `2026-03-28T01:30:00Z`
2026-03-29 | 02:30                | No occurrence
2026-03-30 | 02:30                | `2026-03-30T00:30:00Z`

You can verify this behavior by enumerating occurrences across the transition:

```csharp
var from = new DateTimeOffset(2026, 3, 28, 0, 0, 0, TimeSpan.Zero);
var until = new DateTimeOffset(2026, 3, 31, 0, 0, 0, TimeSpan.Zero);

foreach (var occurrence in schedule.GetOccurrences(from, until))
{
    Console.WriteLine(occurrence.ToString("O"));
}
```

The result contains occurrences for March 28 and March 30, but not for March 29.

## Autumn transition: ambiguous local times

When daylight saving ends, clocks move backward, causing certain local times to occur twice.

In `Europe/Berlin`, the clocks move from 03:00 to 02:00 on October 25, 2026. Therefore, local times between 02:00 and 02:59 occur twice with different UTC offsets.

For a schedule at 02:30, two absolute instants are possible:

Local representation | UTC instant | Schedule result
-------------------- | ----------- | ---------------
`02:30+02:00`        | `00:30Z`    | Selected
`02:30+01:00`        | `01:30Z`    | Not selected

Enbrea.Cron selects **only the earlier absolute instant**, which corresponds to the larger UTC offset.

For example:

```csharp
var schedule = CronSchedule.Parse("30 2 * * *", "Europe/Berlin");

var from = new DateTimeOffset(2026, 10, 25, 0, 0, 0, TimeSpan.Zero);
var until = new DateTimeOffset(2026, 10, 25, 3, 0, 0, TimeSpan.Zero);

foreach (var occurrence in schedule.GetOccurrences(from, until))
{
    Console.WriteLine(occurrence.ToString("O"));
}
```

The result contains exactly one occurrence:

```text
2026-10-25T00:30:00.0000000+00:00
```

The second possible instant at 01:30 UTC is ignored.

## Consistent matching behavior

The same daylight-saving-time policy applies to `IsMatch()` and occurrence calculations.

For example, consider the ambiguous local time 02:30 on October 25, 2026:

```csharp
var schedule = CronSchedule.Parse("30 2 * * *", "Europe/Berlin");

var earlier = new DateTimeOffset(2026, 10, 25, 0, 30, 0, TimeSpan.Zero);
var later = new DateTimeOffset(2026, 10, 25, 1, 30, 0, TimeSpan.Zero);

Console.WriteLine(schedule.IsMatch(earlier)); // true
Console.WriteLine(schedule.IsMatch(later));   // false
```

This ensures that matching and occurrence enumeration produce consistent results without duplicate occurrences during autumn transitions.

## UTC boundaries

All search intervals are defined using `DateTimeOffset` values representing absolute instants.

The interval follows the convention `[fromInclusive, untilExclusive)`:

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

This returns occurrences at 08:00, 09:00, and 10:00 UTC. The occurrence at 11:00 UTC is excluded.

The original UTC offset of a `DateTimeOffset` input does not affect the result. Equivalent values representing the same absolute instant are treated identically.

## Supported calendar years

Enbrea.Cron supports local calendar years from `1970` through `2199`.

Occurrence searches are automatically restricted to this supported range in the configured time zone. Search intervals may extend beyond these years, but occurrences outside the supported local calendar range are not returned.
