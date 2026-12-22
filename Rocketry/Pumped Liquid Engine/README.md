# Rocket Fueling System for a Pumped Liquid Engine rocket
This setup is directly adapted from JakeSays on Youtube, who developed this code and calculations. 
It assumes that you are using Turbo Pumps on the Fuel and Oxydizer lines to your umbilicals. 
It also is pre-set to LOX and LCH4 as Oxidizer and fuel, respectively. If you are not using these, you will 
have to change the `div CapV CapV` value to the molar density of the liquid you are using in the `Fuel-Controller.ic10`
and `Oxidizer-Controller.ic10` code files.  You will also have to change the `mul OMCap CapOV 33.3` and `mul FMCap CapFV 25` 
lines in the `Fuel-Controller.ic10` code file.

## Setup
Need: 
 - (2) Logic Memory Chips
 - (3) IC Housing (Compact)
 - (3) IC10 Chips
 - (1) Logic Switch (Dial)

NOTE:  *I added to the names of these devices the names of my rockets, to tell them apart on the network.*

1. On a wall panel, install all of the above. 
2. Configure the Dial to go from 0-98. This governs how full you want to fill the rocket tanks.
3. You will have a set of one IC Housing, Chip and Memory Chip for each of your Oxydizer (Oxygen) and Fuel (Methane).  I color-coded them appropriately.
   1. Oxydizer Memory, Oxydizer Controller
   2. Fuel Memory, Fuel Controller
4. Export the Controller code to these two chips. Set the Pins on each housing to:
     d0 - Oxydizer Memory chip
     d1 - Dial
     d2 - Oxydizer Turbo Pump
     d3 - LPA Oxygen on the rocket
     (repeat identically for the Fuel Controller)
5. On the third Housing, export the Fuel-Fill-Controller code. Set the Pins to:
     d0 - Liquid Pipe Analyzer Oxydizer on the Rocket
     d1 - Liquid Pipe Analyzer Fuel on the Rocket
     d2 - Oxydizer Memory Chip
     d3 - Fuel Memory Chip

## Fueling Process     
1. The two Turbo Gas Pumps for the Fuel and Oxydizer should already be set to zero and off.
2. Make sure that the LPAs are turn on, on the rocket.
3. Make sure your umbilicals are extended to the rocket and turned on.
4. Set the dial to the percentage full amount that you want on the rocket tanks.
5. The Setting of the memory chips should show a positive (large) number.
6. The Setting of the Turbo Gas Pumps for the Fuel and Oxydizer lines going to the Umbilicals should show non-zero, as well.
7. Activate the two pumps. They will go to zero when the rocket is filled to the percentage you requested on the dial. Turn them off.
8. Retract umbilicals after any validations that you want to do inside the rocket. Check your Rocket UI for total mols, etc.
9. Launch.
10. Profit. 