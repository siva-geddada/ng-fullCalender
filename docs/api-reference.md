# API reference

### Inputs

| Input | Type | Default |
| --- | --- | --- |
| **Data** | | |
| `events` | `SchedulerEvent[]` | `[]` |
| `resources` | `SchedulerResource[]` | `[]` |
| `view` (two-way) | `SchedulerViewType` | `'month'` |
| `date` (two-way) | `Date` | today |
| `views` | `SchedulerViewType[]` | `['month','week','day','year','agenda']` |
| **Layout** | | |
| `height` | `number \| 'auto' \| 'parent' \| string` | — |
| `aspectRatio` | `number` (width ÷ height) | `1.2` |
| `autoHeight` | `boolean \| AutoHeightOptions` | `false` |
| `headerToolbar` | `false \| { left, center, right }` | `{ left: 'prev,next today', center: 'title', right: 'month,week,day' }` |
| `theme` | `'light' \| 'dark' \| 'auto'` | `'light'` |
| `ariaLabel` | `string` | `'Calendar'` |
| **Time & locale** | | |
| `locale` | `string` | browser |
| `timeFormat` | `{ format: '12h' \| '24h' \| 'auto' }` | `auto` |
| `firstDayOfWeek` | `0`–`6` | `0` |
| `slotDuration` | minutes (`5,10,15,20,30,60`) | `30` |
| `slotMinTime` / `slotMaxTime` | `'HH:mm'` | `'00:00'` / `'24:00'` |
| `snapDuration` | minutes | `slotDuration` |
| `scrollTime` | `'HH:mm'` | `'08:00'` |
| `daysOfWeek` | `number[]` | all |
| `numberOfDays` | `number` | — |
| `businessHours` | `boolean \| BusinessHoursConfig \| BusinessHoursConfig[]` | `false` (`true` = Mon–Fri 09:00–17:00) |
| `showBusinessHours` | `boolean` | `true` |
| `weekNumbers` / `weekNumbering` | `boolean` / `'auto' \| 'iso' \| 'us'` | `false` / `'iso'` |
| `nowIndicator` / `nowIndicatorInterval` | `boolean` / ms | `true` / `60000` |
| `minDate` / `maxDate` | `Date \| string \| null` | — |
| `navLinks` | `boolean` (day numbers open the day view) | `false` |
| **Interaction** | | |
| `editable` | `boolean` | `false` |
| `eventStartEditable` / `eventDurationEditable` | `boolean` | `true` / `true` |
| `selectable` | `boolean` | `true` |
| `readonly` / `disabled` | `boolean` | `false` / `false` |
| `dragMinDistance` | px | `5` |
| `eventAllow` / `selectAllow` | callbacks | — |
| **Month / agenda** | | |
| `maxEventsVisible` | `number` | `5` |
| `showMorePopover` | `boolean` | `true` |
| `agendaDays` | `number` | `30` |
| `showEmptyDays` | `boolean` | `false` |
| `noEventsMessage` | `string` | — |
| **Popovers** | | |
| `eventPopover` | `boolean` | `false` |
| `eventPopoverDelay` / `eventPopoverHideDelay` | ms | `300` / `100` |
| `eventPopoverPosition` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'right'` |
| **Timeline** | | |
| `timelineSlotDuration` | minutes | `60` |
| `timelineSnapDuration` | minutes | `timelineSlotDuration` |
| `timelineSlotWidth` | px | `112` |
| `timelineMinTime` / `timelineMaxTime` | `'HH:mm'` | `slotMinTime` / `slotMaxTime` |
| `resourceAreaWidth` | px (`number` or `string`) | `200` |
| `resourceRowHeight` | px | `48` |
| `resourceAreaHeaderContent` | `string` | `'Resources'` |
| **Text** | | |
| `text` | `Partial<SchedulerText>` | English |

### Outputs

| Output | Payload |
| --- | --- |
| `dateClick` | `{ date, dateStr, allDay, jsEvent, resource?, view }` |
| `dateSelect` | `{ start, end, startStr, endStr, allDay, jsEvent, resource?, view }` |
| `dateUnselect` | `{ view }` |
| `eventClick` / `eventDblclick` | `{ el, event, jsEvent, view }` |
| `eventMouseenter` / `eventMouseleave` | `{ el, event, jsEvent, view }` |
| `eventDragStart` / `eventDragStop` | `{ event, el?, jsEvent, view }` |
| `eventDrag` | `{ event, delta, jsEvent, view }` (while dragging) |
| `eventDrop` | `{ event, oldEvent, newStart, newEnd, newResource?, delta, revert, view }` |
| `eventResizeStart` | `{ event, el, jsEvent, view }` |
| `eventResize` | `{ event, startDelta, endDelta, jsEvent, view }` (while resizing) |
| `eventResizeStop` | `{ event, oldEvent, startDelta, endDelta, revert, view }` |
| `eventResourceChange` | `{ event, oldResource?, newResource?, view }` |
| `eventChange` | `{ event, oldEvent }` (after any drop, resize or `updateEvent`) |
| `eventAdd` / `eventRemove` | `event` / `{ event }` |
| `moreClick` | `{ date, events, jsEvent, resource?, sourceView, view }` |
| `datesChange` | `{ start, end }` (visible range) |
| `viewStateChange` | `{ dateRange, view }` |
| `viewChange` / `dateChange` | from the `[(view)]` / `[(date)]` bindings |

### Methods

Reach them with a template reference (`#s="ngxCalendar"`, or `#s` on the element) or `viewChild(NgxCalendar)`:

| Method | Returns | What it does |
| --- | --- | --- |
| `addEvent(event)` | `void` | Adds an event and emits `eventAdd` |
| `updateEvent(event)` | `void` | Replaces the event with the same `id` and emits `eventChange`. Pass the whole event, not only the changed fields |
| `removeEvent(id)` | `void` | Removes the event (the whole series if it repeats) and emits `eventRemove` |
| `getEvents()` | `SchedulerEvent[]` | The working copy, including drags and resizes |
| `getEventById(id)` | `SchedulerEvent \| undefined` | One event from the working copy |
| `getResources()` | `SchedulerResource[]` | All resources |
| `getResourceById(id)` | `SchedulerResource \| undefined` | One resource |
| `changeView(view)` | `void` | Switches view. Does nothing if the view isn't registered |
| `getView()` | `SchedulerViewType` | The view on screen |
| `gotoDate(date)` | `void` | Goes to a `Date` or date string, kept within `minDate` and `maxDate` |
| `getDate()` | `Date` | The current date |
| `getDateRange()` | `DateRange` | The visible `{ start, end }`; `end` is exclusive |
| `next()`, `prev()`, `today()` | `void` | Navigate, like the toolbar buttons |
| `select(start, end)` | `void` | Selects a range and emits `dateSelect`. It is all-day when both ends are midnight |
| `unselect()` | `void` | Clears the selection and emits `dateUnselect` |
| `clearSelection()` | `void` | Same as `unselect()`, and also closes any open popover |

`updateEvent()` and `removeEvent()` do nothing if no event has that `id`.

### Toolbar

`headerToolbar` sections accept `prev`, `next`, `today`, `title` and view names. A comma joins items into one group and a space separates groups. View names are shown as a dropdown. Use `<ngx-calendar-toolbar switcher="buttons" />` for a row of buttons instead. Set `[headerToolbar]="false"` to hide the toolbar.

```ts
headerToolbar = { left: 'prev,next today', center: 'title', right: 'month,week,day,year,agenda,timelineWeek' };
```

### Import paths

| Path | Contains |
| --- | --- |
| `ngx-calendar-kit` | All components, views, types and helper functions |
| `ngx-calendar-kit/views/all` | `provideSchedulerViews()` |
| `ngx-calendar-kit/views/month`, `week`, `day`, `year`, `agenda`, `timeline` | The provider and view definitions for one view type |
| `ngx-calendar-kit/context` | `injectSchedulerContext()`, `provideSchedulerView()` and the parts for custom views |
| `ngx-calendar-kit/module` | `SchedulerKitModule` for NgModule apps |
| `ngx-calendar-kit/styles` | The Sass `theme()` mixin and tokens |

### Components and directives

`CALENDAR_IMPORTS` includes everything in this table except the last two rows.

| Selector | Class | Purpose |
| --- | --- | --- |
| `<ngx-calendar>` | `NgxCalendar` | The calendar |
| `<ngx-calendar-toolbar>` | `NgxCalendarToolbar` | The toolbar. `switcher` is `'select'` (default) or `'buttons'` |
| `<ngx-calendar-body>` | `NgxCalendarBody` | The active view |
| `ng-template[ngxCalendarEvent]` | `NgxCalendarEventTemplate` | Custom event content |
| `ng-template[ngxCalendarDayHeader]` | `NgxCalendarDayHeaderTemplate` | Custom day headers |
| `ng-template[ngxCalendarAgendaDateHeader]` | `NgxCalendarAgendaDateHeaderTemplate` | Custom agenda date headers |
| `<ngx-calendar-event-content>` | `NgxCalendarEventContent` | Default event content, for custom views. Inputs: `occ`, `compact`, `showTime` |
| `[ngxCalendarEventPopover]` | `NgxCalendarEventPopoverTrigger` | Adds the event popover to an element in a custom view |

### More

- [Helper functions](helpers.md) for dates, recurrence and layout
- [Context API](customization.md#context) for custom toolbars and views
