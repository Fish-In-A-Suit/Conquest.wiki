This way of adding models is very likely to be changed in the future, as it's currently quite tedious and repetitive, not counting the fact that the models currently have to be hard-coded.

* Create a new class representing the specific object inside the **models** package and define it's vertex positions, indices and colours
* Define the model from step one to be a private member of class _**Game**_. Then initialize it at the start of the constructor of _**Game**_.
* Create a new **_GameEntity_** instance out of the data defined in step one inside the constructor of **_Game_**. Add this entity to the **entities** array of type _**GameEntity**_ in the same constructor.
* Implement keyboard input logic for that model (access it by an index in the **entities** array) inside Game.updateLogic(Window window)