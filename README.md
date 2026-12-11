# BARROT Bluetooth Linux Fix 🐧

A fix for BARROT Bluetooth USB adapters on Linux.

## Tested hardware
- Adapter: BARROT Bluetooth 6.0
- USB ID: 33fa:0012

## Tested system
- Linux Mint 21.3
- Kernel: 5.15.0-208-generic
- Driver: btusb

## The problem
The USB adapter was detected, but the Bluetooth controller failed to initialize.

## The solution
A backport of the BARROT Bluetooth fix was applied to the Linux btusb driver.

## Patch
See `barrot-btusb-fix.patch` in this repository.

## Credits
Original patch author: Arkadiusz Bokowy.

This repository documents testing and application of the fix on Linux Mint.
