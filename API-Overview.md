
# API Overview

The core package, `Enbrea.Cron`, exposes two immutable classes and an enum in the `Enbrea.Cron` namespace. The optional `Enbrea.Cron.Descriptor` package adds extension methods and description options in the `Enbrea.Cron.Descriptor` namespace.

## CronExpression

Represents a parsed cron expression without an associated time zone.

+ `Parse(string)` parses a cron expression and throws an exception if the syntax is invalid.
+ `TryParse(string, out CronExpression)` attempts to parse an expression without throwing a syntax exception.
+ `HasSeconds` indicates whether the expression contains a seconds field.
+ `HasYear` indicates whether the expression contains a year field.
+ `GetSlotUtc(DateTimeOffset)` rounds an instant down to its canonical UTC minute or second slot.
+ `ToString()` returns the canonical representation of the expression.

See [[Parsing Cron Expressions|Parsing-Cron-Expressions]] and [[Canonical Expressions and Time Slots|Canonical-Expressions-and-Time-Slots]] for details and examples.

## CronSchedule

Represents an immutable combination of a cron expression and a time zone.

+ `CronSchedule(CronExpression, TimeZoneInfo)` creates a schedule from an existing expression and time zone.
+ `Parse(string, TimeZoneInfo)` parses an expression and associates it with a time zone.
+ `Parse(string, string)` parses an expression using a time-zone identifier.
+ `TryParse(string, TimeZoneInfo, out CronSchedule)` attempts to create a schedule without throwing a parsing exception.
+ `TryParse(string, string, out CronSchedule)` attempts to create a schedule using a time-zone identifier.
+ `Expression` provides access to the parsed cron expression.
+ `TimeZone` provides access to the configured time zone.
+ `IsMatch(DateTimeOffset)` determines whether an absolute instant matches the schedule.
+ `GetNextOccurrence(...)` finds the earliest matching instant within a specified interval.
+ `GetPreviousOccurrence(...)` finds the latest matching instant within a specified interval.
+ `GetOccurrences(...)` lazily enumerates matching instants in the specified order.

Occurrence searches use an inclusive start and an exclusive end: `[fromInclusive, untilExclusive)`. All results are returned as UTC instants. Searches support cancellation through a `CancellationToken`.

See [[Creating Schedules|Creating-Schedules]], [[Finding Occurrences|Finding-Occurrences]], and [[Matching Instants|Matching-Instants]] for details and examples.

## CronOccurrenceOrder

Defines the order in which matching occurrences are returned.

+ `Ascending` returns occurrences from earliest to latest (default).
+ `Descending` returns occurrences from latest to earliest.

## Enbrea.Cron.Descriptor

The optional descriptor package adds human-readable descriptions without changing cron parsing or schedule evaluation.

+ `CronExpression.Describe(string language)` generates a localized description of the recurrence pattern.
+ `CronExpression.Describe(CronDescriptorOptions options = null)` uses a set of descriptor options or defaults to English.
+ `CronSchedule.Describe(string language)` includes the expression, time-zone ID, and relative next and previous occurrences.
+ `CronSchedule.Describe(CronDescriptorOptions options = null)` allows a fixed reference time and language selection.
+ `CronDescriptorOptions.Language` selects one of nine ISO 639-1 language codes (`en`, `de`, `fr`, `it`, `pt`, `ru`, `es`, `tr`, `uk`); unsupported values fall back to English.
+ `CronDescriptorOptions.ReferenceTimeUtc` optionally specifies the reference instant for schedule descriptions; otherwise, the current UTC instant is used.

The `Describe()` overloads are extension methods available after referencing `Enbrea.Cron.Descriptor` and adding `using Enbrea.Cron.Descriptor;`. Not every valid cron pattern receives a fully natural-language description; unsupported patterns use a localized generic description containing the canonical expression.

See [[Human Readable Descriptions]] for examples, limitations, and relative occurrence behavior.

## Scope

Enbrea.Cron focuses on parsing cron expressions and evaluating time-zone-aware recurrences. It does not provide a job runner, scheduler daemon, or persistence layer.

To persist a schedule, store the cron expression and time-zone identifier separately.

For supported fields, operators, and macros, see [[Cron Syntax|Cron-Syntax]].
