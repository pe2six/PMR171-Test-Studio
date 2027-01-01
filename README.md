# PMR-171 Test Studio

An independent experimental local virtual PMR-171 firmware test environment for the OpenPMR community. Studio runs application firmware in Renode; the actual firmware draws the virtual LCD and processes receive signals. It is not the official OpenPMR firmware project, a firmware editor or updater, or a physical RF or calibration instrument.

## Current community preview: v1.3.21

- [Release notes and all downloads](https://github.com/pe2six/PMR171-Test-Studio/releases/tag/v1.3.21)
- [Complete Linux candidate ZIP](https://github.com/pe2six/PMR171-Test-Studio/releases/download/v1.3.21/PMR171-Test-Studio-1.3.21-Focused-Receive-Linux-Candidate.zip)
- [Universal AMD64 installer (.deb)](https://github.com/pe2six/PMR171-Test-Studio/releases/download/v1.3.21/pmr171-emulator_1.3.21-1_amd64.deb)
- [OpenPMR test.19 compatibility evidence (Studio 1.3.20)](https://github.com/pe2six/PMR171-Test-Studio/releases/download/v1.3.21/PMR171-Test-Studio-1.3.20-OpenPMR-test19-Compatibility.zip)
- [SHA-256 checksums](https://github.com/pe2six/PMR171-Test-Studio/releases/download/v1.3.21/SHA256SUMS.txt)

### Highlights

- Firmware-led receive, native virtual controls, saved WAV/IQ or authorized KiwiSDR capture and replay; 42 receiver directory entries with filtering and manual URL.
- Automatic FT8/FT4 slot synchronization when the native screen and timestamp/recording permit it. Longer receive replay and audio A/B comparison.
- 19-mode receive selection matrix across 2 m and 70 cm; firmware comparison, modeled receive checks and diagnostic JSON.
- Virtual USB CDC receive tuning/readback for compatible manual-port clients. Companion/Dashboard GUI validation and read-only settings descriptors are outstanding.
- Universal Linux AMD64 installer, desktop launcher and five-language navigation.
- Theme editor, updater UI and unqualified legacy options removed to keep the environment focused.

Thanks to Matt (@picocryptfan) and the OpenPMR development team for their valuable feedback, technical input and cooperation, including the Renode USB model findings and receive-testing priorities.

### Latest verified firmware

[OpenPMR test.19](https://github.com/picocryptfan/openpmr/releases/tag/v1.0-beta1-test.19) was successfully exercised with Studio 1.3.20: 38/38 supported native mode/frequency pairs, eight native FT8 messages from a real recorded KiwiSDR slot, synthetic FT4 decoding and virtual USB native readback. The 1.3.21 cleanup passed targeted regression checks with test.19: native browser FT8 (eight messages, 720,000 frames, zero DMA errors), 433 MHz LSB readback and UI/navigation in five languages. The two FreeDV cases are no longer applicable; mode selection and decode performance are different checks.

### Install and run

The universal .deb targets Debian 12/13 and Ubuntu 22.04/24.04/26.04 (64-bit Intel/AMD; dependency resolution previously verified, not native installation on every distro). Download the raw firmware separately from [OpenPMR](https://github.com/picocryptfan/openpmr/releases). Stop an earlier Studio instance, then install from the download folder:

```bash
sudo apt update
sudo apt install ./pmr171-emulator_1.3.21-1_amd64.deb
pmr171-emulator
```

Use sudo only for APT. See the complete ZIP for installation instructions, editable package source, verification reports and third-party notices. Windows and online builds are outside this Linux preview.

Headless FT8 regression testing remains available:

```bash
pmr171-replay FW-NEW.bin slot.iq --output ft8-test
```

Use a raw firmware BIN and one aligned 15-second 48 kHz S16LE I/Q slot at virtual codec IF. Inspect the native LCD screenshot: successful I/Q delivery alone is not a decoder verdict.

## Limitations

This is virtual receive and software testing. It does not certify physical RF, transmit power or protection, GPS hardware operation, safe flashing or calibration. Do not select a real radio's serial port. No firmware BINs, private recordings or private PCB photographs are redistributed. Older releases remain available under [Releases](https://github.com/pe2six/PMR171-Test-Studio/releases).

Please report Studio version, OS, firmware SHA-256, steps and reviewed JSON/screenshots. Do not share private calibration or unpublished firmware.
