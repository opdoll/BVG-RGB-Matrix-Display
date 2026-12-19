# BVG Departure Board

A small LED matrix board that hangs on my wall and shows the next departures from my local
BVG bus stop, the same way the real BVG displays look. Two 64x32 panels chained
together, driven by an ESP32-S3. It refreshes every 20 seconds.

## The API

The board pulls departures from a [vbb-rest](https://github.com/derhuerst/vbb-rest) instance
that I run myself:

```
https://api.geeek.me
```

The board only calls this endpoint with:

```
{base}/{stopId}/departures?results=20&duration=60
```

## Parts

- Waveshare ESP32-S3 RGB Matrix Driver Board
- 2x P2.5 indoor full colour LED module, HUB75, 160x80 mm, 64x32 pixels
- PD3.0/PD3.1/QC3.0 trigger module, USB-C to DC, set to 5V (default)
- KCD1 rocker switch, 10x15 mm
- 8x M3x15m screws
- 20 AWG wire
- 10x 1x12mm metal dowels


## Enclosure
The enclosure of the display is 3d printed and can be exported for printing from [OnShape](https://cad.onshape.com/documents/7885710a4ac61a76b0b889bf/w/181f37430ff08b797c198d12/e/a03642cf91fd5442cb6dc1c8?renderMode=0&uiState=6b030b05474f868438afe0a6). 

The main enclosure part can be printed in one part if enough space is available on the 3d printer (325mm). Alternatively is can be printed in two parts, which are attached using metal dowels and ca glue or epoxy. The same goes for the USB C trigger module, which is held in place with a tab printed separately.

Power goes straight to the panels and the driver board from the trigger module, through
the rocker switch, not using the onboard usb c connector.

## Flashing

The board is flashed using PlatformIO. The board definition is in `boards/` and needs to be adapted if a different board is used.

```bash
pio run -t upload
```

Serial monitor runs at 115200:

```bash
pio device monitor
```

If the board doesn't show up as a serial device, hold BOOT while plugging in the USB-C cable.

## Config

Everything is set up over wifi, there's nothing to hardcode.

On first boot the board opens a wifi access point called **BVG-Display-Setup**. Once connected,
the config page should open by itself, otherwise go to `192.168.4.1`. Pick your wifi and
fill in the rest of the config.

| Field | What it does |
| --- | --- |
| Stop ID | VBB stop id, e.g. `900086107`. Look it up at `/locations?query=...` on the API |
| Lines | Comma separated, e.g. `221,125`. Leave empty for all lines |
| Directions | Comma separated, has to match the direction string exactly. Empty for all |
| Brightness | 1-255, default 50 |
| API endpoint | Only if you're not using the default |

After it connects, the board shows its IP address for a couple of seconds. The same config
page stays reachable at that address, so you can change the stop or brightness later without
resetting anything. Settings are stored in NVS and survive a reboot.

## Pictures

![img_powered.jpeg](images/img_powered.jpeg)
![img_front.jpeg](images/img_front.jpeg)
![img_back.jpeg](images/img_back.jpeg)
![img_wiring_1.jpeg](images/img_wiring_1.jpeg)
![img_wiring_2.jpeg](images/img_wiring_2.jpeg)

## TODO

- show error codes on display
- enable single panel support
- show api requests in web ui (for debugging)
- idea: add flashing for bus if less than 30 seconds away
- for cancelled bus/train stop using planned time as fall back, edit json filter instead to remove them
