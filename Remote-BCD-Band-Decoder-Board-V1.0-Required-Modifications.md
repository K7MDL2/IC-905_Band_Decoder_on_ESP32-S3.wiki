DO NOT ORDER V1.0 REMOTE BCD DECODER BOARDS.  Use V1.1 files instead. The USB board is unaffected.

The Remote BCD Band Decoder board V1.0 from 20 January 2025 has an error in the schematic and the PCB resulting in the 3 Demux chip input lines being shorted together between the 4 components they connect.  There are 8 trace cuts required with some wire jumpers then tacked in. 

The traces to be cut are easiest to access before U1, U4, U5 and RN1 are installed.  If the board is already assembled, A sharp pointed knife tip can reach all of them except for 2 cuts under RN1.  It is best to remove RN1 to make these 2 cuts. 

Once the cuts are made and the board is assembled, the wire jumpers are then soldered on the bottom of the boards to the chip pins.


Below is the affected area of the old V1.0 (20-Jan-2025) and new corrected V1.1 (31-Jan-2025) schematics.  

V1.0 - Note the shorted traces near U1 pins 16, 17, and 18.  

![{24A3D06A-596B-4AEC-B1A9-13749337E8A7}](https://github.com/user-attachments/assets/e54807e1-e88c-42ca-b6d6-c9f5d950005b)


Corrected schematic

![{9D6CA970-749F-438E-8C35-9EB388F73EFB}](https://github.com/user-attachments/assets/496de6d5-82c8-4aba-a03d-52ff8e5c6685)


Make 8 trace cuts.  

2 are under RN1 between pins 2-3 and 3-4.   2 more at U1 between pins 16-17 and 17-18.   You can access the pins at U1 with the part installed.   For the RN1 cuts however you must desolder and remove RN1.

Trace cuts are marked in read on this unassembled V1.0 PCB for U1 and RN1 area

![{89E071F0-120F-450D-AB66-A73FCD4599E5}](https://github.com/user-attachments/assets/216347df-9c4d-4937-aae6-4cc867a86f51)

For U4 cut the trace close to pins 2 and 3.   Do not damage the long horizontal trace.

For U5 cut the trace close to pins 1 and 2.   Do not damage the long horizontal trace.

Trace cuts are marked in red on this unassembled V1.0 PCB for U4 and U5 area

![{FF720CB6-9D54-4C7E-8CC4-3B9B65706A8D}](https://github.com/user-attachments/assets/e6102455-55b3-4483-9b53-f96a8d990fd8)

Wire jumpers on the bottom of a V1.0 PCB

There are 3 pairs of jumpers.  I used standard PVC solid wire from my junk box.  The insulation melts very easily.  A better option is Teflon (PTFE) insulated wire but all of my stuff is stranded so I went with the PVC.  Once upon a time I had very fine gauge Teflon wire-wrap wire which was perfect for such jobs.

![V1 0 - trace mods 1](https://github.com/user-attachments/assets/1ecbf82f-de18-401f-a58b-8157205e06ab)

A close up of the left side.  Note the wires on RN1 are tacked onto pins 3 and 4.  Pin 2 already has a good trace.

![V1 0 - trace mods 2](https://github.com/user-attachments/assets/9dd7005c-ec05-4f61-8c7a-33f2187d1f08)

Close up of the right side jumpers.  

![V1 0 - trace mods 3](https://github.com/user-attachments/assets/8103fdad-4b51-4c4a-a153-252d9c482b22)
