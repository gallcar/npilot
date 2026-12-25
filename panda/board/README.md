## Programming

```
./flash.py        # flash application
./recover.py      # flash bootstub
```

## Black Panda SCC2 startup forwarding (trial branch)

On this branch the normal F4 build enables startup forwarding. An updater
build from a detached checkout of this branch uses the same default.
Set `BLACK_PANDA_SCC2_STARTUP_FORWARDING=0` to build a comparison image with the
option disabled.

This trial is for a Black Panda with a connected harness and an existing
classic Hyundai SCC2 installation with the radar on CAN bus 2. The firmware
profile is selected at build time, independently of the app's SCC2 setting.

The candidate starts in `noOutput` and forwards received OEM traffic between
CAN buses 0 and 2 while in `noOutput` or `elm327`. The existing host TX rules,
relay fault handling, and heartbeat fallback to `silent` remain in effect.
The flag does not change Hyundai drive-mode safety or select SCC2 in the app.

On the bench, check cold boot and a power cycle in both harness orientations.
Verify that OEM traffic is forwarded before the host selects Hyundai safety,
host actuation is rejected in both initialization modes, and heartbeat loss
still disables forwarding and releases the relay.

## Debugging

To print out the serial console from the STM32, run `tests/debug_console.py`

Troubleshooting
----

If your panda will not flash and green LED is on, use `recover.py`.
If panda is blinking fast with green LED, use `flash.py`.

Otherwise if LED is off and panda can't be seen with `lsusb` command, use [panda paw](https://comma.ai/shop/products/panda-paw) to go into DFU mode.

If your device has an internal panda and none of the above works, try running `../scripts/reflash_internal_panda.py`.
