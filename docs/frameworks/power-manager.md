# PowerManager

`PowerManager` owns the display's power state: the user's brightness, automatic dimming and turning the screen off when nothing happens. It also holds wake locks so an activity that must stay visible, such as a game or a video player, keeps the screen on.

## Import

```python
from mpos import PowerManager
```

`mpos.main` initializes the manager during boot, before the splash screen is drawn. It reads the saved brightness and timeouts, checks whether the display supports real brightness levels, and starts a 1 Hz policy loop as a boot service.

## Behaviour

- With no input for 30 seconds the backlight dims to 30% of the user's brightness.
- With no input for 1 minute the backlight turns off.
- The first touch wakes the screen through a transparent overlay that swallows that touch, so the control underneath is not activated. A key does the same where the board's keys are part of an LVGL group; boards without a group still wake the screen on the next policy tick, and that key also reaches the app.
- Both timeouts are settings (`Screen Dim` and `Screen Off`); `Never` disables either. If the dim timeout is not shorter than the off timeout, dimming is disabled so the off timeout is not changed silently.
- A display with an on/off backlight pin does not offer dimming: it only turns off and on. Boards without backlight control (such as the desktop build) hide the settings and do not run the policy.

## API

```python
PowerManager.has_display_control()  # True when the display's backlight can be controlled
PowerManager.has_levels()           # True when partial brightness levels work (dimming)
PowerManager.get_state()            # STATE_ACTIVE, STATE_DIM or STATE_OFF

PowerManager.get_user_brightness()
PowerManager.set_user_brightness(percent)  # persists display_brightness, applies when active
PowerManager.wake()
PowerManager.dim()
PowerManager.sleep_now()
PowerManager.notify_user_activity()

PowerManager.acquire_wake_lock(owner)
PowerManager.release_wake_lock(owner)
PowerManager.has_wake_lock()

PowerManager.power_off()
```

`PowerManager.reload_settings()` re-reads the display settings and wakes the screen if it was dimmed or off.

## Keeping the screen on

Set `keep_screen_on = True` on an activity:

```python
from mpos import Activity

class PlayerActivity(Activity):
    keep_screen_on = True
```

Activities that render their own frames through `NativeActivity` hold a wake lock automatically while resumed. Other code can use `PowerManager.acquire_wake_lock("owner")` and release it with the same owner string.

## Board backend

The default backend drives `mpos.ui.main_display`. A board can assign its own backend before boot finishes when it needs custom brightness or power-off behaviour:

```python
from mpos import PowerManager

class MyBackend:
    def set_backlight(self, percent): ...
    def get_backlight(self): ...
    def power_off(self): ...

PowerManager.backend = MyBackend()
```

Every method is optional. A backend may also implement `supports_levels()` to declare whether dimming works instead of letting `PowerManager` probe it at boot. The probe briefly sets the backlight to 30%, reads it back and restores the original level before the splash screen is shown.

`PowerManager.power_off()` stops the current activity, calls the board backend's `power_off()` hook when present, and enters deep sleep on ESP32 (or exits the process on desktop). The power button in the drawer uses this path.

## Settings

The Settings app shows these rows when the display supports backlight control:

| Row | Key | Default |
|-----|-----|---------|
| Display Brightness | `display_brightness` | 100 |
| Screen Dim | `screen_dim_timeout` | 30000 ms |
| Screen Off | `screen_off_timeout` | 60000 ms |

All keys live in `com.micropythonos.settings`. The drawer's brightness slider uses the same `display_brightness` key and routes through `PowerManager.set_user_brightness()`.
