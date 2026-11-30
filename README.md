# USB4Apollo

![USB4Apollo logo](./images/usb4apollo_1.png)


**Use almost any USB gamepad on the Apollo Vampire V4 Standalone, A6000 and V4 based accelerators (Firebird, Icedrake, Manticore, Salamander and Phoenix).**

USB4Apollo is free firmware for the [Adafruit Feather RP2040 with USB Type A Host](https://www.adafruit.com/product/5723). Plug your controller into the Feather, plug the Feather into the V4, and the V4 sees a standard ApolloJoypad.

By Todd Gill / [Retro Frog](https://retrofrog.net). Built on [JoypadOS](https://github.com/joypad-ai/joypad-os).

---

## Why you need it

The V4's USB port only works with a handful of gamepads, such as the official ApolloJoypad. Most other controllers do nothing when plugged in.

The reason is that the V4's USB host is very minimal. It skips the normal USB setup that every PC and console does. It sets an address, then immediately starts reading 8-byte ApolloJoypad reports from endpoint 1. Almost every controller expects to be set up first, so the V4 never gets any data from it.

USB4Apollo sits in the middle:

- **Controller side:** the Feather acts as a full USB host. It sets up your controller properly and reads its buttons and sticks.
- **V4 side:** the Feather presents itself as an ApolloJoypad, ready from power-up, which is exactly what the V4 expects.

## What you need

| Part | Notes |
| --- | --- |
| [Adafruit Feather RP2040 with USB Type A Host](https://www.adafruit.com/product/5723) (product 5723) | The only supported board. Other RP2040 boards won't work with this firmware. |
| Male USB-C to Male USB-A cable | Feather to the V4 |
| A USB gamepad | See [Controllers](#controllers) |
| Case (optional) | See [3D-printable case](#3d-printable-case) |

## Installing the firmware

1. Download the latest `.uf2` file from the [Releases](../../releases) page.
2. Hold the **BOOT** button on the Feather while plugging it into your computer with USB-C.
3. A drive called **RPI-RP2** appears.
4. Drag the `.uf2` file onto that drive. The Feather restarts by itself when the copy finishes.

To update later, repeat the same steps with the new `.uf2`.

## Connecting

1. Plug your controller into the Feather's **USB-A** port.
2. Plug the Feather's **USB-C** port into the USB Controller port on the V4 via the USB-C to USB-A cable.
3. Press a button on the controller. The LED changes to show it's connected.

You can plug controllers in and out while it's running.

> ⚠️ **Never plug the Feather's USB-A port into the V4 or a computer.** That port puts out 5 V to power your controller. Only the USB-C port goes to the V4.

### LED

| LED | Meaning |
| --- | --- |
| Flashing/Strobing Blue | No controller detected |
| Steady Blue | Controller connected |

## Button mapping

Face buttons map by **position**, not by the letters printed on them, so the layout feels the same on any controller.

| Controller | V4 / CD32 |
| --- | --- |
| South button (Xbox A, PlayStation ✕, Nintendo B) | Button 1: Red (Fire) |
| East button (Xbox B, PlayStation ○, Nintendo A) | Button 2: Blue |
| West button (Xbox X, PlayStation □, Nintendo Y) | Button 3: Green |
| North button (Xbox Y, PlayStation △, Nintendo X) | Button 4: Yellow |
| L1 / LB | Button 5 |
| R1 / RB | Button 6 |
| L2 / LT | Button 7 |
| R2 / RT | Button 8 |
| Select / Back / Share | Button 9 |
| Start / Menu / Options | Button 10 |
| L3 (left stick click) | Button 11 |
| R3 (right stick click) | Button 12 |
| Left stick | Joystick X/Y |
| D-pad | Hat switch, and also moves the joystick when the left stick is centred |
| Right stick | Z/Rz axes |

### Right stick as face buttons

The right stick also presses the face buttons, which is handy for games that want a second set of directions:

| Right stick | Presses |
| --- | --- |
| Up | North (Yellow) |
| Down | South (Red) |
| Left | West (Green) |
| Right | East (Blue) |

Diagonals press both buttons. The right stick still sends its Z/Rz axes as well.

## Controllers

USB4Apollo supports the wired USB controllers that JoypadOS supports, including many generic USB HID gamepads.


**Limits:**

- Supports wired USB controllers and wireless controllers that use USB dongles. USB hubs are not supported; plug the controller/adapter straight into the Feather.
- One controller at a time.
- Some controllers draw more power than the Feather can supply, such as ones with strong rumble or lots of lighting.

If a controller isn't detected or some buttons are wrong, please [open an issue](../../issues) with the controller's name and its USB VID:PID. On a Mac you can find these in **System Information → USB. On Windows, open Device Manager, right-click the controller (under Human Interface Devices), choose Properties → Details, and set Property to Hardware Ids: the top line shows VID_xxxx&PID_xxxx.**.

## 3D Printable Case

I have also designed and provided a 3d printable case for the Adafruit Feather to protect it from accidental shock and damage. It's a 2 piece snap together design. The adafruit sits down into the the bottom half and the top snaps on. Visible through the top is the controller connectivity LED. Also the boot button is pressable as there is a flexible button press lever integrated into it. 

The case has a bottom shell piece and 2 different top pieces: A single color option and one with a multicolor if you want the USB4APOLLO logo in color. For the multicolor top shell piece, use the "Split to Objects" feature in your slicer and then assign a color to each letter. 

All 3 STLs (bottom and both top pieces are here in the Repo. 



## Licence

Firmware: USB4Apollo is a modified version of JoypadOS, licensed under the Apache License 2.0 (see LICENSE-firmware-Apache-2.0.txt). The firmware also includes the Raspberry Pi Pico SDK, TinyUSB, Pico-PIO-USB, tusb_xinput and BTstack; their licences are in THIRD_PARTY_NOTICES.md. BTstack's licence allows non-commercial use only, so the firmware may be shared freely but not sold.


"Joypad" and JoypadOS product names are trademarks of Robert Dale Smith. USB2Apollo is an independent project and is not affiliated with or endorsed by the JoypadOS project, Apollo Computer or Adafruit.

Provided free of charge, with no warranty. Use at your own risk.
