# df_async_loader

`df_async_loader` is a Flutter package that provides a static method to wait for an asynchronous task to complete while displaying a loading dialog. It simplifies handling async tasks by offering built-in user feedback, helping you manage loading states seamlessly in your app.

## Features

- Async Task Execution: Run any asynchronous function with a loading dialog automatically displayed during task execution.
- Simple Integration: Easy to implement in your Flutter projects, ensuring smooth user experiences during long-running operations.
- Customizable Callback: Trigger actions when the async task is complete using the provided callback.

## Installation

Version 2 requires Flutter 3.47.0 or later and Dart 3.13.0 or later in the Dart 3 series.
Add both packages to your app's `pubspec.yaml` and run `flutter pub get`.

```yaml
dependencies:
  df_async_loader: ^2.0.0
  material_ui: ^1.13.0
```

## Migrating from 1.x

Replace `import 'package:flutter/material.dart';` in the file that builds
your `MaterialApp`, in screens that use the loader, and in widget tests.
Use these imports where you call the loader.

```dart
import 'package:df_async_loader/df_async_loader.dart';
import 'package:material_ui/material_ui.dart';
```

Pass a context below the new `MaterialApp` to `showLoader`. The original
Flutter `MaterialApp` provides a different `MaterialLocalizations` type,
so opening the dialog can fail with `No MaterialLocalizations found`
before your callback runs. If your app still uses the original
`MaterialApp`, stay on `df_async_loader: ^1.0.4` until you migrate.

## Example

```dart
 DfAsyncLoader.showLoader<String>(
  context: context,
  callback: () async {
    // Simulating a delay and returning a string result.
    await Future.delayed(const Duration(seconds: 2));
    return "RESULT!";
  },
  onFinished: (res) {
    // Show a message with the result when the task completes.
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text("CALLED STRING FUNCTION result = $res")),
    );
  },
);
```

## Example with custom loading widget

```dart
 DfAsyncLoader.showLoader<EgObject>(
      context: context,
      customBody: const SizedBox(
        height: 12,
        child: LinearProgressIndicator(),
      ),
      callback: () async {
        // Simulating a delay and returning a custom object.
        await Future.delayed(const Duration(seconds: 2));
        return const EgObject(
          value1: "Value 1",
          value2: false,
        );
      },
      onFinished: (res) {
        // Show a message with the object's values when the task completes.
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
              content: Text(
                  "CALLED OBJECT FUNCTION values = ${res.value1} & ${res.value2}")),
        );
      },
    );
```

## Usage

- Call the `DfAsyncLoader.showLoader<T>()` method, passing your `context`, the async `callback`, and the `onFinished` function to handle the result once the task completes.
