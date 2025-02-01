DO NOT ORDER V1.0 REMOTE BCD DECODER BOARDS.  Use V1.1 files instead. The USB board is unaffected.

The Remote BCD Band Decoder board V1.0 from 20 January 2025 has an error in the schematic and the PCB resulting in the 3 Demux chip input lines being shorted together between the 4 components they connect.  There are 8 trace cuts required with some wire jumpers then tacked in. 

The traces to be cut are easiest to access before U1, U4, U5 and RN1 are installed.  If the board is already assembled, A sharp pointed knife tip can reach all of them except for 2 cuts under RN1. It is best to remove RN1 to make these 2 cuts. 

Once the cuts are made and the board is assembled, the wire jumpers are then soldered on the bottom of hte boards to the chip pins.


Below is the affected area of the old V1.0 (20-Jan-2025) and new corrected V1.1 (31-Jan-2025) schematics.  

V1.0 - Note the shorted traces near U1 pins 16, 17, and 18.  

![{24A3D06A-596B-4AEC-B1A9-13749337E8A7}](https://github.com/user-attachments/assets/e54807e1-e88c-42ca-b6d6-c9f5d950005b)


Corrected schematic

![{9D6CA970-749F-438E-8C35-9EB388F73EFB}](https://github.com/user-attachments/assets/496de6d5-82c8-4aba-a03d-52ff8e5c6685)


Make 8 trace cuts.  

2 are under RN1 between pins 2-3 and 3-4.  2 more at U1 between pins 16-17 and 17-18.   You can access the pins at U1 with the part installed.  For the RN1 cuts however you must desolder and remove RN1.

Trace cuts on an unassembled V1.0 PCB for U1 and RN1 area

reserved for pic

Trace cuts on an unassembled V1.0 PCB for U4 and U5 area

reserved for pic


Wire jumpers on the bottom of a V1.0 PCB

reserved for pic


