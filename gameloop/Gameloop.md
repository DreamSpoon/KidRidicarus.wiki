# Kid Ridicarus - Game Loop
The following explanation is a work in progress, as is the code, so the two might not always align. This was written to explain the *intended* working of the Kid Ridicarus game loop.
To keep things clean and simple, the iterations of the game loop can be pictured as a set of snapshots of the gameworld at points in time.
Snapshots can not be altered after they occur (no backwards time travelling!).
Apply this concept recursively as much as possible in the game loop code:
To advance to the next state, do not alter the current state. Instead use "transient" variables/states to advance.
e.g. To prevent changes to the Box2D World state during World.step, extensions of the AgentContactSensor class can keep lists of start/end/continuing contacts, which are accessible after World.step is finished.
e.g. Split the update step into two (or more) parts to accommodate certain Agent interactions like Mario and head bump tiles:
  * In first part of update step (contacts update), examine list of bricks that Mario's head contacted (maybe he contacts two bricks) and apply head bump to at most one brick
  * In second part of update step (move update), Mario does his regular movement stuff and the bricks that his head hit will do their "bump" action
  * A virtual "mid-update state" is created in the first part (both Mario and the bump tile are given new info about head bumps)
  * Then, the regular update occurs (Mario does head bump stuff, and the brick tile does head bump stuff)

## Agency.update Order of Operations
### 1. World.step method is called
* World.step pushes/drives many of the other events in the game loop by applying physics and "advancing time"
* Agent contact sensors receive contact start/end events from Box2D World
* Sensors do not make any changes to Agents or Agency - they're basically lists that keep track of contact events
* Very little processing of contact events is possible at this stage because contact events are still being generated
* The game world is in a state of flux and does not "settle down" until World.step finishes
### 2. Agent Update Listeners are called in order
* All contact start/end events have finished occurring
* Update listeners are called in order from lowest floating point value to highest floating point value (e.g. listener with update order = 0.5 is called before listener with update order = 0.8)
* Update listeners with equal order can be assumed to run concurrently (e.g. assume that two update listeners with update order = 0.5 are run at the same time)
* This is why it's important to never alter a past state, so that concurrent Agent updates do not interfere with each other
* Update listeners with equal order are not actually run concurrently but, the order in which they are run cannot be assumed to be constant - adopting a concurrent run outlook helps with coding
### 3. Agency Change Queue is processed
The following Agency changes are delayed until after all Agent update listeners have been called:
* Adding Agents to the list of all Agents (Agents can be created mid-update, but the new Agents can't be searched until update frame finishes)
* Removing Agents from the list of all Agents (and destroying their related Box2D bodies)
* Addition/removal of listeners: Update, Draw, Remove
These changes are processed at end of update frame, to prevent changes to current state while next state is being generated.
e.g. Contacts are kept constant by not destroying Box2D bodies until the update frame ends.
### 4. Update complete
* AgentUpdateListeners that were created during the update are NOT called until the next Agency update (all Sprite setup must be done at constructor time)
* New state is ready to draw; any DrawListeners that were created during the update can now be called by Agency.draw
* Draw is run independently of update, to allow frame to be drawn multiple times (e.g. multiple viewpoints) between updates

## Note(s)
Note 1:
Pre-game loop start is not covered here. Agency does not need pre-game loop start to load maps - it is assumed that map/audio/other resource loading is completed elsewhere, and then map/other agents are added to Agency. In a sense, each game loop is treated the same as every other game loop - there is no special first frame or last frame of game loop update. Any operations that might be put in first/last frame should actually be put in the Agent creation code / pre-creation code, or the Agent disposal / post-disposal code.
Note 2:
Some agents may require multiple updates to properly interact with Agency and other Agents. e.g. When a TiledMap meta agent is created, the first update is used to create the collision map bodies in Box2D, the second update is used to create Agents that need a collision map to "stand on".
