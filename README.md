# T-800 Terminator — Raspberry Pi + 3D Printing

A 3D-printed T-800-style head with two red LED eyes, a USB webcam and speaker, controlled by a Raspberry Pi 4 Model B. The Raspberry Pi sits in its own circular enclosure **separately behind** the head; wires run from the eye sockets toward the rear of the skull and into the enclosure. There is **no mechanical attachment** between skull and enclosure.

## Repository layout

- `hardware/` — Raspberry Pi scripts, examples, wiring documentation, setup instructions and tests.
- `design/` — Fusion 360 source designs, printable exports and CAD specifications.
- `docs/` — overall project design, build instructions, and progress.
- `photos/` — non-sensitive photographs and assembly progress.

## Status (documented, not independently hardware-tested)

| System | Progress |
| --- | --- |
| Pi 4 boots / SSH | Working in prior electronics session |
| Two LED eyes | Working in prior electronics session; GPIO22 used for one eye |
| USB webcam | Camera detected; image captured |
| Speaker / voice | Previously worked on; confirm latest tested scripts |
| Circular base | Fusion/Cursor CAD inspection reported PASS |
| Removable lid | Fusion/Cursor CAD inspection reported PASS |
| Skull LED openings | Planned for two 5 mm red LEDs; CAD not verified complete |
| Skull rear wire routing | Planned, not verified complete |
| Final 3D print and physical fit | Not yet confirmed |

## Confirmed base design details

- Base outside diameter **150 mm**, overall height **60 mm**.
- Nominal wall and floor thickness **4 mm**.
- Four Raspberry Pi mounting-hole centers on approximately **58 × 49 mm** pattern, with reported **Ø2.7 mm** holes.
- Four lid mounting bosses at *(±56, 0)* and *(0, ±56)* mm, reported **Ø16 mm**, with **Ø3.4 mm** M3 clearance holes.
- Vertical GPIO-cable exit targeted **12 × 20 mm**, with rounded corners. Other Pi port openings must be checked against actual connector geometry and board placement.
- Lid **Ø150 mm**, **4 mm** disk, locating lip **OD 141 / ID 133 mm**, **3 mm** lip height.
- Latest Cursor report stated 0 modeled assembly interferences; **physical fit remains untested**.

## Important

Actual `.f3d`, `.f3z`, `.stl`, `.3mf`, Raspberry Pi scripts and wiring photos are **not included in this starter archive**. Copy only the verified originals from Fusion/Cursor and the Pi into the appropriate folders before publishing the full project. Review everything for passwords, API keys, credentials, Wi-Fi details, private IP addresses and personal data before committing.

This repository is intended to be **public**. Before publishing any commit, review every file for API keys, passwords, SSH keys, Wi-Fi credentials, private network information, identifying photographs, and other personal data. Do not upload OS images, dependencies, caches, or credentials.
