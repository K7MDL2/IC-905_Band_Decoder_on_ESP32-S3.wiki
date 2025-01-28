Connectors and displays
1.  A 15-pin HD D-Sub will have 6 band enable outputs, 6 PTT outputs, and 1 PTT input.  

2.  Phono jack for PTT-Input (same as the D-Sub input line).

3.  2x 12V coaxial power jacks.  Power is passed through to the 905 for a single power cable connection.

4.  USB Host port and Device port.  Could be used to pass through serial CIV to PC.

5.  Status indicators.  Several options possible.  Can choose at compile time, could have them all working.  A display can be surface mounted in a 3D printed bezel outside the box lid, or mounted on the PCB and visible through a hole cut in the lid. A 3D printed bezel can be added for finish.

     Options:

     a. 6 band LEDs plus power and PTT-in status LEDs

     b. M5AtomS3 with 0.95" color LCD - has time, date, frequency, band name, PTT icon, and 8-digit grid square. (have to add expansion IO via i2c bus).  This is working today (no IO yet)

     c. 128x32 OLED (SSD1306) - will have to rotate pages to get info out.  It is working on my 705 Xvtr box project.

     d. some other screen like the 1.5" color LCD on the ESP32-S3-USB_OTG kit or even an 800x480 graphics screen.

For the prototype and the PCB I went with 8 LEDs.  Red for PTT, Blue for the 6 bands, and Green for power on.  All are programmable and PWM modulated, thus dimmable.  They can be assigned for any function, flash at different rates, whatever is needed. The blue band indicator LEDS for now are lit solid when active.  They flash when that band is in TX.  The Power LED flashes slower when the USB connection to the radio is lost.

6. Back panel potentiometer on the prototype for adjusting LED brightness.  The pot is moved inside the case on the PCB version to make room for a future use 1/8" jack and a 12/24VDC power connection for 24V relays.

7. The PCB back panel has a 4 pin JST-XH 2.54mm pitch connector.  Pins are (fused) +12 output, GND, GND, and +24V Input.  You can use the 12V to power a small DC-DC converter and feed the output back into the box where it is routed to the D-Sub and out to the relays and preamps along with 12V and the PTT and Band outputs.  If you already have 24V available just plug it in.

8.  The LEDs can be mounted close to the PCB with 1/2" light pipes above them.  Alternately, you can raise them up so they are just under the case holes using LED standoffs.  I have a light pipe part number in the BOM.

9.  For the 15-pin D-Sub I like to use the breakout connectors.  They come with regular or minimum with shells.  The 1/8" audio jack, if installed and used, is very close to the D-Sub so the narrow shell option is best.
