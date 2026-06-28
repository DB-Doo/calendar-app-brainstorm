# Threaded Calendar MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first working personal threaded calendar app: Flutter native mobile plus web, sample-data timeline UI first, then Supabase-backed app data and Google Calendar create/edit/delete sync.

**Architecture:** Create a new Flutter app at `/home/dan/Projects/threaded-calendar` with small feature folders for domain models, timeline UI, local sample data, sync status UI, and backend integration. Supabase stores app metadata and a small server-side function boundary owns Google Calendar OAuth/token handling and event writes. The client accesses backend behavior through repository interfaces so local sample data, Supabase data, and Google sync can be tested independently.

**Tech Stack:** Flutter 3.44.0, Dart 3.12.0, Riverpod, GoRouter, Supabase, Supabase Edge Functions, Google Calendar API, Flutter widget tests, Deno tests for Edge Functions.

---

## Implementation Root

All implementation work happens in:

`/home/dan/Projects/threaded-calendar`

The planning/spec repo remains:

`/home/dan/Projects/calendar-app-brainstorm`

Before running any Flutter command in this environment, run:

```bash
export PATH="$HOME/development/flutter/bin:$PATH"
```

## File Structure

Create this structure in `/home/dan/Projects/threaded-calendar`:

- `lib/main.dart`: app bootstrap, providers, router, and theme entry.
- `lib/app/threaded_calendar_app.dart`: root `MaterialApp.router`.
- `lib/app/app_theme.dart`: color system, typography, compact control sizing.
- `lib/features/calendar/domain/thread.dart`: `CalendarThread` value object.
- `lib/features/calendar/domain/timeline_card.dart`: unified `TimelineCard` object for events, tasks, and reminders.
- `lib/features/calendar/domain/dependency_link.dart`: directional dependency between cards.
- `lib/features/calendar/domain/sync_status.dart`: pending, synced, failed, conflict state values.
- `lib/features/calendar/domain/calendar_models.dart`: barrel export for domain types.
- `lib/features/calendar/data/calendar_repository.dart`: repository interface for timeline data and write operations.
- `lib/features/calendar/data/sample_calendar_repository.dart`: deterministic sample data used before backend integration.
- `lib/features/calendar/data/supabase_calendar_repository.dart`: Supabase-backed implementation added after schema work.
- `lib/features/calendar/application/calendar_controller.dart`: Riverpod controller for visible week, card mutations, selected date/thread, and repository calls.
- `lib/features/calendar/presentation/calendar_home_screen.dart`: responsive screen that switches between desktop/web timeline and mobile focused day.
- `lib/features/calendar/presentation/timeline/week_timeline_view.dart`: desktop/web grid layout.
- `lib/features/calendar/presentation/timeline/thread_sidebar.dart`: thread list column.
- `lib/features/calendar/presentation/timeline/day_header.dart`: week header.
- `lib/features/calendar/presentation/timeline/timeline_card_view.dart`: card widget with sync/conflict markers.
- `lib/features/calendar/presentation/timeline/dependency_layer.dart`: custom painter for dependency arrows.
- `lib/features/calendar/presentation/mobile/focused_day_view.dart`: mobile day/thread grouped list.
- `lib/features/calendar/presentation/edit_card_sheet.dart`: create/edit card bottom sheet/dialog.
- `lib/features/calendar/presentation/delete_card_dialog.dart`: delete confirmation for Google-backed cards.
- `lib/features/calendar/presentation/sync_banner.dart`: visible sync/offline/conflict status.
- `supabase/migrations/0001_calendar_core.sql`: core Postgres schema and RLS.
- `supabase/functions/calendar-sync/index.ts`: Edge Function route handler.
- `supabase/functions/calendar-sync/google_calendar_client.ts`: Google Calendar API adapter.
- `supabase/functions/calendar-sync/token_store.ts`: token lookup/storage boundary.
- `supabase/functions/calendar-sync/types.ts`: function request/response types.
- `supabase/functions/calendar-sync/index_test.ts`: Deno tests with mocked Google API behavior.
- `test/features/calendar/domain/calendar_models_test.dart`: domain object tests.
- `test/features/calendar/data/sample_calendar_repository_test.dart`: sample repository tests.
- `test/features/calendar/application/calendar_controller_test.dart`: controller behavior tests.
- `test/features/calendar/presentation/week_timeline_view_test.dart`: desktop timeline widget tests.
- `test/features/calendar/presentation/focused_day_view_test.dart`: mobile view widget tests.
- `test/features/calendar/presentation/sync_error_states_test.dart`: pending/conflict/error UI tests.

---

### Task 1: Scaffold Flutter App And Baseline Tooling

**Files:**
- Create: `/home/dan/Projects/threaded-calendar`
- Create: `/home/dan/Projects/threaded-calendar/.gitignore`
- Create: `/home/dan/Projects/threaded-calendar/analysis_options.yaml`
- Modify: `/home/dan/Projects/threaded-calendar/pubspec.yaml`
- Modify: `/home/dan/Projects/threaded-calendar/test/widget_test.dart`

- [ ] **Step 1: Create the Flutter project**

```bash
cd /home/dan/Projects
export PATH="$HOME/development/flutter/bin:$PATH"
flutter create --org dev.dan --project-name threaded_calendar --platforms=android,ios,web threaded-calendar
cd /home/dan/Projects/threaded-calendar
git init
git branch -m main
```

Expected: Flutter creates `android/`, `ios/`, `lib/`, `test/`, `web/`, and `pubspec.yaml`.

- [ ] **Step 2: Add app dependencies**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter pub add flutter_riverpod go_router intl uuid supabase_flutter
flutter pub add --dev fake_async
```

Expected: `pubspec.yaml` and `pubspec.lock` include the listed dependencies.

- [ ] **Step 3: Replace the generated smoke test**

Write `test/widget_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('test harness is configured', () {
    expect(1 + 1, 2);
  });
}
```

- [ ] **Step 4: Run baseline checks**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter analyze
flutter test
```

Expected: both commands pass.

- [ ] **Step 5: Commit**

```bash
cd /home/dan/Projects/threaded-calendar
git add .
git commit -m "chore: scaffold threaded calendar app"
```

---

### Task 2: Add Domain Models

**Files:**
- Create: `lib/features/calendar/domain/thread.dart`
- Create: `lib/features/calendar/domain/timeline_card.dart`
- Create: `lib/features/calendar/domain/dependency_link.dart`
- Create: `lib/features/calendar/domain/sync_status.dart`
- Create: `lib/features/calendar/domain/calendar_models.dart`
- Create: `test/features/calendar/domain/calendar_models_test.dart`

- [ ] **Step 1: Write the model tests**

Create `test/features/calendar/domain/calendar_models_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:threaded_calendar/features/calendar/domain/calendar_models.dart';

void main() {
  test('card can be rescheduled without changing identity', () {
    final card = TimelineCard(
      id: 'card-1',
      threadId: 'thread-1',
      title: 'Supplier quote',
      start: DateTime.utc(2026, 5, 19, 14),
      end: DateTime.utc(2026, 5, 19, 15),
      kind: TimelineCardKind.event,
      syncStatus: const SyncStatus.synced(),
    );

    final moved = card.rescheduled(
      start: DateTime.utc(2026, 5, 20, 9),
      end: DateTime.utc(2026, 5, 20, 10),
    );

    expect(moved.id, 'card-1');
    expect(moved.start, DateTime.utc(2026, 5, 20, 9));
    expect(moved.end, DateTime.utc(2026, 5, 20, 10));
  });

  test('dependency links preserve direction', () {
    const link = DependencyLink(
      id: 'dep-1',
      sourceCardId: 'request',
      targetCardId: 'quote',
    );

    expect(link.sourceCardId, 'request');
    expect(link.targetCardId, 'quote');
  });

  test('google backed cards require delete confirmation', () {
    final card = TimelineCard(
      id: 'card-2',
      threadId: 'thread-1',
      title: 'Contract sent',
      start: DateTime.utc(2026, 5, 22, 9),
      end: DateTime.utc(2026, 5, 22, 10),
      kind: TimelineCardKind.event,
      googleEventId: 'google-event-123',
      syncStatus: const SyncStatus.synced(),
    );

    expect(card.requiresDeleteConfirmation, isTrue);
  });
}
```

- [ ] **Step 2: Run the failing model tests**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/domain/calendar_models_test.dart
```

Expected: fails because domain files do not exist.

- [ ] **Step 3: Implement `SyncStatus`**

Create `lib/features/calendar/domain/sync_status.dart`:

```dart
sealed class SyncStatus {
  const SyncStatus();

  const factory SyncStatus.synced() = SyncedStatus;
  const factory SyncStatus.pending(String operation) = PendingSyncStatus;
  const factory SyncStatus.failed(String message) = FailedSyncStatus;
  const factory SyncStatus.conflict(String message) = ConflictSyncStatus;

  bool get isPending => this is PendingSyncStatus;
  bool get isFailed => this is FailedSyncStatus;
  bool get isConflict => this is ConflictSyncStatus;
}

final class SyncedStatus extends SyncStatus {
  const SyncedStatus();
}

final class PendingSyncStatus extends SyncStatus {
  const PendingSyncStatus(this.operation);
  final String operation;
}

final class FailedSyncStatus extends SyncStatus {
  const FailedSyncStatus(this.message);
  final String message;
}

final class ConflictSyncStatus extends SyncStatus {
  const ConflictSyncStatus(this.message);
  final String message;
}
```

- [ ] **Step 4: Implement thread and dependency models**

Create `lib/features/calendar/domain/thread.dart`:

```dart
import 'package:flutter/material.dart';

final class CalendarThread {
  const CalendarThread({
    required this.id,
    required this.name,
    required this.group,
    required this.color,
  });

  final String id;
  final String name;
  final String group;
  final Color color;
}
```

Create `lib/features/calendar/domain/dependency_link.dart`:

```dart
final class DependencyLink {
  const DependencyLink({
    required this.id,
    required this.sourceCardId,
    required this.targetCardId,
  });

  final String id;
  final String sourceCardId;
  final String targetCardId;
}
```

- [ ] **Step 5: Implement timeline card model**

Create `lib/features/calendar/domain/timeline_card.dart`:

```dart
import 'sync_status.dart';

enum TimelineCardKind { event, task, reminder }

final class TimelineCard {
  const TimelineCard({
    required this.id,
    required this.threadId,
    required this.title,
    required this.start,
    required this.end,
    required this.kind,
    required this.syncStatus,
    this.notes,
    this.googleCalendarId,
    this.googleEventId,
  });

  final String id;
  final String threadId;
  final String title;
  final DateTime start;
  final DateTime end;
  final TimelineCardKind kind;
  final SyncStatus syncStatus;
  final String? notes;
  final String? googleCalendarId;
  final String? googleEventId;

  bool get isGoogleBacked => googleEventId != null;
  bool get requiresDeleteConfirmation => isGoogleBacked;

  TimelineCard copyWith({
    String? id,
    String? threadId,
    String? title,
    DateTime? start,
    DateTime? end,
    TimelineCardKind? kind,
    SyncStatus? syncStatus,
    String? notes,
    String? googleCalendarId,
    String? googleEventId,
  }) {
    return TimelineCard(
      id: id ?? this.id,
      threadId: threadId ?? this.threadId,
      title: title ?? this.title,
      start: start ?? this.start,
      end: end ?? this.end,
      kind: kind ?? this.kind,
      syncStatus: syncStatus ?? this.syncStatus,
      notes: notes ?? this.notes,
      googleCalendarId: googleCalendarId ?? this.googleCalendarId,
      googleEventId: googleEventId ?? this.googleEventId,
    );
  }

  TimelineCard rescheduled({
    required DateTime start,
    required DateTime end,
  }) {
    return copyWith(start: start, end: end);
  }
}
```

- [ ] **Step 6: Add barrel export**

Create `lib/features/calendar/domain/calendar_models.dart`:

```dart
export 'dependency_link.dart';
export 'sync_status.dart';
export 'thread.dart';
export 'timeline_card.dart';
```

- [ ] **Step 7: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/domain/calendar_models_test.dart
flutter analyze
git add lib/features/calendar/domain test/features/calendar/domain
git commit -m "feat: add calendar domain models"
```

Expected: tests and analysis pass.

---

### Task 3: Add Repository Contract And Sample Data

**Files:**
- Create: `lib/features/calendar/data/calendar_repository.dart`
- Create: `lib/features/calendar/data/sample_calendar_repository.dart`
- Create: `test/features/calendar/data/sample_calendar_repository_test.dart`

- [ ] **Step 1: Write repository tests**

Create `test/features/calendar/data/sample_calendar_repository_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:threaded_calendar/features/calendar/data/sample_calendar_repository.dart';

void main() {
  test('sample repository returns threads, cards, and dependencies', () async {
    final repository = SampleCalendarRepository();
    final snapshot = await repository.loadWeek(DateTime.utc(2026, 5, 22));

    expect(snapshot.threads.map((thread) => thread.name), contains('Wheat export'));
    expect(snapshot.cards.any((card) => card.title.contains('Supplier')), isTrue);
    expect(snapshot.dependencies, isNotEmpty);
  });

  test('reschedule updates a card in sample repository', () async {
    final repository = SampleCalendarRepository();
    final snapshot = await repository.loadWeek(DateTime.utc(2026, 5, 22));
    final card = snapshot.cards.first;

    final moved = await repository.rescheduleCard(
      cardId: card.id,
      start: DateTime.utc(2026, 5, 23, 9),
      end: DateTime.utc(2026, 5, 23, 10),
    );

    expect(moved.start, DateTime.utc(2026, 5, 23, 9));
  });
}
```

- [ ] **Step 2: Run the failing repository tests**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/data/sample_calendar_repository_test.dart
```

Expected: fails because repository files do not exist.

- [ ] **Step 3: Create repository contract**

Create `lib/features/calendar/data/calendar_repository.dart`:

```dart
import '../domain/calendar_models.dart';

final class CalendarSnapshot {
  const CalendarSnapshot({
    required this.visibleDate,
    required this.threads,
    required this.cards,
    required this.dependencies,
  });

  final DateTime visibleDate;
  final List<CalendarThread> threads;
  final List<TimelineCard> cards;
  final List<DependencyLink> dependencies;
}

abstract interface class CalendarRepository {
  Future<CalendarSnapshot> loadWeek(DateTime visibleDate);

  Future<TimelineCard> createCard(TimelineCard card);

  Future<TimelineCard> updateCard(TimelineCard card);

  Future<TimelineCard> rescheduleCard({
    required String cardId,
    required DateTime start,
    required DateTime end,
  });

  Future<void> deleteCard(String cardId);
}
```

- [ ] **Step 4: Create sample repository**

Create `lib/features/calendar/data/sample_calendar_repository.dart`:

```dart
import 'package:flutter/material.dart';

import '../domain/calendar_models.dart';
import 'calendar_repository.dart';

final class SampleCalendarRepository implements CalendarRepository {
  SampleCalendarRepository()
      : _threads = _buildThreads(),
        _cards = _buildCards(),
        _dependencies = _buildDependencies();

  final List<CalendarThread> _threads;
  final List<TimelineCard> _cards;
  final List<DependencyLink> _dependencies;

  @override
  Future<CalendarSnapshot> loadWeek(DateTime visibleDate) async {
    return CalendarSnapshot(
      visibleDate: visibleDate,
      threads: List.unmodifiable(_threads),
      cards: List.unmodifiable(_cards),
      dependencies: List.unmodifiable(_dependencies),
    );
  }

  @override
  Future<TimelineCard> createCard(TimelineCard card) async {
    _cards.add(card.copyWith(syncStatus: const SyncStatus.pending('create')));
    return card;
  }

  @override
  Future<TimelineCard> updateCard(TimelineCard card) async {
    final index = _cards.indexWhere((item) => item.id == card.id);
    if (index == -1) {
      throw StateError('Card not found: ${card.id}');
    }
    _cards[index] = card.copyWith(syncStatus: const SyncStatus.pending('update'));
    return _cards[index];
  }

  @override
  Future<TimelineCard> rescheduleCard({
    required String cardId,
    required DateTime start,
    required DateTime end,
  }) async {
    final index = _cards.indexWhere((item) => item.id == cardId);
    if (index == -1) {
      throw StateError('Card not found: $cardId');
    }
    _cards[index] = _cards[index].rescheduled(start: start, end: end);
    return _cards[index];
  }

  @override
  Future<void> deleteCard(String cardId) async {
    _cards.removeWhere((card) => card.id == cardId);
  }
}

List<CalendarThread> _buildThreads() {
  return const [
    CalendarThread(id: 'wheat', name: 'Wheat export', group: 'Company work', color: Color(0xFF7C3AED)),
    CalendarThread(id: 'cereal', name: 'Cereal launch', group: 'Company work', color: Color(0xFF0284C7)),
    CalendarThread(id: 'reminders', name: 'Reminders', group: 'Personal', color: Color(0xFFDB2777)),
    CalendarThread(id: 'appointments', name: 'Appointments', group: 'Personal', color: Color(0xFF10B981)),
  ];
}

List<TimelineCard> _buildCards() {
  return [
    TimelineCard(
      id: 'request',
      threadId: 'wheat',
      title: 'Received requirement',
      start: DateTime.utc(2026, 5, 18, 9),
      end: DateTime.utc(2026, 5, 18, 10),
      kind: TimelineCardKind.event,
      syncStatus: const SyncStatus.synced(),
      googleCalendarId: 'primary',
      googleEventId: 'google-request',
    ),
    TimelineCard(
      id: 'quote',
      threadId: 'wheat',
      title: 'Supplier quote',
      start: DateTime.utc(2026, 5, 19, 10),
      end: DateTime.utc(2026, 5, 19, 11),
      kind: TimelineCardKind.event,
      syncStatus: const SyncStatus.synced(),
      googleCalendarId: 'primary',
      googleEventId: 'google-quote',
    ),
    TimelineCard(
      id: 'contract',
      threadId: 'wheat',
      title: 'Contract received',
      start: DateTime.utc(2026, 5, 22, 9),
      end: DateTime.utc(2026, 5, 22, 10),
      kind: TimelineCardKind.event,
      syncStatus: const SyncStatus.synced(),
    ),
    TimelineCard(
      id: 'poster',
      threadId: 'cereal',
      title: 'Designer started poster',
      start: DateTime.utc(2026, 5, 20, 13),
      end: DateTime.utc(2026, 5, 20, 14),
      kind: TimelineCardKind.task,
      syncStatus: const SyncStatus.pending('update'),
    ),
    TimelineCard(
      id: 'draft',
      threadId: 'cereal',
      title: 'First draft received',
      start: DateTime.utc(2026, 5, 22, 14),
      end: DateTime.utc(2026, 5, 22, 15),
      kind: TimelineCardKind.task,
      syncStatus: const SyncStatus.conflict('Google event changed title'),
    ),
    TimelineCard(
      id: 'physio',
      threadId: 'appointments',
      title: '12:00 Physio',
      start: DateTime.utc(2026, 5, 22, 17),
      end: DateTime.utc(2026, 5, 22, 18),
      kind: TimelineCardKind.event,
      syncStatus: const SyncStatus.synced(),
    ),
  ];
}

List<DependencyLink> _buildDependencies() {
  return const [
    DependencyLink(id: 'request-to-quote', sourceCardId: 'request', targetCardId: 'quote'),
    DependencyLink(id: 'quote-to-contract', sourceCardId: 'quote', targetCardId: 'contract'),
    DependencyLink(id: 'poster-to-draft', sourceCardId: 'poster', targetCardId: 'draft'),
  ];
}
```

- [ ] **Step 5: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/data/sample_calendar_repository_test.dart
flutter analyze
git add lib/features/calendar/data test/features/calendar/data
git commit -m "feat: add sample calendar repository"
```

---

### Task 4: Add App Shell, Router, Theme, And Controller

**Files:**
- Create: `lib/app/app_theme.dart`
- Create: `lib/app/threaded_calendar_app.dart`
- Create: `lib/features/calendar/application/calendar_controller.dart`
- Modify: `lib/main.dart`
- Create: `test/features/calendar/application/calendar_controller_test.dart`

- [ ] **Step 1: Write controller tests**

Create `test/features/calendar/application/calendar_controller_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:threaded_calendar/features/calendar/application/calendar_controller.dart';
import 'package:threaded_calendar/features/calendar/data/sample_calendar_repository.dart';

void main() {
  test('controller loads sample timeline on build', () async {
    final controller = CalendarController(SampleCalendarRepository());
    final state = await controller.load(DateTime.utc(2026, 5, 22));

    expect(state.snapshot.cards, isNotEmpty);
    expect(state.visibleDate, DateTime.utc(2026, 5, 22));
  });

  test('controller can move a card', () async {
    final controller = CalendarController(SampleCalendarRepository());
    await controller.load(DateTime.utc(2026, 5, 22));

    await controller.rescheduleCard(
      cardId: 'quote',
      start: DateTime.utc(2026, 5, 21, 12),
      end: DateTime.utc(2026, 5, 21, 13),
    );

    final moved = controller.current.snapshot.cards.singleWhere((card) => card.id == 'quote');
    expect(moved.start, DateTime.utc(2026, 5, 21, 12));
  });
}
```

- [ ] **Step 2: Run the failing controller tests**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/application/calendar_controller_test.dart
```

Expected: fails because controller files do not exist.

- [ ] **Step 3: Implement controller**

Create `lib/features/calendar/application/calendar_controller.dart`:

```dart
import '../data/calendar_repository.dart';

final class CalendarState {
  const CalendarState({
    required this.visibleDate,
    required this.snapshot,
    this.isLoading = false,
    this.errorMessage,
  });

  final DateTime visibleDate;
  final CalendarSnapshot snapshot;
  final bool isLoading;
  final String? errorMessage;
}

final class CalendarController {
  CalendarController(this._repository);

  final CalendarRepository _repository;
  CalendarState? _state;

  CalendarState get current {
    final state = _state;
    if (state == null) {
      throw StateError('Calendar state has not been loaded');
    }
    return state;
  }

  Future<CalendarState> load(DateTime visibleDate) async {
    final snapshot = await _repository.loadWeek(visibleDate);
    _state = CalendarState(visibleDate: visibleDate, snapshot: snapshot);
    return current;
  }

  Future<void> rescheduleCard({
    required String cardId,
    required DateTime start,
    required DateTime end,
  }) async {
    await _repository.rescheduleCard(cardId: cardId, start: start, end: end);
    await load(current.visibleDate);
  }
}
```

- [ ] **Step 4: Add theme and app shell**

Create `lib/app/app_theme.dart`:

```dart
import 'package:flutter/material.dart';

final class AppTheme {
  const AppTheme._();

  static ThemeData light() {
    final colorScheme = ColorScheme.fromSeed(
      seedColor: const Color(0xFF2563EB),
      brightness: Brightness.light,
    );

    return ThemeData(
      useMaterial3: true,
      colorScheme: colorScheme,
      scaffoldBackgroundColor: const Color(0xFFF8FAFC),
      visualDensity: VisualDensity.standard,
      cardTheme: const CardThemeData(
        elevation: 0,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.all(Radius.circular(8)),
        ),
      ),
    );
  }
}
```

Create `lib/app/threaded_calendar_app.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

import '../features/calendar/presentation/calendar_home_screen.dart';
import 'app_theme.dart';

final class ThreadedCalendarApp extends StatelessWidget {
  ThreadedCalendarApp({super.key});

  late final GoRouter _router = GoRouter(
    routes: [
      GoRoute(
        path: '/',
        builder: (context, state) => const CalendarHomeScreen(),
      ),
    ],
  );

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'Threaded Calendar',
      theme: AppTheme.light(),
      routerConfig: _router,
      debugShowCheckedModeBanner: false,
    );
  }
}
```

Update `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import 'app/threaded_calendar_app.dart';

void main() {
  runApp(ProviderScope(child: ThreadedCalendarApp()));
}
```

- [ ] **Step 5: Add a temporary home screen stub**

Create `lib/features/calendar/presentation/calendar_home_screen.dart`:

```dart
import 'package:flutter/material.dart';

final class CalendarHomeScreen extends StatelessWidget {
  const CalendarHomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return const Scaffold(
      body: Center(child: Text('Threaded Calendar')),
    );
  }
}
```

- [ ] **Step 6: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/application/calendar_controller_test.dart
flutter test
flutter analyze
git add lib test/features/calendar/application
git commit -m "feat: add app shell and calendar controller"
```

---

### Task 5: Build Desktop Week Timeline UI

**Files:**
- Create: `lib/features/calendar/presentation/timeline/thread_sidebar.dart`
- Create: `lib/features/calendar/presentation/timeline/day_header.dart`
- Create: `lib/features/calendar/presentation/timeline/timeline_card_view.dart`
- Create: `lib/features/calendar/presentation/timeline/dependency_layer.dart`
- Create: `lib/features/calendar/presentation/timeline/week_timeline_view.dart`
- Modify: `lib/features/calendar/presentation/calendar_home_screen.dart`
- Create: `test/features/calendar/presentation/week_timeline_view_test.dart`

- [ ] **Step 1: Write desktop timeline widget test**

Create `test/features/calendar/presentation/week_timeline_view_test.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:threaded_calendar/features/calendar/data/sample_calendar_repository.dart';
import 'package:threaded_calendar/features/calendar/presentation/timeline/week_timeline_view.dart';

void main() {
  testWidgets('week timeline renders threads, days, cards, and sync markers', (tester) async {
    final snapshot = await SampleCalendarRepository().loadWeek(DateTime.utc(2026, 5, 22));

    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: SizedBox(
            width: 1200,
            height: 800,
            child: WeekTimelineView(snapshot: snapshot),
          ),
        ),
      ),
    );

    expect(find.text('Wheat export'), findsOneWidget);
    expect(find.text('FRI 22'), findsOneWidget);
    expect(find.text('Supplier quote'), findsOneWidget);
    expect(find.text('Pending'), findsOneWidget);
    expect(find.byType(CustomPaint), findsWidgets);
  });
}
```

- [ ] **Step 2: Run the failing widget test**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/presentation/week_timeline_view_test.dart
```

Expected: fails because timeline widgets do not exist.

- [ ] **Step 3: Implement thread sidebar**

Create `lib/features/calendar/presentation/timeline/thread_sidebar.dart`:

```dart
import 'package:flutter/material.dart';

import '../../domain/calendar_models.dart';

final class ThreadSidebar extends StatelessWidget {
  const ThreadSidebar({required this.threads, super.key});

  final List<CalendarThread> threads;

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 180,
      color: Colors.white,
      child: ListView.separated(
        padding: const EdgeInsets.all(16),
        itemCount: threads.length + 1,
        separatorBuilder: (_, __) => const SizedBox(height: 18),
        itemBuilder: (context, index) {
          if (index == 0) {
            return Text(
              'THREADS',
              style: Theme.of(context).textTheme.labelSmall?.copyWith(color: Colors.blueGrey),
            );
          }
          final thread = threads[index - 1];
          return DecoratedBox(
            decoration: BoxDecoration(
              border: Border(left: BorderSide(color: thread.color, width: 4)),
            ),
            child: Padding(
              padding: const EdgeInsets.only(left: 8),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(thread.name, style: const TextStyle(fontWeight: FontWeight.w700)),
                  Text(thread.group, style: const TextStyle(color: Colors.blueGrey, fontSize: 12)),
                ],
              ),
            ),
          );
        },
      ),
    );
  }
}
```

- [ ] **Step 4: Implement day header and card view**

Create `lib/features/calendar/presentation/timeline/day_header.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';

final class DayHeader extends StatelessWidget {
  const DayHeader({required this.days, required this.today, super.key});

  final List<DateTime> days;
  final DateTime today;

  @override
  Widget build(BuildContext context) {
    final labelFormat = DateFormat('EEE d');
    return Row(
      children: [
        for (final day in days)
          Expanded(
            child: Container(
              height: 56,
              alignment: Alignment.center,
              color: _sameDate(day, today) ? const Color(0xFFBFDBFE) : Colors.white,
              child: Text(labelFormat.format(day).toUpperCase()),
            ),
          ),
      ],
    );
  }

  bool _sameDate(DateTime a, DateTime b) {
    return a.year == b.year && a.month == b.month && a.day == b.day;
  }
}
```

Create `lib/features/calendar/presentation/timeline/timeline_card_view.dart`:

```dart
import 'package:flutter/material.dart';

import '../../domain/calendar_models.dart';

final class TimelineCardView extends StatelessWidget {
  const TimelineCardView({required this.card, required this.thread, super.key});

  final TimelineCard card;
  final CalendarThread thread;

  @override
  Widget build(BuildContext context) {
    return DecoratedBox(
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(8),
        boxShadow: const [BoxShadow(color: Color(0x220F172A), blurRadius: 12, offset: Offset(0, 6))],
        border: Border(left: BorderSide(color: thread.color, width: 4)),
      ),
      child: Padding(
        padding: const EdgeInsets.all(10),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(card.title, maxLines: 2, overflow: TextOverflow.ellipsis),
            if (card.syncStatus.isPending)
              const Padding(
                padding: EdgeInsets.only(top: 6),
                child: Text('Pending', style: TextStyle(fontSize: 11, color: Color(0xFFB45309))),
              ),
            if (card.syncStatus.isConflict)
              const Padding(
                padding: EdgeInsets.only(top: 6),
                child: Text('Conflict', style: TextStyle(fontSize: 11, color: Color(0xFFB91C1C))),
              ),
          ],
        ),
      ),
    );
  }
}
```

- [ ] **Step 5: Implement dependency painter and timeline layout**

Create `lib/features/calendar/presentation/timeline/dependency_layer.dart`:

```dart
import 'package:flutter/material.dart';

import '../../domain/calendar_models.dart';

final class DependencyLayer extends StatelessWidget {
  const DependencyLayer({
    required this.dependencies,
    required this.cardRects,
    super.key,
  });

  final List<DependencyLink> dependencies;
  final Map<String, Rect> cardRects;

  @override
  Widget build(BuildContext context) {
    return CustomPaint(
      painter: DependencyPainter(dependencies: dependencies, cardRects: cardRects),
      size: Size.infinite,
    );
  }
}

final class DependencyPainter extends CustomPainter {
  const DependencyPainter({required this.dependencies, required this.cardRects});

  final List<DependencyLink> dependencies;
  final Map<String, Rect> cardRects;

  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = const Color(0xFF94A3B8)
      ..strokeWidth = 2
      ..style = PaintingStyle.stroke;

    for (final dependency in dependencies) {
      final source = cardRects[dependency.sourceCardId];
      final target = cardRects[dependency.targetCardId];
      if (source == null || target == null) {
        continue;
      }
      final start = Offset(source.right, source.center.dy);
      final end = Offset(target.left, target.center.dy);
      final midpoint = (start.dx + end.dx) / 2;
      final path = Path()
        ..moveTo(start.dx, start.dy)
        ..cubicTo(midpoint, start.dy, midpoint, end.dy, end.dx, end.dy);
      canvas.drawPath(path, paint);
      canvas.drawCircle(end, 3, paint..style = PaintingStyle.fill);
      paint.style = PaintingStyle.stroke;
    }
  }

  @override
  bool shouldRepaint(covariant DependencyPainter oldDelegate) {
    return oldDelegate.dependencies != dependencies || oldDelegate.cardRects != cardRects;
  }
}
```

Create `lib/features/calendar/presentation/timeline/week_timeline_view.dart` with a fixed MVP geometry:

```dart
import 'package:flutter/material.dart';

import '../../data/calendar_repository.dart';
import '../../domain/calendar_models.dart';
import 'day_header.dart';
import 'dependency_layer.dart';
import 'thread_sidebar.dart';
import 'timeline_card_view.dart';

final class WeekTimelineView extends StatelessWidget {
  const WeekTimelineView({required this.snapshot, super.key});

  final CalendarSnapshot snapshot;

  static const double sidebarWidth = 180;
  static const double headerHeight = 56;
  static const double rowHeight = 128;
  static const double cardWidth = 132;
  static const double cardHeight = 72;

  @override
  Widget build(BuildContext context) {
    final days = _weekDays(snapshot.visibleDate);
    final cardRects = _cardRects(days);

    return Row(
      children: [
        ThreadSidebar(threads: snapshot.threads),
        Expanded(
          child: Column(
            children: [
              DayHeader(days: days, today: snapshot.visibleDate),
              Expanded(
                child: Stack(
                  children: [
                    _GridBackground(days: days, rowCount: snapshot.threads.length),
                    DependencyLayer(dependencies: snapshot.dependencies, cardRects: cardRects),
                    for (final card in snapshot.cards)
                      if (cardRects[card.id] case final rect?)
                        Positioned(
                          left: rect.left,
                          top: rect.top,
                          width: rect.width,
                          height: rect.height,
                          child: TimelineCardView(
                            card: card,
                            thread: snapshot.threads.firstWhere((thread) => thread.id == card.threadId),
                          ),
                        ),
                  ],
                ),
              ),
            ],
          ),
        ),
      ],
    );
  }

  Map<String, Rect> _cardRects(List<DateTime> days) {
    final result = <String, Rect>{};
    for (final card in snapshot.cards) {
      final threadIndex = snapshot.threads.indexWhere((thread) => thread.id == card.threadId);
      final dayIndex = days.indexWhere((day) => day.year == card.start.year && day.month == card.start.month && day.day == card.start.day);
      if (threadIndex == -1 || dayIndex == -1) {
        continue;
      }
      result[card.id] = Rect.fromLTWH(
        dayIndex * 150 + 18,
        threadIndex * rowHeight + 20,
        cardWidth,
        cardHeight,
      );
    }
    return result;
  }

  List<DateTime> _weekDays(DateTime date) {
    final start = DateTime.utc(date.year, date.month, date.day).subtract(Duration(days: date.weekday - 1));
    return [for (var i = 0; i < 7; i++) start.add(Duration(days: i))];
  }
}

final class _GridBackground extends StatelessWidget {
  const _GridBackground({required this.days, required this.rowCount});

  final List<DateTime> days;
  final int rowCount;

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        for (final day in days)
          Expanded(
            child: Container(
              decoration: BoxDecoration(
                color: day.weekday == DateTime.friday ? const Color(0xFFE0F2FE) : const Color(0xFFF8FAFC),
                border: const Border(right: BorderSide(color: Color(0xFFE2E8F0))),
              ),
              child: Column(
                children: [
                  for (var i = 0; i < rowCount; i++)
                    const SizedBox(
                      height: WeekTimelineView.rowHeight,
                      child: DecoratedBox(
                        decoration: BoxDecoration(border: Border(bottom: BorderSide(color: Color(0xFFE2E8F0)))),
                      ),
                    ),
                ],
              ),
            ),
          ),
      ],
    );
  }
}
```

- [ ] **Step 6: Replace home screen with sample timeline**

Update `lib/features/calendar/presentation/calendar_home_screen.dart`:

```dart
import 'package:flutter/material.dart';

import '../data/sample_calendar_repository.dart';
import 'timeline/week_timeline_view.dart';

final class CalendarHomeScreen extends StatelessWidget {
  const CalendarHomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return FutureBuilder(
      future: SampleCalendarRepository().loadWeek(DateTime.utc(2026, 5, 22)),
      builder: (context, snapshot) {
        if (!snapshot.hasData) {
          return const Scaffold(body: Center(child: CircularProgressIndicator()));
        }
        return Scaffold(
          appBar: AppBar(title: const Text('May 2026')),
          body: WeekTimelineView(snapshot: snapshot.requireData),
        );
      },
    );
  }
}
```

- [ ] **Step 7: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/presentation/week_timeline_view_test.dart
flutter test
flutter analyze
git add lib/features/calendar/presentation test/features/calendar/presentation
git commit -m "feat: render threaded week timeline"
```

---

### Task 6: Add Create, Edit, Delete, And Drag Reschedule UI

**Files:**
- Create: `lib/features/calendar/presentation/edit_card_sheet.dart`
- Create: `lib/features/calendar/presentation/delete_card_dialog.dart`
- Modify: `lib/features/calendar/presentation/timeline/timeline_card_view.dart`
- Modify: `lib/features/calendar/presentation/timeline/week_timeline_view.dart`
- Modify: `lib/features/calendar/application/calendar_controller.dart`
- Create: `test/features/calendar/presentation/card_mutations_test.dart`

- [ ] **Step 1: Write mutation widget tests**

Create `test/features/calendar/presentation/card_mutations_test.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:threaded_calendar/features/calendar/presentation/delete_card_dialog.dart';
import 'package:threaded_calendar/features/calendar/presentation/edit_card_sheet.dart';

void main() {
  testWidgets('edit sheet returns edited title', (tester) async {
    String? savedTitle;

    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: EditCardSheet(
            initialTitle: 'Old title',
            onSave: (title) => savedTitle = title,
          ),
        ),
      ),
    );

    await tester.enterText(find.byType(TextField), 'New title');
    await tester.tap(find.text('Save'));
    await tester.pumpAndSettle();

    expect(savedTitle, 'New title');
  });

  testWidgets('delete dialog requires explicit confirmation', (tester) async {
    var confirmed = false;

    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: DeleteCardDialog(
            title: 'Contract sent',
            isGoogleBacked: true,
            onConfirm: () => confirmed = true,
          ),
        ),
      ),
    );

    expect(find.text('Delete real Google Calendar event?'), findsOneWidget);
    await tester.tap(find.text('Delete'));
    await tester.pumpAndSettle();

    expect(confirmed, isTrue);
  });
}
```

- [ ] **Step 2: Run the failing mutation tests**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/presentation/card_mutations_test.dart
```

Expected: fails because the edit and delete widgets do not exist.

- [ ] **Step 3: Implement edit sheet**

Create `lib/features/calendar/presentation/edit_card_sheet.dart`:

```dart
import 'package:flutter/material.dart';

final class EditCardSheet extends StatefulWidget {
  const EditCardSheet({
    required this.initialTitle,
    required this.onSave,
    super.key,
  });

  final String initialTitle;
  final ValueChanged<String> onSave;

  @override
  State<EditCardSheet> createState() => _EditCardSheetState();
}

final class _EditCardSheetState extends State<EditCardSheet> {
  late final TextEditingController _controller = TextEditingController(text: widget.initialTitle);

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          TextField(
            controller: _controller,
            autofocus: true,
            decoration: const InputDecoration(labelText: 'Title'),
          ),
          const SizedBox(height: 12),
          FilledButton(
            onPressed: () => widget.onSave(_controller.text.trim()),
            child: const Text('Save'),
          ),
        ],
      ),
    );
  }
}
```

- [ ] **Step 4: Implement delete dialog**

Create `lib/features/calendar/presentation/delete_card_dialog.dart`:

```dart
import 'package:flutter/material.dart';

final class DeleteCardDialog extends StatelessWidget {
  const DeleteCardDialog({
    required this.title,
    required this.isGoogleBacked,
    required this.onConfirm,
    super.key,
  });

  final String title;
  final bool isGoogleBacked;
  final VoidCallback onConfirm;

  @override
  Widget build(BuildContext context) {
    return AlertDialog(
      title: Text(isGoogleBacked ? 'Delete real Google Calendar event?' : 'Delete card?'),
      content: Text(title),
      actions: [
        TextButton(
          onPressed: () => Navigator.of(context).maybePop(),
          child: const Text('Cancel'),
        ),
        FilledButton(
          onPressed: onConfirm,
          child: const Text('Delete'),
        ),
      ],
    );
  }
}
```

- [ ] **Step 5: Add card callbacks and drag target hooks**

Update `TimelineCardView` to accept callbacks:

```dart
final class TimelineCardView extends StatelessWidget {
  const TimelineCardView({
    required this.card,
    required this.thread,
    this.onTap,
    this.onDelete,
    super.key,
  });

  final TimelineCard card;
  final CalendarThread thread;
  final VoidCallback? onTap;
  final VoidCallback? onDelete;
```

Wrap the existing decorated card in `GestureDetector(onTap: onTap, child: ...)` and add an icon button in the card column:

```dart
Align(
  alignment: Alignment.centerRight,
  child: IconButton(
    tooltip: 'Delete',
    icon: const Icon(Icons.delete_outline, size: 16),
    onPressed: onDelete,
  ),
),
```

In `WeekTimelineView`, wrap each `TimelineCardView` in `Draggable<String>` and each day/thread cell in `DragTarget<String>`. On accept, call a new `onReschedule` callback with card ID and target date. The MVP can preserve the existing hour/minute while changing the day.

- [ ] **Step 6: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/presentation/card_mutations_test.dart
flutter test
flutter analyze
git add lib/features/calendar test/features/calendar/presentation/card_mutations_test.dart
git commit -m "feat: add card mutation controls"
```

---

### Task 7: Add Mobile Focused Day View

**Files:**
- Create: `lib/features/calendar/presentation/mobile/focused_day_view.dart`
- Modify: `lib/features/calendar/presentation/calendar_home_screen.dart`
- Create: `test/features/calendar/presentation/focused_day_view_test.dart`

- [ ] **Step 1: Write mobile view test**

Create `test/features/calendar/presentation/focused_day_view_test.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:threaded_calendar/features/calendar/data/sample_calendar_repository.dart';
import 'package:threaded_calendar/features/calendar/presentation/mobile/focused_day_view.dart';

void main() {
  testWidgets('focused day view groups cards by thread', (tester) async {
    final snapshot = await SampleCalendarRepository().loadWeek(DateTime.utc(2026, 5, 22));

    await tester.pumpWidget(
      MaterialApp(
        home: SizedBox(
          width: 390,
          height: 844,
          child: FocusedDayView(snapshot: snapshot, selectedDate: DateTime.utc(2026, 5, 22)),
        ),
      ),
    );

    expect(find.text('Wheat export'), findsOneWidget);
    expect(find.text('Cereal launch'), findsOneWidget);
    expect(find.text('First draft received'), findsOneWidget);
    expect(find.text('12:00 Physio'), findsOneWidget);
  });
}
```

- [ ] **Step 2: Run the failing mobile test**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/presentation/focused_day_view_test.dart
```

Expected: fails because `FocusedDayView` does not exist.

- [ ] **Step 3: Implement focused day view**

Create `lib/features/calendar/presentation/mobile/focused_day_view.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';

import '../../data/calendar_repository.dart';

final class FocusedDayView extends StatelessWidget {
  const FocusedDayView({
    required this.snapshot,
    required this.selectedDate,
    super.key,
  });

  final CalendarSnapshot snapshot;
  final DateTime selectedDate;

  @override
  Widget build(BuildContext context) {
    final cardsForDay = snapshot.cards.where((card) {
      return card.start.year == selectedDate.year &&
          card.start.month == selectedDate.month &&
          card.start.day == selectedDate.day;
    }).toList();

    return Scaffold(
      appBar: AppBar(title: Text(DateFormat('EEE, MMM d').format(selectedDate))),
      bottomNavigationBar: NavigationBar(
        selectedIndex: 0,
        destinations: const [
          NavigationDestination(icon: Icon(Icons.view_timeline_outlined), label: 'Timeline'),
          NavigationDestination(icon: Icon(Icons.view_agenda_outlined), label: 'Agenda'),
          NavigationDestination(icon: Icon(Icons.search), label: 'Search'),
        ],
      ),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          Wrap(
            spacing: 8,
            children: [
              for (final thread in snapshot.threads)
                Chip(
                  label: Text(thread.name),
                  side: BorderSide(color: thread.color),
                ),
            ],
          ),
          const SizedBox(height: 16),
          for (final thread in snapshot.threads) ...[
            if (cardsForDay.any((card) => card.threadId == thread.id))
              Padding(
                padding: const EdgeInsets.only(top: 14, bottom: 8),
                child: Text(thread.name, style: TextStyle(fontWeight: FontWeight.w700, color: thread.color)),
              ),
            for (final card in cardsForDay.where((card) => card.threadId == thread.id))
              Card(
                child: ListTile(
                  title: Text(card.title),
                  subtitle: Text(DateFormat.jm().format(card.start.toLocal())),
                  leading: Container(width: 4, height: 36, color: thread.color),
                ),
              ),
          ],
        ],
      ),
    );
  }
}
```

- [ ] **Step 4: Switch responsively in home screen**

Update `calendar_home_screen.dart` so widths below `700` use `FocusedDayView` and wider screens use `WeekTimelineView`.

```dart
body: LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth < 700) {
      return FocusedDayView(
        snapshot: snapshot.requireData,
        selectedDate: DateTime.utc(2026, 5, 22),
      );
    }
    return WeekTimelineView(snapshot: snapshot.requireData);
  },
),
```

- [ ] **Step 5: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/presentation/focused_day_view_test.dart
flutter test
flutter analyze
git add lib/features/calendar/presentation test/features/calendar/presentation/focused_day_view_test.dart
git commit -m "feat: add mobile focused day view"
```

---

### Task 8: Add Sync Banner And Error State UI

**Files:**
- Create: `lib/features/calendar/presentation/sync_banner.dart`
- Modify: `lib/features/calendar/presentation/calendar_home_screen.dart`
- Create: `test/features/calendar/presentation/sync_error_states_test.dart`

- [ ] **Step 1: Write sync UI tests**

Create `test/features/calendar/presentation/sync_error_states_test.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:threaded_calendar/features/calendar/presentation/sync_banner.dart';

void main() {
  testWidgets('sync banner shows pending writes', (tester) async {
    await tester.pumpWidget(const MaterialApp(home: SyncBanner(pendingCount: 2, conflictCount: 0, errorMessage: null)));
    expect(find.text('2 pending changes'), findsOneWidget);
  });

  testWidgets('sync banner shows conflict count', (tester) async {
    await tester.pumpWidget(const MaterialApp(home: SyncBanner(pendingCount: 0, conflictCount: 1, errorMessage: null)));
    expect(find.text('1 conflict needs review'), findsOneWidget);
  });

  testWidgets('sync banner shows error message', (tester) async {
    await tester.pumpWidget(const MaterialApp(home: SyncBanner(pendingCount: 0, conflictCount: 0, errorMessage: 'Reconnect Google')));
    expect(find.text('Reconnect Google'), findsOneWidget);
  });
}
```

- [ ] **Step 2: Run the failing sync UI tests**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/presentation/sync_error_states_test.dart
```

Expected: fails because `SyncBanner` does not exist.

- [ ] **Step 3: Implement sync banner**

Create `lib/features/calendar/presentation/sync_banner.dart`:

```dart
import 'package:flutter/material.dart';

final class SyncBanner extends StatelessWidget {
  const SyncBanner({
    required this.pendingCount,
    required this.conflictCount,
    required this.errorMessage,
    super.key,
  });

  final int pendingCount;
  final int conflictCount;
  final String? errorMessage;

  @override
  Widget build(BuildContext context) {
    final message = errorMessage ??
        (conflictCount > 0
            ? '$conflictCount conflict ${conflictCount == 1 ? 'needs' : 'need'} review'
            : pendingCount > 0
                ? '$pendingCount pending ${pendingCount == 1 ? 'change' : 'changes'}'
                : 'All changes synced');

    final color = errorMessage != null || conflictCount > 0
        ? const Color(0xFFFEE2E2)
        : pendingCount > 0
            ? const Color(0xFFFEF3C7)
            : const Color(0xFFDCFCE7);

    return Material(
      child: Container(
        width: double.infinity,
        color: color,
        padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
        child: Text(message),
      ),
    );
  }
}
```

- [ ] **Step 4: Mount sync banner in home screen**

In `calendar_home_screen.dart`, calculate counts from `snapshot.requireData.cards` and place `SyncBanner` above the timeline body.

```dart
final cards = snapshot.requireData.cards;
final pendingCount = cards.where((card) => card.syncStatus.isPending).length;
final conflictCount = cards.where((card) => card.syncStatus.isConflict).length;
```

Use:

```dart
Column(
  children: [
    SyncBanner(pendingCount: pendingCount, conflictCount: conflictCount, errorMessage: null),
    Expanded(child: responsiveBody),
  ],
)
```

- [ ] **Step 5: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/presentation/sync_error_states_test.dart
flutter test
flutter analyze
git add lib/features/calendar/presentation test/features/calendar/presentation/sync_error_states_test.dart
git commit -m "feat: show sync and conflict status"
```

---

### Task 9: Add Supabase Schema

**Files:**
- Create: `supabase/migrations/0001_calendar_core.sql`
- Create: `docs/setup/supabase.md`

- [ ] **Step 1: Create schema migration**

Create `supabase/migrations/0001_calendar_core.sql`:

```sql
create extension if not exists "pgcrypto";

create table public.calendar_threads (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null,
  name text not null,
  thread_group text not null,
  color text not null,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table public.timeline_cards (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null,
  thread_id uuid not null references public.calendar_threads(id) on delete cascade,
  title text not null,
  notes text,
  kind text not null check (kind in ('event', 'task', 'reminder')),
  starts_at timestamptz not null,
  ends_at timestamptz not null,
  sync_status text not null default 'synced',
  google_calendar_id text,
  google_event_id text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table public.dependency_links (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null,
  source_card_id uuid not null references public.timeline_cards(id) on delete cascade,
  target_card_id uuid not null references public.timeline_cards(id) on delete cascade,
  created_at timestamptz not null default now(),
  check (source_card_id <> target_card_id)
);

create table public.calendar_sync_states (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null,
  google_calendar_id text not null,
  sync_token text,
  synced_through timestamptz,
  last_error text,
  updated_at timestamptz not null default now(),
  unique (owner_id, google_calendar_id)
);

create table public.conflict_records (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null,
  card_id uuid not null references public.timeline_cards(id) on delete cascade,
  message text not null,
  google_payload jsonb,
  app_payload jsonb,
  resolved_at timestamptz,
  created_at timestamptz not null default now()
);

alter table public.calendar_threads enable row level security;
alter table public.timeline_cards enable row level security;
alter table public.dependency_links enable row level security;
alter table public.calendar_sync_states enable row level security;
alter table public.conflict_records enable row level security;

create policy "calendar_threads_owner_access"
on public.calendar_threads for all
using (auth.uid() = owner_id)
with check (auth.uid() = owner_id);

create policy "timeline_cards_owner_access"
on public.timeline_cards for all
using (auth.uid() = owner_id)
with check (auth.uid() = owner_id);

create policy "dependency_links_owner_access"
on public.dependency_links for all
using (auth.uid() = owner_id)
with check (auth.uid() = owner_id);

create policy "calendar_sync_states_owner_access"
on public.calendar_sync_states for all
using (auth.uid() = owner_id)
with check (auth.uid() = owner_id);

create policy "conflict_records_owner_access"
on public.conflict_records for all
using (auth.uid() = owner_id)
with check (auth.uid() = owner_id);
```

- [ ] **Step 2: Add setup notes**

Create `docs/setup/supabase.md`:

```markdown
# Supabase Setup

1. Create a Supabase project for `threaded-calendar`.
2. Apply `supabase/migrations/0001_calendar_core.sql`.
3. Enable Google as an auth provider.
4. Add local environment values to `.env.local`, which is ignored by git.
5. Store production secrets only in Supabase project settings or function secrets.

Required local values:

```text
SUPABASE_URL=
SUPABASE_ANON_KEY=
```
```

- [ ] **Step 3: Validate migration syntax**

Check for the Supabase CLI, then run the linter when the command exists:

```bash
cd /home/dan/Projects/threaded-calendar
if command -v supabase >/dev/null 2>&1; then
  supabase db lint
else
  printf 'supabase CLI missing; review supabase/migrations/0001_calendar_core.sql manually before applying it.\n'
fi
```

Expected: linter passes when Supabase CLI is installed. If the CLI is missing, the command prints the manual-review message and exits successfully.

- [ ] **Step 4: Commit**

```bash
cd /home/dan/Projects/threaded-calendar
git add supabase/migrations/0001_calendar_core.sql docs/setup/supabase.md
git commit -m "feat: add Supabase calendar schema"
```

---

### Task 10: Add Supabase Row Mapping

**Files:**
- Create: `lib/features/calendar/data/supabase_calendar_repository.dart`
- Create: `test/features/calendar/data/supabase_calendar_repository_test.dart`

- [ ] **Step 1: Write serialization tests**

Create `test/features/calendar/data/supabase_calendar_repository_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:threaded_calendar/features/calendar/data/supabase_calendar_repository.dart';

void main() {
  test('card row maps to timeline card', () {
    final card = SupabaseCalendarMapper.cardFromRow({
      'id': 'card-1',
      'thread_id': 'thread-1',
      'title': 'Supplier quote',
      'notes': 'Call before signing',
      'kind': 'event',
      'starts_at': '2026-05-19T10:00:00.000Z',
      'ends_at': '2026-05-19T11:00:00.000Z',
      'sync_status': 'synced',
      'google_calendar_id': 'primary',
      'google_event_id': 'google-1',
    });

    expect(card.id, 'card-1');
    expect(card.title, 'Supplier quote');
    expect(card.googleEventId, 'google-1');
  });
}
```

- [ ] **Step 2: Run the failing mapper test**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/data/supabase_calendar_repository_test.dart
```

Expected: fails because the Supabase repository file does not exist.

- [ ] **Step 3: Implement mapper utilities**

Create `lib/features/calendar/data/supabase_calendar_repository.dart`:

```dart
import 'package:flutter/material.dart';

import '../domain/calendar_models.dart';

final class SupabaseCalendarMapper {
  const SupabaseCalendarMapper._();

  static CalendarThread threadFromRow(Map<String, dynamic> row) {
    return CalendarThread(
      id: row['id'] as String,
      name: row['name'] as String,
      group: row['thread_group'] as String,
      color: _colorFromHex(row['color'] as String),
    );
  }

  static TimelineCard cardFromRow(Map<String, dynamic> row) {
    return TimelineCard(
      id: row['id'] as String,
      threadId: row['thread_id'] as String,
      title: row['title'] as String,
      notes: row['notes'] as String?,
      kind: TimelineCardKind.values.byName(row['kind'] as String),
      start: DateTime.parse(row['starts_at'] as String).toUtc(),
      end: DateTime.parse(row['ends_at'] as String).toUtc(),
      syncStatus: _syncStatus(row['sync_status'] as String),
      googleCalendarId: row['google_calendar_id'] as String?,
      googleEventId: row['google_event_id'] as String?,
    );
  }

  static DependencyLink dependencyFromRow(Map<String, dynamic> row) {
    return DependencyLink(
      id: row['id'] as String,
      sourceCardId: row['source_card_id'] as String,
      targetCardId: row['target_card_id'] as String,
    );
  }

  static Map<String, dynamic> cardToRow(TimelineCard card, String ownerId) {
    return {
      'id': card.id,
      'owner_id': ownerId,
      'thread_id': card.threadId,
      'title': card.title,
      'notes': card.notes,
      'kind': card.kind.name,
      'starts_at': card.start.toUtc().toIso8601String(),
      'ends_at': card.end.toUtc().toIso8601String(),
      'sync_status': _syncStatusName(card.syncStatus),
      'google_calendar_id': card.googleCalendarId,
      'google_event_id': card.googleEventId,
    };
  }

  static SyncStatus _syncStatus(String value) {
    return switch (value) {
      'pending' => const SyncStatus.pending('remote write'),
      'failed' => const SyncStatus.failed('Sync failed'),
      'conflict' => const SyncStatus.conflict('Conflict needs review'),
      _ => const SyncStatus.synced(),
    };
  }

  static String _syncStatusName(SyncStatus status) {
    return switch (status) {
      PendingSyncStatus() => 'pending',
      FailedSyncStatus() => 'failed',
      ConflictSyncStatus() => 'conflict',
      SyncedStatus() => 'synced',
    };
  }

  static Color _colorFromHex(String value) {
    final normalized = value.startsWith('#') ? value.substring(1) : value;
    return Color(int.parse('FF$normalized', radix: 16));
  }
}
```

- [ ] **Step 4: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/data/supabase_calendar_repository_test.dart
flutter test
flutter analyze
git add lib/features/calendar/data/supabase_calendar_repository.dart test/features/calendar/data/supabase_calendar_repository_test.dart
git commit -m "feat: add Supabase repository mapping"
```

---

### Task 11: Add Calendar Sync Edge Function Contract

**Files:**
- Create: `supabase/functions/calendar-sync/types.ts`
- Create: `supabase/functions/calendar-sync/google_calendar_client.ts`
- Create: `supabase/functions/calendar-sync/token_store.ts`
- Create: `supabase/functions/calendar-sync/index.ts`
- Create: `supabase/functions/calendar-sync/index_test.ts`

- [ ] **Step 1: Write Edge Function tests**

Create `supabase/functions/calendar-sync/index_test.ts`:

```ts
import { assertEquals } from "https://deno.land/std@0.224.0/assert/mod.ts";
import { handleCalendarSync } from "./index.ts";

Deno.test("create writes to Google and returns event mapping", async () => {
  const response = await handleCalendarSync(
    {
      operation: "create",
      card: {
        id: "card-1",
        threadId: "thread-1",
        title: "Supplier quote",
        startsAt: "2026-05-19T10:00:00.000Z",
        endsAt: "2026-05-19T11:00:00.000Z",
        googleCalendarId: "primary",
      },
    },
    {
      createEvent: async () => ({ id: "google-created-1", updated: "2026-05-19T10:01:00.000Z" }),
      updateEvent: async () => ({ id: "unused", updated: "unused" }),
      deleteEvent: async () => undefined,
    },
  );

  assertEquals(response.ok, true);
  assertEquals(response.googleEventId, "google-created-1");
});
```

- [ ] **Step 2: Run the failing Deno test**

```bash
cd /home/dan/Projects/threaded-calendar
deno test supabase/functions/calendar-sync/index_test.ts
```

Expected: fails because function files do not exist. If `deno` is not installed, install Deno only after user approval if a package manager requires root; otherwise record the missing tool.

- [ ] **Step 3: Implement function types**

Create `supabase/functions/calendar-sync/types.ts`:

```ts
export type CalendarOperation = "create" | "update" | "delete";

export type CalendarSyncCard = {
  id: string;
  threadId: string;
  title: string;
  startsAt: string;
  endsAt: string;
  googleCalendarId: string;
  googleEventId?: string;
};

export type CalendarSyncRequest = {
  operation: CalendarOperation;
  card: CalendarSyncCard;
};

export type CalendarSyncResponse = {
  ok: boolean;
  googleEventId?: string;
  updated?: string;
  errorMessage?: string;
};
```

- [ ] **Step 4: Implement Google client interface and token store boundary**

Create `supabase/functions/calendar-sync/google_calendar_client.ts`:

```ts
import type { CalendarSyncCard } from "./types.ts";

export type GoogleCalendarWriteResult = {
  id: string;
  updated: string;
};

export type GoogleCalendarClient = {
  createEvent(card: CalendarSyncCard): Promise<GoogleCalendarWriteResult>;
  updateEvent(card: CalendarSyncCard): Promise<GoogleCalendarWriteResult>;
  deleteEvent(card: CalendarSyncCard): Promise<void>;
};
```

Create `supabase/functions/calendar-sync/token_store.ts`:

```ts
export type GoogleTokenSet = {
  accessToken: string;
  refreshToken: string;
  expiresAt: number;
};

export type TokenStore = {
  loadGoogleTokens(userId: string): Promise<GoogleTokenSet>;
  saveGoogleTokens(userId: string, tokens: GoogleTokenSet): Promise<void>;
};
```

- [ ] **Step 5: Implement function handler**

Create `supabase/functions/calendar-sync/index.ts`:

```ts
import type { GoogleCalendarClient } from "./google_calendar_client.ts";
import type { CalendarSyncRequest, CalendarSyncResponse } from "./types.ts";

export async function handleCalendarSync(
  request: CalendarSyncRequest,
  google: GoogleCalendarClient,
): Promise<CalendarSyncResponse> {
  try {
    if (request.operation === "create") {
      const result = await google.createEvent(request.card);
      return { ok: true, googleEventId: result.id, updated: result.updated };
    }
    if (request.operation === "update") {
      const result = await google.updateEvent(request.card);
      return { ok: true, googleEventId: result.id, updated: result.updated };
    }
    await google.deleteEvent(request.card);
    return { ok: true, googleEventId: request.card.googleEventId };
  } catch (error) {
    return {
      ok: false,
      errorMessage: error instanceof Error ? error.message : "Calendar sync failed",
    };
  }
}

if (import.meta.main) {
  Deno.serve(async (request) => {
    if (request.method !== "POST") {
      return Response.json({ ok: false, errorMessage: "POST required" }, { status: 405 });
    }

    return Response.json({
      ok: false,
      errorMessage: "Google Calendar client binding is missing",
    });
  });
}
```

- [ ] **Step 6: Verify and commit**

```bash
cd /home/dan/Projects/threaded-calendar
deno test supabase/functions/calendar-sync/index_test.ts
git add supabase/functions/calendar-sync
git commit -m "feat: add calendar sync function contract"
```

---

### Task 12: Connect Flutter Repository To Backend Contract

**Files:**
- Modify: `lib/features/calendar/data/supabase_calendar_repository.dart`
- Modify: `lib/features/calendar/application/calendar_controller.dart`
- Create: `docs/setup/google-calendar.md`

- [ ] **Step 1: Add Google setup doc**

Create `docs/setup/google-calendar.md`:

```markdown
# Google Calendar Setup

1. Create a Google Cloud project.
2. Enable the Google Calendar API.
3. Configure OAuth consent for personal use.
4. Add OAuth clients for web, Android, and iOS.
5. Use the least calendar scope that supports create, edit, and delete events.
6. Store client IDs in platform config and store server-side secrets only in Supabase function secrets.

The Flutter client signs the user in. Long-lived refresh token handling belongs to the backend boundary, not directly in widgets.
```

- [ ] **Step 2: Implement Supabase repository methods using function call boundary**

Update the imports at the top of `supabase_calendar_repository.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

import '../domain/calendar_models.dart';
import 'calendar_repository.dart';
```

Append this repository implementation below `SupabaseCalendarMapper`:

```dart
final class SupabaseCalendarRepository implements CalendarRepository {
  SupabaseCalendarRepository(this._client);

  final SupabaseClient _client;

  String get _ownerId {
    final user = _client.auth.currentUser;
    if (user == null) {
      throw StateError('Google sign-in is required before calendar data can sync.');
    }
    return user.id;
  }

  @override
  Future<CalendarSnapshot> loadWeek(DateTime visibleDate) async {
    final start = DateTime.utc(visibleDate.year, visibleDate.month, visibleDate.day)
        .subtract(Duration(days: visibleDate.weekday - 1));
    final end = start.add(const Duration(days: 7));

    final threadRows = await _client
        .from('calendar_threads')
        .select()
        .eq('owner_id', _ownerId)
        .order('created_at');
    final cardRows = await _client
        .from('timeline_cards')
        .select()
        .eq('owner_id', _ownerId)
        .gte('starts_at', start.toIso8601String())
        .lt('starts_at', end.toIso8601String())
        .order('starts_at');
    final dependencyRows = await _client
        .from('dependency_links')
        .select()
        .eq('owner_id', _ownerId);

    return CalendarSnapshot(
      visibleDate: visibleDate,
      threads: [
        for (final row in threadRows) SupabaseCalendarMapper.threadFromRow(row),
      ],
      cards: [
        for (final row in cardRows) SupabaseCalendarMapper.cardFromRow(row),
      ],
      dependencies: [
        for (final row in dependencyRows) SupabaseCalendarMapper.dependencyFromRow(row),
      ],
    );
  }

  @override
  Future<TimelineCard> createCard(TimelineCard card) async {
    final syncedCard = await _writeGoogle(operation: 'create', card: card);
    final row = await _client
        .from('timeline_cards')
        .insert(SupabaseCalendarMapper.cardToRow(syncedCard, _ownerId))
        .select()
        .single();
    return SupabaseCalendarMapper.cardFromRow(row);
  }

  @override
  Future<TimelineCard> updateCard(TimelineCard card) async {
    final syncedCard = await _writeGoogle(operation: 'update', card: card);
    final row = await _client
        .from('timeline_cards')
        .update(SupabaseCalendarMapper.cardToRow(syncedCard, _ownerId))
        .eq('id', card.id)
        .eq('owner_id', _ownerId)
        .select()
        .single();
    return SupabaseCalendarMapper.cardFromRow(row);
  }

  @override
  Future<TimelineCard> rescheduleCard({
    required String cardId,
    required DateTime start,
    required DateTime end,
  }) async {
    final row = await _client
        .from('timeline_cards')
        .select()
        .eq('id', cardId)
        .eq('owner_id', _ownerId)
        .single();
    final card = SupabaseCalendarMapper.cardFromRow(row).rescheduled(start: start, end: end);
    return updateCard(card);
  }

  @override
  Future<void> deleteCard(String cardId) async {
    final row = await _client
        .from('timeline_cards')
        .select()
        .eq('id', cardId)
        .eq('owner_id', _ownerId)
        .single();
    final card = SupabaseCalendarMapper.cardFromRow(row);

    if (card.googleEventId != null) {
      await _writeGoogle(operation: 'delete', card: card);
    }

    await _client
        .from('timeline_cards')
        .delete()
        .eq('id', cardId)
        .eq('owner_id', _ownerId);
  }

  Future<TimelineCard> _writeGoogle({
    required String operation,
    required TimelineCard card,
  }) async {
    final response = await _client.functions.invoke(
      'calendar-sync',
      body: {
        'operation': operation,
        'card': {
          'id': card.id,
          'threadId': card.threadId,
          'title': card.title,
          'startsAt': card.start.toUtc().toIso8601String(),
          'endsAt': card.end.toUtc().toIso8601String(),
          'googleCalendarId': card.googleCalendarId ?? 'primary',
          'googleEventId': card.googleEventId,
        },
      },
    );

    final data = response.data as Map<String, dynamic>;
    if (data['ok'] != true) {
      final message = data['errorMessage'] as String? ?? 'Google Calendar write failed';
      return card.copyWith(syncStatus: SyncStatus.failed(message));
    }

    return card.copyWith(
      googleEventId: data['googleEventId'] as String? ?? card.googleEventId,
      syncStatus: const SyncStatus.synced(),
    );
  }
}
```

- [ ] **Step 3: Add controller error propagation**

Update `CalendarController` so repository exceptions produce `CalendarState.errorMessage` while preserving the last loaded snapshot.

```dart
Future<void> rescheduleCard({
  required String cardId,
  required DateTime start,
  required DateTime end,
}) async {
  try {
    await _repository.rescheduleCard(cardId: cardId, start: start, end: end);
    await load(current.visibleDate);
  } catch (error) {
    _state = CalendarState(
      visibleDate: current.visibleDate,
      snapshot: current.snapshot,
      errorMessage: error.toString(),
    );
  }
}
```

- [ ] **Step 4: Verify repository/controller tests**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter test test/features/calendar/data/supabase_calendar_repository_test.dart
flutter test test/features/calendar/application/calendar_controller_test.dart
flutter test
flutter analyze
```

Expected: tests and analysis pass.

- [ ] **Step 5: Commit**

```bash
cd /home/dan/Projects/threaded-calendar
git add lib/features/calendar/data/supabase_calendar_repository.dart lib/features/calendar/application/calendar_controller.dart docs/setup/google-calendar.md
git commit -m "feat: connect calendar repository to sync boundary"
```

---

### Task 13: Runtime Verification On Web And Android

**Files:**
- Modify: files identified by verification failures only.

- [ ] **Step 1: Run full automated checks**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter analyze
flutter test
```

Expected: both pass.

- [ ] **Step 2: Run web app**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter run -d chrome --web-port 58731
```

Expected: Chrome opens the app and shows the threaded week timeline with sample data.

- [ ] **Step 3: Run Android app when Flutter lists an Android target**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter devices
ANDROID_DEVICE_ID="$(flutter devices | awk '/android|Android/ { print $1; exit }')"
if [ -n "$ANDROID_DEVICE_ID" ]; then
  flutter run -d "$ANDROID_DEVICE_ID"
else
  printf 'No Android device listed by flutter devices; Android runtime verification not run.\n'
fi
```

Expected: the Android app opens and uses the focused day view on phone width.

- [ ] **Step 4: Record iOS limitation on this Linux machine**

```bash
cd /home/dan/Projects/threaded-calendar
export PATH="$HOME/development/flutter/bin:$PATH"
flutter doctor -v
```

Expected on Linux: iOS build/signing is not available locally. The iOS project files can exist, but simulator/device verification needs macOS or CI with macOS.

- [ ] **Step 5: Commit verification fixes**

If verification required code changes:

```bash
cd /home/dan/Projects/threaded-calendar
git add -A
git commit -m "fix: address runtime verification issues"
```

If no changes were required, do not create an empty commit.

---

## Self-Review Checklist

- Spec coverage:
  - Threaded timeline UI: Tasks 5 and 7.
  - Google Calendar create/edit/delete: Tasks 11 and 12.
  - Flutter iOS/Android/web: Tasks 1 and 13.
  - Supabase backend metadata: Tasks 9 and 10.
  - Sync/error states: Tasks 8, 11, and 12.
  - MVP exclusions: preserved by limiting Apple/Outlook, teams, notifications, AI scheduling, attachments, and full recurring-series editing.
- Placeholder scan: every task includes concrete files, commands, expected results, and code snippets for the worker to apply.
- Type consistency: domain object names are `CalendarThread`, `TimelineCard`, `DependencyLink`, `SyncStatus`, `CalendarSnapshot`, and `CalendarRepository` throughout the plan.
