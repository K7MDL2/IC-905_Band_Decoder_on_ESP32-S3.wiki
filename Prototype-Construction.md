Jan 8, 2025

Got my aluminum box and started the construction of a prototype band decoder for the IC-905.  I plan to design a PCB following successful testing.

I found 3 small proto boards that fit into the enclosure PCB slots and I cut one in half to fit the length.  The CPU pin headers link the middle and half board together, and heavy bus wire links the last board (the IO interface board) to the group.  I am thinking I may design the PCB to do similar allowing the IO board to be swapped out for different types of drivers.  Hi-side, Low-side, both-sides, opto, etc.  Vertical heigh is limited by design, so I elected to solder the boards.  It a CPU module goes bad, I will just cut it out and desolder the pins left in the board, they are only $7.

![20250108_225321](https://github.com/user-attachments/assets/9af58c44-14fc-456a-9bf5-f03461b5eefe)

This is just getting started to wire after mounting all the hardware.  Bare wire is ground bus, orange is +5V.  The 12V jacks are linked to pass through 12 to the radio.  12V goes through a reverse polarity protection diode to a LM78L05 100ma 5V regulator.  I measured about 50ma for the CPU module.  The IO will only take a bit more.  LEDs, if used, will consume much more.  I am looking at using an OLED display instead.  Have to mount it somehow TBD.

Since the HD 15pin D-Sub pins do not fit the holes in the proto board I cut the board out around the pins and will solder direct to each pin.  Most every pin will be used.

![20250108_225332](https://github.com/user-attachments/assets/68f48f17-8d2d-4aa7-ac0d-307f101c08dd)

The 2 USB and 5Vin pin all go through diodes to Vbus which supplies the CPU 3.3V regulator.  The IC-905 USB port requires +5V present to detect USB and operate but is self-powered and draws no current.  I bridged 5V from the +5Vin pin (external V supply input) to the USB OTG USB power pin by soldering a ~1000ohm resistor between the 2 diodes on the connector side.  The resistance value was chosen to protect against external shorts.  Since there is no current draw by the radio, there is no voltage drop in normal use.

![20250108_225636](https://github.com/user-attachments/assets/10c57e67-e245-4203-8f14-7762e7681d8f)

The box is small, meant to easily mount to the back of the 905 control head and not take up much space.  

![20250108_233822](https://github.com/user-attachments/assets/9a1182b4-7089-452b-8c0b-e47f1622aa74)

The 2 18-pin DIP chips on the I/O section are ULN2803A Darlington pair open collector drivers.  The A version is matched for 3-5V logic levels.  It will invert so a logic 1 will ground the output which is what most equipment needs.  I plan to put selectable current-limited 5V or 12V on the 15-pin connector.  13 for in and out, 1 for GND, last pin for low current voltage out.

![20250108_233629](https://github.com/user-attachments/assets/a4395731-3d74-4b15-a06f-3e6b687d6c2d)

This is the front panel.  The left USB is the host port that connects to the radio.  It supplies a weak 5V thanks to the 1K resistor added above.  The 2nd port is for programming, debug, and in the future, will bridge the radio to a PC to ass CI-V serial.  Audio will not pass through so need to use the analog jacks or the LAN connection for audio.

![20250108_233739](https://github.com/user-attachments/assets/36a5306a-8c6e-48b5-a966-419ec62e40ca)

This is what I call the back panel.  External 12V and the 15 pin IO connector.  I left room for a 1/8" audio jack in case I decide to add an analog CI-V bus jack connected to a level converter circuit and the hardware serial port.  The 12V is passed through to the front panel 12V jack which runs to the radio control head.

![20250108_233858](https://github.com/user-attachments/assets/9a9e46be-e43f-440d-bb90-2b2bd4f23c32)

Now to wire the 15-pin connector via the I/O chips which will be about 30-40 jumper wires to solder to finish this, not counting the final display solution.

Display: I have a spot behind the CPU for a 4-pin socket to mount an OLED display under the box top.  The idea is I could cut a rectangular hole and elevate the OLED to fit just below the box and line up with the hole.  Optionally, I can use 8 LEDs for power ON, PTT in, and 6 band outputs.  These use more power and since the box is not a split body, the LEDs will sit just below the holes in the case above them, not through them.  Could mount the OLED in a surface mount 3D printed bezel and just pass the cable through a hole.  

Mounting brackets can be mounted to the sides with drilled holes as there is plenty of open space inside at the edges.

I will defer cutting the opening in the end plates until I install a PCB and have final connector placement.
