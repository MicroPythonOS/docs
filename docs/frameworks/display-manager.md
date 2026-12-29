# DisplayManager

`DisplayManager` owns display controls: the user's brightness, the hardware
backlight backend, and backlight capability detection. `PowerManager` applies
its temporary dim and screen-off brightness overrides through
`DisplayManager`; display geometry and density remain in
[DisplayMetrics](display-metrics.md).

## Import

```python
from mpos import DisplayManager
```

`mpos.main` initializes `DisplayManager` during boot, before `PowerManager` and
before the splash screen is drawn. It reads the saved brightness, probes the
backlight, and applies the saved brightness.

## Behaviour

- `display_brightness` is the user's target brightness, 0 to 100 (default
  100). It is stored in `com.micropythonos.settings`.
- At init, `DisplayManager` briefly sets the backlight to 30%, reads it back,
  and restores the original level. This detects whether the display has
  backlight control and whether partial levels work (dimming); a board backend
  can declare `supports_levels()` to skip the inference.
- Dimming and turning the screen off do not change `get_brightness()`. Setting
  the brightness while the screen is dimmed or off wakes it and applies the new
  level.
- The Settings Display Brightness row and the drawer brightness slider both
  route through `DisplayManager.set_brightness()`.

## API

```python
DisplayManager.has_brightness_control()  # True when the backlight can be controlled
DisplayManager.has_brightness_levels()   # True when partial brightness levels work (dimming)

DisplayManager.get_brightness()
DisplayManager.set_brightness(percent, persist=True)  # persists display_brightness, applies when active
DisplayManager.reload_settings()          # re-reads display_brightness and applies it when active
```

`has_brightness_control()` is `False` on boards without backlight control (such
as the desktop build). An on/off backlight pin has control but no levels, so
only turning the screen off and on is offered, not dimming or a brightness
slider.

## Board backend

The default backend drives `mpos.ui.main_display`. A board can assign its own
backend before boot finishes when it needs custom brightness handling:

```python
from mpos import DisplayManager

class MyDisplayBackend:
    def set_backlight(self, percent): ...
    def get_backlight(self): ...
    def supports_levels(self): ...  # optional: declare whether partial levels work

DisplayManager.backend = MyDisplayBackend()
```

`supports_levels()` is optional. Without it, `DisplayManager` infers level
support from the boot probe.

## Settings

| Row | Key | Default |
|-----|-----|---------|
| Display Brightness | `display_brightness` | 100 |

Screen Dim and Screen Off are owned by [PowerManager](power-manager.md). All
keys live in `com.micropythonos.settings`.

## See also

- [PowerManager](power-manager.md): dim/off policy, wake locks and power-off
- [DisplayMetrics](display-metrics.md): display size, DPI and density buckets
