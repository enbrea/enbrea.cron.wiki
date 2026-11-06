The `CronExpression` class represents an immutable recurrence rule without an associated time zone. It provides methods for parsing and validating cron expressions and inspecting their structure.

## Parsing an expression

Use `CronExpression.Parse()` to create a cron expression from a string:

```csharp
using Enbrea.Cron;

var expression = CronExpression.Parse("30 8 * * MON-FRI");
```

This expression represents a recurrence at 08:30 every Monday through Friday.

The parser validates the expression and throws an exception if the syntax is invalid.

## Parsing without exceptions

When processing user input or configuration values, use `CronExpression.TryParse()` to handle invalid expressions without throwing a syntax exception:

```csharp
if (CronExpression.TryParse("30 8 * * MON-FRI", out var expression))
{
    Console.WriteLine("Valid cron expression.");
}
else
{
    Console.WriteLine("Invalid cron expression.");
}
```

If parsing succeeds, the method returns `true` and provides the parsed expression. Otherwise, it returns `false`.

## Supported expression formats

Enbrea.Cron supports three different expression formats:

+ **5 fields** — minute, hour, day of month, month, and day of week.
+ **6 fields** — adds a seconds field at the beginning.
+ **7 fields** — adds a year field at the end.

For example:

```csharp
var daily = CronExpression.Parse("30 8 * * *");            // Every day at 08:30
var withSeconds = CronExpression.Parse("15 30 8 * * *");   // Every day at 08:30:15
var withYear = CronExpression.Parse("0 30 8 * * * 2028");  // Every day at 08:30 in 2028
```

The `HasSeconds` and `HasYear` properties indicate whether the corresponding fields were explicitly included:

```csharp
var expression = CronExpression.Parse("15 30 8 * * * 2028");

Console.WriteLine(expression.HasSeconds); // true
Console.WriteLine(expression.HasYear);    // true
```

Five-field expressions implicitly match second zero.

For supported values, operators, and special modifiers, see [[Cron Syntax]].

## Using macros

Enbrea.Cron supports predefined macros for common recurrence patterns:

```csharp
var minutely = CronExpression.Parse("@minutely");
var hourly = CronExpression.Parse("@hourly");
var daily = CronExpression.Parse("@daily");
var weekdays = CronExpression.Parse("@weekdays");
var weekends = CronExpression.Parse("@weekends");
var weekly = CronExpression.Parse("@weekly");
var monthly = CronExpression.Parse("@monthly");
var yearly = CronExpression.Parse("@yearly");
```

Macros are expanded into their equivalent five-field cron expressions during parsing. `@weekdays` means midnight Monday through Friday, and `@weekends` means midnight on Saturday and Sunday. All supported macros and their expansions are listed in [[Cron Syntax]].

For example:

```csharp
var expression = CronExpression.Parse("@daily");

Console.WriteLine(expression.ToString()); // 0 0 * * *
```

## Canonical representation

The `ToString()` method returns a normalized representation of the parsed expression. Equivalent syntax can therefore produce identical canonical strings.

For example, weekday names are converted to their numeric equivalents:

```csharp
var expression = CronExpression.Parse("30 8 * * MON-FRI");

Console.WriteLine(expression.ToString()); // 30 8 * * 1-5
```

The canonical representation is useful for logging, comparing normalized expression strings, and storing recurrence rules.

For more details, see [[Canonical Expressions and Time Slots]].

## Time-zone independence

A `CronExpression` defines a recurrence rule but does not specify a time zone. For example, `30 8 * * MON-FRI` describes 08:30 on weekdays without defining where that local time applies.

To evaluate the expression against actual instants, combine it with a `TimeZoneInfo` using `CronSchedule`:

```csharp
var expression = CronExpression.Parse("30 8 * * MON-FRI");
var timeZone = TimeZoneInfo.FindSystemTimeZoneById("Europe/Berlin");

var schedule = new CronSchedule(expression, timeZone);
```

The resulting schedule evaluates the expression in Berlin local time and accounts for daylight-saving-time transitions.

See [[Creating Schedules]] for details.
