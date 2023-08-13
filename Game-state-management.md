##How the game states work  
The game is built upon different states of the game, eg. main menu state, battle state etc.  
The game1.cs, the first loaded script of the game, creates the Game State Manager and then loads the party creation state to the manager, this is the first state the the player will see at this point of the game.  
  
Once the party creation state is loaded, singleton state manager will create the state, it is able to do this because the party creation state had been loaded previously. The state takes the desktop from game1.cs and the graphics device, from this it can load the ui classes and functionality classes.  
  
To load a new state, you call the `Game_State_Manager.Instance.AddScreen(new Party_Create_State(GraphicsDevice));` method  
to unload a state call the `Game_State_Manager.Instance.RemoveScreen();` method