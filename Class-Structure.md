### main.cpp
- Contains Engine object and calls the engine.Run() function. No other functionality as of yet.

### Engine.cpp
- Contains three Controller pointer objects - one for the menu, one for the game, and one to store the currently active Controller.
- Contains an SDL renderer object and an SDL Window object.
- Run()
	- creates menu and game Controller objects, and assigns the menu as the active Controller.
	- Initialises the SDL window and renderer
	- Starts game loop. Calls Draw() and Input() in every iteration, and increases the timeAccumulator counter using SDL_GetTicks();.

- Input()
	- Processes keyboard input. Currently outputs a message when any key is pressed, and closes the program if the Escape key is pressed.

- Update()
	- Calls the update function of the currently active Controller. Checks if the current Controller is still in the foreground. If it isn’t, it switches the two Controllers by calling ToggleMenu()

- Draw()
	- Calls the Draw() function of the active Controller.

- ToggleMenu()
	- Checks if the bShowMenu flag is set to ‘True’. If it’s True, set the active Controller to the Menu. If it’s ‘False’, set the active Controller to the Game.

### Controller.cpp
- Base Controller class containing the virtual functions Update(), Draw(), LoadScene() and LoadAssets(), inherited by ControllerGame.cpp and ControllerMenu.cpp.
- Getter and Setter for the foreground status flag.

### ControllerMenu.cpp
- Inherited the Update(), Draw() and LoadScene() functions from Controller.cpp. Currently only the Update() function sets the bActive flag to false.

### ControllerGame.cpp
- Inherited the Update(), Draw() and LoadScene() functions from Controller.cpp. Draw() function draws the placeholder shapes. No other functionality yet.