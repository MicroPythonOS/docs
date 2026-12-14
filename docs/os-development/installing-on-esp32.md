The easiest way to install on the ESP32 is using the [webinstaller](https://install.MicroPythonOS.com), of course.

But if you need to install a version that's not available there, or you built your own, then you can manually install it on an ESP32 device.

1. **Get the firmware**

    - Download a release binary (e.g., `MicroPythonOS_esp32_0.5.0.bin`)
    - Or build your own [on MacOS](../os-development/macos.md) or [Linux](../os-development/macos.md)

2. **Put the ESP32 in Bootloader Mode**

    If you're already in MicroPythonOS: go to Settings - Restart to Bootloader - Bootloader - Save.
    
    Otherwise, physically keep the "BOOT" (sometimes labeled "START") button pressed while powering up the board.
    This is explained in more detail at [the webinstaller](https://install.micropythonos.com/)
    
3. **Flash the firmware**

    ```
    ~/.espressif/python_env/idf5.2_py3.9_env/bin/python -m esptool --chip esp32s3 write_flash 0 firmware_file.bin
    ```

    Add the `--erase-all` option if you want to erase the entire flash memory, so that no old files or apps will remain.
    
    There's also a convenient `./scripts/flash_over_usb.sh` script that will attempt to flash the latest firmware that you compiled yourself.

4. **Access the MicroPython REPL shell**

    After reset, the REPL shell should be available on the serial line.
    
    Any serial client will do, but it's convenient to use the `mpremote.py` tool that's shipped with lvgl_micropython:
    
    ```
    ./lvgl_micropython/lib/micropython/tools/mpremote/mpremote.py
    ```

5. **Populate the filesystem** (only for development)

    In development, you probably want to override the "frozen" libraries and apps that are compiled in, and replace them with source files, which you can edit.

    This makes MicroPythonOS startup a lot slower, as the Python scripts have to be compiled at runtime instead of at build time.
    But once MicroPythonOS and the code you're testing has loaded, the speed will be normal again.

    There's a convenient script that will do this for you.
    
    Usage:

    <pre>
    ```
    ./scripts/install.sh
    ```
    </pre>

    <pre>
    ```
    ./scripts/install.sh com.micropythonos.about # to install one single app
    ```
    </pre>

    Make sure there is enough free space on the device (~3-4 MB) to fit the files. If needed, free up space from the REPL:

    ```
    import shutil ; shutil.rmtree("/roms")
    import shutil ; shutil.rmtree("/cache")
    ```

    On MacOS, the install.sh script needs: `brew install --cask serial`

    If you need to frequently update a small number of files, you can also update them manually, for example:

    <pre>
    ```
    ./lvgl_micropython/lib/micropython/tools/mpremote/mpremote.py cp internal_filesystem/lib/mpos/device_info.py :/lib/mpos
    ```
    </pre>

## Installing an OTA image over WiFi (no bootloader)

A built or downloaded `.ota` (the app-slot image, not the full 16 MB `.bin`)
can be installed by the OS that is already running, without bootloader mode
or a button dance:

```bash
python3 scripts/mpos_controller.py ota-install \
    http://192.168.1.232:8768/MicroPythonOS_esp32s3_0.24.0.ota \
    --serial-port /dev/ttyACM0 --no-reset \
    --wifi-ssid <ssid> --wifi-password <password>
```

The updater writes the inactive OTA slot, switches the boot partition and
reboots. Apps, preferences and the storage partition survive, and an image of
the version that is already running is accepted (the updater does not compare
versions), which is what makes CI artifacts testable. `--no-restart` writes the
slot and leaves the current image running.

The image must fit the inactive partition with the 4 KB block padding the
updater adds (on the ESP32-S3 the slot is 3,670,016 bytes). Bootloader,
partition-table and other full-flash changes still need the `.bin` and
step 2 above.

## Notes

- Ensure your ESP32 is compatible (see [Supported Hardware](../getting-started/supported-hardware.md)). If it's not, then you might need the [Porting Guide](../os-development/porting-guide.md).
