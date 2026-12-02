# Personal fork notes

Upstream: https://github.com/finamp-app/finamp (MPL-2.0). Base: upstream `redesign`, version 1.1.0.

## Changes

- Tracks tab supports grid view (cover cards): tap plays, long press opens the track menu.
- List/grid toggle button next to the sort button on the music screen tabs.
- The general "View type" setting includes Tracks.

## Build and install (main PC)

```sh
export PATH=$HOME/.cargo/bin:$HOME/development/flutter/bin:$PATH
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk ANDROID_HOME=$HOME/Android/Sdk
flutter build apk --debug --target-platform android-arm64
adb install -r build/app/outputs/flutter-apk/app-debug.apk
```

The debug build is `com.unicornsonlsd.finamp.debug` and installs next to the store app.
After changing models, regenerate code with `dart run build_runner build`.

Last verified: 2026-12-02 on the Galaxy Z Fold6 (owner confirmed it works).
