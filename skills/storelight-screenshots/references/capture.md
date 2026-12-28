# Capture clean raw screens

StoreLight adds the device frame, the background and the headlines. The raw file should be the plain full screen.

## Before you capture

- Build and run the app the way the project's README describes. If a simulator has to be started, say so first.
- No debug banner in the picture.
- Believable demo data. No real names, emails or messages of users.
- Ask before changing the app's code for a banner or demo data, and undo the change afterwards.
- Close keyboards, permission dialogs and tooltips, unless they are the point of the screen.
- Use the same theme (light or dark) and the same device for all screens.
- For another language, switch the app to it and capture the same screens in the same order.

## iOS Simulator

Use a large iPhone (a Pro Max model). `booted` means the simulator that is running now: if several are running, use the UDID from `xcrun simctl list devices booted`.

```bash
mkdir -p store-screenshots/raw

# Clean status bar: 9:41, full battery and signal
xcrun simctl status_bar booted override --time "9:41" --batteryState discharging --batteryLevel 100 --wifiBars 3 --cellularBars 4

# Grant a permission before you open the app, so its dialog does not cover the screen.
# The change can close a running app.
xcrun simctl privacy booted grant location com.example.myapp

# One command per screen
xcrun simctl io booted screenshot store-screenshots/raw/01-home.png

# Put the status bar back
xcrun simctl status_bar booted clear
```

`xcrun simctl privacy` without arguments lists the permissions it can grant; notifications are not among them. The `discharging` state gives a full battery without the charging bolt.

`simctl` can't tap. To reach a screen, use a deep link (`xcrun simctl openurl booted "myapp://settings"`), a UI test the project already has, or a simulator tool you have been given. If none works, ask the user to open the screen and tell you when it is ready.

## Android emulator or device

On a real phone ask the user before you run these commands: they change its settings. With several devices connected, add `-s <serial>` from `adb devices` to each command.

```bash
mkdir -p store-screenshots/raw

# Clean status bar (demo mode)
adb shell settings put global sysui_demo_allowed 1
adb shell am broadcast -a com.android.systemui.demo -e command enter
adb shell am broadcast -a com.android.systemui.demo -e command clock -e hhmm 0941
adb shell am broadcast -a com.android.systemui.demo -e command battery -e level 100 -e plugged false
adb shell am broadcast -a com.android.systemui.demo -e command notifications -e visible false

# One command per screen
adb exec-out screencap -p > store-screenshots/raw/01-home.png

# Leave demo mode
adb shell am broadcast -a com.android.systemui.demo -e command exit
adb shell settings put global sysui_demo_allowed 0
```

## Check the files

Open every picture before uploading: the right screen, no dialogs over it, no personal data, all files of the same size.

```bash
sips -g pixelWidth -g pixelHeight store-screenshots/raw/*.png   # macOS
```
