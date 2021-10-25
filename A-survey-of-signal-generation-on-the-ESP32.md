# Projects Demonstrating Broadcast Techniques

## Cnlohr's ESP8266 Demo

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
