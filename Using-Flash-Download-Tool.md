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

Below is the Flash Download Tool screen shot from my system.   Unzip the flash tool and run flash_download_tool_3.9.5.exe (or newer version possibly).   It will raise a small dialog box wih 3 choices.
![{11EE2525-32FA-42C0-9AFE-87D05A87A9ED}](https://github.com/user-attachments/assets/a3a1f0e7-0314-4eac-a471-7839ec38832c)

1. Choose Chip Type = ESP32-S3
2. WorkMode = Develop
3. LoadMode = UART

![image](https://github.com/user-attachments/assets/ac806607-01e8-4fe2-af3a-e75f1196376e)

1. Download the zip file that interests you.  Hopefully the zip file name is self-describing.

The zip files with the precompiled images to flash are here:  https://github.com/K7MDL2/IC-905_Band_Decoder_on_ESP32-S3/tree/main/Precompiled_Builds

The zip file will have a readme file with the filenames and offset numbers to enter into the tool for 3 files that get downloaded to the CPU. The above image shows the files in the typical firmware zip file.  

2. Configure the Bootloader file: Click the 3 dots on the 1st line to navigate to your unzipped folder and select the bootloader.bin file then enter the offset (the right column) number noted in the Readme file. These could change with board model.

3. Configure the Application file: Click the 3 dots on the 2nd line to navigate to your unzipped folder and select the IC905_ESP32-S3_PTT_Breakout.bin file then enter the offset number noted in the Readme file.  The name in the zip and associated Readme may be different than what I showed above.

4. Configure the Partition Table CSV file: Click the 3 dots on the 3rd line to navigate to your unzipped folder and select the partition-table.bin file then enter the offset number noted in the Readme file.  The zip and associated Readme may be different than mine above. 

5. The radio buttons for SPI Speed should be default at 40MHz.  SPI Mode should be default with DIO.  The DoNotChgBin box is checked.

6. Plug a USB cable into your PC and the CPU UART (often labeled COM) port.  Find the COM port number Windows assigned in Device Manager.   Now select that COM port in the pick list in the lower right corner.   If using a single USB port device then press, or, press and hold for several seconds the reset/boot mode button, to put it into programming mode.  For the M5AtomS3 there is a button on the side you press for at least 3 seconds.  

7. Set Baud Rate to 115200 Baud.

8. There will be a green "IDLE" status.  Click on the START button to begin flashing.

9. A green progress bar updates until it is done in about 60 seconds.

10. The IDLE status eventually turns to a CYAN colored "FINISH".  Hit stop to return to IDLE status.

11. Open a terminal program such as HyperTerm or puTTY on the same com port used for flashing the CPU.  Set baud to 115200.  You should see debug and status text from the CPU.

12. You can now plug the CPU USB Host port into the radio.  You will need 5V on that USB Host port for it to work. You can use a Y cable or jumper in a resistor like I did.  It takes virtually no current so the resistor value can be large.  I used 1Kohm.  Leave the PC USB cable connected.

13. Spin the VFO dial and you should see VFO frequency and Band info.  Press the PTT and see ON a and off PTT messages.

![{F46006EF-CF66-4BA5-B798-319B4A8A519B}](https://github.com/user-attachments/assets/260f4e49-5fa6-4f72-8b2d-4906197df740)

You can see frequency, the output port GPIO pin patterns that are sent for band and PTT groups of pins.

