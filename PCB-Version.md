Updated 20 January 2025

These are the 2D and 3D images of the PCBs I ordered on 20-Jan-2025.  Should have them around Jan 30th.  I also ordered hardware from DigiKey to build a couple of these and see if it all worked out as planned.  There are several differences from the prototype build.    

I ordered 20 boards sets. There are 2 PCBs in a set. The main USB decoder and the optional Remote BCD decoder.  Details below.


![image](https://github.com/user-attachments/assets/c45ac161-fed3-427b-8923-41811dce2c08)



![image](https://github.com/user-attachments/assets/8823bcb0-a3c8-470e-98d7-2823973be588)



![image](https://github.com/user-attachments/assets/1830fb5f-3686-43f5-a908-912749586c1e)



![image](https://github.com/user-attachments/assets/c43eb553-e9ce-426f-8317-e2de99b5d294)



![image](https://github.com/user-attachments/assets/09e0763f-bfb6-4d9c-b618-8a67f7350bf3)


I finished up the Band Decoder PCB design(s).  Upsized the main board a tad from the prototype 60x100mm to 74mm x 120mm to fit a standard Hammond 1455J1202BK aluminum slide-in box.  I know these boxes will be still made in a year or 3 unlike the Amazon boxes, cost was not much more from DigiKey.  I ordered 20 PCB board sets from JLPCB in China, should be here in bit over 1 week. 

As parts arrive and I start assembling more detail I will add to the page and also post a final BOM (Bill of Materials) for what I ended up using.   

There are 2 PCBs - the USB Decoder and the optional Remote BCD decoder.  

## 1. The USB decoder

This will slide into the box. I envision portable users mounting it on the back of their IC-905 controller head for convenience and to keep the USB cable short.   Hammonds sell end plate flanges which can help. I added many hardware features into this.

Upsizing the PCB made space to put in a 2x20 pin header hole pattern positioned between the main board and the I/O section.   All traces between the board go through these pins.  The boards has shorting traces so you do not need to install the header pins for normal usage.  If a new I/O module is created, maybe one with high and low side drivers, you can cut the boards apart between the 2 rows, and install the new board into the case with either wire jumpers or the 2x20 pin header and shorting caps.  
 
### **. On the rear panel is:
 
  * 1/8" audio jack for future possible USB to Analog CI-V bridging
  * 12VDCout/24VDCin connector for a local external 12 to 24VDC converter or dedicated 24V supply if you have that
  * HD 15 D-Sub for the GND, 24V, 12V, 6 Band and 6 PTT outputs. 
  * 2.1 x 5.5mm standard coaxial DC 12V jack. - this is the external 12V for the decoder and is passed through to front to power the 905 control head.

### ** Front panel: 

 *  A 2nd 2.1 x 5.5 DC coaxial jack - this one connects via a short cable to the 905.   This way only 1 DC cable is required from your DC power source.   
 *  USB Host port.  This connects with a short USB cable to the Control head. 
 *  2nd USB Port.  This is for programming and debugging.  In the future I hope to use it as a PC to Radio CI-V bridge.
 *  Phono Jack for the Radio SEND cable.    This gives us our wired PTT input that is passed through to the appropriate band PTT output.

As the 3 cables that connect to the control head are all on the front, if the box is mounted on the back of the controller then these 3 can be <6"-8" and no need to disconnect them when setting up or tearing down from field use.  Just disconnect the HD15 and DC power on the back panel.


### ** The box top - LEDs indicators:

In the prototype, because the box was not a split body, I drilled 8 holes directly over 8 elevated LEDs   The Hammond box is not split either.  A possible 3D printed case may change that. 

For "production" I chose an easier path.  Still need the 8 holes but I will mount the 3mm LEDs on the board and use clear domed plastic "light pipes" that push into the holes above them.  If they are too long and extend over the LED body then you can push them up with a screwdriver from the open end panel, or pry them out from the top to clear the LEDs and slide the board out.  My plan is they sit just above the LED tops.  The LEDs I am using focus most of the light straight up.  Parts are on order, I measured in three times, ordered once. :-).  I think it will work out nice.   I also LED standoffs as a back plan.

The LED brightness pot is now inside the box to make room on the back panel for connectors. 


## 2. Remote BCD Decoder. 

This was a recent addition to the project scope.  I was thinking about my temporary winter RF Unit install 100 feet away on a mast and I did not want to run up to 15 conductor (or multiple multi-conductor cables) cable out there.  Expensive and heavy.  I have a long roll of easy to get 7-conductor cable, with 2 or 3 heavier gauge conductors in it for the DC power.   

This is a simple low-cost BCD 3-wire + PTT into a 1-of-8 decoder.  There are actually 2 decoder chips in parallel, 8 Band outputs and 8 PTT outputs, the PTT is connected to the enable input of the PTT decoder chip.  All that is needed is to reprogram the USB Band Decoder to put out BCD and PTT on 4 of the 12 outputs.  The USB decoder LEDs will still indicate the correct band since they are separate and programmable.  Other wires are used for 12V, GND, and optional 24V.  The board is a small 40mm x 140mm board with 3x 4mm dia mounting holes (6/32 screw will fit).  It uses 3x right angle "pluggable terminal blocks" for easy field wire install. I ordered versions with securing screws.

## General

Both boards use open collector ULN2803A octal drivers.   I have diode protected weak pullups to 5V on the inputs.  There are 0ohm resistors you can replace with something suitable if driving with more than 5V.

Most of the parts are hardware and I chose through hole parts which save space over SMD hardware parts since the leads are under the part and not out at the side and back.  The part count is relatively small and assembly is pretty easy and won't take much time. 

The firmware is working well on the protype board.  Some pin assignment changes will be made for the PCB as I moved things around for better PCB layout.   I also added a lot more bypass caps.