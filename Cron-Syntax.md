Enbrea.Cron supports a flexible cron syntax for defining calendar-based recurrences. Expressions can specify individual values, ranges, lists, steps, and special calendar rules for weekdays and days of the month.

The syntax is inspired by traditional Unix cron and Quartz, but does not implement either format completely.

## Expression formats

Enbrea.Cron accepts the following field layouts:

Fields | Order
------ | -----
5      | minute hour day-of-month month day-of-week
6      | second minute hour day-of-month month day-of-week
7      | second minute hour day-of-month month day-of-week year

Each field represents a specific component of the schedule, such as the minute, hour, or day of the month. The following table lists the supported values for each field:

Field          | Allowed values
-------------- | --------------
Second, minute | `0–59`
Hour           | `0–23`
Day of month   | `1–31`
Month          | `1–12`, `JAN–DEC`
Day of week    | `0–7`, `SUN–SAT` (`0` and `7` mean Sunday)
Year           | `1970–2199`

Five-field expressions implicitly match second zero. Six- and seven-field expressions explicitly include seconds, allowing recurrences with second-level precision.

For example:

```text
30 8 * * *            # Every day at 08:30
15 30 8 * * *         # Every day at 08:30:15
0 30 8 * * * 2028     # Every day at 08:30 in 2028
```

## Operators

Enbrea.Cron supports several operators for defining recurring values and special calendar conditions.

Operator | Meaning                                 | Example
-------- | --------------------------------------- | -------
`*`      | Every value                             | `* * * * *`
`,`      | List                                    | `0,15,30,45 * * * *`
`-`      | Inclusive range                         | `0 8-18 * * *`
`/`      | Step                                    | `*/10 * * * *`
`?`      | Unspecified day of month or day of week | `0 9 ? * MON`
`L`      | Last day of month                       | `0 0 L * ?`
`LW`     | Last weekday of month                   | `0 0 LW * ?`
`nW`     | Nearest weekday to day `n`              | `0 0 15W * ?`
`nL`     | Last occurrence of weekday `n`          | `0 0 ? * 5L`
`n#m`    | `m`th occurrence of weekday `n`         | `0 0 ? * 2#3`

### Wildcards

The `*` operator represents every allowed value of a field.

For example:

```text
* * * * *       # Every minute
0 * * * *       # Every hour
0 0 * * *       # Every day at midnight
```

### Lists and ranges

Use `,` to specify multiple individual values and `-` to define an inclusive range:

```text
0,30 * * * *        # Every hour at minutes 0 and 30
0 9-17 * * *        # Every hour from 09:00 through 17:00
30 8 * * MON-FRI    # Monday through Friday at 08:30
```

Month and weekday abbreviations are case-insensitive.

Weekday ranges can wrap across Sunday, for example `FRI-MON`, which includes Friday, Saturday, Sunday, and Monday.

Descending ranges in other fields are invalid.

### Steps

Use `/` to specify a step interval.

Enbrea.Cron supports `*/n`, `a/n`, and `a-b/n` expressions:

```text
*/5 * * * *         # Every five minutes
0 */2 * * *         # Every two hours
0 8-18/2 * * *      # Every two hours from 08:00 through 18:00
```

Steps are evaluated within the allowed values of the corresponding field.

### Unspecified days

The `?` operator can be used in the day-of-month or day-of-week field to indicate that the field does not impose a restriction.

For example:

```text
0 9 ? * MON         # Every Monday at 09:00
0 9 15 * ?          # The 15th of each month at 09:00
```

Both fields cannot simultaneously contain `?`.

### Last days and weekdays

The `L` operator represents the last day of a month when used in the day-of-month field:

```text
0 0 L * ?           # Midnight on the last day of each month
```

The `LW` operator selects the last weekday (Monday through Friday) of the month:

```text
0 0 LW * ?          # Midnight on the last weekday of each month
```

The `W` operator selects the weekday nearest to a specified day of the month:

```text
0 0 15W * ?         # Midnight on the weekday nearest to the 15th
```

Weekdays refer to Monday through Friday. Public holidays are not considered.

### Weekday occurrences

Use `nL` to specify the last occurrence of a particular weekday within a month:

```text
0 0 ? * 5L          # Last Friday of each month
```

Use `n#m` to specify the `m`th occurrence of weekday `n`:

```text
0 0 ? * MON#2       # Second Monday of each month
0 0 ? * 5#3         # Third Friday of each month
```

If the specified occurrence does not exist in a particular month, no match is produced.

For example, `MON#5` produces no match in months containing only four Mondays.

## Day-of-month and day-of-week semantics

The day-of-month and day-of-week fields can both restrict the recurrence.

When **both fields are restricted**, Enbrea.Cron combines their conditions using **OR**. An occurrence matches if either condition is satisfied.

For example:

```text
0 9 15 * MON        # On the 15th of each month OR every Monday
0 9 15 * ?          # On the 15th only
0 9 ? * MON         # Every Monday only
```

When one field contains `?`, only the other field determines the matching calendar days.

When both fields contain `*`, every calendar day is eligible.

## Macros

Enbrea.Cron supports predefined macros for common recurrence patterns. Macros are expanded into their corresponding cron expressions during parsing.

Macro                  | Expansion
---------------------- | ---------
`@yearly`, `@annually` | `0 0 1 1 *`
`@monthly`             | `0 0 1 * *`
`@weekly`              | `0 0 * * 0`
`@daily`, `@midnight`  | `0 0 * * *`
`@hourly`              | `0 * * * *`
`@minutely`            | `* * * * *`
`@weekdays`            | `0 0 * * 1-5`
`@weekends`            | `0 0 * * 6,7`

For example:

```csharp
using Enbrea.Cron;

var expression = CronExpression.Parse("@daily");

Console.WriteLine(expression.ToString()); // 0 0 * * *
```

`@minutely` runs every minute; `@weekdays` runs at midnight Monday through Friday; and `@weekends` runs at midnight on Saturday and Sunday. Macros are case-insensitive and expand to **five-field** expressions (with second zero). Their times are interpreted in the time zone of a `CronSchedule`.

The original macro name is not retained. `ToString()` returns the canonical expanded expression.

See [[Canonical Expressions and Time Slots]] for more information.

## Examples

The following expressions demonstrate common scheduling scenarios:

```text
* * * * *                  # Every minute
0 0 * * 1-5                # Midnight Monday through Friday (@weekdays)
0 0 * * 6,7                # Midnight Saturday and Sunday (@weekends)
*/15 * * * *               # Every 15 minutes
0 */2 * * *                # Every two hours
30 8 * * MON-FRI           # Monday to Friday at 08:30
0 9 1 * ?                  # First day of every month at 09:00
0 0 L * ?                  # Last day of every month at midnight
0 0 LW * ?                 # Last weekday of every month
0 0 ? * MON#2              # Second Monday of every month
0 */5 * * * *              # Every five minutes, at second zero
0 0 12 ? JAN MON#2 2028    # Second Monday in January 2028 at noon
```

All examples define local calendar recurrences without specifying a time zone.

To evaluate them against actual instants, create a `CronSchedule` with an explicit time zone:

```csharp
var schedule = CronSchedule.Parse("30 8 * * MON-FRI", "Europe/Berlin");
```

## Supported calendar years

Enbrea.Cron supports local calendar years from `1970` through `2199`.

The optional seventh field can restrict a recurrence to one or more years within this range:

```text
0 0 0 1 1 ? 2028          # January 1, 2028 at midnight
0 0 0 1 1 ? 2026-2030     # January 1 in each year from 2026 to 2030
0 0 0 1 1 ? 2026-2030/2   # January 1 in 2026, 2028, and 2030
```

Occurrence calculations do not produce results outside the supported local calendar year range.

## Scope and compatibility

Enbrea.Cron is designed for parsing and evaluating calendar-based recurrence rules.

Although its syntax includes features inspired by Unix cron and Quartz, it is not a complete implementation of either format.

In particular:

+ Cron expressions define recurrence rules, not executable commands.
+ A time zone is required to evaluate a recurrence against absolute instants.
+ Occurrence searches require explicit start and end boundaries.
+ The library does not execute jobs or manage background workers.

For details about time-zone interpretation and daylight-saving-time behavior, see [[Time Zones and Daylight Saving Time]].
