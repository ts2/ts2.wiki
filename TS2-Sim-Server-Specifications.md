# Description
This is the central piece of the software. It is shipped with the TS2 release.

It can be run:

- Locally for a standalone game (as it is now)
- Remotely on another PC or even on a cloud server for multi-player gaming

The TS2 sim server tasks are

- To centralize the game data, that is:
      -  Scenery layout (The track items, and how they are connected to each other, their states, etc.)
      - Possible and set routes
      - Services and Trains
-    To enforce interlocking by calling in turn the appropriate managers on :
     -   Route setting/unsetting
     -  Change of points position
     - Update of signals aspects
-    Make the clock tick

The TS2 sim server communicates with other TS2 components through websocket.

# Requirements
The TS2 sim server should be as simple as possible. As said above, it is only in charge of holding the data, have the complex calculations made by managers and send the info to the clients.

With this in mind, the following requirements must be met by the sim server:

- The sim server has no UI and will not depend on Qt or any of its binding
- The sim server only communicates via websocket. Other means of communication will be implemented by independent proxies.
- One sim server instance = one simulation only
- The sim server is started on the command line by giving it 3 arguments:
     - The port on which to listen for websocket connections
     - A Simulation to load (given as a JSON string)
     - A list of extra JSON strings to be stored as is and that can be requested by managers (For now, we only have TSL JSON data that will be requested by the SignalItem manager).
- Sim servers will be spawned by an external orchestrator that will manage the different simulations, which one to load, etc. 
    - This orchestrator will be included in the client for standalone and LAN games
    - A web orchestrator can be developed to spawn sim servers 'in the cloud' to have online gaming
- The sim server will register managers and clients as they connect. The sim server will NOT search for clients or managers.
- Sim server will include full test suite.

# Development Steps

Proof of concepts for TS2 sim server in different languages (e.g. Golang, C++, python) are welcome. 

These PoCs must pass each of the following steps successfully and have a test suite to demonstrate the achievement of the requirements

## Step one: Create simulation data structure and load from JSON

To pass the first step, the sim server must:
- Have the same data structure as TS2 v0.6 including references/pointers between instances
- Be able to load a simulation from v0.6 JSON simulation string to the data structure

## Step two: Serve data through websocket (pull mode)

To pass this step, the sim server must:
- To serve the incoming requests on the following route requests by returning appropriate JSON data 
    - Route ```/object``` should return the full list of object ids
    - Route ```/object/id``` should return the full data of the object with the given id (or code depending on the object)

## Step three: Implement TS2 internals

- Route setting
- Train positions

## Step four: Register clients and push required events (push mode)

To pass this step, the sim server must:
- Register clients that require to be pushed some events and push the said events
- Register managers that require to be called upon events to validate them


