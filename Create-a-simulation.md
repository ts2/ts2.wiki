TS2 allows you to create your own simulation thanks to the integrated editor.

The editor has 6 tabs:
- General tab
- Scenery tab
- Routes tab
- Train Type tab
- Service tab
- Trains tab

When creating a new sim, you should fill in the tabs in order.

# General tab
This tab holds the options of the simulation. For a start, you need just give it a title, and you can come back to the options later.

# Scenery tab
This tab allows you to create the layout of your simulation. The scenery is composed of 'Track Items' connected together.

## Inserting a track item
To insert a track item, just drag it from the tools box into the layout. You can then move it around and resize it if the item allows it.

You can modify the properties of each item in the properties window. Among the different properties, we have:
- Maximum speed: This is the maximum speed allowed for trains on this item. It is expressed in meters per second.
- Real length: This is the length this item would have in real life, expressed in meters.

Signal items are special items that can have different types. Select the type you want in the properties.

Buffers are signals with type 'Buffer'.

## Deleting a track item
Select the item and click on the del key. (Note for ubuntu users, the del key does not work on unity, so please use the Edit->Delete menu instead)

## Validating the scenery
Before you can go to the next tab you need to validate your scenery by clicking on the 'Validate Scenery' button on the page. 

To have a valid simulation : 
- All items should be linked
- Items at the end of the scenery should be 'End items', even if you have put a buffer
- Do not make loops, they are not supported yet

# Routes tab
This tab enables you to define authorized routes. This tab is enabled only if the Scenery tab has been validated.

To define a route, you should:
- Switch points as you need by clicking on each one
- Select the signal at the beginning of the route
- Select the signal at the end of the route: The route should be highlighted
- Click on "Add route"

# Train Type tab
On this tab you will create the different rolling stock that will be available in your simulation.

A train type can itself be composed of several 'elements', each of which must be other train types. When you define elements, this will allow the train type to be split during the simulation.

For example:
- Train type EMU type 315 (4 vehicles)
- Train type double EMU Type 315 composed of "EMU type 315" + "EMU type 315" (8 vehicle)

Now if we have 1 loco + 8 cars and we only need to split the loco but the 8 cars will always be kept together, then we will define the following types:
- Type "loco"
- Type "8 cars"
- Type "loco with 8 cars" composed of "loco" + "8 cars"

# Service tab
With this tab you can create the timetables.

# Trains tab
A train is an instance of train type running a service. You can define each train independently or have them generated automatically from services by clicking on the appropriate button.