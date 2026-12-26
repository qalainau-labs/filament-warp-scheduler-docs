# Changelog

All notable changes to `qalainau/filament-warp-scheduler` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.29.0] - 2026-12-27

Run `php artisan migrate` after this update. The subscription links that people already use keep working, before and after the migration.

### Security

- The secret part of an iCal subscription link is no longer stored as plain text. The table `warp_scheduler_feeds` keeps a hash to find the address and a value encrypted with your `APP_KEY` to show it again, so a copy of the database alone does not open anyone's calendar. The new migration `update_warp_scheduler_feeds_hide_tokens` converts the saved addresses. Until you run it, everything works as before and new addresses are still stored as plain text.

### Changed

- `$feed->token` still returns the token, but `Feed::where('token', …)` no longer finds a link; look for `token_hash` with `hash('sha256', $token)`. The token is no longer part of `$feed->toArray()`.
- If you replace `APP_KEY` without keeping the old one in `APP_PREVIOUS_KEYS`, the next time a person opens the address they get a new one, and the old one stops working.
- To go back to an earlier version, roll this migration back first (`php artisan migrate:rollback`); it restores the addresses.

## [1.28.0] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- A signed-in user who could open the calendar file import could get the address of another file on the same storage disk. The field now takes only a file you upload.
- A line break in a name or title can no longer add lines of its own to the calendar files (.ics).
- Connecting an external calendar can be finished only by the person who started it, and within 30 minutes.
- The link that starts connecting an external calendar is now read only in its own format.
- On a shared browser, the pinned resources, hidden colors, collapsed lanes and tasks of one person are no longer shown to the next person.

### Changed

- If someone was connecting an external calendar during the update, they are asked to start again.
- Coming back from an external calendar with an incomplete link now shows the same message instead of an error page.
- Pinned resources (without `storePins`), hidden colors, collapsed lanes and tasks, and hidden empty rows remembered by the browser are reset once after this update.

## [1.27.1] - 2026-12-26

### Changed

- README: added direct links to the 5,000 people, dispatch board, Gantt chart and shift board demos, product page and comparison guide, added a "When to choose Warp Scheduler" section, and updated "Tested on" to reflect the current release test matrix and link to `warpui.com/how-we-test`.

## [1.27.0] - 2026-12-25

Run `php artisan filament:assets` after this update.

### Changed

- A reminder that could not be sent (for example while your mail server is down) is now sent again at the next run, until the event starts. Before, it was recorded as sent and was never sent again. The error is reported to your exception handler and the command goes on with the other reminders.
- When a reminder has several recipients and only some of them cannot be reached, the others get it and it is not sent again (so nobody gets it twice).
- New installations get shorter index names, so `migrate` no longer fails on MySQL when your connection uses a table prefix of up to eleven characters, such as `app_`. Existing tables are not changed.

### Fixed

- Saving a single date of a repeating event after a colleague changed it with “This event” or “This and following” no longer says “Someone else moved this event” when they only changed something like the title. It says someone else changed it; nothing is saved and the window stays open.
- Saving the edit window of an event no longer puts back the title, notes or other fields a colleague changed while you had it open: only what you changed is written. If you both changed the same field to different values, nothing is saved, a message says so and the window stays open.
- Dragging an event across a daylight saving change no longer shifts its start by one hour when you grab it on the other side of the change.

## [1.26.0] - 2026-12-25

### Changed

- `NoOverlap` now checks every day of a repeating event, not only the first or dragged day, when you create a series, turn an event into one, change its rule, or move or edit the whole series or “this and following”. If a later day is already booked, nothing is saved and the message names that day. A series that already overlaps can still be renamed, shortened or moved to free places. Up to 1,000 days from the start and 1,000 from today are checked, at most ten years ahead. If you want to save such a series anyway, use `NoOverlap::make()->warn()` or a `capacity()`.
- Undo and Redo of a change to a repeating event, and dragging its card to another resource's lane on the board, check every day in the same way. If a colleague has booked one of its later days in the meantime, nothing changes and the message names that day. A deleted series that already overlapped can still be brought back, as long as no other event has been added on top.
- Moving a whole daily series by a day or more is no longer refused because it overlaps its own other days.

### Fixed

- Saving an edit form that was opened before a colleague moved the event no longer puts the event back. A time or resource you did not change keeps the colleague’s value; if you both changed the time, or both changed the resource, nothing is saved and a message says so.
- Saving the form of one day of a series after that day, or the whole series, was moved or deleted by someone else no longer adds a second event on the old day.

## [1.25.1] - 2026-12-21

### Fixed

- In a panel with `->spa()`, leaving a page right after it opened no longer fills the browser console with errors such as “busy is not defined” and “monthLabel is not defined”. The slot picker loads the free days when the page opens; an answer that arrives after you have left a page is no longer applied to that page.

## [1.25.0] - 2026-12-17

### Added

- Optional MCP tools for reading events, finding free slots, and previewing or confirming event moves through `SchedulerTools`.

## [1.24.1] - 2026-12-11

### Fixed

- Pages written right to left (`dir="rtl"`) no longer get a 10,000px horizontal scrollbar. The hidden element used to measure tabular digits sat off screen to the left, which counts as scrollable width in RTL.

## [1.24.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Changed

- README: a new section, *Warp Scheduler or Warp Capacity?*, explains which plugin fits which job and links to Warp Capacity.

### Fixed

- German: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.23.0] - 2026-12-06

### Added

- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.22.0] - 2026-12-03

### Added

- When Warp Audit is installed, moving events (including dependent ones) is recorded as one named operation (`warp-scheduler.move`) instead of many separate changes.
- When Warp Audit is installed, changing recurring events is recorded as one named operation (`warp-scheduler.recurrence`) instead of many separate changes.

### Fixed

- Pinned rows (`pinnableResources()`): the band now ends with a stronger line and, once the board is scrolled, a soft shadow, so the top pixels of the rows passing under it no longer look like part of the band.
- Pinned rows: the dot at the top of the current-time line is drawn once, under the time header, instead of a second time at the bottom edge of the band.
- Pinned rows: "Pin to top" / "Unpin" in a row's right-click menu now looks like the rest of the Filament dropdown (icon, hover color, dark mode) and is separated from the `resourceActions()` items by a divider.

## [1.21.0] - 2026-12-03

### Added

Six new options for finding your way on a big board. Every one is off by default: a scheduler that does not call them renders the same HTML and payload as before, and behaves the same.

- **Saved views** (`savedViews()`, `shareableViews()`): a "Views" menu in the toolbar saves the view, zoom, filters, chosen date range, hidden legend colors and the "Only rows with events" switch under a name, and opens them again with one click. Views are per user, per page and per tenant; shared views can be opened by everyone on the same page in the same tenant, and only the owner can overwrite or delete them. Needs `php artisan migrate` (new table `warp_scheduler_views`); without the table the menu shows a notice.
- **Color legend** (`legend()`): labels under the toolbar say what each event color means. Clicking one hides the events of that color in the browser (remembered per page); `legend(..., toggleable: false)` only shows the labels.
- **Week numbers** (`weekNumbers()`): ISO 8601 week numbers such as "W49" in the timeline and Gantt headers, the week and day views, and the month views.
- **PNG export**: `exportable(['csv', 'xlsx', 'png'])` adds "Image (PNG)" to the export menu. The image is made in the browser from the current view and period, every row included. `exportable()` without arguments still offers CSV and XLSX only. Images from other sites are loaded again with CORS for the image; those whose site does not allow CORS are left out, with a notice.
- **Only rows with events** (`hideEmptyRowsToggle()`): a toolbar switch on the resource timeline hides the rows (and empty groups) without events in the shown period. The server reads only the resource keys, with the same filters, tenancy and recurring events (about 0.3 s for 5,000 people and 200,000 bookings).
- **Pinned rows** (`pinnableResources()`): right-click a row's heading and choose "Pin to top" to keep it in a band under the time header while the other rows scroll (up to 10 per user and page by default). Pins are saved per user, page and tenant in the new table `warp_scheduler_pins` (`php artisan migrate`), or in the browser when there is no signed-in user or no table.

## [1.20.1] - 2026-12-02

### Fixed

- **A timeline that opens on a day near the end of the month now shows that day**: with `initialDate()` and the month zoom (Gantt or resource timeline), the first view started at the 1st of the month, so a date late in the month (and its bars) was off screen to the right, and the timeline looked empty. When today is not in the shown month, the first view now scrolls so that `initialDate()` is visible. When today is in that month, it still scrolls to today.

## [1.20.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.19.5] - 2026-11-30

### Fixed

- **`whenIdle()` now waits for the work that starts a moment after you act**: right after you typed in the search field, `whenIdle()` resolved before the search had run (it waits 250 ms for you to stop typing), so a browser test could read no results. The same pause was not counted after a zoom or a move on a board with summary rows or utilization (300 ms before they are loaded again), or after a click on an event that can be renamed (250 ms before its window opens, in case of a double click). `whenIdle()` now waits for all of these, and for 150 ms after the last key press or click.

## [1.19.4] - 2026-11-30

### Fixed

- **A change you made is no longer shown as undone when the server is slow to answer**: on a busy server Livewire sometimes ends a call without its answer, or the connection drops after the server has saved. When that happened to moving, copying or resizing an event, placing an event from the unscheduled list or dropping one in from outside, Undo and Redo, saving drafts (`batchSave()`), renaming, reordering, moving an event back to the list, to the board or to another scheduler, and linking, unlinking or splitting Gantt tasks, the scheduler put the event back where it was without a word, even though the change had been saved (pressing again could make a second copy). It now shows a yellow "We couldn't confirm whether your change was saved" notice and reloads the events (and the unscheduled list and board), so you see what was really saved. The call is not sent twice.
- After Undo, or when the events were read again after someone else moved an event, an event that had moved back to a row higher up was still drawn but could no longer be found by its key: it could not be selected, dragged with the keyboard or opened from the search, and the next save of a neighbouring event could make it disappear from the screen until the page was reloaded. Reading events again now keeps every event findable.
- With Filament 5.12.1, pressing the button in an event's or resource row's edit, delete or custom action window after someone else had deleted that event or row closed the window without a word (or did nothing). It says "This event no longer exists." (or "This resource no longer exists.") again and closes the window, also when the form's fields are sent with the press.
- With Filament 5.12.1, on a page of your own resource whose model is the events' or resources' model (and that resource has create, edit or view pages), clicking an event, creating one in a free slot, or adding or editing a resource row did nothing. Filament gives such actions the URL of those pages, and 5.12.1 no longer opens actions with a URL in a window. The scheduler's windows now always open as windows.

## [1.19.3] - 2026-11-28

### Fixed

- **The timeline no longer stops when the server is slow to answer**: on a busy server Livewire sometimes ends a call without its answer. When that happened to the rows of a scheduler whose `resources()` depend on the visible period (after a row action, an event edit or changing the period), the scheduler stopped with "Cannot read properties of undefined". It now asks once more, and if there is still no answer it keeps the rows it shows.
- The time slot search and the slot picker no longer leave an error in the browser console when a call is cancelled (leaving the page, pressing twice); exports and the board refresh no longer do either on Livewire 4.4.2–4.4.4. Reads such as the free slot search and the slot picker's days and times are asked once more; moving a card is not sent twice and the board is read again instead.

## [1.19.2] - 2026-11-27

### Fixed

- Pressing the button in a resource row's edit, delete or custom action (`resourceActions()`) dialog after someone else had deleted that row (or moved it out of your tenant) did nothing and left the dialog open. The dialog now closes with "This resource no longer exists." and the row disappears from the table.

## [1.19.1] - 2026-11-27

If you put the scheduler on a resource page (a page that uses `InteractsWithRecord`), please update: these fixes keep the page's own record safe.

### Fixed

- Put on a resource page (`InteractsWithRecord`), editing or deleting an event or a resource row that someone else had just deleted, or one the page does not show, could change or delete the page's own record. Those actions now refuse to open, as on other pages.
- Put on a resource page, deleting an event or a resource row no longer sends you to the resource's list.
- Put on a resource page, the edit and delete dialogs named the page's record ("Delete Room") instead of the event or row. They now name it as on other pages ("Delete room booking").
- Pressing the button in an event's delete, edit or custom action dialog after someone else had deleted that event did nothing and left the dialog open. The dialog now closes with "This event no longer exists." and the events are loaded again.

## [1.19.0] - 2026-11-25

### Added

- **Describe a free slot through a shared AI gateway**: when your app binds an AI gateway to `warp.ai` (Warp SaaS does it for you, or write your own in about 20 lines), the sentence field of `freeSlotSearch()` uses it instead of calling Anthropic itself. The gateway picks the model and can count and limit each request per company, person and feature. Name the feature with the new `Scheduler::aiFeature('meeting_search')`. When the gateway says the feature can't be used now (for example, the monthly limit is reached), the sentence field and its button are greyed out with the gateway’s sentence under them; when it refuses a request, the user sees its sentence. Nothing changes for apps without a gateway: your own `ReadsSlotRequests` binding still comes first, and the Anthropic key still works with the same model. Requests through the gateway are not counted against the plugin's 10-per-minute limit (the gateway applies its own quota); your own reader and the Anthropic key keep that limit. See the README.

### Deprecated

- Calling Anthropic directly through `services.anthropic.key` and `ai.model` for slot requests. This keeps working in 1.x with the same default model and request body, and will be removed in 2.0. Bind `warp.ai` instead.

## [1.18.0] - 2026-11-23

### Added

- Gantt task splitting with `taskSplitting()`: right-click a bar and choose **Split here**, then drag each part; successors follow the last part and every change goes through the usual checks. Parts are stored in the new `warp_scheduler_task_segments` table (run `php artisan migrate`; without `taskSplitting()` the table is never read). Translated into all 10 languages.
- Gantt parent tasks: `parent()` on an event source nests subtasks under their parent, with collapsible rows, a summary bar and weighted progress. Dragging a parent moves all its subtasks with the usual checks, and with `rollUp` (default) the parent's dates follow its subtasks. Translated into all 10 languages.
- Gantt `startNoEarlierThan()` and `deadline()` on an event source, read from your model's columns or a closure: tasks can't start before their date (also when `dependencies()` moves them, including `pullForward` and `workingDays`), and tasks that end after their deadline get a red mark, with both dates in the tooltip and accessible text. Translated into all 10 languages.
- `SlotPicker` form field: pick a day and one of its free times (from the business hours, blocked time, existing events, buffers and conflict rules of a scheduler), filling the start, end and resource. Works in panel forms and in public booking pages, sends only times to the browser, and checks the choice again on the server when the form is submitted. Translated into all 10 languages.
- `recurringAcrossResources()` lets events shared by several resources (`resourcesRelationship()`) repeat: each occurrence is drawn on every resource, an occurrence can be moved on one row with the usual “this / following / all” choice, and every resource of every changed occurrence is checked against the conflict rules. Without it, nothing changes.
- `undoRedo()` adds Undo and Redo (buttons and Ctrl+Z / ⌘Z, Ctrl+Shift+Z) for drags, resizes, moves of several events, the unscheduled pool, renaming, board cards and deleting. The history is kept on the server and each undo goes through the same permission, tenancy, conflict-rule and save-callback checks as a normal change. Translated into all 10 languages.
- `RequiresSkills` conflict rule with `EventSource::requiredSkills()` and `Scheduler::resourceSkills()`: only resources with every required skill can take an event, checked on the server at every entry point, and the rows of the people who do not fit are dimmed while you drag. Translated into all 10 languages.
- `highlightAvailableTime()` paints, when a drag starts, where the event could be dropped on every loaded row (green where it fits, yellow where only a warning rule is broken).
- `summaryRow()` adds rows of totals under the resource timeline and the Gantt chart (for example the number of bookings or the revenue per day), counted on the server with your callback, with optional subtotals for each resource group (`groups: true`). Translated into all 10 languages.

### Fixed

- All-day events whose start and end use the same column (for example `->start('due_on')->end('due_on')->allDay()`, such as due dates) could no longer be moved in the month, week and timeline views when `resizable(false)` was set (since 1.17.0): dropping them on another day was taken as a resize and refused. They move again; stretching them to two days or more is still refused.
- `visibleHours()` with an end earlier than the start (for example `visibleHours('18:00', '06:00')` for night shifts) drew a single one-minute column and placed events wrongly. Each day now runs from the start time to the end time of the next morning, in the timeline (day and week zooms) and the week and day views, including dragging, resizing, fetching, business hours, the current-time line and daylight saving nights. Settings whose end is after the start are unchanged.
- Importing an `.ics` file ignored the conflict rules (`conflictRules()`): on a board that refuses overlaps, the imported events were added on top of the existing ones. Each event of the file is now checked like a drag or a form; the ones that break a rule are skipped and the others are imported. The notification says how many were imported, and lists the skipped events by name.
- In the Gantt chart, the linked events that moved along with a task (`dependencies()`, including `workingDays` and `pullForward`) ignored the conflict rules, so a successor could be pushed onto another event of its row. When any moved successor would break a rule, the whole change is now refused: nothing moves, and the notification names the event and the reason. This applies to dragging, the edit modal and creating a link.
- In Japanese, Chinese and Korean, the row of dates under the month in the timeline and Gantt chart was empty in the month view: the label (for example “16日 月”) did not fit the day column, and nothing was drawn instead. The day now falls back to a shorter form (“16日”, then “16”).
- A time marker and a time range that were close together drew their labels on top of each other. Labels that would overlap now go on the next line.

## [1.17.0] - 2026-11-21

### Added

- Optional working-day Gantt dependency scheduling for all-day tasks, including holidays, working-day durations and lag, and pulling successors earlier against all predecessor constraints.
- Reminders for each occurrence of recurring events, excluding deleted occurrences and sending moved occurrences at their new time.
- Optional preparation, cleanup and travel buffers on timed events, with timeline/day/week bands and buffer-aware overlap checks and free-slot search.
- Optional `poll()` refreshes visible events in the background, preserving the current view and pausing during edits, modals, pending drafts and hidden tabs.
- Gantt and resource-timeline milestones with draggable diamonds, right-side titles and centered dependency arrows; events with identical start and end timestamps now render as diamonds instead of thin bars, with `EventSource::milestone()` to override detection.
- `Scheduler::timeMarkers()` and `timeRanges()` add labeled, timezone-aware lines and translucent bands behind timeline, Gantt and day/week events, fetched for each displayed period.

## [1.16.0] - 2026-11-20

### Added

- **Badges in resource columns**: give a `resourceColumns()` column `badges` to show small colored badges in its cells instead of text, for example which materials of an order are ready. Each badge takes a label and an optional Filament color name or CSS color (with optional `background` and `border`). Color names adapt to dark mode and printing. Badges that do not fit the column are summed up as `+N`. Works in the timeline, Gantt and printouts, with `align` and `action`.
- **`persistFiltersInSession()`**: keeps the `filtersForm()` values in the session, per page, scheduler component and user, so they are still set after leaving the page and coming back.
- **`showResourceCount()`**: shows the number of listed rows next to the title, after filters and the period are applied. Translated into all 10 languages.

## [1.15.3] - 2026-11-20

### Fixed

- **Console error `warpScheduler is not defined`**: on pages where Livewire re-renders the component inside another Alpine component, the browser console could show `warpScheduler is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.15.2] - 2026-11-19

### Changed

- When every event source is `allDay(true)`, the working-hours shading (`businessHours()`, availability rows, the `useWarpDatePicker()` calendar) is drawn per day instead of per hour: only days without working time are shaded. Before, such a board showed thin white vertical strips on every working day. Boards with a timed source look the same as before. Nothing to configure.

### Fixed

- The preset buttons of `dateRangePresets()` now look pressed while the displayed period is that preset's range, and stop looking pressed once you change a date, extend the range or navigate.
- A day-only header (for example `zoomSettings()` with `headerRows` set to `[HeaderRow::Day]` on the week zoom) no longer cuts the label to "20日…" in a narrow column. It switches to a shorter form ("20日 金", then "20日") that fits, in all 10 languages.

## [1.15.1] - 2026-11-19

### Changed

- View and zoom tabs turn into selects when they do not fit the toolbar, and return when there is room.
- Board columns shrink to 10rem before scrolling horizontally, keeping more columns visible beside an open sidebar.
- Gantt rows no longer follow the start date: tasks stay in the order they were created in (or the `order()` you set), so a dragged task keeps its row instead of jumping above or below another task. After updating, tasks of a project that were created out of date order show in a different order; set `order()` to choose it.

### Fixed

- The conflict rules (`NoOverlap` and the others) now also apply to items dropped from outside the scheduler (`onExternalDrop()`), including drops onto an event, and to events moved in from another scheduler (`onAdopt()`). Before, a board that forbids double bookings accepted these drops on top of a booked time. A refused drop saves nothing and shows the reason.

## [1.15.0] - 2026-11-18

### Added

- Optional `align` (`start`, `center`, `end`) for `resourceColumns()` sets the alignment of a column's header and cells; the default stays `end`.

## [1.14.0] - 2026-11-18

### Added

- Optional `resourceColumns()` actions open a resource action directly from a timeline or Gantt cell, with resource-menu fallback for hidden or unauthorized actions.

## [1.13.0] - 2026-11-18

### Fixed

- Exact date ranges honor configured header rows, including zoom overrides, with daily widths and clipped, sticky month headings.

- Invalid browser-supplied periods return empty results instead of server errors or evaluating callbacks and queries with out-of-range dates.
- After an action (event or row actions, create, edit, delete) or a new payload from Livewire, the timeline and the Gantt keep the rows on screen and the scroll position (the row you were looking at stays in place) instead of clearing the rows and jumping back to the top while they reload. Responses from fetches started before the reload are ignored.

### Added

- Opt-in `headerDragScroll()` pans timeline and Gantt headers with mouse, pen or touch, with Escape cancellation, RTL support and validated date-range edge extension.

- `EventSource::order()` and `reorderUsing()`: ordered overlap lanes, vertical drag insertion and Alt+Up/Down reordering in resource timelines and Gantt, with scoped server validation and row-preserving refresh.

- `dateRangePicker()`, `dateRangePresets()` and `initialDateRange()`: inclusive date ranges in the timeline/Gantt, server-calculated presets and validated period-aware navigation. `dateRangeDayWidth()` sets a minimum daily width (56px by default) with horizontal scrolling and an initial position near today; `dateRangeExtendButtons()` extends either boundary with fetch-limit protection.
- `resizableResourceColumns()`: drag or keyboard-resize resource headings, with per-page/user browser persistence, reset and print support.
- `dayHeaderColor()` and `dayBackground()`: server-calculated daily colors, holiday-aware callbacks, layered row/day backgrounds (full opacity in light mode, 20% in dark mode) and print support.

- `keepResourceGroupOrder(bool|Closure)`: preserve first-seen resource group order at every nesting level.
- `resourceBackground(string|Closure|null)`: fill resource rows in the timeline and Gantt, with dark-mode blending and print support.
- `resourceColumns()` column `color`: record-aware CSS text colors alongside attribute or `state` values, also used in print.
- `EventSource::inclusiveEnd()` for all-day models storing the last included date, including single-column milestones and null end dates.
- `resourceActions(array|Closure)`: Filament actions on resource rows, with server-rendered menus and scoped model resolution.
- Range-aware `resources()` closures: named `$start` / `$end` receive immutable local bounds; navigation and filters reload rows before events, with validated persisted periods and stale response protection.

### Changed

- Restrict resource lookups and event-fetch authorization to requested keys while retaining tenant, filter and range scopes; preserve full-query membership for limited, offset, grouped and having queries.
- `RecurrenceRule::parse()` and `occurrencesBetween()` are now public API, and the README shows how to read the occurrences of a recurring event in your own code (your own reminders, reports and exports), skipping the deleted and moved ones. See "Reading the occurrences in your own code".

## [1.12.0] - 2026-11-15

### Added

- `SchedulerPage::canWrite()`: override it on your page to make the schedule look-only for some people (same as `readOnly()`, and write calls from the browser answer 403). See "Restricting pages per role" in the README.

## [1.11.1] - 2026-11-14

### Fixed

- Events assigned to several resources through a relationship (`resources()`) can be moved, copied and resized again in apps that use `Model::shouldBeStrict()` or `Model::preventAccessingMissingAttributes()`. The scheduler no longer reads a resource column that such events do not have.
- Accessibility: text that was too light to read now meets 4.5:1. The badges on board cards are darker in light mode and lighter in dark mode (the card color itself is kept for the background), the waiting-time warning is a darker orange, and grey counts, durations and the "No cards" text are lighter in dark mode.

## [1.11.0] - 2026-11-13

### Added

- Drag an event from the timeline onto the unscheduled pool to take it off the timeline (`warpSchedulerUnschedule`).
  The same rules as moving decide whether it may go back, `EventSource::unscheduleUsing()` is used when set, and
  repeating events are refused with a reason. On by default whenever the pool is shown, for event sources with
  `unscheduleUsing()` or with nullable start and end columns; `returnToPool(false)` turns it off. The browser dispatches `warp-scheduler:unscheduled`.
- `boardWidth('280px')` sets the width of the board beside the timeline (`BoardLayout::Beside`). Only CSS lengths are
  taken.
- README: "Testing drags, the pool and the board" with feature tests for `warpSchedulerSchedule`,
  `warpSchedulerUnschedule` and `warpSchedulerMoveCard`, and a note on unique columns copied by `replicate()` when one
  occurrence of a recurring event is changed.
- Board swimlanes: `swimlanes('owner_id')` splits the board into a lane per value of a column, or per resource when
  the column is the resource column, with an Unassigned lane. Dragging a card to another lane writes that column (for
  a card on the timeline with resource lanes, it moves the event to that resource and checks the conflict rules).
  Lanes fold and stay folded in the browser. `canMoveCard()` and `afterCardMoved()` also receive `$fromLane` and
  `$toLane`. Off by default.
- Allowed moves between board columns: `transitions(['ready' => ['booked'], ...])`. While a card is dragged, the
  columns it may not move to are dimmed, and the server refuses such moves, including a card dropped on the timeline
  when its column may not move to the `scheduled()` column. Off by default.
- Drafts: with `batchSave()`, dragged and resized events stay drafts with a dashed outline until **Save all** saves
  them in one transaction (through the same checks as `moveEvents()`) or **Undo all** puts them back. If someone else
  changed one of the events in the meantime, nothing is saved and their change is not overwritten. Occurrences of
  repeating events and Alt copies are still saved at once. Off by default.
- A second time scale: `secondaryTimezone('America/New_York')` adds a second column of hours to the week and day views
  and a row under the hours of the timeline. `resourceTimezone('timezone')` shades each resource's night in its own
  time zone. Both only change what is drawn; saved times are unchanged. Off by default.
- Finding a free slot: `freeSlotSearch()` adds a panel to search up to three free times by length, resources (all
  together or any one), dates, hours and weekdays, with the same rules as dragging, and opens the create form with
  the chosen time and resources. With an Anthropic API key, a sentence ("a free hour next week in the afternoon for
  Tanaka and room A") can be turned into the conditions by Claude; the sentence and the names of the resources on
  screen are sent to Anthropic, events are not. Off by default; `freeSlotSearch(ai: false)` hides the sentence field.

## [1.10.4] - 2026-11-12

### Changed

- Now requires Filament 5.9 or later (was 5.0). Parts of the plugin did not work on older 5.x versions, which were never tested. The tests now also run on the lowest supported versions before each release.

### Fixed

- Calendar sync: pulling a change for an event whose link has no last-synced time no longer fails with "Method Carbon\\CarbonImmutable::minValue does not exist".

## [1.10.3] - 2026-11-10

### Security

- An event color read from a record (`EventSource::color()`) can no longer add CSS to the cards of the unscheduled
  pool and the board. A color that is not a color name or a CSS color (for example one containing `;`) is ignored.
- The README now says that the `$data` of `onExternalDrop()` and the `$event` of `onAdopt()` come from the browser and
  must be checked like request input.

## [1.10.2] - 2026-11-10

### Fixed

- Days off are now shaded the same way in every view, following `workingDays()` (or the working days of the calendar
  with `useWarpDatePicker()`). The month, week and day views shaded only holidays, so Saturday and Sunday looked like
  working days, and the timeline always shaded Saturday and Sunday, even when Saturday was a working day.

## [1.10.1] - 2026-11-10

### Fixed

- The timeline, the Gantt chart and the other scrolling views no longer flicker without end when the board's height is
  not a whole number of pixels, which is common with display scaling such as 125% or 150% on Windows. The browser
  rounds the height up (896.6px to 897px), so the content came out a fraction of a pixel too tall, and the scrollbars
  appeared and disappeared on every frame from the first render. Clicking the zoom again or resizing the window
  stopped it. The board now uses the exact height, and content that is less than a pixel taller than the box no longer
  makes it scroll. 1.9.1 fixed the same flicker for whole-pixel heights only. If you added `scrollbar-gutter: stable`
  to `.fi-warp-sch-scroller` as a workaround, you can remove it.

## [1.10.0] - 2026-11-09

### Fixed

- The menu that asks which events of a repeating event to move now says what it asks ("This event repeats. Change
  which events?") and has a Cancel item. Closing it with Escape or a click outside still cancels the move.
- Long items of the right-click menu wrap onto a second line instead of being cut off with "…".
- A wide event that runs past the right edge of the timeline shows its badge (such as "Urgent") at the visible right
  edge. The badge used to be drawn at the end of the event, out of view.
- Gantt bars that start before the visible part of the chart show their title from the left edge of the chart
  ("Requirements" instead of "ments").
- Utilization counts an all-day event as the available time of its day, not 24 hours. A whole-day job for someone who
  works 08:00–18:00 used to show 240% for the day; it now shows 100%. Without working hours, a day is still 24 hours.

### Added

- `createResourceIcon()`: the icon of the toolbar button that adds a resource. It is a plus by default (it was a
  person with a plus, which looked like "add a person" on boards of rooms or vans). Use `Heroicon::UserPlus` to keep
  the old icon on a board of people.
- `EventSource::reducesAvailability()`: the time of these events (vacation, sick leave) is taken off the available
  time for utilization, so a day off no longer counts as a free working day. Without it nothing changes.

### Documentation

- `useWarpDatePicker()` (added in 1.9.2) needs Warp DatePicker, which is not released yet; the README says so.

## [1.9.2] - 2026-11-07

### Fixed

- Renaming an event in place (double-click on its title) no longer ends when the board is scrolled until the event is
  out of view. The input used to be hidden with `visibility: hidden`, which made the browser take the focus away, so
  the half-typed title was saved and the input closed. It now becomes transparent and keeps the focus, and shows
  again on the event when it is scrolled back; Enter saves and Escape cancels as before.

### Added

- `useWarpDatePicker()`: with Warp DatePicker installed, the board uses its calendar — public holidays and company days off named and shaded, working weekdays and weekly business hours, availability from the business hours of each day (none on days off, without breaks, shorter before holidays, in the calendar's time zone, per resource with a closure) and half days off as named blocked time. Rows of the availability table still come first.

## [1.9.1] - 2026-11-07

### Fixed

- A save callback that returns `false` is refused like a `ChangeRejected` without a message: the change is rolled back,
  the user sees "The change was not saved.", the event jumps back (or the form stays open) and no hooks run. This
  covers `moveUsing()`, `createUsing()`, `updateUsing()`, `deleteUsing()`, `unscheduleUsing()` and `onExternalDrop()`.
  Before, `false` from `moveUsing()` and the others was taken as success, so the board showed a change that was not
  saved. `createUsing()` returning `false` was an error.
- A new record that `moveUsing()` (a copy, an occurrence of a recurring event), `createUsing()` or `onExternalDrop()`
  returns without saving it is refused the same way, and anything the callback saved is rolled back. Before, a copy
  that was never saved appeared on the board until the next reload.
- The timeline, the Gantt chart and the other scrolling views no longer flicker without end when the content is only a
  few pixels taller than the box, with scrollbars that take up space (Windows, or "Always show scrollbars" on macOS).
  The scrollbars used to appear and disappear on every frame. The scrolling area is now always exactly as tall as the
  content. If you added `scrollbar-gutter: stable` to `.fi-warp-sch-scroller` as a workaround, you can remove it.

### Documentation

- `$start` and `$end` in `moveUsing()`, `onExternalDrop()` and `onAdopt()` are in the scheduler's time zone, and
  Eloquent saves them without converting: the `BookingService` example in "Saving through your own code" now converts
  them to `app.timezone` (saving them as they are put a booking 9 hours late on a Tokyo board in a UTC app).
- The times of `warpSchedulerFetch` and `warpSchedulerMove` in tests are Unix timestamps in milliseconds, written in
  the scheduler's time zone (the README and the Boost skill said "wall-clock times written as UTC milliseconds").
- The Boost guidelines and skill: returning `false` or an unsaved record, the time zone of `$start` and `$end`, and
  hiding records that `deleteUsing()` only marks as cancelled with `modifyQueryUsing()`.

## [1.9.0] - 2026-11-06

### Added

- `->height('auto')` makes the resource timeline and the Gantt view as high as their rows, with the utilization band
  right under the last row, so a board of four vans no longer leaves an empty box and the page scrolls instead of the
  board. `->height('auto', max: '80vh')` scrolls inside the box past the max. `height` also goes in `zoomSettings()`
  and `viewSettings()` (`'auto'`, pixels or a CSS length), for example `'auto'` for the day and `640` for the week.
  The other views keep the default height. See [Height of the board](README.md#height-of-the-board).

### Changed

- Stacked layout (`eventLayout: 'stacked'`): while dragging, the label names the day and the place the event goes
  to (`Tue, Nov 3 · 2nd`, translated in the 10 languages) instead of a time range, and sits just under the day's
  header instead of covering it. The timed layout still shows the times on the header. There is no setting for the
  old label; the time the event gets is still passed to `moveUsing()` as before.

## [1.8.0] - 2026-11-06

### Added

- Instructions for AI coding assistants (Claude Code, Cursor, Codex) through [Laravel Boost](https://laravel.com/docs/boost):
  a guideline that Boost adds to `CLAUDE.md` and `AGENTS.md`, and the `warp-scheduler-development` skill for building
  boards and testing them. Select `qalainau/filament-warp-scheduler` in `php artisan boost:install`, or add it to
  `"packages"` in `boost.json`. See [AI coding assistants (Laravel Boost)](README.md#ai-coding-assistants-laravel-boost).

- `php artisan warp:assign-tenant "App\Models\Team" 1` gives the iCal subscription links and connected calendars that
  have no tenant (saved before the app had tenancy) to one tenant. `--dry-run` only counts them. Rows that already have
  a tenant are not touched. The same command also covers the tables of the other Warp plugins in the app.
- `document.querySelector('.fi-warp-sch-stage').warpScheduler.eventRects({ resource, date })` returns the events drawn
  now with their key, record key, resource, title, subtitle, start and end (the wall-clock time in the scheduler's time
  zone, `'2026-11-02T09:00'`) and their box on the screen in viewport pixels, for browser tests and screen recordings.
  `await warpScheduler.whenIdle()` waits until nothing is loading, saving or waiting to be drawn.
- README: "Testing with tenancy" (another tenant's IDs are treated as "not there", not as an exception, and how to
  check what a tenant sees) and "Browser tests and screen readers".

### Changed

- The screen reader list of the events on screen now reads the subtitle, the date and time and the resource after the
  title (before, the time and resource were only in an `aria-label`, which many screen readers skip for list items).
  So `innerText` and Playwright's `getByText()` find them too. Each item also has `data-key`, `data-record-id`,
  `data-resource`, `data-start` and `data-end`.

## [1.7.1] - 2026-11-02

### Fixed

- The work week view is called 「週（平日）」 in Japanese and 「근무 주간」 in Korean, so it is clear it is a week of
  weekdays (it was 「稼働日」 and 「근무일」, "working days").

## [1.7.0] - 2026-11-01

### Added

- A stacked layout for the week and month zooms of the resource timeline:
  `zoomSettings([TimelineZoom::Week->value => ['eventLayout' => EventLayout::Stacked]])` (or `viewSettings()`, or
  `->eventLayout(EventLayout::Stacked)`) puts each day's events of a resource under each other, in time order, as
  full-width blocks of that day, so a week of busy routes fits on one screen and every block is readable. Rows grow
  to the busiest day. Dragging a block to another day, resource or place in the day gives it the start of the event
  that is at that place now (after the last one: when the last one ends; on an empty day: the same time of day), and
  dropping it back on its own place saves nothing. Drops from the side list and the pool work the same way. Without
  it, nothing changes.

### Fixed

- A Week (or Day) zoom with only day header rows (`headerRows([HeaderRow::Day])`, also in `zoomSettings()`) still
  drew a line every 30 minutes when the days were wide. Each day is now one cell.

### Changed

- `slotWidth` (in `slotWidth()`, `viewSettings()` and `zoomSettings()`) is now the width of the finest tick, as the
  README says: one `slotDuration` in the Day and Week zooms (30 minutes unless you change it), one day in the Month
  and Quarter zooms, one week in the Year zoom. Until now it was the width of the lowest header tick: a Week zoom
  with `slotWidth => 100` was 100px per 6 hours, a Day zoom 100px per hour. **If you set `slotWidth`, your timeline
  is now wider.** To keep the old width with 30-minute slots, divide the value by 12 for the Week zoom and by 2 for
  the Day zoom (with `slotDuration => 60`: by 6 and 1), by 7 for the Quarter zoom and by about 4.3 for the Year zoom.
  The Month zoom does not change. Without `slotWidth`, nothing changes.

## [1.6.0] - 2026-10-31

### Added

- `zoomSettings([TimelineZoom::Day->value => ['slotWidth' => 96, 'rowHeight' => 64], ...])` changes the slot width,
  time steps, drag rounding, row height and the other view settings per timeline zoom, on top of `viewSettings()`.
  Switching the zoom switches the settings. Without it, nothing changes.
- `rowHeight` in `viewSettings()` and `zoomSettings()`, for a row height per view or per zoom.
- `viewLabels([...])` and `zoomLabels([...])` rename the view and zoom tabs from PHP, with a text, a translation key or
  a closure, without publishing the language files. Views and zooms that are not listed keep their translated names.

## [1.5.0] - 2026-10-31

### Added

- `timelineZooms([TimelineZoom::Day, TimelineZoom::Week])` chooses which zooms the timeline offers. With one zoom, the
  zoom buttons are hidden. A zoom that is not in the list (the initial zoom, or one set from JavaScript) falls back to
  the first one.
- `EventSource::showTime(false)` leaves the time out of the event boxes, so a box shows only its title and subtitle.
  The tooltip, quick-info popup, drag label and list views still show the time.
- `timeFormat('HH:mm')` writes every time on the scheduler in one format (Carbon `isoFormat` tokens: `H`, `HH`, `h`,
  `hh`, `m`, `mm`, `A`, `a`): event boxes, the hour ticks of the timeline and time grids, tooltips, the quick-info
  popup, the drag label, the list views and the board cards. Without it, times follow the locale as before
  (`en_GB` writes "7:20", not "07:20").

## [1.4.0] - 2026-10-31

### Added

- Translations in German, French, Spanish, Italian, Brazilian Portuguese, Korean, and simplified and traditional
  Chinese, next to English and Japanese.

## [1.3.1] - 2026-10-25

### Fixed

- After publishing the migrations (`php artisan vendor:publish --tag=filament-warp-scheduler-migrations`, as the README
  says for editing them), `php artisan migrate` stopped with "table already exists": Warp Scheduler ran its own copy as
  well. A published migration now replaces the bundled one; migrations you have not published still run as before.
- Printing any other page of the app (Ctrl+P, or another plugin's print) gave blank pages, and every page printed in
  landscape. The scheduler's print styles are loaded on every page; they now hide the rest of the page only while the
  scheduler itself is printing, and the paper orientation is set only for the scheduler's own print.

## [1.3.0] - 2026-10-25

### Upgrading

- Run `php artisan migrate`. The new `update_warp_scheduler_keys_to_strings` migration changes the key columns of the
  package's tables (`owner_id`, `tenant_id`, `schedulable_id`, `predecessor_id`, `successor_id`, `override_id`,
  `resource_id`) from numbers to strings. Existing rows are kept. If you query these tables yourself on PostgreSQL,
  compare them with string keys (`(string) $model->getKey()`).
- If your event model already has a tenant relationship (for example `Booking::team()`) but older rows have an empty
  `team_id`, fill it before updating (see the README), or turn the new filter off with
  `EventSource::make(Booking::class)->scopeToTenant(false)`.

### Added

- Full support for Filament's multi-tenancy (`Panel::tenant()`), documented in the new "Tenancy" section of the README.
  Events are filtered by the event model's own tenant relationship when it has one, and `EventSource::scopeToTenant()`
  changes the relationship name or turns this off for one source.
- Events and resources created in the scheduler (the create modal, Alt-drag copies, `.ics` imports, events pulled from
  Google or Outlook, and the "+" button for resources) are attached to the current tenant.

### Fixed

- In a panel with tenancy, the unscheduled pool and the board listed the cards of every tenant, and their cards could be
  booked or moved from another tenant. They now only show the current tenant's records.
- A Gantt dependency of another tenant could be removed by its number.
- The create and edit modals accepted a resource of another tenant sent from the browser.
- Opening the delete modal of an event or a resource that is not shown (for example another tenant's, by sending its
  number) failed with a server error. The modal now stays closed.
- A resource that belongs to several tenants (for example a user in two teams) showed the events of every tenant, and a
  change in one tenant was pushed to the calendars connected in the other. Events are now filtered by their own tenant
  relationship, and changes only go to calendars connected in the same tenant.
- An iCal feed whose tenant was deleted listed the events of every tenant; it now returns 404. A feed whose user left
  the tenant returns 403, and a calendar connection in the same situation stops syncing.
- A queued sync job, or a feed served by a long-running worker such as Octane, could keep the tenant of the previous
  job or request.
- Teams, users, resources and events with UUID or ULID keys could not be saved on MySQL, MariaDB and PostgreSQL
  (subscription links, connected calendars, recurring events, Gantt dependencies and baselines, reminders, availability
  and blocked time), because the package's tables stored these keys in number columns. They are string columns now.

## [1.2.1] - 2026-10-20

### Added

- A dashboard widget that uses `InteractsWithPageFilters` fetches its events again when the page filters change, and
  closures such as `resources()` can take `array $pageFilters`.
- Changing the dates of a Gantt task in the edit modal moves its successors along, as dragging it does (unless
  `dependencies(reschedule: false)`).

### Fixed

- Events are found in the right range when the app time zone (`app.timezone`), Filament's time zone or the
  scheduler's `timezone()` is not UTC. With the app in a zone ahead of UTC, the last hours of the visible range (in
  the day view, the whole evening) were missing; with the scheduler showing another zone than the app, the conflict
  rules looked at the wrong hours, so the create and edit modals could double-book a resource. Utilization, day
  cells, exports, `.ics` downloads, baselines and blocked time use the same corrected range.
- A save that a model event stops (`saving`, `creating` or `updating` returning `false`) is reported as refused
  instead of as saved: the event goes back, the modal stays open, and no hooks run and nothing is sent to synced
  calendars. An Alt-drag copy the model refused no longer leaves an event without a record on the timeline.
- `ChangeRejected` thrown from `unscheduleUsing()` while moving a board card is shown as a notification instead of
  failing the request.
- Board cards show the new resource, time and title after an event was dragged, resized, moved with the keyboard,
  pasted, renamed, dropped from outside or moved to another scheduler.
- Moving a board card to another column fetches the timeline again, so colours, badges or locks that depend on the
  column are up to date.
- The resource day and resource week views show the new columns after a filter or a resource edit changed the
  resources, instead of the old ones until the window was resized. Settings that a filter changes (such as hidden days
  from a closure) apply at once, and the utilization row no longer shows the numbers of the previous groups while the
  new ones load.
- Tooltips without a `tooltip()` view show the new title and time after an event changed.
- An event moved twice quickly (two drags, or the arrow keys) goes back to its last saved place when the saves fail,
  instead of staying at the first, unsaved, place.
- Pasting cut events that fails no longer brings back an event deleted since it was cut, or puts it back where it was
  before it was moved.
- After an Alt-drag copy, the copy is selected, so the highlight and the arrow keys act on the same event. The same
  holds when an event shared by several resources is moved to another row.
- After the events are fetched again (an action, `warp-scheduler-refresh`), dependency arrows and blocked time that
  were removed elsewhere disappear.
- An `onExternalDrop()` callback that does not return the record it created no longer leaves the drop empty: the
  scheduler fetches the events again.
- The event menu and the quick info no longer open late, after the user scrolled, clicked elsewhere or changed the
  range while they loaded.
- The rename box stays on its event while the scheduler scrolls.
- When several selected events are moved together and one of them is refused, the hooks and synced calendars are no
  longer told about the moves that were rolled back.
- Day cells are fetched again after an action or `warp-scheduler-refresh`, and after a filter change.
- The migrations run on MySQL. Three indexes (on `warp_scheduler_dependencies`, `warp_scheduler_occurrence_exceptions`
  and `warp_scheduler_external_links`) had default names longer than MySQL's 64 characters, so the migration stopped
  with an error. If you published the migrations before and they failed on MySQL, publish them again.
- Searching events by title ignores upper and lower case on PostgreSQL too (it matched only the exact case there).
- Sending reminders no longer fails on PostgreSQL when it runs inside a database transaction and a reminder was
  already sent.

## [1.2.0] - 2026-10-20

### Added

- `createUsing()`, `updateUsing()` and `deleteUsing()` on an event source replace how records are created, changed
  and deleted, so every change can go through your own services. `updateUsing()` also covers renaming in place,
  moving cards on the board and taking records off the timeline; `createUsing()` also covers `.ics` imports.
- Throw `ChangeRejected` from a save callback, `onExternalDrop()` or `onAdopt()` to refuse a change: the database
  transaction is rolled back, the message is shown, the event goes back and a modal stays open.
- `moveUsing()` receives `$copy` and `$original` for Alt-drag copies and pasted events, and can return the record it
  created.
- `dependencies(reschedule: false)` keeps dependency arrows, linking and the critical path without moving successors,
  so dates can be calculated by your application.

### Fixed

- Tooltips show the new title and time after an event was renamed, moved or edited, instead of the ones loaded
  before the change.

### Changed

- Renaming in place, drops from outside and adoptions from another scheduler run in a database transaction, and
  deleting an event removes it from synced calendars only after the record was deleted.

## [1.1.3] - 2026-10-20

### Changed

- Support moves to https://warpui.com/support?plugin=scheduler: questions before and after buying, bug reports (also
  private ones) and an email when the fix is released. The README, the license agreement and the `support` links in
  `composer.json` point there, and `composer.json` links the public docs instead of the private repository.

## [1.1.2] - 2026-10-20

### Changed

- The license agreement adds a refund policy (section 5): a full refund within seven days of purchase for a defect
  that cannot be fixed or worked around.

## [1.1.1] - 2026-10-20

### Changed

- The license agreement no longer lists a Lifetime tier. The tiers are Single Project and Unlimited Projects, each with one year of updates.

## [1.1.0] - 2026-10-19

### Added

- A board (kanban) above or beside the timeline: `EventSource::stage()` names the stage column and `board()` lists
  the columns, as `BoardColumn`s or an enum. Cards move between columns, onto a resource to be scheduled, and back
  from the timeline to a column, which takes the record off the timeline. Columns can have a WIP limit
  (`limit()`), show only the nearest cards (`recent()`) and keep the schedule (`keepsSchedule()`); cards can show
  how long they have waited (`agingFrom()`). Users switch between the board above or beside the timeline, the board
  only and the timeline only. `canMoveCard()`, `afterCardMoved()`, `cardView()` and
  `EventSource::unscheduleUsing()` customise it, and the browser receives `warp-scheduler:card-moved`.
- `warp-scheduler-refresh` makes every scheduler on the page fetch its events again (and redraw its board).

## [1.0.6] - 2026-10-18

### Changed

- The commercial license agreement is now one text for every Warp plugin (the plugin you purchase is the "Software"); the terms are unchanged.
- The Excel export writes the sheet to a temporary file as it goes instead of building it in memory, so exporting many events needs much less memory.

## [1.0.5] - 2026-10-14

### Fixed

- Creating, editing or deleting an event no longer re-renders the whole page, which showed as the page refreshing
  once (on a page with many resources the response was several hundred kilobytes). Only the closed modal and the
  unscheduled pool are rendered again; the board fetches its events as before. Typing in an event's form while it is
  open renders only that modal, also when the last change is sent together with Save.
- While dragging on the timeline or the Gantt chart, the start and end times (and why a place is refused or flagged)
  are shown in the time header, over a band marking the event's time, instead of on the board, where they covered the
  rows around the drop target.
- Dragging an item from the unscheduled pool or the side list no longer shows the browser's picture of the item under
  the cursor, which covered the drop target. On the board the item is drawn where it would land, and its times are
  shown in the time header.
- A short event can be lengthened again. Events 18 pixels tall (or wide, on the timeline) or less had no resize
  edge, so an event shortened to 15 minutes could only be moved. The end edge now stays grabbable on any event; the
  start edge still needs room for moving.

## [1.0.4] - 2026-10-14

### Fixed

- Placing an event from the unscheduled pool, by dragging it or with the sparkles button, no longer re-renders the
  whole page and fetches every loaded event again, which showed as the page refreshing once. The placed event comes
  back in the response, and the item leaves the pool in the browser.
- After an action (create, edit, delete) or a change to a recurring series, the board keeps showing its events while
  they are fetched again instead of emptying until the response arrives.
- The start and end times shown while dragging no longer cover the dragged event when there is no room above it:
  they go below it, on a translucent background.

## [1.0.3] - 2026-10-14

### Fixed

- Event modals open from dashboard widgets. `SchedulerWidget` did not render the action modals, so clicking, creating,
  editing or deleting an event on a widget showed nothing. If you give a widget a view of your own, keep
  `<x-filament-actions::modals />` in it.
- After clicking an event and closing its quick info or menu with Escape, the arrow keys, Delete and Ctrl/Cmd+C act on
  the selected event again; focus now returns to the board.
- The Resource day view shows one day instead of the same week as Resource week.
- Pulling a locked or read-only event and letting go no longer opens its edit form.
- The list of events for screen readers and the browser's find is updated when an event is renamed or reassigned
  without moving.
- On phones, resource names are shown in the narrow resource column; the extra columns and the per-row utilization
  meter are left out there.

### Changed

- The phone layout (`mobileView()` and the narrow resource column) follows the screen width instead of the
  scheduler's width, as the README described, so a widget in half a desktop dashboard keeps its view. A scheduler
  narrower than 640px still shows its views in a select and hides the unscheduled pool.

## [1.0.2] - 2026-10-14

### Fixed

- The Excel export includes the two fills Excel reserves in the workbook's styles, and its temporary file is removed
  even when writing fails.
- On a slow first visit, when Filament's font finished loading after the scheduler was first drawn, text kept the
  fallback font's widths. The scheduler now measures again and redraws once the font has loaded.
- Avatars from SVG images without a width and height are drawn instead of left empty.

### Changed

- `composer.json` declares `ext-zip`, which the Excel export needs.

## [1.0.1] - 2026-10-13

### Fixed

- Dropping an element whose `data-warp-scheduler-draggable` is a number, a string or a JSON array no longer fails on the
  server; the value is passed to `onExternalDrop()` as `['value' => ...]`.
- The README no longer mentions `->recordAttributes()`, which Filament 5 tables do not have, and explains how to escape
  the JSON in `extraAttributes()`.

## [1.0.0] - 2026-10-13

### Added

- Canvas-rendered resource timeline for Filament 5 with day, week, month, quarter and year zoom, nested
  collapsible resource groups, vertical and horizontal virtualization and events loaded per block of resources.
- Resource day, week, day, month and list views and a Gantt chart, with a view switcher (`views()`).
- `SchedulerPage`, `SchedulerWidget` and the `InteractsWithScheduler` trait; `EventSource` for any number of
  event models; the `Schedulable` and `SchedulerResource` contracts.
- Drag and drop to move, copy (Alt) and resize events, range selection to create events, an unscheduled pool,
  Filament create, edit and delete actions, custom `eventActions()` in a context menu, keyboard editing and
  touch dragging. Changes are checked against read-only mode, locks and model policies on the server.
- Filters form, tenant scoping, display time zones with floating all-day dates, dark mode and SPA mode support.
- Recurring events (`recurring()`, `RecurrenceInput`) stored as RFC 5545 rules, expanded on the server, with
  this, following and all edit scopes.
- Business hours, availability and blocked time tables, capacity and conflict rules (`NoOverlap`,
  `WithinAvailability`, `NoBlockedTime`, `CustomRule`) that reject or warn, previewed while dragging.
- Utilization meters, group heatmaps and a histogram (`utilization()`).
- Work week, N-day, year, month agenda and multi-day resource views (grouped by resource or by date).
- Resource and event avatars (`resourceImage()`, `image()`), event variants (`variant()`), labelled blocked time,
  shift header rows (`shifts()`) and a side list to drag people onto slots or events (`sideList()`).
- A compact layout for narrow screens (`mobileView()`) and mirrored drawing for right-to-left languages (`rtl()`).
- Event hooks (`afterEventCreated()`, `afterEventMoved()`, `afterEventUpdated()`, `afterEventDeleted()`), browser
  `warp-scheduler:*` events, print orientation and date range (`printOptions()`) and monthly or yearly rules on the
  nth weekday, a day of the month or chosen months in `RecurrenceInput`.
- CSV and XLSX export (`exportable()`), .ics import (`icsImport()`), read-only events from a callback
  (`eventsUsing()`) and adding, editing and deleting resources on the board (`resourceSchema()`).
- Events assigned to several resources through a `belongsToMany` relationship (`resourcesRelationship()`) and
  reminders sent as database notifications (`reminders()`, `warp-scheduler:send-reminders`).
- Multi-select with Ctrl/Cmd + click and group dragging, copy, cut and paste, in-place renaming, event search,
  drops from any page element (`onExternalDrop()`), moving events between schedulers (`onAdopt()`) and booking
  unscheduled events into the first free slot.
- Event subtitles, icons and badges, server-rendered tooltips, a quick-info popup, resource descriptions, colors and
  extra columns, day cell content, holidays and loading placeholders.
- Slot duration, snap, slot width and height, scroll time, working and hidden days, visible hours (hidden time
  is squeezed out of the timeline), timeline header rows and per-view overrides (`viewSettings()`).
- Gantt dependencies with lag, critical path, baselines and progress; successors move along when a task is
  pushed later.
- iCal export and per-user subscription feeds (`icalFeed()`), printing and PDF.
- Two-way sync with Google Calendar and Microsoft Outlook (`calendarSync()`), with queued jobs, webhooks and
  the `warp-scheduler:sync-calendars` and `warp-scheduler:renew-calendar-watches` commands.
- English and Japanese translations, screen reader support and browser find for the events on screen.
