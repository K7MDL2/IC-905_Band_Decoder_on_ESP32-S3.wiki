If you are not into software development, do not fear!

You do not need to install the esp-idf development environment to flash the latest firmware onto your CPU module.  Espressif has a firmware flashing tool that runs on Windows.  The link below explains how to use the tool and has the link to download the tool.  The zip file sets off a false positive on virus scan.  The .exe file inside the zip is signed and checks out fine, this is a documented issue.

https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html

Using the tool is pretty simple for our needs.  In the repository I will have one or more versioned zip files. The version could just be updates or could be targeted at different hardware. Choose the one you want that matches your hardware and feature needs.  I do not know yet if variations in available hardware will break things.  

For example, the ESP32-S3-DevKitCV-1 has clones that could have differences. There are variations with none, or different sized PSRAM.  Version 1.1 of the DevKitC board moved the onboard RGB LED from GPIO_35 to GPIO_48 to avoid conflicts with 32KB PSRAM addressing.  We are not using PSRAM in this project should be disabled by default, the GPIO pins should be free.  The RGB LED is only connected if you bridge a pair of solder pads.  Time will tell.  

You can see the variations in this table:
https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide.html#ordering-information

I used this the N16R8 clone variant for my prototype.  It was easy on this board to bridge external 5V onto the USB Host port by soldering a resistor between the 5V and host USB Host port Vbus isolation diodes.
https://www.amazon.com/dp/B0CKXJLP4B?th=1

Assuming you have compatible hardware, lets flash the firmware onto it.

Below are Flash Download Tool screen shots from my system.   

1. Unzip the flash tool and run flash_download_tool_3.9.5.exe (or newer version possibly).   It will raise a small dialog box with 3 choices.

![{C2A8B7A7-4AED-4D3F-91AB-F45B9C0D990F}](https://github.com/user-attachments/assets/4be8dc33-943a-4eb8-a70c-bde707ecc41b)

1. Choose Chip Type = ESP32-S3
2. WorkMode = Develop
3. LoadMode = UART

The main application interface will now open.  The filename boxes will initially be blank. Here I have entered the filenames described in steps below along with memory location data called offsets.

![image](https://github.com/user-attachments/assets/ac806607-01e8-4fe2-af3a-e75f1196376e)

2. Download the folder file containing the precompiled firmware files for your hardware. The folder name is self-describing, I will refer to these as the firmware folder.  The filenames within each firmware folder are normally identical.  The firmware folders are located here:  https://github.com/K7MDL2/IC-905_Band_Decoder_on_ESP32-S3/tree/main/Precompiled_Builds

There is a readme file with the filenames and offset numbers to enter into the tool for 3 files that get downloaded to the CPU. The above application image shows the 3 files.  

3. Configure the Bootloader file: Click the 3 dots on the 1st line to navigate to your firmware folder and select the bootloader.bin file then enter the offset (the right column) number noted in the Readme file. These could change with board model.

4. Configure the Application file: Click the 3 dots on the 2nd line to navigate to your firmware folder and select the IC905_ESP32-S3_PTT_Breakout.bin file then enter the offset number noted in the Readme file.  The name in the firmware folder and associated Readme may be different than what I showed above.

5. Configure the Partition Table CSV file: Click the 3 dots on the 3rd line to navigate to your firmware folder and select the partition-table.bin file then enter the offset number noted in the Readme file.  The name in the firmware folder and associated Readme may be different than mine above. 

6. The radio buttons for SPI Speed should be default at 40MHz.  SPI Mode should be default with DIO.  The DoNotChgBin box is checked.

7. Plug a USB cable into your PC and the CPU UART, often labeled COM on the CPU silkscreen.  Find the COM port number Windows assigned in Device Manager.  Now select that COM port in the pick list in the lower right corner.  If using a single USB port device then press and hold for several seconds the reset/boot mode button, to put it into programming mode.  For the M5AtomS3 there is a button on the side you press for at least 3 seconds.  If there was something visible on the display before, it should be blank now in programming mode.

8. Set Baud Rate to 115200 Baud.

9. There will be a green "IDLE" status.  Click on the START button to begin flashing.

10. A green progress bar updates until it is done in about 60 seconds.

11. The IDLE status eventually turns to a CYAN colored "FINISH".  Hit stop to return to IDLE status.

12. Open a terminal program such as HyperTerm or puTTY on the same com port used for flashing the CPU.  Set baud to 115200.  You should see debug and status text from the CPU.

13. You can now plug the CPU USB Host port into the radio.  You will need 5V on that USB Host port for it to work. You can use a Y cable or jumper in a resistor like I did.  It takes virtually no current so the resistor value can be large.  I used 1Kohm.  Leave the PC USB cable connected.

14. Spin the VFO dial and you should see VFO frequency and Band info in the debug (if you are on a 2 USB port board).  Press the PTT and see ON and OFF PTT messages.   If you have LEDs wired, or better yet, scored one of the PCBs, you should have 8 LEDs.

![{F46006EF-CF66-4BA5-B798-319B4A8A519B}](https://github.com/user-attachments/assets/260f4e49-5fa6-4f72-8b2d-4906197df740)

In the debug messages you can see frequency, the output port GPIO pin patterns that are sent for each band and PTT groups of pins.  You may also see LED brightness levels adjusting in response to the ADC reading the brightness adjust pot and then set the LED brightness accordingly. 

