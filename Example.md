# Example
> Source File : [examples/MoveSTest.ino](https://github.com/UniQHW/NudeAudio_Move-S_Readable-BT-Controller/blob/master/examples/MoveSTest.ino)

### Note
The example has been written for Arduino boards, it should however run and function on devices that meet the [Microcontroller Boards Requirement List](https://github.com/UniQHW/NudeAudio_Move-S_Readable-BT-Controller/wiki/Requirements) with the exception of the embedded/internal LED (```LED_BUILTIN```) which may not be present on all devices. Shall this be the case, one may assign ```LED_BUILTIN``` to a pin controlling an external LED.

### Overview

The provided example file tests the libraries core functionality with nothing but serial logging and the embedded LED (```LED_BUILTIN```)

While paired, the following information is sprinted to the serial console :

```
Device has been paired
```

The incoming speaker volume is then polled for readings below 10, being loud and usually high pitched noises. If values below 10 have been detected, the internal board LED (```LED_BUILTIN```) remains ON.

---

During pairing mode, while intervaling/flashing the Bluetooth LED, the following information is printed to the serial console :

```
Awaiting device
```
The Arduino then polls for further changes

---

During pairing mode, with the Bluetooth LED off (aka in sleep mode), the following information is printed to the serial console :

```
Entered sleep mode
Awaiting device
```
The Arduino then polls for further changes