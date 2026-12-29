# Riverpod list optimization

Tick one row in a list, and only that row rebuilds.

Watching a whole list from a screen is the easy way to write it, but then every change to one item rebuilds everything that watches the list. This small Flutter app shows how to avoid that with Riverpod's `select`, in two places.

**The screen watches only the length.** Ticking a task doesn't change how many tasks there are, so the `ListView` stays as it is.

```dart
final tasksLength = ref.watch(
  tasksProvider.select((value) => value.value?.length),
);
```

**Each row gets an index and watches only its own task.**

```dart
final currentTask = ref.watch(
  tasksProvider.select((value) => value.value?[index]),
);
```

This works because `Task` defines `==` and `hashCode`. Riverpod compares the old and new task, sees that the other rows are equal, and leaves them alone.

## See it happen

```bash
flutter pub get
flutter run
```

Tick a task and watch the console. The screen and every row print a line when they build, so a tick should print one line:

```
Building TodoItem for index: 3
```

## Where to look

| File | What it shows |
| :-- | :-- |
| [`lib/models/task.dart`](lib/models/task.dart) | The equality that makes it work |
| [`lib/providers/task_providers.dart`](lib/providers/task_providers.dart) | An `AsyncNotifier` that replaces one item without mutating the list |
| [`lib/screens/tasks_screen.dart`](lib/screens/tasks_screen.dart) | Watching the length |
| [`lib/widgets/todo_item.dart`](lib/widgets/todo_item.dart) | Watching one item |

## Before you copy it

- The screen listens only to the length, so it won't notice an error on the first load. Watch `hasError` as well if you need the error view.
- Rows are found by index. If your list can shrink or change order, give each row the task's id and look it up by that.
