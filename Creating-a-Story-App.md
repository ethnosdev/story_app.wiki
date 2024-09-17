> **Note**: The package isn't done yet, so this page will read like a tutorial from the future. It describes how you will create an app when the package is done. By writing the tutorial first, it also will guide the process of creating the package.

## Setup

Create a new Flutter project and the `story_app` package to your `pubspec.yaml`.

```yaml
dependencies:
  story_app: ^1.0.0
```

The package is designed to let you customize the app as much or as little as you like. If the default layout is good enough for you, then you can just use that.

## Prebuilt App

The `StoryApp` widget is a framework for the entire app. It has the following screens defined:

```
Story list screen
Story details screen
About screen (optional)
```

You just need to supply the following things:

- Story text files.
- Story audio files.
- Story image files.
- Color scheme.

Start by creating the following folders and adding your resources there:

- `assets/text`
- `assets/audio`
- `assets/images`

Also add them to your pubspec.yaml:

```
flutter:
  assets:
    - assets/text/
    - assets/audio/
    - assets/images/
```

Then define a list of StoryAsset objects to tell the StoryApp where they are:

```dart
// assets.dart

final storyAssets = [
  StoryAsset(
    text: 'assets/story/story1.txt',
    audio: 'assets/story/story1.mp3',
    image: 'assets/story/story1.jpg',
  ),
  StoryAsset(
    text: 'assets/story/story2.txt',
    audio: 'assets/story/story2.mp3',
    image: 'assets/story/story2.jpg',
  ),
  StoryAsset(
    text: 'assets/story/story3.txt',
    audio: 'assets/story/story3.mp3',
    image: 'assets/story/story3.jpg',
  ),
];
```

Open `main.dart` and replace it with the following code:

```dart
import 'package:flutter/material.dart';

import 'assets.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return StoryApp(
      theme: ThemeData(primarySwatch: Colors.blue),
      assets: storyAssets,
      about: AboutScreen(
        title: 'About',
        content: 'This is a story app built with Flutter.',
        contact: 'hello@example.com',
      )
    );
  }
}
```

That's it. Run your app now, and you should have a working story app.

### Notes

In actuality, there will probably be a few more setup details needed:

- Setup audio player: https://pub.dev/packages/just_audio_background