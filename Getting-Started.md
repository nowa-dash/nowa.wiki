# Getting Started

## What you need

- A Raspberry Pi 3b or higher
- A touchscreen
- A microSD card or usb stick (At least 8GB but bigger if you want to store music or download a lot of software)

If usb boot isn't working please check [youtube](https://www.youtube.com/results?search_query=enable+usb+boot+on+raspberry+pi)

## Installation

1. Download the latest image from the [releases page](https://github.com/AlexJonker/rusty-dash/releases/latest).
2. Flash the image to the SD card with [Raspberry Pi Imager](https://www.raspberrypi.com/software/)

## First boot

The system auto-logs in as the `alarm` user on tty1 and starts the desktop (labwc + quickshell) automatically. The desktop menu offers a terminal and an exit option.

### Connecting to WiFi

Open the foot terminal and use NetworkManager:

```sh
nmtui
```

## Default credentials

| User | Password |
| --- | --- |
| `alarm` | `alarm` |
| `root` | `root` |

## Installing software

If you want to install more software you can do so by using the preinstalled aur helper [paru](https://github.com/Morganamilo/paru)