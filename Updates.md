# Updates
## 2025-09-28
Started the wiki as a way to centralize information about interface features and usage as well as to have a place to post updates separate from code changes.

![20250922_170429080](https://github.com/user-attachments/assets/c750e4cf-47d9-414a-999e-39c7025411bd)
![20250928_150819780](https://github.com/user-attachments/assets/35686d78-34d9-4895-b719-45b604597503)

First test PCB designed around the RP2040-Zero (Waveshare and compatible knockoffs) arrived, complete with audio stereo jack for data recorder compatible saving and loading.  The combination of SMD chips with mostly through-hole components may be a bit strange, but honestly they're not that hard to hand solder on (if done first) and they bring the size of the PCB right down.

Unfortunately it will need at least one revision before I make the schematic available to the public. For some reason (perhaps because I left the unused inputs on the hex inverter floating) there was a kind of interference when in Family Basic Keyboard mode. Removing the 100k resistor solved the issue, and the circuit works perfectly without it though I don't know why it does. 

![20250923_115514224](https://github.com/user-attachments/assets/6614f731-3c83-4459-a7cd-04ca12802342)

The second major issue is that the particular RP2040-Zero I used has trouble hitting the clock speeds (even default clock speeds) that I set for the interface. This could be a QA issue on the part of the manufacturer or it could be some natural variance in RP2040 production. This is compounded by the use of a driver driven LED on the 'Zero that is most easily controlled over PIO, on which I have no SMs available in some modes, so I did not even have the LED to show failure to properly start up.

The remedy for this is going to be a modest lowering of the target clock to 168MHz and an optional release that slightly over-volts the core (+0.05V) which in my case makes the RP2040-Zero reach the target clock far more reliably (90+% of the time). Secondly, I'll add an external indicator LED to the PCB using one of the free GPIO pins so that it will be much easier to diagnose a troublesome RP2040.

<img width="450" height="513" alt="usb2nes" src="https://github.com/user-attachments/assets/1e225425-4b8a-411e-a582-d66b4da59442" />

Lastly a sneak peek. I am working on a cut down version of the interface to attach to the NES/AV Famicom and compatible controller port. I am planning to spin it off into its own project repository because many features can be cut out of the code, but it will essentially run on the same "usb2famikb-lib". D0 being connected could even make controller emulation whether by keyboard or USB controller possible, or even have inputs fed in over i2c (TAS inputs fed into the console perhaps?). Having a controller port available on the interface to pass the controller through would be nice as well, but I will leave that for a later revision.

That's all for now. I will slowly add to the wiki and feed in updates as I get things done.