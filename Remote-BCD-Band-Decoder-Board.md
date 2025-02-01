The Remote BCD Band Decoder board has a 12V power jack (optional), and 3 pluggable terminal blocks.

Here is the V1.1 board with silkscreen pin labels visible.  Connectors on the V1 are the same, just missing the labels.

![{FB11F5EA-80AD-414C-BBFE-214618959ADD}](https://github.com/user-attachments/assets/c914d146-802d-4479-8203-821f9e806dde)

Looking at the connectors, left to right

------------------

DC2 12V optional power input. 12V may also be supplied through J2 or J3.

------------------

J2 Inputs - left side next to DC2, 8 pins

These have a pullup voltage to 5V through a diode and 220ohm resistor and runs to the inputs of a ULN2803A octal driver chip. It can handle voltages higher than 5V if you install an appropriate resistor in R1-R4.  For 5V use a shorting wire, the internal ULN2803A resistor network is sized for 3-5V.   See the ULN2803A data sheet for values.

PTT

C

B

A

24V

12V

GND

GND

How it works:

The logic inputs A, B, C and PTT are active low, inverted by U1 then sent to a pair of 74HC238 3-line decoders wired in parallel (U4 and U5). Their outputs are inverted through a ULN2803A buffer (U2 and U3).   With no connection to inputs A-C and PTT, they are pulled high.   Only Band Output 1 is ON (i.e active LOW or closure to GND).

The PTT input line controls the enable line (G2) on the PTT decoder chip U5 for the PTT group of outputs.  They will all be open until PTT input is grounded (which is then inverted by U1 raising G2 high enabling the outputs), then one of U5's 8 outputs will be high, which is then inverted by U2, pulling 1 output low based on the active band.

Here is the truth table for the decoder ship.  Again, both PTT and Band decoder inputs are wired in parallel. The only difference is the PTT on the Enable line G2 for U5.  Both decoders have G0 and G1 wired to GND.  U4 G2 is hard wired HIGH so it is always enabled.

![{4E6B36EA-04E2-4533-973F-909006F90BBF}](https://github.com/user-attachments/assets/db099dcd-e5ec-4f8a-b406-4878b038abea)

------------------

J4 PTT Outputs - middle, 10 pins

These are open collector.  Only 1 of the 8 pulls low during PTT event.  In RX all are open.

8 (spare)

7 (spare)

6 (10G)

5 (5600)

4 (2300)

3 (1200)

2 (430)

1 (144)

GND

24V

------------------

J3 Band Outputs - right side, 10 pins

These are open collector.  Only 1 of the 8 pulls low.

8 (spare)

7 (spare)

6 (10G)

5 (5600)

4 (2300)

3 (1200)

2 (430)

1 (144)

GND

12V

------------------

You can calculate the input value by this formula
(7 - (I - 1) = X     
where X is the active output, ranges from 1 to 8
where I is the input value, ranges from 0 to 7.

Example:

The number 7 is a binary 111.  All inputs HIGH you get 7 on the input.  (7-(7-1)) = Band 1 active

The number 5 is a binary 101.  Ground input B you get 5 on the input.  (7-(5-1)) = Band 3 active

The number 1 is a binary 001.  Ground input C and B you get 1 on the input.  (7-(1-1)) = Band 7 active

The number 3 is a binary 011.  Ground input C you get 3 on the input.  (7-(3-1)) = Band 5 active

If PTT is the 4th bit from the radio side controller wiring, then issue a 0x07 pattern to ground bit 4 activating PTT for the active band at the time.

------------------

In summary, all inputs open = Band 1 (144 for the 905).   All grounded = Band 8.  Grounding input A activates output 2 (430 on the 905). 

Use these values to customize the Decoder output values for Band and PTT.   Refer to https://github.com/K7MDL2/IC-905_Band_Decoder_on_ESP32-S3/wiki/Configuring-custom-output-patterns for a bit of explanation on where and how to edit these values.  

I have already set up an alternate table for this BCD coding. Setting #define REMOTE_BOARD in the code and recompiling will activate these patterns on the first four of the 6 outputs on the USB decoder.  Outputs 1-3 are A, B and C for band select.  Output 4 will be PTT.  

This is the custom BCD values set in Decoder.h for the remote board.  It takes into account the inversion in the USB decoder side.

![{702D65CF-203A-44A3-BF27-1CAE93819154}](https://github.com/user-attachments/assets/f60c43a5-de73-47e9-bcd7-345a4e226836)

I expect to have precompiled images available for stable builds.

