# Templates & custom parts

```html
<ngx-calendar [events]="events()">
  <!-- Event body (all views) -->
  <ng-template ngxCalendarEvent let-occ let-event="event" let-compact="compact">
    <strong>{{ event.title }}</strong>
  </ng-template>

  <!-- Day headers (week/day columns, month cells) -->
  <ng-template ngxCalendarDayHeader let-date let-today="today">{{ date | date: 'EEE d' }}</ng-template>

  <!-- Agenda date headers -->
  <ng-template ngxCalendarAgendaDateHeader let-date let-events="events">
    {{ date | date: 'fullDate' }} · {{ events.length }}
  </ng-template>
</ngx-calendar>
```

## Your own toolbar or view

### Context

`injectSchedulerContext()` (from `ngx-calendar-kit/context`) works in any component placed inside `<ngx-calendar>` and in custom views.

| Member | What it gives you |
| --- | --- |
| `view()`, `date()`, `range()`, `title()` | The current view, date, visible range and toolbar title |
| `occurrences()`, `resources()` | Events in the visible range with repeats expanded, and all resources |
| `selection()` | The selected range, or `null` |
| `views()`, `activeView()` | The available view definitions and the active one |
| `options()`, `text()` | The resolved settings and interface text |
| `setView(view)`, `setDate(date)` | Change the view or date |
| `next()`, `prev()`, `today()` | Navigate |
| `canNavigate(1 \| -1)` | `false` when `minDate` or `maxDate` blocks that direction |
| `label(key, count?)` | Interface text for a key |

#### A custom toolbar

```ts
import { Component } from '@angular/core';
import { injectSchedulerContext } from 'ngx-calendar-kit/context';

@Component({
  selector: 'app-calendar-toolbar',
  template: `
    <button type="button" [disabled]="!calendar.canNavigate(-1)" (click)="calendar.prev()">Back</button>
    <strong>{{ calendar.title() }}</strong>
    <button type="button" [disabled]="!calendar.canNavigate(1)" (click)="calendar.next()">Forward</button>
    <span>{{ calendar.occurrences().length }} events</span>
  `,
})
export class CalendarToolbar {
  protected readonly calendar = injectSchedulerContext();
}
```

Add `<ngx-calendar-body />` yourself when you replace the toolbar:

```html
<ngx-calendar [events]="events()">
  <app-calendar-toolbar />
  <ngx-calendar-body />
</ngx-calendar>
```

#### A custom view

```ts
import { Component } from '@angular/core';
import { DatePipe } from '@angular/common';
import { addDays, startOfDay } from 'ngx-calendar-kit';
import { SchedulerViewDefinition, injectSchedulerContext, provideSchedulerView } from 'ngx-calendar-kit/context';

@Component({
  selector: 'app-three-day-list',
  imports: [DatePipe],
  template: `
    @for (o of calendar.occurrences(); track o.key) {
      <p>{{ o.start | date: 'EEE HH:mm' }} {{ o.event.title }}</p>
    }
  `,
})
export class ThreeDayList {
  protected readonly calendar = injectSchedulerContext();
}

const THREE_DAYS: SchedulerViewDefinition = {
  type: 'threeDays',
  labelKey: 'threeDays',
  component: ThreeDayList,
  range: (date) => ({ start: startOfDay(date), end: addDays(startOfDay(date), 3) }),
  step: (date, direction) => addDays(date, 3 * direction),
  title: (range, _date, options) => range.start.toLocaleDateString(options.locale),
};

// Add this to your app's providers
export const threeDaysProvider = provideSchedulerView(THREE_DAYS);
```

To show it, set `view="threeDays"`. To offer it in the toolbar, add `threeDays` to both `views` and `headerToolbar`, and set its label with `[text]="{ threeDays: '3 days' }"`.
