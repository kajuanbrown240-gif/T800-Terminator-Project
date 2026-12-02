# Project layout and requirements

## Physical arrangement

1. Printed T-800 head sits at the front, separate from the electronics enclosure.
2. Raspberry Pi 4 Model B sits inside the circular printed enclosure **behind** the head.
3. Both red 5 mm LEDs mount at the eye sockets. The wiring should run inside protected paths toward a discreet rear skull exit and onward to the enclosure.
4. No physical attachment between skull and Pi enclosure; allow detachable, strain-relieved cable connections.

## Electronics

- Raspberry Pi 4 Model B; Raspberry Pi OS on 64-bit ARM (`aarch64`) in past electronics testing.
- Two 5 mm red through-hole LEDs from a kit labeled 2.0–2.2 V nominal forward voltage.
- Each LED requires an appropriately rated current-limiting resistor; do not wire LEDs directly across supply rails.
- USB webcam and external speaker.
- Leave access for Pi's four USB ports, Ethernet, both micro-HDMI ports, USB-C power, audio connector, GPIO header, CSI/DSI, microSD, and expansion/service needs.

## Next build stages

- Verify final CAD source file and exported STL/3MF are up to date.
- Check actual Pi port openings against cable and connector dimensions.
- Test print LED holders or small skull eye regions before full skull printing.
- Test-fit base/lid and all fastening hardware.
- Assemble, connect, test, and document.
