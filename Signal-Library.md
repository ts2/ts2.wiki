### What is it all about ?

Signal types (such as UK_3_ASPECTS, UK_4_ASPECTS but even BUFFER) are now defined in JSON configuration files and are not hardcoded anymore. This allows anybody to create its custom signals and the way these signals will behave in the simulation without the need to hack into TS2. It also allows to create such custom signals very quickly. 

### How does it work?

New signal types are defined in .tsl files in the data directory. All .tsl files are loaded when the application is started and are merged to create the signal library holding all available signal types.

TSL files are just plain JSON. There format is:
```JSON
{
    "__type__": "SignalLibrary",
    "signalAspects": {
...
    },
    "signalTypes": {
...
    }
}
```
This defines two type of objects:
- signalAspects is a library of aspects that signals can show. The same aspect can be used by different Signal Types in the same file or in other TSL files.
- signalTypes which defines all the different available types for a signal Item when editing it in a simulation file. A signal type defines the different aspects that a signal can show with the conditions for them to show.

#### Signal aspects
Signal aspects in TS2 have 6 possible "light bulbs" (three rows of 2) which are numbered:
- 1 at the bottom right next to the signal pole
- 2 at the left of bulb 1
- 3 above bulb 1
- 4 above bulb 2
- 5 above bulb 3
- 6 above bulb 4

The ```signalAspects``` key takes a dictionary as value whose:
- Keys are ```aspect codes```
- Values are ```aspect definition``` dictionary

```aspect definition``` takes 7 key-value pairs:
- ```__type__``` must be equal to "SignalAspect"
- ```lineStyle``` is 1 for buffers, 0 for all other signals
- ```outerShapes``` is a list of 6 integers defining the outer shape (background shape) of each of the 6 bulbs. Signification of each integer is given here: https://github.com/ts2/ts2/blob/develop/ts2/scenery/signals/signalaspect.py#L24
- ```outerColors``` is a list of 6 colors to fill the outer shape of each bulb. #RRGGBB format
- ```shapes``` is a list of 6 integers to draw the actual shape of each bulb. Same codes as ```outerShapes```
- ```shapesColors``` is a list of 6 colors to fill the shape of each bulb. #RRGGBB format 
- ```actions``` is a list of actions that the train must perform in turn when meeting this aspect (For now only the first action is executed). Each action is actually conforming to a speed limit (which can be 0) and is defined by a list of two numbers:
  - The first one is the target at which the action (speed limit) must be performed. It can be 0: ASAP, 1: Before this signal, 2: before next signal
  - The second one is the speed in metres / second to achieve at the target

#### Signal Types
A signal type is defined by its possible states. A state is an aspect together with the conditions for this aspect to show.

The ```signalTypes``` key takes a dictionary as value whose:
- Keys are ```type codes```
- Values are ```type definition``` dictionary

```type definition``` dictionary takes only 2 keys:
- ```__type__``` must be equal to "SignalType"
- ```states``` which is a list of ```state``` dictionaries

```state``` dictionary takes 3 keys:
- ```__type__``` which must be equal to "SignalState"
- ```aspectName``` is a string which must match one of the keys of ```signalAspects```
- ```conditions``` is a dictionary of conditions where:
  - Keys are ```condition codes```
  - Values are lists of parameters depending on condition codes. If condition code does not require parameters, it should be an empty list.

The order of the list of states is very important since every state will be evaluated in the order of the list to define the active aspect of the signal. The first state which matches all conditions defined in it is selected as the active aspect of the signal.

Available ```condition codes``` are:
- NEXT_ROUTE_ACTIVE (no parameters): A route must be set from this signal
- PREVIOUS_ROUTE_ACTIVE (no parameters): A route must set to this signal
- TRAIN_NOT_PRESENT_ON_NEXT_ROUTE (no parameters): No trains must be present on the route starting from this signal or between this signal and the next signal on the line if no route is set.
- TRAIN_NOT_PRESENT_ON_ITEMS (no parameters in tsl file): No train must be present on any items defined in "No train params" property (in TS2 editor).
- TRAIN_PRESENT_ON_ITEMS (no parameters in tsl file): Trains must be present simultaneously on all items defined in "Train present params" property (in TS2 editor).
- ROUTES_SET (no parameters in tsl file): At least one route defined in "route set params" property in TS2 editor must be set.
- NEXT_SIGNAL_ASPECTS (parameters = list of signal aspect names): The signal at the end of the route starting at this signal (or the next signal on the line if no route is set) must show one of the aspect given in the list.
- ROUTE_SET_ACROSS (no parameters): A route must be set across this signal, in the same direction as this signal, but neither starting nor ending at this signal (just going over)

### What can we do with it?

This system is very flexible to create all sorts of signals even with complicated logic. I've created the following new signals in just a few minutes (see UK.tsl and FR.tsl):
- Automatic signals : no need to setup a route from these signals, they just follow the next signal and check if there a train in the block
- UK "approach release from red" signals : I like this one because it seemed so difficult to setup with the previous signal system and it is now so easy to do.
- French BAL signals : I made them use almost all 6 "light bulbs" in turn, so it's interesting to see how signal aspects work.
