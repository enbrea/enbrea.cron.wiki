Enbrea.Cron.Descriptor is an optional companion package that turns cron expressions and schedules into localized, human-readable descriptions. It does not modify scheduling behavior or execute jobs.

## Installation

Install [Enbrea.Cron.Descriptor](https://www.nuget.org/packages/Enbrea.Cron.Descriptor/) from NuGet:

```sh
dotnet add package Enbrea.Cron.Descriptor
```

The descriptor package depends on `Enbrea.Cron`, so the core library is installed transitively if it is not already referenced.

Add both namespaces where you want to use the extension methods:

```csharp
using Enbrea.Cron;
using Enbrea.Cron.Descriptor;
```

## Describing an expression

Call `Describe()` on a `CronExpression`. The result describes the local calendar recurrence rule, without assigning a time zone:

```csharp
var expression = CronExpression.Parse("30 8 * * MON-FRI");

Console.WriteLine(expression.Describe("en")); // every weekday at 08:30
Console.WriteLine(expression.Describe("de")); // jeden Werktag um 08:30
```

The overloads are:

+ `Describe(string language)` — chooses a language explicitly.
+ `Describe(CronDescriptorOptions options = null)` — supplies options; omitting them uses the defaults.

The formatter recognizes common recurrence patterns, including every minute, every hour at a specified minute, every day at a given time, weekdays, weekends, a particular day of the week, a day of the month, and a day and month of the year.

For example, expressions created from the new macros work directly:

```csharp
Console.WriteLine(CronExpression.Parse("@minutely").Describe("en")); // every minute
Console.WriteLine(CronExpression.Parse("@weekdays").Describe("en")); // every weekday at 00:00
Console.WriteLine(CronExpression.Parse("@weekends").Describe("en")); // every weekend day at 00:00
```

Macros are already expanded by the parser, so the descriptor receives the canonical expression, not the original macro name. See [[Cron Syntax]] and [[Canonical Expressions and Time Slots]].

## Supported languages

Set `CronDescriptorOptions.Language` or pass the language code directly to `Describe()`.

Language | Code
-------- | ----
English | `en`
German | `de`
French | `fr`
Italian | `it`
Portuguese | `pt`
Russian | `ru`
Spanish | `es`
Turkish | `tr`
Ukrainian | `uk`

Codes are two-letter ISO 639-1 identifiers. An omitted, empty, or unrecognized language falls back to English. Language codes are matched without regard to case.

```csharp
var expression = CronExpression.Parse("0 6 15 * *");

Console.WriteLine(expression.Describe(new CronDescriptorOptions
{
    Language = "de"
})); // jeden Monat am Tag 15 um 06:00
```

## Describing a schedule

A `CronSchedule` has a time zone, so its description includes the expression, the configured time-zone ID, and relative information about the next and previous matching occurrences:

```csharp
var schedule = CronSchedule.Parse("0 * * * *", TimeZoneInfo.Utc);

var description = schedule.Describe(new CronDescriptorOptions
{
    Language = "en",
    ReferenceTimeUtc = new DateTimeOffset(2026, 1, 1, 10, 30, 0, TimeSpan.Zero)
});

Console.WriteLine(description);
// every hour at minute 0. Time zone: UTC. next occurrence in 30 minute(s). previous occurrence 30 minute(s) ago.
```

The schedule has the same overloads as an expression: `Describe(string language)` and `Describe(CronDescriptorOptions options = null)`.

### Reference time and relative occurrences

`CronDescriptorOptions.ReferenceTimeUtc` is an optional `DateTimeOffset?` reference instant. Provide a UTC instant when you need reproducible relative wording, such as in tests or a scheduled UI refresh. If omitted, the formatter uses `DateTimeOffset.UtcNow` when generating the description.

The formatter looks for:

+ The next occurrence within `[reference, reference + 365 days)`.
+ The previous occurrence within `[reference - 365 days, reference)`.

These are bounded searches. If an occurrence does not exist within the relevant 365-day interval, the description says no occurrence was found in the selected interval; it does **not** mean the schedule never has another occurrence.

Relative phrases use the largest applicable unit (days, hours, minutes, or seconds), with the numeric amount rounded down to a whole unit. The description contains relative wording rather than an exact occurrence timestamp. If you need precise instants, use `CronSchedule.GetNextOccurrence()` or `CronSchedule.GetPreviousOccurrence()` directly; see [[Finding Occurrences]].

## Descriptor limitations

The descriptor recognizes a useful subset of valid expressions. It is **not** a fully general natural-language formatter for every operator supported by the cron parser.

Expressions that cannot be summarized by the recognized patterns fall back to a localized generic description containing `CronExpression.ToString()` (for example, `schedule: 15 30 8 * * *` in English for a rule with nonzero seconds).

In particular, nonzero seconds, a specific year restriction, and complex ranges, steps, or special calendar modifiers can result in this generic text. A seconds field containing `0` can still be recognized when the remaining fields match a supported pattern.

Descriptions are meant for display and user guidance, not for round-tripping cron rules or for storing schedule state. Persist the canonical expression and time-zone identifier instead; see [[Creating Schedules]].

## API reference

Type | Description
---- | -----------
`CronDescriptorOptions` | Options with `Language` and nullable `ReferenceTimeUtc` init-only properties.
`CronExpressionDescriptorExtensions` | Provides `Describe()` overloads for `CronExpression`.
`CronScheduleDescriptorExtensions` | Provides `Describe()` overloads for `CronSchedule`.

All these types are in the `Enbrea.Cron.Descriptor` namespace. See [[API Overview]] for the complete public surface of both packages.
