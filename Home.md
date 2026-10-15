## Introduction

**Enbrea.Cron** is a .NET library for parsing cron recurrence expressions, checking whether an instant matches, and enumerating occurrences. 

+ Supports `.NET 10`.
+ Parses 5-, 6-, and 7-field cron expressions, including macros such as `@daily` and `@monthly`.
+ Supports cron modifiers such as `?`, `L`, `LW`, `W`, and `#`.
+ Separates cron expressions from schedules, combining a parsed expression with a required time zone.
+ Checks whether a `DateTimeOffset` instant matches a schedule.
+ Computes next and previous occurrences and enumerates occurrences in ascending or descending order.
+ Handles daylight-saving-time transitions by skipping nonexistent local times and selecting the earlier instant for ambiguous local times.
+ Supports local calendar years from `1970` through `2199`.

## Installation

Install the package from [NuGet](https://www.nuget.org/packages/Enbrea.Cron) using the .NET CLI:

```sh
dotnet add package Enbrea.Cron
```

Or using the Package Manager Console in Visual Studio:

```powershell
Install-Package Enbrea.Cron
```

Or add the package reference directly to your project file:

``` xml
<ItemGroup>
  <PackageReference Include="Enbrea.Cron" Version="x.y.z" />
</ItemGroup>
```

Replace `x.y.z` with the desired package version.

## Quick start

A `CronExpression` represents an immutable time-zone-independent recurrence rule. A `CronSchedule` pairs that rule with an explicit time zone. Occurrence calculations return UTC instants and use a deterministic daylight-saving-time policy.

The library calculates schedules; it does **not** execute jobs or manage background workers.

All types are located in the `Enbrea.Cron` namespace:

### Parsing cron expressions

Parse a cron expression using the `CronExpression` class:

```csharp
using Enbrea.Cron;

var expression = CronExpression.Parse("30 8 * * MON-FRI");

Console.WriteLine(expression.ToString());
```

Use `TryParse()` to handle invalid expressions without throwing a syntax exception:

```csharp
if (CronExpression.TryParse("0 */15 * * * *", out var expression))
{
    Console.WriteLine(expression.ToString());
}
```

### Creating a schedule

Combine a cron expression with a time zone to create a schedule:

```csharp
var schedule = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");
```

This schedule represents 08:30 every Monday through Friday in Berlin, automatically accounting for daylight-saving-time changes.

Alternatively, use an existing `TimeZoneInfo`:

```csharp
var expression = CronExpression.Parse("@daily");
var schedule = new CronSchedule(expression, TimeZoneInfo.Utc);
```

### Matching an instant

Check whether a specific instant matches a schedule:

```csharp
var schedule = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");

var instant = new DateTimeOffset(2026, 10, 15, 6, 30, 0, TimeSpan.Zero);

if (schedule.IsMatch(instant))
{
    Console.WriteLine("The instant matches the schedule.");
}
```

### Finding the next or previous occurrence

Find the next or previous matching occurrence within a specified interval:

```csharp
var schedule = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");

var from = new DateTimeOffset(2026, 10, 1, 0, 0, 0, TimeSpan.Zero);
var until = from.AddMonths(1);

var next = schedule.GetNextOccurrence(from, until);
var previous = schedule.GetPreviousOccurrence(from, until);

Console.WriteLine(next?.ToString("O"));
Console.WriteLine(previous?.ToString("O"));
```

Both methods return `null` if no matching occurrence exists within the interval.

### Enumerating occurrences

Enumerate all matching occurrences within an interval:

```csharp
var schedule = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");

var from = new DateTimeOffset(2026, 10, 1, 0, 0, 0, TimeSpan.Zero);
var until = from.AddMonths(1);

foreach (var occurrence in schedule.GetOccurrences(from, until))
{
    Console.WriteLine(occurrence.ToString("O"));
}
```

By default, occurrences are returned in ascending order. Use `CronOccurrenceOrder.Descending` to enumerate them in reverse order:

```csharp
foreach (var occurrence in schedule.GetOccurrences(from, until, CronOccurrenceOrder.Descending))
{
    Console.WriteLine(occurrence.ToString("O"));
}
```

Search boundaries are **inclusive at the start and exclusive at the end**: `[fromInclusive, untilExclusive)`. All occurrences are returned as UTC instants.

## Using Enbrea.Cron

+ [[Parsing Cron Expressions]]
+ [[Cron Syntax]]
+ [[Creating Schedules]]
+ [[Finding Occurrences]]
+ [[Matching Instants]]

## Advanced Topics

+ [[Time Zones and Daylight Saving Time]]
+ [[Canonical Expressions and Time Slots]]
+ [[API Overview]]

## Releases

+ [Enbrea.Cron on NuGet](https://www.nuget.org/packages/Enbrea.Cron/)
+ [Changelog](https://github.com/enbrea/enbrea.cron/blob/develop/CHANGELOG.md)
