# ngx-calendar-kit

An event scheduler (calendar) for **Angular 22+**, built with signals and styled with SCSS. It has month, week, day, year and agenda views, plus timelines at day, week, month and year scale. Every view shares the same event model, popovers, selection, and drag & resize behavior.

[Documentation](https://builds.siva-geddada.in/projects/ng-fullcalender/docs/) · [npm package](https://www.npmjs.com/package/ngx-calendar-kit) · [GitHub repository](https://github.com/siva-geddada/ng-fullCalender) · [Report an issue](https://github.com/siva-geddada/ng-fullCalender/issues)

![Month view](images/month.png)

| Event details | "+N more" list |
| --- | --- |
| ![Event popover](images/event-popover.png) | ![More popover](images/more-popover.png) |

## What you can build

| You want to | Use |
| --- | --- |
| Show a month, week, day, year or agenda calendar | `view` and `provideSchedulerViews()` |
| Plan people, rooms or machines in rows | A `timeline*` view with `resources` |
| Let users move and resize events | `[editable]="true"` with `(eventDrop)` and `(eventResizeStop)` |
| Undo a change your server rejects | `revert()` on the drop and resize payloads |
| Create an event from a dragged range | `(dateSelect)` and `addEvent()` |
| Repeat events, skip dates or add extra ones | `rrule`, `exdate` and `rdate` |
| Block some drops or selections | `eventAllow`, `selectAllow`, `minDate` and `maxDate` |
| Load only the events on screen | `(datesChange)`, which reports the visible range |
| Show event details on hover, focus or click | `[eventPopover]="true"` |
| Shade working hours or hide weekends | `businessHours` and `daysOfWeek` |
| Control the calendar from your own buttons | `next()`, `prev()`, `today()`, `gotoDate()` and `changeView()` |
| Design your own event, header, toolbar or view | Templates, `injectSchedulerContext()` and `provideSchedulerView()` |
| Match your brand or support dark mode | CSS variables, the SCSS `theme()` mixin and `theme` |
| Translate the interface | `locale`, `timeFormat`, `firstDayOfWeek` and `text` |
| Work with dates and repeating events in your own code | The exported helper functions |

## Features

**Month** (dense calendar planning)
- All-day bars that span days and show when they continue from or into another week
- Short summaries of timed events, with a dot, title and time
- Per-day overflow: as many event rows as fit the cell (capped by `maxEventsVisible`), then a "+N more" link that opens a popover
- Range selection, an optional week-number column, and custom day cells

**Week & Day** (timed schedules)
- Business-hours shading, a working-days filter (`daysOfWeek`) and a custom day count (`numberOfDays`)
- An all-day row above the time grid
- Overlapping events placed side by side
- A current-time line, drag & resize snapped to `snapDuration`, and horizontal scrolling on small screens

**Timeline** (horizontal time)
- Four scales: `timelineDay`, `timelineWeek`, `timelineMonth` and `timelineYear`
- Two-level sticky headers and fixed-width slots (`timelineSlotWidth`) with horizontal scrolling
- One row per resource; drag events between rows
- Business-hours and weekend shading, plus the current-time line

**Agenda & Year** (scanning the schedule)
- The agenda groups events by date, with a custom date-header template and optional empty days
- The year view shows twelve mini-months with event dots and today, selected, range and disabled states

**Everywhere**
- Recurring events, with exceptions created automatically when you drag one occurrence
- Event popovers on hover, focus or click
- Light, dark and automatic themes from CSS variables
- `Intl`-based localization, 12h/24h time, keyboard navigation and ARIA labels
- No runtime dependencies besides Angular

## Next steps

- [Install the package](installation.md)
- [Build your first calendar](quick-start.md)
- [Browse the API reference](api-reference.md)
- [Use the helper functions](helpers.md)
