Updated: 15 Jan 2025

The IC905_ESP32-S3_PTT_Breakout.h file has several user customizable values that are set before compiling the program.  They are listed below.  If they are preceded by a '//' then they are commented out and interpreted as switched off.


    #define ALL_RADIOS 0

    #define IC705 0xA4
    #define IC905 0xAC
    #define IC9700 0xA2
    #define RADIO_ADDR ALL_RADIOS  // default ALL_RADIOS

    #define LED_BRIGHT_LEVEL  600  // (0-8100).  Sets all LEDs brightness level. Default=600

    //#define GET_EXT_MODE_INFO    // Enable extended mode info poll after normal mode result received.  
                                   // Only used when there is a display and may interfere with WSJT-X if PC Passthrough on

    //#define POLL_FOR_TIME        // Polls every 1 second for time and location info from radio
                                   // Only used when there is a display and may interfere with WSJT-X if PC Passthrough on

    #define WIRED_PTT   1          // 1 = use the wired input for fastest PTT response time
                                   // 0 = poll radio for TX status. Polling delay can be adjusted with parameters below.

    #define PTT_DELAY    30        // PTT sequencing delay. Not used yet. 
                                   // At start of PTT -> TX event, turns OFF IF switch to prevent
                                   // RF flowing while downstream relays are switching.

    #define POLL_PTT_DEFAULT 247   // poll the radio for PTT status odd numbers to stagger them a bit
                                   // Also polls the wired inputs  Can go down to 25-45.  When using wired PTT set this slow.

    #define POLL_RADIO_UTC    998  // poll radio for time and location

    #define POLL_RADIO_MODE  6101  // poll radio for extended mode, filter and datamode

    #define USE_LEDS               // operate band/PTT status LEDS (likely instead of using a OLED).

    //#define RGB_LED_PIN 48       // RGB LED on DevKitC-1 is GPIO48

    //#define ATOMS3                // Compile with setting for the M5Stack M5AtomS3 which features a color LCD

    //#define PROTOTYPE           // PIN and ADC assignments unique to the prototype build

    #define CIV_SERIAL            // Pass through CI_V bus data on serial (USB or analog) between radio and PC
  
    //#define UART_DEBUG            // 3rd Serial channel for debugging radio CI-V to Radio bridging. Using Pins 21 and 47.
                                  // This could also be wired to the 1/8" audio jack and used for USB to Analog CI-V bridge 
                                  // with some more work. 

    #define REMOTE_BOARD          // Use BCD output patterns instead of 1 of 6 to control the Remote BCD Band Decoder PCB.

