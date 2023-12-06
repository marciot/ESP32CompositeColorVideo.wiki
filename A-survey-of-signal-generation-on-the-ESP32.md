# Projects Demonstrating Broadcast Techniques

## Cnlohr's ESP8266 Demo (NTSC, B&W and Color)

Video    | Color? | Audio | Sketch?
---------|--------| ------|---------
I2S, DMA | Yes    | No    | No

Cnlohr demonstrated the broadcast transmission of NTSC to a nearby TV set, first in B&W, then in color.

This project uses the I2S bus and DMA buffers to shift out those buffers at 80Mhz. No digital-to-analog
conversions are used, instead the 1-bit samples are used to approximate a signal via FFT.

- https://hackaday.com/2016/01/31/tv-transmitter-uses-esp8266/
- https://github.com/cnlohr/channel3
- http://cnlohr.github.io/channel3/web/page/index.html
- [Broadcasting Analog TV on an ESP8266](https://www.youtube.com/watch?v=SSiRkpgwVKY)
- [Broadcasting COLOR Channel 3 on an ESP](https://www.youtube.com/watch?v=bcez5)

## Alexander12827 port of Cnlohr's ESP8266 Demo

Video    | Color?  | Audio | Sketch?
---------|---------| ------|---------
I2S, DMA | Unknown | No    | Yes

Alexander12827/chlib got portions of cnlohr's demo to run in the Arduino IDE

- https://github.com/Alexander12827/chlib

## Bitluni's AM Transmitter

Video    | Color?  | Audio       | Sketch?
---------|---------| ------------|---------
N/A      | N/A     | I2S, DAC    | Yes

Bitluni demonstrates sending out samples via the DAC at ~13MHz to transmit AM modulated audio

- https://github.com/bitluni/ESP32AMRadioTransmitter
- https://bitluni.net/am-radio-transmitter

# Projects Demonstrating Non-Broadcast Techniques

## DavidAntliff's ESP32 Digitally Controlled Oscillator

Video    | Color?  | Audio        | Sketch?
---------|---------| ------------ |---------
N/A      | N/A     | RMT, LED_PWM | No


DavidAntliff demonstrates how to generate square waves from 10Hz to tens of MHz using the RMT and LED_PWM
perhipherals

- https://github.com/DavidAntliff/esp32-dco

## Bitluni's NTSC Composite (NTSC, B&W)

Video    | Color?  | Audio        | Sketch?
---------|---------| ------------ |---------
I2C, DAC | N/A     | No           | Yes

Bitluni demonstrates how to generate B&W NTSC graphics using the ESP32 and demonstrates the rendering of
3D meshes.

- https://bitluni.net/esp32-composite-video

## Bitluni's Composite Video and Audio (NTSC, B&W)

Video    | Color?  | Audio        | Sketch?
---------|---------| ------------ |---------
I2C, DAC | N/A     | Timer        | Yes

Bitluni's demonstrates how to use a timer interrupt to write audio samples.

- https://bitluni.net/esp32-composite-audio

## Bitluni's Color PAL (PAL, Color)

Video    | Color?  | Audio        | Sketch?
---------|---------| ------------ |---------
I2S, DAC | Yes     | Timer        | Yes

Bitluni demonstrates how to generate a color PAL signal.

-- https://bitluni.net/esp32-color-pal

## Bitluni's Space Shooter (PAL, Color)

Video    | Color?  | Audio        | Sketch?
---------|---------| ------------ |---------
I2S, DAC | Yes     | Timer ISR    | Yes

Bitluni demonstrates how to make a small arcade game.

-- https://github.com/bitluni/ESP32SpaceShooter

## rossumur's and PeterBarrett1976's ESP-8-BIT (NTSC/PAL, Color)

Video                       | Color?  | Audio        | Sketch?
----------------------------|---------| -------------|---------
Audio PPL ISR, I2S DMA, DAC | N/A     | LED PWM      | Yes

Rossumur and Peter Barrett demonstrate how to use the Audio PPL peripheral to generate a color carrier
in both PAL and NTSC, but end up having to use the LED PWM hardware for audio.

- https://github.com/rossumur/esp_8_bit
- Datasheet: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/ledc.html
- Arduino: https://github.com/espressif/arduino-esp32/blob/master/cores/esp32/esp32-hal-ledc.h

## Siesta0123 Port (NTSC, Color)

Video                   | Color?  | Audio        | Sketch?
------------------------|---------| -------------|---------
Audio PPL, I2S DMA, DAC | Yes     | No           | Yes

Siesta0123 was able to adapt Bitlumi's original PAL color routines to work with NTSC. Although the code is
very different from ESP32_8_BIT, it seems to also work by enabling the Audio PPL. As a consequence, it
suffers from the same audio limitation as the former.

- https://github.com/siesta0123/DawnOfAV

## FabGL (NTSC/PAL, Color)

FabGL now supports many different NTSC and PAL standards

https://www.reddit.com/r/esp32/comments/un8rx1/fabgl_now_supports_pal_ntsc_composite_video/
https://github.com/fdivitto/FabGL/blob/1ad27134a17275dafe86a685be7389d7a49339fb/src/devdrivers/cvbsgenerator.cpp

## Jan Ostman's Audio Hacking on the ESP8266

Video                       | Color?  | Audio        | Sketch?
----------------------------|---------| -------------|---------
N/A                         | N/A     | I2S          | Yes

Jan Ostman demonstrates how to perform [[pulse-density modulation]] (PDM) on the ESP8266 to generate sounds.

- https://www.hackster.io/janost/audio-hacking-on-the-esp8266-fa9464

# Projects repackaging these demos into a library

## ESP_8_BIT_composite (NTSC/PAL, Color)

This project adapts the ESP_8_BIT code for use with the AdaFruit GFX library. Adapts the SEGA emulator's
256 x 240 framebuffer with rgb332 colors

- https://github.com/Roger-random/ESP_8_BIT_composite

## ESPCompositeColorVideo (NTSC/PAL, Color)

This project adapts the ESP_8_BIT code to add NTSC color to Bitluni's previously published demos. Adapts
the Atari emulator's 336 x 240 framebuffer with Atari's 255 color palette

- https://github.com/marciot/ESP32CompositeColorVideo


[pulse-density-modulation]: https://en.wikipedia.org/wiki/Pulse-density_modulation