# Samsung Call Touch Fix

![Samsung Call Touch Fix](banner.svg)

A lightweight Android root companion that attempts to restore touch responsiveness when a cellular call arrives on supported Samsung devices. It is intended for devices experiencing incoming-call touch issues after a display replacement, including some custom ROM setups.

## Before you use it

This is an experimental mitigation. Results depend on the touch controller, kernel, ROM and root implementation. A replacement display can have hardware faults that software cannot resolve. Test with a noncritical incoming call before relying on it. Keep the system dialer as your default.

## Interface

<p align="center"><img src="interface.png" alt="Call fix settings showing incoming call, ringtone and diagnostics controls" width="300"></p>

## Features

- Incoming-call trigger using Android phone-state broadcasts
- Root-assisted Samsung touch-driver commands when supported
- Optional touch-controller power cycle, disabled by default
- Optional temporary ringtone volume reduction with restoration
- Root and driver diagnostics
- Settings saved across normal restarts
- Responsive glass-style settings interface

## Requirements

- Android 8.0 or later
- Root access with a working su command
- Samsung touch driver exposing the supported TSP interfaces
- Phone State permission

Compatibility varies. Custom ROM support is not guaranteed.

## Setup

1. Build and install the debug APK or obtain a trusted build.
2. Open the app and grant Phone State permission.
3. Check root and driver status and grant root access when prompted.
4. Enable the call fix. Leave touch power cycling off initially.
5. Test an incoming call with the screen off and inspect the last result.

Power cycling can briefly interrupt touch. Ring volume changes may be restricted by system policy. If the ROM restricts background broadcasts, check its battery settings. After reboot, unlock once and test a call. Force stopping the app requires opening it again.

## Source code

Download [android-source.zip](android-source.zip) and extract it to access the Android project. The archive includes the complete source and project configuration.

## Build from source

Install JDK 21, Gradle 8.9 and Android SDK 35. Configure the SDK location in Android Studio or in an untracked local.properties file.

~~~sh
gradle :app:assembleDebug
~~~

The APK is generated at app/build/outputs/apk/debug/app-debug.apk.

## Privacy

The app stores settings and the latest diagnostic result locally. Diagnostics can include device model and kernel messages. Review reports before sharing them publicly.

## Project structure

- app/src/main/java/io/github/calltouch/fixapp/fix — call trigger, root helper and ringtone guard
- app/src/main/java/io/github/calltouch/fixapp/ui — settings interface
- docs/images — README artwork and interface preview

## Disclaimer

This utility is independent and is not affiliated with Samsung. Root operations and touch-controller commands carry risk. Use only on devices you own and understand how to recover.
