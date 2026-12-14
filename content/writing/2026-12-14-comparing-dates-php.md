+++
path = "comparing-dates-php"
title = "Comparing Dates in PHP: DateTime, Time Zones, and Carbon"
description = "Compare PHP dates with operators and avoid common traps with object identity, strings, microseconds, time zones, and Carbon."
date = 2026-12-14

[taxonomies]
tags = ['PHP', 'dates', 'DateTime', 'Carbon']

[extra]
static_thumbnail = "/images/2026-12-14/1.webp"
subtitle = "Operators, time zones, microseconds, and Carbon"
+++

![cover photo](/images/2026-12-14/1.webp)

PHP compares two dates with the same operators you use for numbers:

```php
$now = new DateTimeImmutable();
$tomorrow = new DateTimeImmutable('tomorrow');

if ($now < $tomorrow) {
    echo 'Now is earlier than tomorrow!';
}
```

That covers most cases. The rest of this post is about the ones where the result isn't what you expect.

<div class="separator"></div>

## Comparison operators

`DateTime` and `DateTimeImmutable` objects support `<`, `<=`, `>`, `>=`, `==`, `!=` and `<=>`, so you can compare a
`DateTime` with a `DateTimeImmutable`. PHP compares the **moment in time**, not the text, so two dates in different
time zones can be equal:

```php
$madrid = new DateTimeImmutable('2024-03-01 10:00', new DateTimeZone('Europe/Madrid'));
$utc = new DateTimeImmutable('2024-03-01 09:00', new DateTimeZone('UTC'));

var_dump($madrid == $utc);  // bool(true): 10:00 in Madrid is 09:00 in UTC
var_dump($madrid <=> $utc); // int(0)
```

### `==`, not `===`

`===` checks whether both variables hold the **same object**. Two objects with the same date are still two objects:

```php
$a = new DateTimeImmutable('2024-03-01');
$b = new DateTimeImmutable('2024-03-01');

var_dump($a == $b);  // bool(true)
var_dump($a === $b); // bool(false)
```

### Sorting and ranges

Since `<=>` works, so do `sort()`, `usort()`, `min()` and `max()`:

```php
$dates = [
    new DateTimeImmutable('2024-03-05'),
    new DateTimeImmutable('2024-01-01'),
    new DateTimeImmutable('2024-02-10'),
];

sort($dates);                           // 2024-01-01, 2024-02-10, 2024-03-05
usort($dates, fn($a, $b) => $b <=> $a); // 2024-03-05, 2024-02-10, 2024-01-01

echo max($dates)->format('Y-m-d');      // 2024-03-05
```

To check whether a date falls inside a period, include the start and exclude the end:

```php
$start = new DateTimeImmutable('2024-03-01');
$end = new DateTimeImmutable('2024-04-01');
$date = new DateTimeImmutable('2024-03-31 23:59:59');

var_dump($start <= $date && $date < $end); // bool(true)
```

Ending the period with `$date <= new DateTimeImmutable('2024-03-31')` looks equivalent, but that date is midnight, so
anything later on March 31 falls outside.

<div class="separator"></div>

## Don't compare date strings

Strings in `Y-m-d` format happen to sort like dates, so `'2024-03-05' < '2024-03-10'` gives the right answer. Change
the format and the same comparison is wrong:

```php
var_dump('05/03/2024' < '10/02/2024'); // bool(true), but 5 March is after 10 February
var_dump('2024-3-5' < '2024-03-10');   // bool(false), but 5 March is before 10 March
```

PHP compares them character by character, so the first different character decides. Turn them into dates first with
`createFromFormat()`:

```php
$a = DateTimeImmutable::createFromFormat('d/m/Y', '05/03/2024');
$b = DateTimeImmutable::createFromFormat('d/m/Y', '10/02/2024');

var_dump($a > $b); // bool(true)
```

<div class="separator"></div>

## Microseconds

`new DateTimeImmutable()` includes the current microseconds. If a date is stored or sent without them, they are lost,
so it no longer compares equal to the original:

```php
$createdAt = (new DateTimeImmutable('2024-03-01 12:30:15'))->setTime(12, 30, 15, 100000);
$stored = $createdAt->format('Y-m-d H:i:s'); // keeps only the seconds
$loaded = new DateTimeImmutable($stored);    // microseconds are now 000000

var_dump($createdAt == $loaded); // bool(false)
var_dump($createdAt > $loaded);  // bool(true)
```

If the stored precision is seconds, compare at that precision. PHP 8.4 added `setMicrosecond()`; on older versions,
format both dates to seconds:

```php
var_dump($createdAt->setMicrosecond(0) == $loaded); // bool(true), PHP 8.4+

var_dump($createdAt->format('Y-m-d H:i:s') === $loaded->format('Y-m-d H:i:s')); // bool(true)
```

<div class="separator"></div>

## Same day, different time

`==` compares the exact moment, so 08:00 and 21:15 on the same day are different dates. To compare calendar days,
compare the date part, or move both dates to midnight:

```php
$morning = new DateTimeImmutable('2024-03-01 08:00');
$evening = new DateTimeImmutable('2024-03-01 21:15');

var_dump($morning == $evening);                                    // bool(false)
var_dump($morning->format('Y-m-d') === $evening->format('Y-m-d')); // bool(true)
var_dump($morning->setTime(0, 0) == $evening->setTime(0, 0));      // bool(true)
```

Which day a moment belongs to depends on the time zone. Half past midnight in Madrid is still the previous day in UTC:

```php
$madrid = new DateTimeImmutable('2024-03-02 00:30', new DateTimeZone('Europe/Madrid'));
$utc = $madrid->setTimezone(new DateTimeZone('UTC'));

var_dump($madrid == $utc);     // bool(true): same moment
echo $madrid->format('Y-m-d'); // 2024-03-02
echo $utc->format('Y-m-d');    // 2024-03-01
```

Before comparing days, convert both dates to the time zone that defines "the day" for your case, like the user's or the
shop's.

<div class="separator"></div>

## How far apart are two dates?

`diff()` returns a `DateInterval`. The total number of days is in `days`. The `d` property is only the days part of
"2 months and 4 days", and mixing them up is a common bug:

```php
$interval = (new DateTimeImmutable('2024-01-01'))->diff(new DateTimeImmutable('2024-03-05'));

echo $interval->days;                // 64
echo $interval->d;                   // 4
echo $interval->format('%R%a days'); // +64 days
```

`days` is always positive. `invert` is `1` when the argument is earlier than the date you called `diff()` on, and `%R`
prints that sign.

For checks like "older than 30 days", you don't need `diff()` at all. Move the reference date and compare:

```php
$createdAt = new DateTimeImmutable('2024-01-01');

if ($createdAt < new DateTimeImmutable('-30 days')) {
    echo 'Older than 30 days';
}
```

<div class="separator"></div>

## Carbon

[Carbon](https://carbon.nesbot.com/) extends `DateTime`, and `CarbonImmutable` extends `DateTimeImmutable`, so the
operators above work with Carbon too. Carbon also provides named comparison methods and helpers for common checks:

```php
use Carbon\CarbonImmutable;

$date = CarbonImmutable::parse('2024-03-01 21:15');

var_dump($date->lt('2024-03-05'));                    // bool(true)
var_dump($date->isSameDay('2024-03-01 08:00'));       // bool(true)
var_dump($date->between('2024-03-01', '2024-03-31')); // bool(true), both ends included
```

`between()` includes both ends by default, and `'2024-03-31'` means midnight, so `2024-03-31 10:00` is not between
those two dates. `isSameDay()` compares the calendar day shown in each date's time zone, so convert both dates to the
time zone that defines the day before using it.

Carbon 3 returns a float from `diffInDays()`, and the result is negative when the argument is earlier:

```php
$start = CarbonImmutable::parse('2024-03-01');
$end = CarbonImmutable::parse('2024-03-05');

var_dump($start->diffInDays($end));               // float(4)
var_dump($end->diffInDays($start));               // float(-4)
var_dump($end->diffInDays($start, true));         // float(4)
var_dump($start->diffInDays('2024-03-02 12:00')); // float(1.5)
```

This changes comparisons that assume a positive result. For a date 40 days in the future, `$date->diffInDays() > 30`
is false because the result is about `-40`.

Pass `true` as the second argument to get the absolute value, and cast to `int` if you need whole days:
`(int) $date->diffInDays($other, true)`.

<div class="separator"></div>

## Comparing with "now" in tests

Any comparison with the current time, like `$expiresAt < new DateTimeImmutable()`, gives a different result depending
on when the test runs. Ask for the current time instead of creating it. [PSR-20](https://www.php-fig.org/psr/psr-20/)
defines a `ClockInterface` with a single `now()` method:

```php
use Psr\Clock\ClockInterface;

final class Subscription
{
    public function __construct(private DateTimeImmutable $expiresAt) {}

    public function isExpired(ClockInterface $clock): bool
    {
        return $this->expiresAt <= $clock->now();
    }
}
```

In tests, pass a clock frozen at the moment you need, a [test double](/testing-with-test-doubles/) like Symfony's
`MockClock`:

```php
use Symfony\Component\Clock\MockClock;

$clock = new MockClock('2024-03-01 12:00');
$subscription = new Subscription(new DateTimeImmutable('2024-03-01 11:59'));

var_dump($subscription->isExpired($clock)); // bool(true)
```

With Carbon, `CarbonImmutable::setTestNow('2024-03-01 12:00')` does the same for `now()`, `isPast()` and relative
strings like `'tomorrow'`.

<div class="separator"></div>

## Summary

- Compare `DateTime` objects with `<`, `>` and `==`; validate parsed input and account for its precision.
- Use `==` for equal date values, not `===` for object identity or string comparisons.
- Pick a time zone before deciding whether two moments are on the same day.
- For "older than N days", compare with a moved date instead of measuring a `diff()`.
- On Carbon 3, the `diffIn*()` methods return signed floats.

<div class="separator"></div>

## References

- [DateTimeInterface::diff | PHP manual](https://www.php.net/manual/en/datetime.diff.php)
- [DateTimeImmutable::createFromFormat | PHP manual](https://www.php.net/manual/en/datetimeimmutable.createfromformat.php)
- [Comparison | Carbon docs](https://carbon.nesbot.com/guide/date-time-manipulation/comparison.html)
- [PSR-20: Clock | PHP-FIG](https://www.php-fig.org/psr/psr-20/)
