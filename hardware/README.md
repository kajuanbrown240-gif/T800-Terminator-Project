# Raspberry Pi hardware and software

Place the **actual tested source code** here; none has been copied from the Raspberry Pi automatically.

## Previously reported hardware progress

- Raspberry Pi 4 Model B booted with monitor/keyboard; SSH from Windows PowerShell worked.
- Two LED eyes blinked/worked; one eye used BCM GPIO22. Confirm the other GPIO from the active tested script, do not infer.
- USB webcam detected and initial still image captured.
- External speaker connected; sound and voice behavior are being developed/tested.

## Add before publishing

1. `src/` scripts and a `requirements.txt` reflecting tested versions.
2. Wiring diagram including BCM pin names, grounds, series resistors, audio and webcam connections.
3. `docs/SETUP.md` with safe OS installation, SSH, dependencies, camera and audio setup.
4. Optional `config-examples/` containing **placeholder-only** example settings.
5. Unit/hardware-test instructions and brief working demonstration.

Never commit API keys, passwords, SSH keys, Wi-Fi credentials, `.env` files, private images, or machine-specific logs.
