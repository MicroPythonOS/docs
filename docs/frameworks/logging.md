# Logging

MicroPythonOS keeps its log in RAM and reads it out when asked, the way
Android's `logcat` does. A badge usually has no cable attached, so a warning
that scrolls past on the UART is lost; the RAM buffer keeps the last lines
until you want them.

## Reading the log

```python
import mpos
print(mpos.logcat())     # the recent lines, newest last
mpos.clear_log()         # start over
```

Over the serial port, the host tool has an action for it:

```sh
python3 scripts/mpos_controller.py logcat --serial-port /dev/ttyACM0 --no-reset
```

## What goes where

By default:

| Level | RAM log | UART |
|-------|---------|------|
| `debug` | no | no |
| `info` | yes | no |
| `warning` | yes | no |
| `error`, `critical` | yes | yes |

Only errors reach the UART, so a board that cannot start still says why on the
cable, while routine boot chatter (timing warnings, driver ids) no longer
interleaves with a host that is talking to the REPL. `print()` output is not
logging and still goes to the UART unchanged.

## Configuring it

`mpos.log.setup()` installs the handlers and can be called again to change the
levels:

```python
import logging
from mpos import log

log.setup(uart_level=logging.DEBUG)          # send everything to the cable
log.setup(memory_level=logging.DEBUG)        # keep debug lines in RAM too
```

The RAM buffer holds `mpos.log.MAX_LINES` lines (128) and is not written to
flash, so it disappears on reset. Apps log the usual way:

```python
import logging
logger = logging.getLogger(__name__)

logger.warning("battery at %s%%", level)
```

Remember that `mpy-cross -O` strips `if __debug__:` blocks from the frozen
firmware, so wrap development-only `logger.debug()` calls in that guard.
