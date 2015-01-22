All examples derive from `BaseGame`. It keeps track of the login and savegame menu and sets up delegates for these menu's. For example: whenever the Save button is pressed, the `BaseGame` will handle that and make a request to the back-end.

When deriving from `BaseGame` you need to override two methods:
* `T Serialize()`: called whenever the game needs to be saved. The returned instance of `T` will be serialized to a JSON file and then saved on the server.
* `void Deserialize(T data)`: called whenever the game wishes to be saved.