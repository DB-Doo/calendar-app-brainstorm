# Threaded Calendar App Design

## Summary

Build a personal threaded calendar app inspired by the prototype screenshot. The main view is a timeline where rows are threads or projects, columns are days, and cards can be linked with dependency arrows across time.

The first version is for one person, not teams. It should work as native app-store style apps on iOS and Android, plus a web version for computer use. The recommended stack is Flutter for the client, Supabase for the hosted backend, and Google Calendar API for calendar event sync.

## Goals

- Provide a threaded timeline calendar with project/category rows and day columns.
- Sync with Google Calendar and support creating, editing, and deleting real Google Calendar events.
- Work across iOS, Android, and web from one Flutter codebase.
- Keep personal app metadata, dependency lines, thread assignments, and sync state consistent across devices.
- Use a free/easy backend path for MVP development while keeping the design portable.

## Non-Goals For MVP

- Team sharing or multi-user collaboration.
- Apple Calendar or Outlook sync.
- Full recurring-series management.
- Notifications.
- AI scheduling.
- File attachments.
- Advanced project-board views.
- Installed desktop app. Flutter web is enough for computer use initially.

## Recommended Architecture

Use Flutter for iOS, Android, and web. Flutter gives one client codebase while still allowing native mobile builds for app-store style distribution.

Use hosted Supabase as the backend. Supabase stores app-only data such as threads, cards, dependency links, Google event mappings, sync cursors, preferences, and conflict records. Postgres is a strong fit because the app data is relational.

Use Google Calendar as the source of truth for actual calendar events. The app can create, edit, and delete Google Calendar events through a backend sync layer.

Use a small backend layer, implemented with Supabase Edge Functions or a similar server-side function boundary, for Google OAuth token handling and Google Calendar API writes. The Flutter client should not manage long-lived Google refresh tokens directly.

The user's laptop is useful for local development, but it should not be the production backend. Hosted Supabase avoids laptop sleep, network changes, HTTPS exposure, backups, and uptime problems.

## Main Screens

### Desktop And Web

The desktop/web view keeps the full prototype shape:

- Left sidebar lists threads, grouped by type or user preference.
- Timeline header shows days across the top.
- The current day is highlighted as a vertical band.
- Each row belongs to a thread.
- Cards sit on the day where the event/task/reminder belongs.
- Dependency links draw between related cards.
- Top toolbar includes navigation, today, search, zoom/view density, and create controls.

### Mobile

The phone layout uses a focused thread/day view rather than trying to squeeze the full desktop grid onto a small screen.

- Top bar shows the current date and create action.
- Thread chips let the user switch or filter visible threads.
- The main content is a vertical list of cards grouped by thread for the selected day.
- Dependency relationships are shown inline, using compact connectors and next-step context.
- Bottom navigation includes Timeline, Agenda, and Search.

The full timeline can later be added as a landscape/tablet view, but the MVP mobile experience should optimize for quick review and edits.

## Core Objects

### Thread

A colored row/category such as "Wheat export," "Cereal launch," "Reminders," or "Appointments." Threads group cards and provide the row structure in the timeline.

### Card

The visible item on the timeline. A card may represent a Google Calendar event, a task-like milestone, or a reminder. The MVP should keep cards unified rather than splitting events, tasks, and reminders into separate user-facing models.

### Dependency

A directional link from one card to another. Dependencies are rendered as arrows/lines in the timeline and compact relationship markers on mobile.

### GoogleEventMapping

The bridge between a local app card and the real Google Calendar event ID. This allows app-only metadata to live in Supabase while the event itself lives in Google Calendar.

### SyncState

Per-calendar sync cursor and status data. This lets the app incrementally sync with Google Calendar instead of fully reloading every event.

### ConflictRecord

A saved issue when Google Calendar and the app disagree. Examples include a deleted Google event, simultaneous edits, or a field changed on both sides.

## Sync And Data Flow

Sign-in starts with Google OAuth. After the user connects Google Calendar, the backend stores encrypted token material and records which calendars are enabled.

The initial sync pulls a bounded window, such as 90 days back and 180 days forward. It creates local card records for visible Google events and stores mappings to the Google event IDs.

When the user creates, edits, moves, or deletes a Google-backed card:

1. The Flutter client sends the intended change to the backend.
2. The backend writes the change to Google Calendar.
3. If Google accepts the write, Supabase is updated with the returned event ID, timestamps, and sync metadata.
4. The Flutter client refreshes from Supabase state.

Thread assignment, dependency lines, color/category metadata, card layout, and local notes live in Supabase because Google Calendar does not model those concepts naturally.

Recurring events should display in the timeline. MVP editing should support simple occurrence-level handling and defer full recurring-series editing until the basic flow is solid.

Each device should keep a local read cache so the app opens quickly and can show the last synced timeline while offline. Google-backed writes should queue visibly and retry when backend connectivity returns.

## Error Handling And Safety

Calendar writes should be conservative.

If Google Calendar accepts a change, Supabase updates immediately. If Google rejects the change, the app keeps the local card unchanged and shows a clear error.

If the app is offline, write actions become pending and are visibly marked on the card until they succeed or fail.

Deleting a Google-backed card requires confirmation because it deletes the real Google Calendar event. Deleting an app-only card removes the card and its dependency lines.

If a Google event changes outside the app, the app updates the local card automatically when safe. If both Google and the app changed the same field, the app creates a conflict record and marks the card so the user can choose between the Google version and app version.

OAuth failures should route the user through reconnecting Google. Sync failures should retry with backoff and keep the last good local cache visible.

## MVP Scope

The MVP includes:

- Google sign-in.
- Calendar selection.
- Initial Google Calendar sync.
- Week timeline view.
- Thread list and thread colors.
- Card create, edit, and delete.
- Drag-to-reschedule.
- Dependency lines between cards.
- Mobile focused-day view.
- Offline read cache.
- Visible sync, pending, conflict, and error states.

## Testing Strategy

Testing should cover:

- Unit tests for data model behavior and sync-state transitions.
- Backend tests for Google Calendar create, update, delete, sync, OAuth refresh, and failure handling with mocked Google API responses.
- Flutter widget tests for timeline layout, card edit/delete states, pending sync markers, conflict markers, mobile focused-day grouping, and dependency rendering.
- Manual device verification on Android, iOS simulator or device when available, and web.
- A small end-to-end path: sign in, sync, create event, move event, delete event, and verify the Google event mapping is updated correctly.

## Source Notes

Current official docs checked during design:

- Flutter supported platforms: https://docs.flutter.dev/reference/supported-platforms
- Flutter overview: https://flutter.dev/
- Google Calendar API events: https://developers.google.com/workspace/calendar/api/v3/reference/events
- Google Calendar create events guide: https://developers.google.com/workspace/calendar/api/guides/create-events
- Supabase pricing: https://supabase.com/pricing
- Firebase pricing: https://firebase.google.com/pricing
- Cloudflare D1 limits: https://developers.cloudflare.com/d1/platform/limits/

