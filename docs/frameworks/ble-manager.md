# BLEManager

`BLEManager` wraps the MicroPython `bluetooth` module for Bluetooth Low Energy apps: lifecycle, multi-listener IRQ routing, scanning with filters, connectable advertising, a multi-service GATT server, a GATT client and a desktop simulation mode.

On the desktop build there is no `bluetooth` module, so `BLEManager` automatically uses the in-memory simulation backend (`mpos.testing.mocks.MockBluetooth`). `BLEManager.is_simulation()` reports whether simulation mode is active. It is used for GUI tests and for running apps in the emulator.

## Import

```python
from mpos import BLEManager, GattClient, GattServer, ScanResult
```

## Lifecycle

```python
if not BLEManager.is_available():
    print("No Bluetooth on this board")

try:
    BLEManager.activate()
except OSError as e:
    print("Bluetooth unavailable: %s" % e)
```

- `activate()` powers the controller on and installs the manager's IRQ dispatcher. Calling it when the radio is already active is a no-op.
- `acquire(owner_tag)` claims the shared radio for an app or service and activates it. It returns `True` when the claim succeeds and `False` when another owner already holds the radio. Acquiring the same tag again is idempotent.
- `release(owner_tag)` drops that owner's claim. The manager deactivates the radio only when the last owner releases it; releasing an unknown tag returns `False`.
- `deactivate()` stops scanning and advertising, notifies the GATT server and clients, and powers the controller off immediately. Do not call it from an IRQ callback or a `GattClient` callback triggered by one: on NimBLE those callbacks run on the host task that `active(False)` waits for, so the call would deadlock. Use `acquire()`/`release()` from lifecycle hooks such as `onResume`/`onPause`, and raise or schedule work outside the callback.
- `is_active()` reads the current radio state.
- `get_ble()` returns the underlying `bluetooth.BLE()` or mock object when an app needs a raw feature such as `config("mac")`.

## IRQ routing

```python
def handler(event, data):
    if event == BLEManager.IRQ_SCAN_RESULT:
        addr_type, addr, adv_type, rssi, adv_data = data
        print(BLEManager.mac_str(addr), rssi, adv_data)

BLEManager.register_irq(handler)
BLEManager.unregister_irq(handler)
```

`register_irq()` adds a listener without replacing other listeners; each handler is isolated so an exception in one does not stop the others. All event constants match the MicroPython `bluetooth` module (`IRQ_SCAN_RESULT`, `IRQ_SCAN_DONE`, `IRQ_CENTRAL_CONNECT`, `IRQ_CENTRAL_DISCONNECT`, `IRQ_GATTS_WRITE`, `IRQ_GATTC_*`, ...).

Transient NimBLE buffers are copied before handlers run: `addr` and `adv_data` on scan results, `payload` on notifications/reads, and UUIDs are rebuilt as `bluetooth.UUID` objects on hardware (or kept as bytes in simulation). For return-value events (`IRQ_GATTS_READ_REQUEST`, `IRQ_L2CAP_ACCEPT`, `IRQ_GET_SECRET`, `IRQ_SET_SECRET`) the first non-`None` return value from the handlers is returned to NimBLE.

The GATT server/client dispatch and the recursion guard happen inside the manager; apps only need to listen to the events they care about.

## Scanning

```python
BLEManager.clear_scan_results()
BLEManager.add_scan_filter(service_uuid=0xB1E3)
BLEManager.start_scan(duration_ms=5000, interval_us=30000, window_us=30000, active=True)

for result in BLEManager.get_scan_results():
    print(BLEManager.mac_str(result.addr), result.rssi, result.parsed_ad)

BLEManager.stop_scan()
```

A `ScanResult` has `addr_type`, `addr`, `rssi`, `adv_data` and `parsed_ad`. The manager retains the latest advertisement and scan response separately per `(addr_type, addr)`, bounded alongside the 64 results, and combines them before filtering and parsing. A name, service UUID or manufacturer field that arrives only in an active-scan response therefore matches filters and stays in the stored result when the next advertisement arrives. `adv_type == 0x04` is treated as the scan response; other advertisement types update the advertisement slot. Results are deduplicated by `(addr_type, addr)`, updated to the latest RSSI/combined data and capped at 64 entries. `duration_ms=0` scans continuously until `stop_scan()`; otherwise `IRQ_SCAN_DONE` clears `is_scanning()`.

`add_scan_filter()` narrows what is stored and delivered to IRQ handlers. Filters are OR-ed; each filter can combine `mac`, `name` (substring of complete or short name), `service_uuid` (16/32/128-bit, matched at the exact advertised UUID width) and `manufacturer_id`. `clear_scan_filters()` resets them.

## Advertising

```python
adv_data = BLEManager.ad_build([
    BLEManager.ad_service_uuid(0xB1E3),
    (BLEManager.AD_TYPE_SHORT_NAME, b"Badge"),
])
BLEManager.start_advertising(interval_us=100000, connectable=True, adv_data=adv_data)
BLEManager.stop_advertising()
```

`start_advertising()` accepts either raw `adv_data`/`resp_data` or the convenience `name` and `service_uuid` arguments. Advertising is connectable by default. `is_advertising()` tracks whether advertising is currently active, so it becomes `False` as soon as a central connects or `stop_advertising()` is called. After a central disconnects, the manager automatically restarts advertising with the exact same payload, interval and connectable flag unless `auto_restart=False` or a handler has stopped advertising.

## Suspend and resume

Another framework (for example Wi-Fi provisioning) can pause BLE without losing the app's setup:

```python
if BLEManager.suspend("com.example.provisioning"):
    ...
    BLEManager.resume("com.example.provisioning")
```

`suspend(owner_tag)` saves advertising configuration, scan state and filters, then stops both. Only the same owner tag can resume. `resume()` returns `False` when another owner holds the suspension.

## GATT server

```python
server = BLEManager.create_gatt_server()
server.add_service(
    0xB2E4,
    [
        (0xB2E5, BLEManager.FLAG_WRITE, 128),  # (uuid, flags, optional buffer size)
        (0xB2E6, BLEManager.FLAG_READ | BLEManager.FLAG_NOTIFY),
    ],
    on_handles=lambda handles: ...,
    owner_tag="com.example.app",
)
handles = server.register()

def on_write(conn_handle, value_handle, value):
    print("write:", conn_handle, value_handle, value)

server.on_write(on_write, value_handle=handles[0][0])
server.on_read(lambda conn, handle: b"current value", value_handle=handles[0][1])
server.notify(conn_handle, handles[0][1], b"hello")
```

- `add_service(uuid, characteristics, on_handles=None, owner_tag=None)` batches services and characteristics before a single `register()`. A characteristic entry is `(uuid, flags)` or `(uuid, flags, buffer_size)`. `on_handles` receives that service's value handles. 32-bit GATT UUIDs are expanded to the Bluetooth 128-bit base form (`xxxxxxxx-0000-1000-8000-00805F9B34FB`) before registration, matching what ATT reports to clients and avoiding the pinned NimBLE 32-bit UUID conversion bug.
- `remove_owner(owner_tag)` removes previously added services before registration; apps can rebuild their own services without touching others.
- `register()` returns the handles as a tuple of tuples and is idempotent. Before reusing cached handles it probes the hardware; if NimBLE was power-cycled behind the manager's back the probe fails, the stale handles are dropped and the services are registered again.
- `on_write(callback, value_handle=None)` routes by handle and falls back to the default callback. The callback receives `(conn_handle, value_handle, value)` with the value already read from the GATT table.
- `on_read(callback, value_handle=None)` runs on `IRQ_GATTS_READ_REQUEST`. Returning `bytes` writes the value and answers status 0; returning an `int` passes that status back to NimBLE.
- `read()`, `write(value_handle, data, send_update=False)`, `notify()`, `indicate()` and `set_buffer()` are thin helpers over the GATT table. `is_registered()` reports whether the server is currently registered.
- `deactivate()` clears the server's callbacks because the handles are no longer valid; set them again when reactivating. Service definitions stay until `remove_owner(owner_tag)` removes them before registration.

## GATT client

```python
client = BLEManager.create_gatt_client()
client.addr_type = 0
client.addr = BLEManager.mac_bytes("aa:bb:cc:dd:ee:ff")
client.target_service_uuid = 0xB2E4
client.target_char_uuid = 0xB2E5
client.on_char_done = lambda c: c.write(c.value_handle, b"hello", response=True)
client.on_write_done = lambda c: c.disconnect()
client.on_notify = lambda c, handle, data: print("notify", handle, data)
client.on_error = lambda c, message: print("error:", message)
client.connect()
```

A client owns one connection and discovers the target service and characteristic automatically when `target_service_uuid` / `target_char_uuid` are set. Callbacks:

| Callback | Signature | When |
| --- | --- | --- |
| `on_connect` | `(client)` | Connection established |
| `on_disconnect` | `(client)` | Local or remote disconnect, exactly once; `BLEManager.deactivate()` resets connections without calling it |
| `on_service_done` | `(client)` | Service discovery finished |
| `on_char_done` | `(client)` | Characteristic discovery finished; `value_handle` is ready |
| `on_write_done` | `(client)` | Write finished (also called immediately for `response=False`, since NimBLE sends no write-done for write-without-response) |
| `on_read_done` | `(client, value_handle, payload)` | Read finished; payload is `None` on error |
| `on_notify` | `(client, value_handle, payload)` | Notification or indication for this connection |
| `on_error` | `(client, message)` | Timeout, discovery failure or non-zero GATT status |

Methods: `connect(addr_type=None, addr=None, timeout_ms=10000)` (the timeout is passed to NimBLE and a connect failure event reports `on_error("connect failed")`), `disconnect()`, `discover_services()`, `discover_characteristics(start, end)`, `read(value_handle)`, `write(value_handle, data, response=True)` and `close()`. A second `connect()` while connected, connecting or busy raises `RuntimeError` without changing the existing target; `discover_*`, `read()` and `write()` during a pending connect return `False` without cancelling it. A cancelled or timed-out connect records the attempt and disconnects a late `IRQ_PERIPHERAL_CONNECT` for that address rather than leaking an unowned link. `is_connected`, `is_busy` (true while connecting, with a deadline watchdog that cancels the pending connect) and `value_handle` are properties. `last_status` holds the last GATT status and `error` the last error message. `disconnect_on_error` defaults to `True`.

Characteristic discovery appends `(end_handle, value_handle, props, uuid)` to `characteristics`, matching MicroPython's `IRQ_GATTC_CHARACTERISTIC_RESULT` layout (`conn_handle, end_handle, value_handle, properties, uuid`). Service and characteristic UUID matching normalizes 16/32-bit Bluetooth UUIDs to their 128-bit base form, so a 32-bit target matches a compliant peer that reports the equivalent 128-bit UUID.

Always call `close()` when done: it disconnects if needed and removes the client from the manager's listener list.

## AD, MAC and UUID helpers

```python
BLEManager.ad_field(ad_type, data)                  # one framed AD field (bytes)
BLEManager.ad_build([(ad_type, data), ...])         # <= 31 bytes, raises ValueError if too long
BLEManager.ad_build([pre_framed_bytes, ...])        # pre-framed fields are accepted too
BLEManager.ad_parse(adv_data)                       # dict type -> bytes, or list for repeated types
BLEManager.ad_name("Badge", short=False)            # (ad_type, name)
BLEManager.ad_service_uuid(uuid, complete=True)     # (ad_type, LE bytes) for 16/32/128-bit
BLEManager.ad_service_data(uuid, data)              # (AD_TYPE_SERVICE_DATA_*, LE uuid + data)
BLEManager.ad_manufacturer(company_id, data)        # (0xFF, company id LE + data)

BLEManager.mac_str(addr)                            # "aa:bb:cc:dd:ee:ff"
BLEManager.mac_bytes("aa:bb:cc:dd:ee:ff")
BLEManager.mac_compare(a, b)

BLEManager.uuid_bytes(val)                          # int / "B2E4" / "6E40..." / bytes -> LE bytes
BLEManager.uuid(val)                                # bluetooth.UUID on hardware, value in simulation
BLEManager.uuid_eq(a, b)                            # normalizes int, string, bytes and UUID
```

The helper functions return `(ad_type, payload)` tuples that can be passed straight to `ad_build()`. `ad_name()` truncates names longer than 29 bytes on a UTF-8 character boundary and returns `AD_TYPE_SHORT_NAME` when truncation occurs, while `ad_build()` raises `ValueError` when the complete set of fields would exceed 31 bytes so oversized advertising data cannot silently reach the radio. `uuid()` expands 32-bit UUIDs to 16-byte 128-bit base form on hardware and in simulation; `uuid_eq()` treats 16/32-bit Bluetooth UUIDs and their 128-bit base forms as equal, while advertisement UUID filtering stays width-exact.

## Simulation

On the desktop and in tests, `BLEManager.Simulation` drives the mock backend directly:

```python
BLEManager.Simulation.reset()
BLEManager.Simulation.set_scan_results([
    (0, b"\x11\x22\x33\x44\x55\x01", 0, -42, adv_bytes),
])
BLEManager.Simulation.inject_scan_result("aa:bb:cc:dd:ee:02", -55, adv_bytes)
BLEManager.Simulation.inject_central_connect(1, b"\x01\x02\x03\x04\x05\x06")
BLEManager.Simulation.inject_gatt_write(1, value_handle, b"payload")
BLEManager.Simulation.inject_gatt_notify(1, value_handle, b"payload")
BLEManager.Simulation.inject_central_disconnect(1)
```

`reset()` restores the manager to a clean, uninitialized state. `inject_central_connect` / `inject_central_disconnect` fire the corresponding manager events; `inject_gatt_write` and `inject_gatt_notify` exercise the GATT server/IRQ paths.

For a GATT client, set `BLEManager.get_ble().gattc_services` (tuples `(start_handle, end_handle, uuid)`) and `.gattc_characteristics` before `connect()` (the mock connects immediately by default). Characteristic fixtures are 5-tuples `(def_handle, end_handle, value_handle, props, uuid)` or 4-tuples `(end_handle, value_handle, props, uuid)`, so definition, end and value handles stay distinct. `._auto_emit_connect = False` holds the connection pending until `emit_peripheral_connect()` is called, which is useful for testing timeouts and cancelled connects.

## Apps using BLE

`ScanBluetooth` and `BLE Debug` in `internal_filesystem/apps/` are the reference ports. Both use `BLEManager` rather than opening `bluetooth.BLE()` directly, acquire the radio in `onResume` and release their owner tag in `onPause`, so they run in simulation mode on the desktop and never power off a radio owned by another app or background service. `BLE Debug` is the swiss-army tool for development: scan with parsed advertisement details, advertise, run a GATT server with write/echo/notify, connect as a GATT client to discover, read and write characteristics, and watch an event log. It refuses to reuse a GATT table another owner already registered instead of power-cycling the radio.
