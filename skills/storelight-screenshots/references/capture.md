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

On a real phone ask the user before you run these commands: they change its settings. With several devices connected, put `-s <serial>` from `adb devices` right after `adb` in each command.

If `adb` is not found, call it by its full path: it is in `platform-tools` inside the Android SDK. The SDK folder is `$ANDROID_HOME`, `sdk.dir` in the project's `local.properties` (`android/local.properties` in Flutter and React Native) or, on macOS, usually `~/Library/Android/sdk`.

```bash
mkdir -p store-screenshots/raw

# Clean status bar (demo mode): 9:41, full battery, Wi-Fi, no notification icons
adb shell settings put global sysui_demo_allowed 1
adb shell am broadcast -a com.android.systemui.demo -e command enter
adb shell am broadcast -a com.android.systemui.demo -e command clock -e hhmm 0941
adb shell am broadcast -a com.android.systemui.demo -e command battery -e level 100 -e plugged false
adb shell am broadcast -a com.android.systemui.demo -e command network -e wifi show -e level 4 -e fully true
adb shell am broadcast -a com.android.systemui.demo -e command notifications -e visible false

# Grant a permission before you open the app, so its dialog does not cover the screen
adb shell pm grant com.example.myapp android.permission.POST_NOTIFICATIONS

# One command per screen
adb exec-out screencap -p > store-screenshots/raw/01-home.png

# Leave demo mode
adb shell am broadcast -a com.android.systemui.demo -e command exit
adb shell settings put global sysui_demo_allowed 0
```

`pm grant` works only for a permission the app declares and that Android asks the user for (notifications: Android 13 and later). Demo mode hides the mobile signal, and that is fine: the icon it can show instead may stay white on a light screen. Phones from makers other than Google may ignore some demo mode commands, so look at the first picture.

To reach a screen, use a deep link or tap. Take the coordinates from the `bounds` of the element, not from a guess:

```bash
adb shell "am start -W -a android.intent.action.VIEW -d 'myapp://settings' com.example.myapp"

adb exec-out uiautomator dump /dev/tty   # elements on the screen: text, content-desc and bounds
adb shell input tap 540 1200
```

If the dump is empty or has no useful labels, ask the user to open the screen and tell you when it is ready.

## Check the files

Open every picture before uploading: the right screen, no dialogs over it, no personal data, all files of the same size.

```bash
sips -g pixelWidth -g pixelHeight store-screenshots/raw/*.png   # macOS
```
