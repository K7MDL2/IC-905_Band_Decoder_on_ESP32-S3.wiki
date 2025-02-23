### Updated 1 Feb 2025

Some trace cuts and wire jumpers needed on the Remote Decoder board.  Also changed CN1 to 220ohm for a stronger pullup.  See the Wiki pages detail the Remote board modification for details.  Outputs follow the inputs.  See Remote Board Wiki for input patterns to activate the outputs.   A V1.1 Remote board is published with the corrections for future board orders.

Some firmware changes include fixing USB init so it should now work with an IC-9700, the Power LED now is OFF if no USB connection, flashing for USB connection but No CI-V radio address detected, and solid when all is good.    

Created #define REMOTE_BOARD to change the band outputs to 3-line BCD over the 1st 3 outputs (pins 1-3) and PTT for all bands is output on the 1st line of the PTT outputs (pin 7)

### 27 Jan 2025

Carved out the Hammond box plastic endplates.  They are fairly thick which required cutting clearance holes around the D-Sub retaining jackscrews. It is soft plastic which is easy to cut but also hard to cut/file cleanly.  I plan to use the aluminum flanged end plates on order.   Pictured below is the prototype and the PCB version side by side.

![20250126_221739](https://github.com/user-attachments/assets/39bdcdb2-5bbe-4804-a1a0-b2ec8cda855b)

![20250126_221831](https://github.com/user-attachments/assets/67bb867c-d200-44c2-9ce6-e10e218a070f)


### 25 Jan 2025

Received all but 1 of the needed parts.  Missing a pair of 3-to-8 line decoder chips used on the Remote board.  Also got one Hammond 1455J1202BK aluminum box today.   The 1202BK is black with plastic end panels. The 1455J1201BK variant has aluminum end panels.  I placed an order for aluminum flanged end panels. They are about $18 a pair, almost as much as the box but will make mounting easier.  PC Board fit is perfect. The D-Sub has 0.5mm clearance worst case, close but also perfect.  The 1/2" long light pipes work as planned and allow sliding the board in and out without touching the LEDs.

I was most concerned about captivation screw ears on the pluggable terminal block connectors fitting right on the Remote Decoder board.  They do.  In the picture below I have a bottom entry 10-position plug and an 8-position straight entry plug shown.  I used right angle headers on the PCB.  You can use a top entry header, or straight entry plugs as you prefer.  These are 3.5mm pitch Molex parts.  You can skip the captivation screw version if you like, these have plenty of friction requiring a pretty good tug to pull them out.

![20250125_162908](https://github.com/user-attachments/assets/24c393a9-c37f-45b4-a2e4-65763aa3f3bb)

Here are the latest pictures.  Note the 2x20 header pin is not required, it is for future separated IO module.  I used axial lead bypass capacitors since I had a bag of them I wanted to use up.

![20250125_160846](https://github.com/user-attachments/assets/6b836dd9-0713-4337-972b-3eccf0ca3570)

![20250125_160852](https://github.com/user-attachments/assets/8a6dc900-d7d2-42cf-a8b8-245a508b040f)

![20250125_160907](https://github.com/user-attachments/assets/0e80e564-6903-49f9-a5ca-da784db78c56)

The optional 1/8" jack is not used today, it is not even wired to anything.  I would leave it out for now.  It is very close to the D-Sub but the connectors with shells I have do fit, they just barely touch.

![20250125_163423](https://github.com/user-attachments/assets/6e31cbc5-b0d4-44e1-a105-5222531a11fb)

![20250125_163505](https://github.com/user-attachments/assets/0a4632cc-9c20-457e-b1ec-1a3c71137001)

![20250125_163659](https://github.com/user-attachments/assets/b20f718a-12bf-47dd-a387-27873e16abc1)

Here I have drilled the case with 8x .101" (7/64) holes for the 1/2" long LED light pipes.  I think they work OK.  The first hole is 20mm from the front edge, and 26mm from the long side edge, so they are directly above the LEDs.  The LEDs are 0.200" apart.

![20250125_211632](https://github.com/user-attachments/assets/77709509-d49c-413f-882f-8371cfe217d0)

![20250125_211907](https://github.com/user-attachments/assets/c03e07d2-ac69-4ee8-860c-d5dccd3fc0fb)

I used a piece of prototype (aka vectorboard) as a drill jig.  The idea is I drill the first hole, then the last hole in the case and the proto board, stick a light pipe into each hole to hold the proto board in alignment, then drill through both the proto board and case for the remaining 6 holes in between.  As you may notice I was slightly off the mark placing the hole at one end. You only get one shot at getting it right.  I think it is worth the time to make a drill jig with some kind of durable material like aluminum flat bar or HPDE.  You can make your mistakes on that then use it when you finally get the holes right.  I thought I could skip that step if I was really careful...

Below shows 5mm long pieces of shrink tube slipped over each LED and then heat shrunk so they stay in place. Don't melt the LEDs!  This reduces incidental light pickup by the close spaced LEDs.

![20250125_213328](https://github.com/user-attachments/assets/b311632f-3208-414b-98e9-4961f8cb5eaf)

You can skip the light pipes and use long LED leads with LED spacers, or do what I did in the prototype and used a piece of
proto board with the LEDs mounted tight to the board and use long leads to space the board up so the LEDs almost touch the case. The board keeps them aligned and sturdy.

### 1K Resistor mod to CPU board for 5V Host Port power

Do not forget to install the 1K resistor across the 2 diodes to supply the required 5V on the USB host port.

![20250125_215818](https://github.com/user-attachments/assets/8fe49073-bba6-4fbc-80fd-5fcc67290130)


### 24 Jan 2025

I have published the PCB Gerber files, schematic PDFs, and BOM spreadsheets at https://github.com/K7MDL2/IC-905_Band_Decoder_on_ESP32-S3/tree/main/PCB_files

Discussion on the BOM is at https://github.com/K7MDL2/IC-905_Band_Decoder_on_ESP32-S3/wiki/Bill-Of-Materials


### 23 Jan 2025

20 sets of PCBs arrived today early.  

![20250123_123705](https://github.com/user-attachments/assets/439ef68b-d986-4bab-92c9-cd592de17d4c)

Assembled and tested the main board.  Only missing 1 4-pin connector and resettable fuse for 24V option, and 1 resistor network for the LEDs.  Used an axial resistor poked into the holes to test the LEDs.  Everything is working as designed.  The missing parts should arrive Jan 25th.  Assembled the Remote Decoder board minus the chips and edge connectors which are arriving Jan 25th.  12V and 5V power and LED working.

![20250123_183641](https://github.com/user-attachments/assets/5e3937df-7ab0-4eae-bef5-57cf71789798)

![20250123_183439](https://github.com/user-attachments/assets/d1f0d048-ca44-4bd0-9cd6-5f118142f0a2)

The 2x20 pin header footprint is not used today.  There are shorting traces between the pair of holes.  The idea is that you can cut the IO module from the main board and replace it with a different kind of IO.  Opto, high side driver, custom.  Then wire jumper the holes or use a 2x20 pin header with 20 shorting blocks.  In future PCB orders I may just make them 2 separate boards.  This order for 20 sets was about $77. Half of that was shipping.  Roughly $4 a board set shipped.  Making it 3 boards will probably add another $16-$18, the new board itself is probably only $2 of that.  2x20 pin header another $1.   For a $3000 radio, small beans...

![20250123_183456](https://github.com/user-attachments/assets/e8639d9b-7787-4a28-b524-085644753722)

![20250123_183544](https://github.com/user-attachments/assets/ea8b9c42-d7e5-4be6-9553-d8e466344001)

I like using the 15 pin D-Sub breakouts. No soldering and easy to change wiring in the field or just put a test probe onto a pin.

![20250123_194510](https://github.com/user-attachments/assets/b92a8884-3944-4ddd-a13e-8f8206985ff5)

Updated the firmware for the new GPIO pin assignments.  #define PROTOTYPE switches back to the prototype build configuration.  The Hammond enclosure and the other parts should be here in 2 days.  In theory the PCB should slide right in perfect.  I have some 1/2" long LED light pipes to try out so I mounted the LEDs onto the PCB.

### 21 Jan 2025

PCBs are done and have shipped today.  Should see them in a few days.   Added code to flash the Power_ON LED every 1 second when there is no valid USB connection to the radio.  Also created a new function to flash PTT LEDs. Flashes the active band LED about twice a second to show it is responding to PTT and in TX state.  The PTT Input LED turns on and off following the PTT_Input wire state, it is unaware of any downstream logic.  Flashing the output LEDs is intended to confirm which PTT output is commanded and that happens at the end of the decision logic chain so there is high confidence the correct hardware port is actually operating.  Note that if the USB connection is lost and there was a band active beforehand, any new PTT event will still be processed for that band.  This is desirable in the case there is a T/R relay at a remote preamp, you do not want to Tx into the preamp.

20 January 2025 - These are the 2D and 3D images of the PCBs I ordered on 20-Jan-2025.  Should have them around Jan 30th.  I also ordered hardware from DigiKey to build a couple of these and see if it all worked out as planned.  There are several differences from the prototype build.    

I ordered 20 boards sets. There are 2 PCBs in a set. The main USB decoder and the optional Remote BCD decoder.  Details below.

![{607D6631-7314-49E3-9F55-472D1383CD04}](https://github.com/user-attachments/assets/a0aa3d88-b15c-4850-b688-c8d7c9a086f7)

![{92133190-F7FC-4D78-BB2C-387E1D5D7FC4}](https://github.com/user-attachments/assets/57d4dd6b-d8c6-4db0-9313-18c821a7b0fa)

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