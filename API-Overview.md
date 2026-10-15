
# API Overview

All public types are in the `Enbrea.Cron` namespace. The API consists of two immutable classes and one enum for controlling occurrence order.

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

## Scope

Enbrea.Cron focuses on parsing cron expressions and evaluating time-zone-aware recurrences. It does not provide a job runner, scheduler daemon, or persistence layer.

To persist a schedule, store the cron expression and time-zone identifier separately.

For supported fields, operators, and macros, see [[Cron Syntax|Cron-Syntax]].
