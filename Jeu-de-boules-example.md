The Jeu de boules is found in the `jeudeboules_example.unity` scene. The example uses all three features of the back-end:

* Login
* Load and save the current state of the game
* Submit a highscore and load all highscores 

The main script of the game is `BallGame.cs`. This class sets up the game and handles all input.

## Load and save
The actual call to the back-end is handled by the [`BaseGame`](https://github.com/eamonwoortman/django-unity3d-example/wiki/BaseGame) class, which our `BallGame` extends. Our main script just needs to implement two methods to enable us to save (serialize) and load (deserialize) our game data. The `BaseGame` class will use these two methods to get and give us our game data.
### Saving
When saving the state of the game we need to save three things:
* The balls and their position
* The current turn of the player
* The position and rotation of the target cube

For this we created a data model class called `JeuDeBoulesData.cs`. When we save the game, we serialize this object to a JSON string with our JSON library.

Because our `BallGame` derives from `BaseGame` we need to override the `Serialize()` method. This method requires us to return the generic type we used to derive from `BaseGame`, our `JeuDeBouleGameData` in this case.

### Loading
Loading works the other way around. We receive an instance of `JeuDeBouleData` and then setup our target cube, our balls and the player his turn.

For this we need to implement the `Deserialize(T data)` method. This will return to us an instance of our game data object (in our case `JeuDeBouleData`).

## Highscores
At the end of a round the game will send your highscore to the server. This part isn't handled by our base class `BaseGame`. We make this call by ourselves. We do this by calling `ExampleBackend.PostScore(int score)`. This will make the POST request to our back-end. We can setup a delegate on the `ExampleBackend` to get a notification for the request was succesful or not. 