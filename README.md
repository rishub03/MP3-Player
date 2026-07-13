# Custom PCB MP3 Player (iPod Classic Inspired)

A bare-metal embedded systems project — custom PCB MP3 player 
built from scratch using STM32F411CEU6, KiCad 9.0, and Embedded C.

## Status
- [x] Schematic complete (ERC clean)
- [x] PCB layout complete (DRC clean)
- [x] Gerbers generated
- [ ] PCB ordered from JLCPCB
- [ ] Firmware development
- [ ] Working prototype

## Hardware
- **MCU:** STM32F411CEU6 (ARM Cortex-M4, 100MHz)
- **Audio DAC:** PCM5102A (I2S)
- **Headphone Amp:** TPA6132A2
- **Display:** 1.3" SH1106 OLED (I2C)
- **Storage:** MicroSD card (SPI, FAT32)
- **Input:** EC11 Rotary Encoder
- **Power:** LiPo 3.7V 2000mAh, TP4056 charging, DW01A protection
- **PCB:** 4-layer, 55×95mm, JLCPCB fabrication

## Firmware (Planned)
- Platform: STM32 HAL + FreeRTOS
- MP3 decoding, I2S audio output
- OLED UI, rotary encoder input
- FAT32 file system on SD card

## Tools
- KiCad 9.0 (Schematic + PCB)
- STM32CubeIDE
- Embedded C

## Author
Rishabh B — ECE Graduate, Chennai
