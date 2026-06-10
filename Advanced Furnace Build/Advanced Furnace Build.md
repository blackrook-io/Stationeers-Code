# Advanced Furnace Build

![](Images/image.png)

<br>

Ideally, this furnace build should be done on a 1x2 grid of steel frames with the furnace entirely enclosed into a room of Reinforced Walls/Windows (late game). Pressurizing this room retains heat in the furnace and isolates any accidents, if you make one wall of this room a normal wall or window, so any explosion gets directed or vented in a specific, safe direction to protect your base.  Exhaust piping can be directed into a filtration system or just vented safely away.

<br>

The Control Systems of the furnace need not be physically near the furnace room itself, they can be remote. The goal is to be able to remotely control the furnace from a safe or convenient distance. 

## Process Flow:

![](Images/image%202.png)

1. User selects Ingot at the Control panel and then presses the Start button (bottom right).
2. Database gets TARGET TEMP and TARGET PRESSURE (center).  
3. Database sends this data to the Furnace Controller IC and stores them in the stack.
4. Furnace Controller calculates and activates.  Comes up to temp/pressure.
5. Furnace Controller gets the selected ingot hash from the Database, and when it matches, ejects the ingot and goes back into the Idle Loop (shutdown).
6. Foundry Database clears the control station readouts and selections.

<br>

## IC Housings used:

![](Images/image%203.png)

Furnace Controller \- This manages the pressurization and furnace states of the smelting process, as well as the operational state (open/closed) state of the advanced furnace.  Given the data from the Foundry Database, it manages the Fuel and Coolant Pumps to hit the proper numbers, and produce the ingot, and eject.

  **_NOTE:_** 

  The `Setting` of the Furnace Controller shows a State of the furnace, process-wise. You could couple a Diode light to this integer, changing the `Color` accordingly for a visual indicator of the status of the process.

    0 - Idle loop - Fuel and coolant pumps are off, the furnace is vented and empty, cooling.  
    1 - Starting up - **It is important that this is only set by the Foundry Database.**_
    2 - Operation - Active temp and pressure activity, furnace is loading and/or smelting
    3 - Ejecting - Hash of the requested ingot matches the ingot hash in the furnace.

<br>

[Foundry Database](https://steamcommunity.com/sharedfiles/filedetails/?id=3740210673) \- This controller manages the lookups of Target Temperature and Target Pressure for smelting the various ingots that are chosen at the Control Station. Once the `Start` button is pressed, this system sends this data to the Furnace Controller for use in the calculations there. It also sets the optional readout LEDs at the Control Station, for reference.  Note here that these are the only two numbers sent, as the Furnace Controller works toward those numbers.

<br>

[Foundry Hash Lookup](https://steamcommunity.com/sharedfiles/filedetails/?id=3740211339) - This controller is simply a user convenience, as it sets the control system display console to the corresponding ingot image, based on the Control Station’s`IngotSelectDial` current integer. It operates alphabetically for fast lookup.  Since Coal and Cobalt are never ‘smelted’ by themselves, they are omitted from the selectable ingots.  

<br>

[Silo Inventory](https://steamcommunity.com/sharedfiles/filedetails/?id=3740211889) - This IC simply manages the LED displays of current silo contents in the furnace area, reading the silos and displaying their ore inventory counts (stacks of 50). There is one silo for every ore, Coal and Cobalt included, and then one more for Steel Ingots as those are also Advanced Alloy requirements.  _Instead of coding up the system to make Steel then add the other components for advanced alloys, it is easier to just keep an inventory of 50g Steel ingots on demand._

![](Images/image%204.png)

![](Images/image%205.png)

[Silo Delivery](https://steamcommunity.com/sharedfiles/filedetails/?id=3740212293) - This IC is going to simply send the proper ores to the Furnace once the Furnace Controller signals to do so when it begins it’s “Start” phase.  This IC then checks the integer of the `IngotSelectDial`, sends the proper ore counts and then clears itself, waiting for the next signal.

<br>

Emergency Vent Controller - 

![](Images/image%206.png)

This is a simple controller to allow manual venting of the Exhaust pipe system and keeping the pressure low. This shunts exhaust away from the filtration system for gases/atmosphere and out a chimney stack pipe away from the base in the event of a critical pressure or temperature situation.  It utilizes a Turbo Pump to clear as much as possible in as quick a time as possible. 

![](Images/image%207.png)

<br>

[Fuel Mixer Controller](https://steamcommunity.com/sharedfiles/filedetails/?id=3740213476) - Manages the Fuel Tank, the Gas Mixer ratio and the maintenance of that section of the system.  It runs independently from the Furnace, so as to not be coupled to it, but also because it might be physically distant from the furnace. This allows this system to maintain set levels of properly mixed and ready Fuel not just for the Furnace but any Combustion Centrifuges or Deep Ore Miners that you might need to fuel, as well.

 **_SAFETIES:_** 
    * Each input (CH4, O2) pipe is checked to ensure that it has at least 1.0 MPa of pressure (this is adjustable in the code) or it will not engage the Fuel Mixer.  
    *Also in the code are MIN and MAX TANK PRESSURE settings, adjustable to maintain pressure levels based on preferences. 

![](Images/image%208.png)

* * *

<br>

### Furnace Parts Needed

- 1 Advanced Furnace, named:
    - _Furnace_
    - 1 Electronic Parts
- 1 Gas Mixer, named:
    - _Fuel Mixer_
- 2 Volume Pumps, named:
    - _Fuel Pump_
    - _Coolant Pump_
    - \[Optional\] Pumps on the O2 and CH4 lines.
- 5 Pipe Analyzers, named:
    - _O2 PA_
    - _CH4 PA_
    - _Fuel PA_
    - _Coolant PA_
    - \[Optional\] Exhaust PA  (Not used in the code but recommended for info displays)
- Small Insulated Tank for ready-mixed Fuel \*
    - _or_ 6 Gas Utility for 2 inline large storage tanks
- Lots of Chutes, Lots of Insulated Pipe
- Lots of Heavy Coil

_\* good if you are also fueling Combustion Deep Miners and/or Centrifuges, separately._

### Furnace Build:

The Advanced Furnace is built and assembled in the usual manner, of course. Arrange and build your input and output chutes, as desired.  The furnace will need both power and network (joined) for this.  

- Run the Liquid Output to an Active Liquid Drain somewhere safe. You can reclaim and filter this, if needed.
- Run your Output piping either to your Gas Reclamation/Filtration System or vent it a safe distance from your base.

![](Images/image%209.png)

The input pipe is the concentration of careful attention.  We are going to build two feeds into this Input on the back of the furnace, one that pumps Fuel to the furnace and one that pumps inert Coolant, such as Nitrogen, for pressurization for certain alloys. This setup mixes fuel separately elsewhere, requiring simply a pipe up to the furnace, terminating in a Volume Pump that the Furnace Controller code operates.  The Coolant and Fuel pipes then join together into a ‘T’ fitting at the Input of the furnace to minimize risk. A single segment of pipe can be emptied each tick by a furnace on ‘Input 100’ setting, so do not expect to store gases in this pipe segment.

<br>

The independent Fuel Mixer Controller has the singular task of maintaining a supply of pre-mixed Fuel in a tank.  It operates based on the current gas temperatures from the sources to get the right 67% Methane/33% Oxygen mix. **Note here that the controller assumes that your O2 feed is connected to the second (”bottom”) input of the Gas Mixer. (see below)** This build uses a tank between the Fuel Mixer and the Fuel Pump, which this Controller maintains at a set pressure range to always ensure Fuel is available (I use 10-20MPa). 

<br>

Be sure that you get the build order of this section of the furnace right, for messing this up can result in an overpressure situation and an explosion.  

![](Images/image%2010.png)

Here you see the brown reclaim line that I used when building this system out, as I needed to completely empty the tank and fuel line from testing the Fuel Mixer code (had a bad mix). That is not needed for you, but since it might come in handy some time, I left it in place. This line just fed back into my exhaust line that the Gas Atmospheric Filtration system separated back out to reclaim the O2 and CH4 for reuse.

<br>

Simple layout diagram:

                                            ( Fuel Tank )

Furnace ==== Fuel Pump ==== ||  ==== Fuel Mixer \== CH4 gas line == CH4 Analyzer == CH4 source

                 ||                                                          ^ ===== O2 gas line === O2 Analyzer == O2 source

                    \== Coolant Pump ==== N source

<br>

Below you will see the two Pumps (Fuel and Coolant) leading to the furnace.

<br>

![](Images/image%2011.png)

The Coolant line just requires a Pipe Analyzer to read temperature and pressure and a named Volume Pump to activate and send coolant into the furnace when needed. The Furnace Controller will use this data to properly mix Coolant and Fuel, when needed, during the smelting process.

<br>

An assumption, at this point, is that your chosen Coolant gas (I use and recommend Nitrogen), your CH4/H2 gas and your O2 gas sources are all sufficiently pressurized to something above 2MPa, meaning that you have adequate gases to get this furnace fired up. Insufficient gases can cause problems in the fuel line and production process. I recommend tracking and alerting on these three critical gas storage amounts/pressures to alert you of potential outages at your Control station, so that you do not start a smelt without proper gases.  Leaving this furnace in a low supply state (high pressure, no coolant) can result in very bad results as the controller will keep attempting to reach the proper Temp or Pressure for the selected ingot.

<br>

* * *

<br>

## Control Station:

_This station can be combined and co-located with the Silo Inventory and Control systems, below.  If you also wish, your control station could have displays showing your gas network inventories._

### Control Station Parts Needed:  

_This station is combined with the Silo Inventory and Control systems, below._  

- Modular Consoles (NOTE: This build assumes the [Modular Consoles Mod](https://steamcommunity.com/workshop/filedetails/?id=3505169479))
- Modular Console Displays
- Modular Console Labels
- Modular Console Inputs
- **\[Required\]** 6 IC Housings (Compact) and IC10 Chips, named:
    - _Furnace Controller_
    - _Foundry Database_
    - _Fuel Mixer Controller_
    - _Foundry Hash Lookup_
    - _Silo Delivery Controller_
    - _Silo Inventory Controller_  
These, of course, have their respective IC code loaded  
NOTE: This code expects Compact IC Housings, with the data and power ports as one. Change the code if you use the standard IC Housing configuration.
- 2 HASH Display Cards in Consoles
    - Set one to watch the Foundry Hash Lookup IC
    - Set the other to watch the Furnace product
- Several Modular Console LED3s, named:
    - _CH4Reading_
    - _O2Reading_
    - _MixerSetting_
- Modular Console Dial, named:
    - _IngotSelectDial_
- Modular Console Light Diode Small, named:
    - _FuelMixStatus_

This is just a fun control station with all the Inputs and Displays that you will want to manage your foundry process from a single location.  This can be located anywhere you wish, built however you like.  The code controllers are expecting a few things to be specific, however, such as the `IngotSelectDial` being specifically named as an example.  The Pumps feeding the furnace, anything called out with a specific name, above, is called out by name in the respective areas of the IC code so ensure that they match exactly.  

<br>

**BIG NOTE**:  The HASH codes used in the code are referencing items found only in the **Modular Consoles Mod**.  If you choose to use standard game equipment for your control station, it is up to you to edit the code accordingly.

<br>

In addition, feel free to add as many additional Consoles and monitors as you wish or require.  A good addition to this setup would be a matched control station for your Atmospherics system, for all your stored gases.  Or readouts on counts of ingots and alloys you have on hand in your storage system for your manufacturing section.

<br>

* * *

<br>

## Silo Inventory and Controller Systems:

- 9 SDB Silos (8 ores incl Coal + Steel)
- 9 Sorters
- 9 Stackers
- Lots of Heavy Coil
- Lots of Chutes
- 2 IC Housings (Compact) and IC10 Chips, named:
    - _Silo Delivery Controller_
    - _Silo Inventory Controller_
- Modular Consoles **\***
- Modular Console Displays **\***
- Modular Console Labels **\***

**\*** _You may already have these if you built the Furnace Control Station the way that I did, above. I list them here in case someone is building this as a standalone setup._  

_<br>
_

![](Images/image%2012.png)

These two ICs will run a display of current Silo inventory on a Modular Console system, tracking how much ore of each type is available in storage. These are intended to be built into your control room, but you can of course run this system separately elsewhere, as well. Note that the Silo system network and the Furnace system network need to be the same, as the Silo Delivery Controller is directly signaled by the Furnace Controller with the final selection/confirmation of the ingot required, which triggers the delivery process.  If you wanted to separate these, a Logic Memory could be used and the respective codes store and clear that object accordingly, but that modification is up to you.

<br>

The second IC will simply await being signaled by the Furnace Controller.  It then checks the `IngotSelectDial` on the Control station, then sending the proper ores into the chute delivery system to the furnace.  

<br>

**NOTE:** _This is currently built to be a single-ingot process and does not handle multi-ingot counts._

<br>

When building the Silo array, each should be named “Silo <Ore>” (”Silo Coal”, “Silo Steel”, “Silo Cobalt”). Each Silo should have an attached Stacker set to 50, with a Logic Sorter (named like the Silos, “Sorter Coal”, “Sorter Steel”) set to sort out the particular Ore or Ingot type for that Silo.  When building, remember that the wanted/accepted chute is on the left side of the Sorter, the reject/pass chute is on the right.  Thus, the left eject port needs to connect to the Stacker, the right eject port passes the non-matching ore to the next Sorter in line. 

<br>

![](Images/image%2013.png)

In this image, the ore comes down the line, coming in from the right side of the image, and accepted ore matches go into the stacker (coming out of the LEFT output port on the sorter), then into the silo.  All ore rejects continue down the line.  You might want to do something with last-sorter-rejects, I just dump it to the floor for manual management. If a Mining Backpack or Reagent Mix gets into the sorter system, they will be spit out here.

<br>

The code for each Logic Sorter is hand-loaded using a temporary IC Housing and Chip, with the d0 set to the specific Logic Sorter for that Ore/Ingot type.  This should only need to be done once, and can be tedious, but it only takes about five minutes.  I use a laptop to change the code, export to the chip, change the pin on the IC Housing to the right Sorter, load the chip and power the Housing.  Repeat ten times.

<br>

**NOTE:** If you get an error while doing this, check that you actually placed a Logic Sorter and not a standard Sorter.  Standard Sorters will not take this data load and will throw an error on the IC Housing when you turn it on.  This has caught me many times.  Just swap out the Sorter to be a Logic Sorter and make sure you set the name properly again.

<br>

### Logic Sorter IC Code

```
alias sorter d0
define steel HASH("ItemSteelIngot") # ItemCoalOre, ItemCopperOre, etc.
s sorter Mode 1 # Any
clr sorter # erase any stale instructions in RAM
sll r0 steel 8
or r0 r0 SorterInstruction.FilterPrefabHashEquals
put sorter 0 r0
```

<br>

Once this system is built, you can build a separate Unpacker (Stacker kit) and a Logic Sorter with the sorting type set (using the same IC Chip and Housing process above) to a Mining Backpack,  Dump the non-matching into your silo feed chutes in front of the sorter system for your ores, and accept the backpack, deliver that back to the player.  I recommend having a standalone Input Chute joined in near the furnace, for the occasional manual use, as well.

<br>

The outputs of the Silos should feed into a chain of chutes that deliver to the Furnace input.  The Silo Delivery Controller will open the individual silos to send the right ores, when needed.

<br>

* * *

<br>
<br>

## FURNACE LOGIC

See the code listing up above.  The Furnace Controller simply handles the Furnace, the Fuel Pump and the Coolant Pump. Below is the relevant math to calculating the two Volume Pump settings, based on the TARGETTEMP and TARGETPRESSURE stored and retrieved from the Foundry Database controller.

<br>

### Fuel Pump Setting:

   500 x ( ( `Fuel PA Volume` x `TARGETPRESS` ) x ( ( `TARGETTEMP` + 100 ) / `CURRENTTEMP` ) )   
                                                 -----------------------------  
                         ( `Fuel PA TotalMoles` x `Fuel PA Temperature`) x 8314.46

<br>

### Coolant Pump Setting:

    `Coolant PA Volume` x  ( ( `CURRENTTEMP` / `TARGETTEMP`) / ( `Coolant PA Temperature` x 250,000 )   
                                                  -----------------------------  
                   ( `Coolant PA TotalMoles` x`Coolant PA Temperature` ) x 8314.46

<br>

## Pump Rules

Once those two are set, we then do calculations to determine if the Pumps should be ON or if we should be VENTING.

  If (Is `CURRENTPRESS` > (`TARGETPRESS + 100`)), then set Furnace `SettingOutput` to 30, else leave 0

  Set `Fuel Pump` ON if:  `CURRENTTEMP` < `TARGETTEMP`   or   `CURRENTPRESS` < `TARGETPRESS`

  Set `Coolant Pump` ON if: Is `CURRENTTEMP` > ( `TARGETTEMP + 100` )

<br>

_It should be noted that it can take time for this setup/code to build the appropriate level of pressure in the furnace to deliver the ingot as selected, but personally, I much prefer it this way versus a faster pressurization. Future tweaks may ensue to speed this process up, but for now I am leaving it this way as I prefer to err on the side of caution than not._