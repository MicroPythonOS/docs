# PowerManager

`PowerManager` owns the display's power state: automatic dimming and turning
the screen off when nothing happens. It also holds wake locks so an activity
that must stay visible, such as a game or a video player, keeps the screen on.
Brightness and backlight hardware live in
[DisplayManager](display-manager.md).

## Import

```python
from mpos import PowerManager
```

`mpos.main` initializes the manager during boot, before the splash screen is
drawn. It reads the saved dim and off timeouts and starts a 1 Hz policy loop as
a boot service.

## Behaviour

- With no input for 30 seconds the backlight dims to 30% of the user's
  brightness from [DisplayManager](display-manager.md).
- With no input for 1 minute the backlight turns off.
- The first touch wakes the screen through a transparent overlay that swallows
  that touch, so the control underneath is not activated. A key does the same
  where the board's keys are part of an LVGL group; boards without a group
  still wake the screen on the next policy tick, and that key also reaches the
  app.
- Both timeouts are settings (`Screen Dim` and `Screen Off`); `Never` disables
  either. If the dim timeout is not shorter than the off timeout, dimming is
  disabled so the off timeout is not changed silently.
- A display with an on/off backlight pin does not offer dimming: it only turns
  off and on. Boards without backlight control (such as the desktop build) hide
  the settings and do not run the policy.

## API

```python
PowerManager.get_state()            # STATE_ACTIVE, STATE_DIM or STATE_OFF
PowerManager.get_dim_timeout()
PowerManager.get_off_timeout()

PowerManager.wake()
PowerManager.dim()
PowerManager.sleep_now()
PowerManager.notify_user_activity()

PowerManager.acquire_wake_lock(owner)
PowerManager.release_wake_lock(owner)
PowerManager.has_wake_lock()

PowerManager.add_event_listener(callback)
PowerManager.remove_event_listener(callback)

PowerManager.register_wake_source(source_id, label, default=True)
PowerManager.get_available_wake_sources()
PowerManager.get_enabled_wake_sources()
PowerManager.is_wake_source_enabled(source_id)

PowerManager.woke_from_deep_sleep()
PowerManager.get_wake_cause()
PowerManager.get_fast_wake_app(prefs=None)
PowerManager.is_time_valid()

PowerManager.suspend(duration_ms=None)
PowerManager.deep_sleep(until=None)
PowerManager.power_off()
```

`PowerManager.reload_settings()` re-reads the dim and off settings and wakes
the screen if it was dimmed or off.

`PowerManager.suspend(duration_ms)` stops the current activities, asks the
board to arm its wake sources, and enters deep sleep. `duration_ms` is a
timer wake fallback; omit it to rely on the board's wake sources only.
`PowerManager.deep_sleep(until)` sleeps until `until` (Unix epoch seconds) and
returns immediately if that time has already passed. On non-ESP32 builds both
methods return without sleeping.

On a deep-sleep reset, `PowerManager.get_fast_wake_app(prefs)` returns the
configured `auto_start_app` fullname when one is set (excluding HowTo).
`mpos.main` uses it to skip the boot splash and launcher and start that app
directly, falling back to the normal boot sequence if the app is unavailable.

## Power events

Boards with a PMU deliver hardware events through the manager. Listeners are
synchronous callables that receive the event name:

```python
def on_power_event(event):
    print("power event:", event)

PowerManager.add_event_listener(on_power_event)
```

| Event | Meaning |
|-------|---------|
| `power_key_short` | The board's power key was pressed briefly. |
| `power_key_long` | The board's power key was held. |
| `charger_inserted` | External power (VBUS) was connected. |
| `charger_removed` | External power (VBUS) was removed. |
| `battery_low` | The battery reached the low-battery threshold (5%). |
| `screen_off` | The screen entered the off state. |
| `screen_on` | The screen woke from the off state. |

The event names are also available as
`PowerManager.EVENT_POWER_KEY_SHORT`, `EVENT_POWER_KEY_LONG`,
`EVENT_CHARGER_INSERTED`, `EVENT_CHARGER_REMOVED` and `EVENT_BATTERY_LOW`.

When `battery_low` arrives and the battery is at or below 5%,
`PowerManager` raises one high-priority notification with ID
`system.battery_low`. The notification is cleared automatically once the
battery charge rises above 5%, so a later drop raises it again. On the
T-Watch S3 Plus the short power key toggles the screen through `PowerManager`
instead of switching the PMU rails directly.

## Keeping the screen on

Set `keep_screen_on = True` on an activity:

```python
from mpos import Activity

class PlayerActivity(Activity):
    keep_screen_on = True
```

Activities that render their own frames through `NativeActivity` hold a wake
lock automatically while resumed. Other code can use
`PowerManager.acquire_wake_lock("owner")` and release it with the same owner
string.

An activity can override `onScreenOff(self)` and `onScreenOn(self)` to pause
work while the screen is off. `NativeDisplay.flush()` also skips rendering
while `PowerManager.get_state()` is `STATE_OFF`, and the notification-bar
timers pause until the `screen_on` event.

## Board backend

A board can assign its own backend before boot finishes when it needs custom
power-off or inactivity behaviour:

```python
from mpos import PowerManager

class MyBackend:
    def power_off(self): ...
    def prepare_suspend(self): ...
    def get_inactive_time(self): ...
    def trigger_activity(self): ...

PowerManager.backend = MyBackend()
```

Every method is optional. `get_inactive_time()` and `trigger_activity()` fall
back to `mpos.ui.main_display` when the backend does not implement them.

`PowerManager.power_off()` stops the current activity, calls the board
backend's `power_off()` hook when present, and enters deep sleep on ESP32 (or
exits the process on desktop). The power button in the drawer uses this path.

A backend can also declare `can_pmu_off()` and `can_wake_after_pmu_off()`.
When both return true and the `power_off()` hook succeeds, `PowerManager`
leaves the shutdown to the hook (for example an AXP2101 `shutdown()`) instead
of calling `machine.deepsleep()`. The default backend reads `power_off`,
`can_pmu_off` and `can_wake_after_pmu_off` from the active board module.

`prepare_suspend()` is called before `PowerManager.suspend()` or
`PowerManager.deep_sleep()` enters deep sleep. It should arm the board's wake
sources, such as external GPIO wake pins. The T-Watch S3 Plus arms its PMU
interrupt pin so PWR wakes the watch; the Waveshare 1.54 and unPhone arm their
power-switch wake pins.

## Settings

The Settings app shows these rows when the display supports backlight control:

| Row | Key | Default |
|-----|-----|---------|
| Screen Dim | `screen_dim_timeout` | 30000 ms |
| Screen Off | `screen_off_timeout` | 60000 ms |
| Wake Sources | `wake_sources` | Board defaults (shown only when the board registers wake sources) |

Boards register the wake sources they support with
`PowerManager.register_wake_source(source_id, label, default=True)` (such as
`WAKE_POWER_BUTTON`, `WAKE_TOUCH`, and `WAKE_WRIST_RAISE`). When `wrist_raise`
is enabled, the policy loop checks the accelerometer while the screen is off
and wakes on a down-to-face-up tilt. `woke_from_deep_sleep()`,
`get_wake_cause()` (`"none"`, `"timer"`, `"pin"`, `"touch"`, `"ulp"`,
`"unknown"`), and `is_time_valid()` report deep-sleep wake state after boot.

Display Brightness belongs to [DisplayManager](display-manager.md). All keys
live in `com.micropythonos.settings`.

## See also

- [Power Management guide and case studies](../apps/power-management.md)
- [DisplayManager](display-manager.md)
- [BatteryManager](battery-manager.md)
