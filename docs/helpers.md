# Helper functions

These are the functions the calendar uses itself. Import them from `ngx-calendar-kit` to work with dates and events in your own code. They are plain functions, so they don't need a calendar on the page.

**Dates.** These use local time and return a new `Date` without changing the one you pass in.

| Function | Returns |
| --- | --- |
| `toDate(value)` | A `Date`, or `null` if the value is empty or invalid. `YYYY-MM-DD` is read as local midnight |
| `addMinutes(date, n)` | The date `n` minutes later. Use a negative `n` to go back, here and below |
| `addDays(date, n)` | The date `n` days later at the same clock time, even across daylight saving changes |
| `addMonths(date, n)`, `addYears(date, n)` | The date `n` months or years later. Jan 31 plus one month gives the last day of February |
| `startOfDay(date)`, `startOfMonth(date)`, `startOfYear(date)` | Midnight at the start of that period |
| `startOfWeek(date, weekStartsOn)` | Midnight on the first day of the week. `0` is Sunday, `1` is Monday |
| `isSameDay(a, b)` | `true` if both fall on the same calendar day |
| `diffDays(a, b)` | Calendar days from `a` to `b`; negative if `b` is earlier |
| `isoWeek(date)` | ISO week number |
| `weekNumber(date, numbering, firstDayOfWeek)` | Week number using `'iso'`, `'us'` or `'auto'` |

**Events and recurrence**

| Function | Returns |
| --- | --- |
| `normalizeEvent(event)` | The event with parsed dates and defaults filled in, or `null` if the start is invalid or the end is before the start |
| `normalizeEvents(events)` | The same for a list, leaving out invalid events |
| `parseRRule(text)` | A `RecurrenceRule` object, or `null` if `FREQ` is missing or not supported |
| `expandOccurrences(normalizedEvents, range)` | Every occurrence that overlaps `{ start, end }`, sorted by start |
| `publicEvent(occurrence)` | What the outputs send: your original event, or an `ExpandedEvent` for one occurrence of a series |
| `toExpandedEvent(occurrence)` | Always an `ExpandedEvent` |

**Layout, for custom views**

| Function | Returns |
| --- | --- |
| `layoutDayColumn(occurrences, day, startHour, endHour)` | `TimedSegment[]`: `top`, `height`, `left` and `width` as percentages, with overlapping events side by side |
| `layoutSpans(occurrences, firstDay, days)` | `SpanSegment[]`: `startCol`, `span` and `lane` for all-day and multi-day bars |

## Examples

### List the occurrences in a week

```ts
import { addDays, expandOccurrences, normalizeEvents, startOfWeek, SchedulerEvent } from 'ngx-calendar-kit';

const events: SchedulerEvent[] = [
  { id: 1, title: 'Standup', start: '2026-11-02T09:30:00', duration: 15, rrule: 'FREQ=WEEKLY;BYDAY=MO,WE,FR' },
];

const start = startOfWeek(new Date(2026, 10, 11), 1); // Monday, Nov 9
const week = { start, end: addDays(start, 7) };

const occurrences = expandOccurrences(normalizeEvents(events), week);
occurrences.map((o) => o.start); // Nov 9, 11 and 13 at 09:30
```

### Remove one occurrence of a repeating event

`removeEvent()` removes the whole series. To skip a single date, add it to `exdate`. Pass this function the calendar and the `event` from `(eventClick)`:

```ts
import { ExpandedEvent, NgxCalendar, SchedulerEvent, toDate } from 'ngx-calendar-kit';

function removeOccurrence(calendar: NgxCalendar, event: SchedulerEvent | ExpandedEvent) {
  if (!('originalId' in event)) {
    calendar.removeEvent(event.id); // not a repeating event
    return;
  }
  const series = calendar.getEventById(event.originalId);
  if (!series) return;

  const skipped = typeof series.exdate === 'string' ? series.exdate.split(',') : (series.exdate ?? []);
  const exdate = [...skipped, event.start].map((d) => toDate(d)).filter((d) => d !== null);
  calendar.updateEvent({ ...series, exdate });
}
```

## See also

- [Calendar methods](api-reference.md#methods), such as `addEvent()` and `gotoDate()`
- [Custom toolbars and views](customization.md)
