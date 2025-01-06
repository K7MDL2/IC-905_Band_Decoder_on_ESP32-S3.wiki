


With all my decoder projects, you can simply edit the patterns in the code to produce any output activation pattern you need.  I default to one pi per band but you can do weird stuff just as easily.

A my last QTH I had  5-band transverter with 4 of the bands going to high power amps.  Each amp used a 12V power on signal, I activated 1 at a time.  144 and 1296 had dedicated antennas.  222, 432 and 903 shared a LPDA with a common feed.  Each antenna hada a bidirectional coupler.  

On band change 
1.	1 PA was powered up
2.	Amp or barefoot transverter output switched to the common feedline if it was 222, 432, or 903
3.	The appropriate coupler lines (fwd and ref power) were switched to the dual channel power detector inputs
4.	Finally, PTT was passed along to the transverter and the amps. 

As I changed antenna config over time, I simply edited the assigned bit pattern and activated multiple ports as needed,

For illustration, the particular band decoder used above can be programmed by editing a config file and recompile, the same we will do, but it is also USB or LAN connected and a Python desktop app sets the patterns for you.  I chose ‘custom’ mode to do the above scenario, note the byte patterns in the fields below.  Pictures do not show in this forum for some reason but the direct receipients will see them.  I will put this info in a Wiki page with the visual aides.





![image](https://github.com/user-attachments/assets/c9199a4c-99a9-4a3d-b47e-5e03f7b6da29)

Given these CPUs are BLE and WiFi enabled, it is possible to do a similar thing.  If we use a dual USB model CPU, then the 2nd port can connect to a PC and do this customization.  I would just need to make the control protocol the same as my existing decoders – simple ascii messages.

For now we will just edit some lines for each Band Decoder Output and PTT Output in a file and compile. 




![image](https://github.com/user-attachments/assets/bc1bb806-ed87-48d2-a8df-04c407fb6a42)


![{A01D0695-685D-442D-B70E-13F21483C73E}](https://github.com/user-attachments/assets/9f4b5ff5-4317-4718-8a3d-e0cafac9f3c3)
