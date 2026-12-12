# hfeasy
Firmware for devices using the HF-LPx100 or LPB130 modules.

You can contribute to this project by:
- Developing code and submit PR's
- Posting photos/info to support new devices
- Sending beer money to Revolut tag [@ljalves](http://revolut.me/ljalves) (or click)

# Implemented Features:
* MQTT client
* HTTP config, control and status webpages

After flashing hfeasy, open web page:
  * http://\<deviceip\>/
* HTTP control:
  * status: http://\<deviceip\>/state
  * on: http://\<deviceip\>/state?sw=1
  * off: http://\<deviceip\>/state?sw=0
* Timers:
  * http://\<deviceip\>/timer
* Export the whole configuration (HFeasy settings, WiFi, IP, NTP, crontab...) as JSON:
  * http://\<deviceip\>/export (also the *Export config* link on the main page)
  * the WiFi SSID and keys are not exported; the file still contains the MQTT and web login passwords in clear text: keep it safe
* Import a configuration exported by `/export`:
  * http://\<deviceip\>/import (select the JSON file; network settings - WiFi mode, IP, DNS, access point, web login - are only imported if the box is checked)
  * nothing is written to flash until you click *Save to flash and restart*
* Export the module web pages partition ("customized webpage" of the module web server):
  * http://\<deviceip\>/webexport (downloads `hfeasy-webpage.bin`)

# Recovery mode
  * The device will reset config options and change to AP mode so that you can re-configure it.
    * Module: Toggle the switch 6 or more times within 3 sec
    * Plug: Press and hold the switch for more than 3 sec

# Known supported devices
* Wifi Plug ([Ankuoo REC](http://www.lumitek.cn/en/productsd.php?pid=1095), [Ankuoo NEO](https://www.ankuoo.com/products/?sort=1))

![Wifi Plug](http://www.lumitekgroup.com/upload/2015062911265369.jpg)

* Wifi Module (http://www.lumitek.cn/en/productsd.php?pid=1093)
![Wifi Module](http://www.lumitekgroup.com/upload/2015062315503112.jpg)

* US Wall Dimmer (AW51011D)
<img src="https://images-na.ssl-images-amazon.com/images/I/413UPchrIfL._SL1000_.jpg" width="400">

* US Wall Switch (AW51011) (https://github.com/ljalves/hfeasy/issues/12)

* G-Homa (https://github.com/ljalves/hfeasy/issues/26)

* Any LPB100/LPT100F/LPB130 device should be supported using the custom config option


# Devices supported with manual config:

* Orvibo S20 WiWo-S20-E2 (https://github.com/ljalves/hfeasy/issues/21)

* Mill panel heaters using an HF-LPT120A module are **not** supported by the
  current firmware images. The HF-LPT120A is a different module family from
  the LPB100/LPT100F and LPB130 modules HFeasy builds for; see
  [Adding support for a new device](#adding-support-for-a-new-device) below.
  Do not flash an LPB100/LPT100F/LPB130 image onto an HF-LPT120A.

# Adding support for a new device

Use this checklist to verify whether a device can run HFeasy and to collect
the information needed to add a preset for it. Flashing alternative firmware
into a mains appliance can leave it unusable and is done at your own risk:
only open the device with power removed and isolated, and stop if you cannot
record how it is wired before changing anything.

## 1. Identify the module first

* Read the exact marking on the WiFi module (for example `HF-LPB100`,
  `HF-LPT100F` or `HF-LPB130`) and count its pins. A photo of the marking is
  the most useful thing you can post in an issue.
* Match it against the module types in the SDKs shipped in this repository:
  * `boards/lpxx00` (SDK 1.52, `sdk/1.52/include/hfgpio.h`): LPB100 (0),
    LPT100 (1), LPT200 (2), LPB105 (3), LPT100F (4).
  * `boards/lpb130` (SDK 4.13, `sdk/4.13/include/hsf/hfgpio.h`): LPB130 (0),
    LPT230 (1), LPT130 (2), LPT330 (3), LPB135 (4), LPT130B (5).
* If the module is not in either list, HFeasy cannot run on it as it stands:
  supporting it means porting to a new SDK and board directory (kernel
  library, linker layout, flash/upgrade image format and GPIO pin map), not
  just adding a device preset. Do not try to flash an image built for another
  module family; the presence of the module's own `/iweb.html` upgrade page
  does not mean an HFeasy image is accepted by that module.

## 2. Record the hardware before flashing anything

* Photograph the module marking, both sides of the board and every cable
  before disconnecting anything, and note the device model.
* Identify, by continuity/measurement with the device unpowered, which module
  pins connect to: the relay (or dimmer) drive, the push/toggle button, the
  LEDs and the buzzer if fitted. Pin numbers used in HFeasy are module pin
  numbers (1 to the module pin count), not SoC GPIO numbers; `src/gpio.c`
  translates them per module type.
* Also note whether each LED/relay output is active low: presets encode this
  with `GPIO_INV_LED1`, `GPIO_INV_LED2` and `GPIO_INV_RELAY` (see
  `src/gpio.h`).
* Note the stock settings (module name, WiFi mode) before replacing the
  firmware. HFeasy's `/webexport` page only backs up the web pages partition
  once HFeasy itself is running; it is not a backup of the stock firmware.

## 3. Test with the custom config before adding a preset

For LPB100/LPT100F/LPB130 devices a preset is only a convenience:

1. Build the matching board (see [Building](#building)), flash it through the
   module web upgrade page (`/iweb.html`) from any browser (no Windows
   flashing tool is needed for the supported modules), then open
   `http://<deviceip>/`.
2. On the *Device* page (`/config`) select `custom`.
3. On the *GPIO* page (`/config_gpio`) set the module type and the pin
   numbers measured in step 2 (`f0` to `f9`: LED1, LED2, relay, button push,
   button toggle, button up, button down, buzzer, dimmer I2C clock/data),
   plus the active-low checkboxes that apply.
4. Click *Save changes to flash and restart*, then test: `/state?sw=1` and
   `/state?sw=0`, the physical button, the LEDs and recovery mode (see
   above). Export the working configuration at `/export` and keep the file;
   its contents are exactly what a preset has to reproduce.

## 4. Add a preset for a verified device

Once the custom config works, a preset is three coordinated edits (in that
order, which must match):

1. `src/config.h`: append `DEVICE_<NAME>` at the end of the device enum,
   just before `DEVICE_END`. Append only: the numeric value is stored in
   flash (and in exported configs), so inserting in the middle would change
   the meaning of existing devices' stored values.
2. `src/config.c`: append the matching row at the end of
   `gpio_default_config[]` (order: LED1, LED2, relay, button push, button
   toggle, button up, button down, buzzer, dimmer I2C clock, dimmer I2C data,
   module type, inverted-output flags), then add the matching `<option>` to
   `config_page` and the matching `device == N` "selected" argument in
   `httpd_page_config`, in the same position as the other entries.
3. `src/gpio.c` (only for a new module type): add the pin map for the module
   and extend `gpio_module_types[]` and `gpio_module_nrpins[]` (and
   `NR_MODULES`); `hfeasy_gpio_init` translates module pin numbers through
   the map into `hf_gpio_fid_to_pid_map_table`. Then offer the new module
   type on the GPIO config page (`config_page_gpio` in `src/config.c`).
   Existing module types need no change here.

Then build, select the new preset on the *Device* page, save to flash and
restart, and repeat the tests from step 3. Config import already
range-checks the `device` value against `DEVICE_END`, so no change is needed
there.

When opening an issue for a new device, post: a close-up photo of the module
marking, photos of the board, the pin map measured in step 2 (including
active-low outputs), and confirmation that the custom config from step 3
works, ideally with the exported `/export` JSON attached.

## Mill heaters and the HF-LPT120A

Mill panel heaters (issue #48) use an HF-LPT120A, a DIP10 module based on the
MC300 SoC (http://www.hi-flying.com/hf-lpt120a). It is not an LPB100,
LPT100F or LPB130 and is not in either SDK list above, so no current HFeasy
image runs on it and there is no pin preset that can change that.

HF-LPT120A pins (from the HF-LPT120A manual):

| Pin | Name | Notes |
| --- | --- | --- |
| 1 | GND | |
| 2 | DVDD | +3.3V |
| 3 | nReload | can be configured as GPIO_2 |
| 4 | EXT_RESETn | module reset, active low |
| 5 | UART0_RX | GPIO_19 |
| 6 | UART0_TX | GPIO_20 |
| 7 | GPIO_5 | also UART1_TXD |
| 8 | GPIO_6 | also UART1_RXD |
| 9 | GPIO_3 | can be configured as nReady |
| 10 | GPIO_15 | can be configured as nLink |

In a Mill heater the module does not drive a bare relay output the way the
plugs and wall modules above do: it is connected to the heater's own control
board, which handles the buttons, display and thermostat, and the module
communicates with that board over its UART pins (check continuity on your
model; heater generations differ). Making local control work in place would
therefore need, in addition to an HF-LPT120A SDK port (step 1), an
implementation of the heater controller's UART protocol. Projects that
remove the HF-LPT120A and replace it with a different SoC speaking that
protocol to the heater board are a separate approach, outside this firmware.

The manufacturer flashing tools for the HF-LPT120A are Windows programs; that
does not affect the supported modules above, whose HFeasy images are built as
described under [Building](#building) (on Linux for the LPB130, see
`boards/lpb130/tools/build.sh`) and flashed from a browser through
`/iweb.html`.

# Building

Select the board for a Makefile build:

```
BOARD=lpb130 make
BOARD=lpxx00 make
BOARD=lpxx00 make clean
```

The LPXX00 Makefile uses Keil MDK ARMCC through Wine. Override `WINE` or
`KEIL_ARMCC_BIN` if needed.

Output in `build/lpb130/`:
* `HFEASY.bin`: serial upload image
* `HFEASY_UPGRADE.bin` (or the `--name` file): image to upload through the web interface

Intermediate build artifacts are stored in `build/obj_${BOARD}/`.



# Aternative auto-build for lpb130

Linux or WSL (Debian/Ubuntu), no root needed. From the repository root:

```
bash boards/lpb130/tools/build.sh --setup     # once: arm-none-eabi-gcc 7-2018-q2, make, 32bit loader
bash boards/lpb130/tools/build.sh             # build
bash boards/lpb130/tools/build.sh --name HFEASY_WEB_UPGRADE_LPB130_V11.bin   # custom name for the web upgrade file
bash boards/lpb130/tools/build.sh --songs   # with the buzzer melodies (they do not fit the LPB130 flash: the size check fails there; for other modules)
```


Tools are installed in `~/.hfeasy-tools` (override with `HFEASY_TOOLS`). The build runs in a temporary copy, so a repository path containing spaces is fine.


# Firmware
* [Releases](https://github.com/ljalves/hfeasy/releases/)

* [Old download place](https://drive.google.com/open?id=1HWl-QiYM2u8lW9TAv1M6Kr9DPkj1_wRG)
* hfeasy 0v7
  * Changes:
    * MQTT fixes: Publish state when sub and pub topics are different
* hfeasy 0v6
  * Changes:
    * Added WiFi LED config option (under /config)
    * US wall dimmer module is now supported
* hfeasy 0v5
  * Changes:
    * Due to limited webpage size, config was split in 2 pages (/config and /config_mqtt)
    * Added "HTTP auth" config option (sets authentication ON for all webpages)
    * Increased switch debounce time (should fix random turn ons/offs)
    * /state webpage changed to JSON format - if your setup parses the previous webpage output, you need to change it.
* hfeasy 0v4
  * Changes:
    * Added more status (hostname and uptime)
    * Fixed missing HTTP headers
    * More robust switch debouncer for on/off module
* hfeasy 0v3
  * Changes:
    * Added MQTT QoS setting
    * Added module hostname setting
    * Added on/off countdown timers (http://\<ip\>/timer)
* hfeasy 0v2
  * Changes:
    * Added MQTT authentication
    * Added recovery mode for both devices: press the switch 6 times withing 2 sec and the device enters AP mode and resets config
    * Added buzzer driver (for on/off module only). Right now just for fun, try: http://\<ip\>/state?tone=3 (dont go > 21)
* haeasy 0v1
  * Initial release

* Original firmware:
  * Also available on the gdrive folder + factory webpage .bin

# Device info
All devices have a hard-coded firmware flash webpage at: http://\<deviceip\>/iweb.html

This webpage allows to configure the device wifi parameters and flash new firmware.
No matter which firmware you flash, this webpage is always there (make the device almost "unbrickable").

There is another webpage at: http://\<deviceip\>/

In here you can setup the wifi parameters, change the access user/pass and flash new firmware too.
The access to there webpages is password protected.
The user/pass defaults to admin/admin.
If you upgrade to the latest official firmware, the user/pass is changed to admin/Lumlink@100

# TODO
* Add dayly/weekly timers (configurable by webpage)
* ... and suggestions are welcome (open an issue)

## Default module web pages

`boards/lpb130/web/hfeasy-webpage.bin` is a backup of the default web partition of the module (see `boards/lpb130/web/README.md`), to restore a module whose web access was broken by "Upgrade customized webpage".
