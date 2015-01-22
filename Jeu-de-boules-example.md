The Jeu de boules is found in the `jeudeboules_example.unity` scene. The example uses all three functions of the back-end:

* Login
* Load and save the current state of the game
* Submit a highscore and load all highscores 

The main script of the game is `BallGame.cs`. This class sets up the game and handles all input.

## Load and save
When saving the state of the game we need to save three things:
* The balls and their position
* The current turn of the player
* The position and rotation of the target cube

For this we created a data model class called `JeuDeBoulesData.cs`. When we save the game, we serialize this object to a JSON string with our JSON library.

Loading works the other way around. We receive an instance of `JeuDeBouleData` and then setup our target cube, our balls and the player his turn.