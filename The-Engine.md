# Intro
The Unnamed engine is an hobby project build using java.

# Basic workings
This chapter will explore the basic internal working of the engine.
## Input states
The engine has three main input states including `NONE`, `GAME` and `GUI`
### None state
This input state has no effect and only allows the force quit command (`LEFT_CTRL + LEFT_ALT + Q`). While the engine starts up in this mode, it should never be reached during a normal application cycle.
### Game state
The game input state is the most complex input state as well as the state that the developer must add actions to. This state handles all gameplay related inputs such as interactions, camera movement, etc. These actions are added as events and are executed in the order of creation. These events include the interfaces that can be found [here](https://github.com/KoosSA/Game/tree/master/Client/src/main/java/client/io/input/receivers/handlers). Of these I prefer to use the [IGeneralInputHandler](https://github.com/KoosSA/Game/blob/master/Client/src/main/java/client/io/input/receivers/handlers/IGeneralInputHandler.java) but tjis is just personal preference.
### Gui state
The gui input state pass all inputs to the NiftyGui library for handeling. Just note that custom input events such as the ones described in the Game state above, will not work. Therefor all interaction should be done via the GUI.
