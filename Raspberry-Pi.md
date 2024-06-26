Raspberry Pi (RPi)

# Emulation

To [virtualise a RPi](https://gist.github.com/plembo/c4920016312f058209f5765cb9a3a25e) [on Windows](https://www.minitool.com/partition-disk/qemu-for-windows.html):

1. Install [QEmu](https://www.qemu.org/) to emulate the ARM CPU
2. Add the Qemu directory to the `PATH` environment variable
3. Get [Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/) Lite 64-bit image
4. Create a drive:

```bash
qemu-img create -f qcow2 rpi.img 4G
```

Run the [ARM system emulator](https://www.qemu.org/docs/master/system/target-arm.html)

TODO this doesn't work yet

```bash
qemu-system-arm -machine raspi2b -m 1G -smp 4 -boot order=dc -hda rpi.img -cdrom "C:\Users\cs1jsth\Downloads\2024-03-15-raspios-bookworm-arm64-lite.img"
```