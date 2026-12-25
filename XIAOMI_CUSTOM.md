# CleanYourTV — Xiaomi Mi TV Customized

Personal fork of [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) for **Xiaomi Mi TV 43" 4K** (`MiTV-MOOR2`, codename `venom`, Android 11 / RTM5.220609.003.2674).

## Custom Tweaks Applied

1. **`launcher/app/src/main/res/values/config.xml`**
   - Hidden Live TV from Home grid: `<item>com.mitv.livetv</item>` in `hidden_apps`
   - Back button opens screensaver on Home: `back_opens_clock = true`
   - Dedicated YouTube remote key: `190:com.google.android.youtube.tv` in `app_keys`
   - Auto-restore accessibility key service: `restore_key_services = true`
   - Settings pill opens full-screen Android Settings: `settings_key_panel = false`
   - Held Volume Up/Down repeat fix: `volume_pauses_filter = true`

2. **`launcher/app/src/main/res/layout/activity_main.xml`**
   - Greeting uses sentence/title case (`android:textAllCaps="false"`, `android:letterSpacing="0.04"`)

3. **`launcher/app/src/main/java/com/gathin/tvhome/MainActivity.java`**
   - **8 custom time-based greetings**:
     - `12:00 AM – 5:00 AM`: `Night owl mode, Adii`
     - `5:00 AM – 8:00 AM`: `Quiet morning`
     - `8:00 AM – 12:00 PM`: `Make today count, Adii`
     - `12:00 PM – 3:00 PM`: `Eat, then watch, Adii`
     - `3:00 PM – 5:00 PM`: `Afternoon breeze`
     - `5:00 PM – 7:00 PM`: `Evening chill`
     - `7:00 PM – 10:00 PM`: `What’s tonight’s pick?`
     - `10:00 PM – 12:00 AM`: `One more episode?`
   - **Accurate HDMI / Fire TV Stick status dots**:
     - `INPUT_STATE_CONNECTED` (`0`): green dot (`dot.setBackgroundTintList(null)`) + `Connected`
     - `INPUT_STATE_CONNECTED_STANDBY` (`1`) & `INPUT_STATE_DISCONNECTED` (`2`): yellow dot (`0xFFFFC107`) + `Not connected`
     - Raw HDMI port with no active CEC child device defaults to `INPUT_STATE_CONNECTED_STANDBY` (so a powered-off Fire TV Stick plugged into HDMI 1 shows yellow `Not connected` instead of green `Connected`, and turns green as soon as the Fire TV Stick powers on and registers its CEC device `HDMI100008`).

## Build & Install

```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
export PATH=$JAVA_HOME/bin:$PATH

cd launcher
./gradlew assembleRelease -PlauncherProcessName=:home --console=plain

adb connect <TV_IP>:5555
adb -s <TV_IP>:5555 install -r app/build/outputs/apk/release/app-release.apk
adb -s <TV_IP>:5555 shell "pm grant com.gathin.tvhome android.permission.WRITE_SECURE_SETTINGS; pm grant com.gathin.tvhome android.permission.ACCESS_FINE_LOCATION; am force-stop com.gathin.tvhome && am start -n com.gathin.tvhome/.MainActivity"
```

## Updating from Upstream (`Gathin23/cleanyourtv`)

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main

git checkout xiaomi-custom
git rebase main
git push --force-with-lease origin xiaomi-custom
```
