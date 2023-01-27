# Schematic
* Run ERC, check for violations
* Check for unused/unnecessary components
* Check parts being used - are they in [Shared Parts](https://github.com/broncoracing/Wiki/wiki/Shared-Parts)?
  * If not, could they be replaced by one of the shared parts?
* Voltage regulators - check decoupling capacitors or other passives (Check part datasheets).
* Decoupling capacitor (100nF/0.1uF or other value recommended by datasheet) on digital ICs
* If the board has a microcontroller, make sure the programming header is included and accessible
* If using CAN, include the 4 pin CAN/power header from [Shared Parts](https://github.com/broncoracing/Wiki/wiki/Shared-Parts)
* Reverse voltage protection?
* Overvoltage/surge protection?
* ESD protection (TVS diodes, series resistors) on IO
* Test points for critical circuits (Anything analog/discrete digital logic)
* Appropriately sized resistors/capacitors (make sure the voltage rating is high enough)
* Don't use tantalum caps unless you have a real good reason

# PCB/Layout
* Layer stackup - Signal, gnd, power, signal
* Run DRC, check for violations
* Check routing of key signals
* Check for traces under sensitive or noisy components.
* Look for traces/pads that can be susceptible to solder bridging.
  * if two adjacent pins are connected, make the trace go out and back rather than
* check for dead-end traces (unless there on purpose).
* Make sure vias can handle high enough currents for high current traces.
* Where possible, use power/ground planes.
  * Ground planes necessary under high speed traces
  * Stitching vias for planes on multiple layers
* Make sure part footprints match datasheet
  * Especially non-standard footprints
* ESD protection near connectors
* Differential pairs (e.g. CAN) lengths matched
* Board outline is appropriately sized/shaped
* Proper mounting holes + clearance around holes
* Mounting holes isolated or grounded?
* Silkscreen labels for connectors/test points
* Author/board name/revision/date (month only is fine) on silkscreen
* Meme

# Part selection
* Are parts available?
  * Are there many in stock or equivalent parts available?
  * Particularly for parts that are likely to fail or need replacement
* Footprint sizes - don't make us hand-assemble too many 0402s!