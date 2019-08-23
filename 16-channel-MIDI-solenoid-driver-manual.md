Sources for this board are located here: https://github.com/willemcvu/midi-solenoid-driver/tree/master/hardware/midi-solenoid-driver

![3d-view](https://raw.githubusercontent.com/willemcvu/midi-solenoid-driver/master/hardware/midi-solenoid-driver/3d.JPG)

![annotated-front](https://raw.githubusercontent.com/willemcvu/midi-solenoid-driver/master/hardware/midi-solenoid-driver/front.JPG)

# Product Specifications
* Switching type: low-side FETs with flyback protection diodes
* Number of channels: 16
* Operating voltage range: 8-20VDC (caps + LM7805 rated to 25V maximum, you can try your luck above 20V but I don't recommend it)
* Maximum current per channel, continuous: 2.5A
* Maximum current per channel, peak: 8A
* Maximum current per fuse (two fuses, each responsible for half of the 16 channels): 15A
* Data input format: 3.3V UART, 38.4k baud, carrying standard MIDI messages
* Maximum number of daisy-chained boards: 5
* Maximum cable length between boards: 8in

# Wiring/connections
* Power in
  * First, connect the power in to the green two-connection terminal block by the fuses. Be sure to connect positive to the side labelled with a plus on both the front and back silkscreen of the PCB. __If you reverse-voltage your board, you won't be getting a replacement!__
* Solenoids
  * Next, connect the solenoids you'd like to control to the large green output terminal block, in pairs, starting on the left at channel 1. Channel "1" is the lowest note, channel "16" is the highest note.
    * __Note:__ This direction can be changed by changing and reflashing the board firmware. I will add a flag to the firmware at some point to allow this to be done very easily.
* Data cables
  * Once power and solenoids are connected, it's time to connect data cables between boards, as well as to a data source.
  * The correct cables to use are straight-wired RJ11 data cables. 6P6C, 6P4C, and 6P2C cables (6, 4, and 2 populated conductors, respectively) will all work fine.
    * __Note:__ Until I release a new version of this board with an RS485 interface, it is very important that you use straight-wired data cables. Reverse-wires chords, typically used for phones, will not work and have a possibility of damaging the boards. In order to check whether a cable is straight-wired or reverse-wired, look at the wire colors inside the crimp connectors on each end. If holding the cable such that both ends are next to each other with the clip the same direction, a straight-wired cable will have the same color wires from left to right on one end vs the other. If the colors are reversed from one end vs the other when holding the ends in the same orientation, you have a reverse-wired cable. Here's a good visual demonstration: https://www.showmecables.com/blog/post/telephone-cables
  * Direction does not matter here - data can be fed in to the left or right sides of the driver board, and it will work the same either way.

# DIP switch configuration
__Eventually, I plan on making a simple page that tells you the proper DIP switch configuration from a couple simple drop-downs.__
The DIP switches are read upon power-up of the board. Re-configuring switches while the board is powered up will not take effect until the board is powered off and then on again.
* Lowest MIDI note
  * The large DIP switch with 8 positions selects the lowest MIDI note that the board responds to via a binary value. This note is the note that channel 1 on the board responds to, and all other channels are the consecutive notes above this.
  * MIDI notes have numbers associated with them, from 0 for C0 up to 128 for C8. In order to set the lowest note a board responds to:
    1. Determine the MIDI number of the note you'd like to program as the lowest note: ![midi note table unsw.edu.au](https://newt.phys.unsw.edu.au/jw/graphics/notes.GIF)
    2. Convert that number to a binary value (note: Google decimal to binary converter).
    3. Start from the switch for bit 0 (2nd from the right). Flip this switch up if the right-most binary digit is a one, down if it is a zero. Moving left digit-by-digit, flip each switch like-wise. If there are less digits in your binary number than there are switches, then flip the remaining switches down, since those higher bits are zeros.
 * MIDI channel
    * The small four-position DIP switch selects the MIDI channel that the board responds to. MIDI channels range from 0 to 15 (referred to by some software as 1-16 instead of 0-15). These switches are configured in the same way as the MIDI note switches are configured. For example, to set the board to respond to channel 5 (binary value: `0b0101`), set the switches from left to right as down, up, down, up.

# Programming + flashing firmware with the Arduino IDE
The board uses the AtMega328PB microcontroller, and the firmware is written using the Arduino IDE. The firmware is located in this repo at `/firmware/midiSolenoidDriver/`.

In order to reflash firmware, either for assembling your own board, or for flashing custom firmware, you'll need an ISP programmer. I personally use the SparkFun Pocket AVR Programmer, part number PGM-09825, and this guide will assume you're using a similar usbtinyisp programmer.

1. Follow the "how to install" guide for MCUdude's MiniCore package: https://github.com/MCUdude/MiniCore#boards-manager-installation
2. Open this board's firmware in the Arduino IDE.
3. Open __Tools > Board__ and under __MiniCore__, select __ATmega328__.
4. Under __Tools__, set the following options:
    1. __Bootloader > No__
    2. __Clock > 8 MHz internal__
    3. __Variant > 328PB__
    4. __Programmer > USBtinyISP__
5. Connect the ISP programmer to the ISP programming port + your computer's USB port.
6. If this is a brand-new, never-flashed chip (aka, you made your own board), then select __Tools > Burn Bootloader__ to set the proper fuses on the Atmega328PB.
7. You can now upload Arduino code using __Sketch > Upload Using Programmer__.