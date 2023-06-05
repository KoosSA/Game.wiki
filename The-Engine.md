# Intro
The Unnamed engine is an hobby project build using java.

# Basic workings
This chapter will explore the basic internal working of the engine.
## Input states
The engine has three main input states including `NONE`, `GAME` and `GUI`
### `NONE` state
This input state has no effect and only allows the force quit command (`LEFT_CTRL + LEFT_ALT + Q`). While the engine starts up in this mode, it should never be reached during a normal application cycle.
### `GAME` state
The game input state is the most complex input state as well as the state that the developer must add actions to. This state handles all gameplay related inputs such as interactions, camera movement, etc. These actions are added as events and are executed in the order of creation. These events include `[IKeyInputHandler](https://github.com/KoosSA/Game/blob/master/Client/src/main/java/client/io/input/receivers/handlers/IKeyInputHandler.java)`