# PHMMU - An Implementation of the Apple HMMU, using PLDs.



<img width="1151" height="903" alt="2026-12-18 22 33 36" src="https://github.com/user-attachments/assets/4691b9af-2678-4f13-903c-0041df4f9711" />


## So What Is It? 

This is a reimplementation of the HMMU as found in the Macintosh II, in three GAL16V8 PLDs.
The design is intentionally designed to look like a replica of the original HMMU prototype found on the "Paris" Macintosh II prototype. 


<img width="500" height="293" alt="image" src="https://github.com/user-attachments/assets/897f40f7-908b-4b1a-aa41-050b55a88d28" />


The Original Paris Prototype HMMU: https://apple.fandom.com/wiki/VLSI_VI475?file=Apple_HMMU_prototype.jpg




<img width="500" height="375" alt="telegram-cloud-photo-size-4-5848147072647896300-y" src="https://github.com/user-attachments/assets/23070179-d056-4c59-953c-43fb7b05a49d" />


My Own Implementation, Next to an Original HMMU.


## What Does It Do? 

The HMMU is effectively a very cut down MMU, that fits into the same socket as the MC68851 MMU. 
This provides two modes of operation - 24 bit mode (where the 68020 address map is reshuffled around) and 32 bit mode, which directly passes the 68020 address pins to the external address lines.
More information is provided in the patent for the MMU: https://patents.google.com/patent/US4774652A/en

At the moment, the "working" equations implement the schematics as detailed in the patent in two GALs - (MAP-HI and MAP-LO).
The third GAL (ASF) is used to generate the physical address strobe from the FC0-FC2 signal, and the 68020s address strobe. 
At the moment, the physical address strobe is generated in a different method than the one detailed in the patent. 
The equation is identical to that found in the Macintosh IIx, IIcx and the SE30 - which is sufficient for the PHMMU to operate. 

However, the working equations omit the Bus Error generation that the HMMU implements. 
This missing functionality basically implements a Bus Error (BERR) whenever a write is attempted whilst FC3 and A14 to A31 are all low. 
The Work In Progress PALs are an attempt to add this functionality back in. 
However, the PHMMU does work, the system will boot up in 24 bit and 32 bit mode. 
Although it must be noted that the system can occasionally lock up, likely due to the missing BERR generation. 


<img width="240" height="320" alt="telegram-cloud-photo-size-4-5843788612850356748-y" src="https://github.com/user-attachments/assets/23cc6823-c610-4f7c-b2c5-f638a1b95dc2" />
<img width="240" height="320" alt="telegram-cloud-photo-size-4-5843788612850356749-y" src="https://github.com/user-attachments/assets/46a2d885-9f46-4093-ac90-bbb87e39da3b" />


## Current Status of the Project

The current VDEV1 gerbers need some slight tweaking on the board before the PHMMU will work. 
This includes adding a bodge wire from the resistor to pin 11 of the ASF. 
The track connecting the resistor to pin 11 of U1 (MAP-HI) needs to be cut.
Two more connections are then needed to link pin 11 of U3 (ASF) to pin 5 of U1 (MAP-HI), and then pin 18 of U2 (MAP-LO).

<img width="640" height="480" alt="telegram-cloud-photo-size-4-5848147072647896301-y" src="https://github.com/user-attachments/assets/2da61ef3-4ca6-4795-ae1f-3ae28ca718f2" />

The above PHMMU has the required bodges for the board to work. 

VDEV2 Will include all of the bodges required, as well as the additional tracks required for the BERR Generation. 
The WIP equations will be tested with a modified VDEV2 board first, to see if the BERR generation resolves the random lockups. 
