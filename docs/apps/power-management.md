# Power Management

MicroPythonOS manages display brightness, idle dimming, screen-off wake
overlays, hardware power events, wake sources and deep sleep through
[PowerManager](../frameworks/power-manager.md) and
[DisplayManager](../frameworks/display-manager.md). This page walks through the
user-facing behaviour and four practical case studies for app and board
developers.

## Out-of-the-box behaviour

On any board with backlight control, the OS automatically:

1. **Dims** the backlight to 30% of the user's brightness after **30 seconds**
   of inactivity (skipped on boards whose backlight is on/off only).
2. **Turns the screen off** after **1 minute** of inactivity and places a
   transparent wake overlay on `lv.layer_top()` so the first tap wakes the
   display without activating whatever button was underneath.
3. **Pauses background UI work** while the screen is off: notification-bar
   timers pause until wake, `NativeDisplay.flush()` skips rendering, and the
   foreground activity receives `onScreenOff()` / `onScreenOn()`.
4. **Alerts on low battery**: when a PMU or fuel gauge reports `battery_low`
   at or below 5%, a high-priority `Battery low` notification appears once and
   clears automatically once the battery recovers above 5%.

| Screen timeouts in Settings | Wake Sources picker | Low-battery notification in the drawer |
|---|---|---|
| ![Screen Dim and Screen Off settings](../assets/images/power_settings.png) | ![Wake Sources checkboxes](../assets/images/power_wake_sources.png) | ![Battery low notification in the drawer](../assets/images/power_low_battery_drawer.png) |

Settings adapts to the hardware: `Display Brightness` and `Screen Dim` only
appear when the display supports brightness levels, `Screen Off` only appears
when backlight control exists, and **Wake Sources** only appears when the board
registers wake sources.

---

## Case study 1: Smartwatch (LilyGO T-Watch S3 Plus)

A watch needs instant screen toggling, wrist-raise wake, charger/battery
awareness, and deep sleep that preserves the clock.

- **Configurable wake sources:** the board registers `power_button`, `touch`
  and `wrist_raise`, which appear as checkboxes under **Settings → Wake
  Sources**. Unchecking `Touch` stops accidental sleeve taps from waking the
  dark screen while keeping the side power button active.
- **Wrist-raise wake:** when `Wrist raise` is checked and the screen is off,
  `PowerManager` samples `SensorManager`'s accelerometer and wakes the display
  on a down-to-face-up tilt, without falsely waking while flat on a desk.
- **PMU events:** the AXP2101 driver routes short power-key presses through
  `PowerManager` (toggling screen off/on) and emits `power_key_short`,
  `power_key_long`, `charger_inserted`, `charger_removed` and `battery_low`.
- **Deep sleep with RTC and fast wake:** calling `PowerManager.suspend(duration_ms)` or
  `PowerManager.deep_sleep(until)` stops activities, arms the board's enabled
  wake pin (GPIO21 for PWR or GPIO16 for touch), and enters deep sleep. After
  waking, an app can inspect why it woke and whether the clock is valid:

```python
from mpos import PowerManager

if PowerManager.woke_from_deep_sleep():
    cause = PowerManager.get_wake_cause()  # "pin", "timer", ...
    if PowerManager.is_time_valid():
        show_watch_face(cause)
```

  When **Settings → Auto Start App** is set to a watch face or other lightweight
  app, a deep-sleep wake skips the splash screen and launcher and starts that
  app directly, so the clock is on screen as quickly as possible. If the app
  fails to start, the normal boot sequence takes over.

---

## Case study 2: Video player, camera or game

An app that must stay visible without touch input sets a single class
attribute:

```python
from mpos import Activity

class CameraPreviewActivity(Activity):
    keep_screen_on = True
```

`ActivityNavigator` acquires a wake lock on `onResume` and releases it on
`onPause`, so the screen stays bright while the activity is in the foreground
and resumes normal dim/off timing as soon as the user leaves. Native games
built on `NativeActivity` hold a wake lock automatically while resumed, and
`NativeDisplay.flush()` returns immediately if the screen is turned off
explicitly.

For non-activity code (such as a long transfer or external USB display), call
`PowerManager.acquire_wake_lock("owner")` and
`PowerManager.release_wake_lock("owner")` directly.

---

## Case study 3: Pausing work while the screen is off

Apps with live animations, sensor polling or periodic refreshes can stop
drawing while the display is dark by overriding `onScreenOff()` and
`onScreenOn()`:

```python
from mpos import Activity

class DashboardActivity(Activity):
    def onScreenOff(self):
        if self._poll_timer:
            self._poll_timer.pause()

    def onScreenOn(self):
        if self._poll_timer:
            self._poll_timer.resume()
```

Services or background listeners can subscribe to the same transitions via
`PowerManager.add_event_listener(callback)` for `screen_off` and `screen_on`
(as well as `charger_inserted`, `charger_removed` and `battery_low`).

---

## Case study 4: Adding power support to a new board

Most boards need only a few lines in their board module (`mpos/board/<id>.py`):

```python
from mpos import PowerManager

# 1. Declare the wake sources this board supports (shows Settings -> Wake Sources)
PowerManager.register_wake_source(PowerManager.WAKE_POWER_BUTTON, "Power button", default=True)
PowerManager.register_wake_source(PowerManager.WAKE_TOUCH, "Touch", default=True)

# 2. Arm wake pins before PowerManager.suspend() / deep_sleep()
def prepare_suspend():
    import esp32
    from machine import Pin
    if PowerManager.is_wake_source_enabled(PowerManager.WAKE_POWER_BUTTON):
        esp32.wake_on_ext0(pin=Pin(5, Pin.IN, Pin.PULL_UP), level=esp32.WAKEUP_ALL_LOW)
    else:
        esp32.wake_on_ext0(pin=None)

# 3. Optional: hardware PMU shutdown (skips machine.deepsleep() when both flags are True)
can_pmu_off = True
can_wake_after_pmu_off = True

def power_off():
    pmu.shutdown()
```

## Related

- [PowerManager API reference](../frameworks/power-manager.md)
- [DisplayManager API reference](../frameworks/display-manager.md)
- [BatteryManager API reference](../frameworks/battery-manager.md)
