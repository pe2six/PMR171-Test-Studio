# PMR-171 Test Studio

An independent experimental virtual PMR-171 and firmware test environment for the OpenPMR community. It runs firmware in Renode and supports virtual front-panel controls, firmware comparison, automated receive tests, virtual transmit diagnostics, FT8 receive testing and theme editing. It is not the official OpenPMR firmware project.

## Download

See [Releases](https://github.com/pe2six/PMR171-Test-Studio/releases) for installation packages, English documentation and checksums. The community test edition targets Debian 13 and Ubuntu 22.04 on 64-bit Intel/AMD. The standalone HTML colour editor also works in modern Windows browsers; the Linux virtual radio itself is not a Windows application.

Download the firmware BIN separately from [OpenPMR](https://github.com/picocryptfan/openpmr/releases). The tested reference is [test.16](https://github.com/picocryptfan/openpmr/releases/tag/v1.0-beta1-test.16).

## Important limitations

Virtual results do not certify physical RF behaviour, transmit power, protection, calibration migration or safe flashing. Keep virtual theme outputs in the virtual environment. Native Ubuntu installation has not been re-tested for 1.3.11. No firmware BINs or private PCB photographs are redistributed.

Please include the Studio version, OS, firmware SHA-256, steps and reviewed diagnostic JSON or screenshots when reporting issues. Do not share calibration, EEPROM dumps or unpublished firmware.

See the Community ZIP for installation instructions, editable package source and third-party notices.
