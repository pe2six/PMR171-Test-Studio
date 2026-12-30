# PMR-171 Test Studio

An independent experimental virtual PMR-171 firmware test environment for the OpenPMR community. It runs firmware in Renode and supports virtual front-panel controls, firmware comparison, automated receive tests, recorded I/Q, digital mode decoding and theme editing. It is not the official OpenPMR firmware project or a firmware updater.

## Current community preview: v1.3.16

- [Release notes and all downloads](https://github.com/pe2six/PMR171-Test-Studio/releases/tag/v1.3.16)
- [Complete Linux Community Candidate ZIP](https://github.com/pe2six/PMR171-Test-Studio/releases/download/v1.3.16/PMR171-Test-Studio-1.3.16-Community-Candidate.zip)
- [Real KiwiSDR FT8 verification pack](https://github.com/pe2six/PMR171-Test-Studio/releases/download/v1.3.16/PMR171-1.3.16-Real-KiwiSDR-FT8-Verification.zip)
- [SHA-256 checksums](https://github.com/pe2six/PMR171-Test-Studio/releases/download/v1.3.16/SHA256SUMS.txt)

### Highlights

- Integrated KiwiSDR capture with 42 selectable receivers, region filtering and manual URL entry; KiwiClient is included in the installer.
- Receive-only I/Q replay up to 120 seconds, firmware PCM audio export and A/B comparisons.
- Synchronized FT8 testing, manual replay for additional digital modes, front-panel controls, improved navigation, desktop launcher and read-only calibration inspection.
- A real 7.074 MHz KiwiSDR I/Q recording replayed through exact OpenPMR test.16 produced eight visible native FT8 messages, seven matching an independent host decoder; all 720,000 I/Q frames arrived with zero DMA errors. This verifies the virtual decode path, not physical RF sensitivity.
- USB update functionality is intentionally removed. Use official OpenPMR update procedures for a physical radio.

### Headless FT8 regression testing

The installed `pmr171-replay` command works independently of the browser:

```bash
pmr171-replay FW-NEW.bin slot.iq --output ft8-test
```

Supply a raw firmware BIN and one 15-second 48 kHz S16LE I/Q slot at the virtual codec IF. The output includes a native LCD screenshot and JSON receipt. Inspect the screenshot for actual decoding; a successful transport receipt alone is not a decoder verdict.

## Compatibility and installation

The Linux community package targets Debian 12/13 and Ubuntu 22.04 on 64-bit Intel/AMD. Ubuntu 22.04 installation of 1.3.16 was confirmed by the author; the exact Debian and Ubuntu package launchers were tested on a Linux cloud host. Debian 12 container support was independently reported for 1.3.11. The standalone HTML colour editor also works in modern Windows browsers; the Linux virtual radio itself is not a Windows application.

Download the firmware BIN separately from [OpenPMR](https://github.com/picocryptfan/openpmr/releases). The tested reference is [test.16](https://github.com/picocryptfan/openpmr/releases/tag/v1.0-beta1-test.16). See the Community ZIP for installation instructions, editable package source, verification reports and third-party notices. Older releases remain available on the [Releases page](https://github.com/pe2six/PMR171-Test-Studio/releases).

## Important limitations

Virtual results do not certify physical RF behaviour, transmit power, protection, calibration migration or safe flashing. Keep virtual theme outputs in the virtual environment. No firmware BINs or private PCB photographs are redistributed.

Please include the Studio version, OS, firmware SHA-256, steps and reviewed diagnostic JSON or screenshots when reporting issues. Do not share calibration, EEPROM dumps or unpublished firmware.
