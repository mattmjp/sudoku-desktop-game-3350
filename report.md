Matthew Peters \
8024041

# Maintaining a Legacy System

## Getting the System Running
This section will explain how I got the legacy [Sudoku Game](https://github.com/Oskarowski/sudoku-desktop-game/tree/master) running on 
my system. 

### Dev Environment
IDE: Neovim \
Java Version: 21 \
Maven Version: 3.9.6
OS: Arch Linux \
My dev environment is all terminal based. I use Neovim as my code editor, mise to manage all dev tools, 
and tmux to manage my terminal. 

### Steps to Get Running
Upon following the README instructions and setting up my def environment upon running 
```
mvn install
```
as instructed by the README I ran into the error in the screenshot below.
[Error 1](./Error1.png) \
Upon reading the error messages I could see that the jooq dependency was causing the issue. After doing 
some digging around in the pom.xml files in the project I found that the JdbcDao module was the only module 
that uses jooq. After adjusting the pom.xml file for that module I ended up getting further in the compilation 
but still couldn't fully compile the project. 
[Error 2](./Error2.png) \
I did some more investigation and reading in the [maven documentation](https://maven.apache.org/pom.html#Plugins) and 
the [jooq](https://www.jooq.org/doc/latest/manual/code-generation/codegen-execution/codegen-maven/) documentation and discovered 
that the source of my issues was the JdbcDao module was not properly inheriting the jooq plugin 
through maven's pluginManagement system. After adding jooq to the parent pom.xml the project properly compiled. 
[Compilation]() \
ADDDDDDDDDD

## Understanding the System
This project is the classic Sudoku game played to pass time, build problem solving skills, and for many other reasons 
one would be inclined to try their hand at Sudoku. This particular build of the game allows the user to play the game 
on three levels of difficulty, save and load games manually in their file system or through the games database, and supports 
both english and polish languages. The game is built with the JavaFX platform to build the GUI that the user interacts with. It 
has a very simple UI to make the users interaction with the game as simple as possible. \
\
Below is a screenshot of the easy difficulty being changed to the Matt difficulty, its an easy difficulty.
[Name in UI]()
ADDDDDD

## Architecture Exploration and Reflection
The application appears to use an MVC architecture which is also stated in the README file. There are some clear separation of code in 
the different modules. The View module contains the View and Controller code for the application and is also contains the launch point 
for the application in App.java which initializes the application before handing over control to the MainMenuController.java controller. \

### Separation Between UI and Logic
Below the function endGame in the GameController.java file that show separation of UI and Logic. \
The endGame function calls to the sudokuBoard object to check if there is an end to the game, this is where the logic happens. 
If the game has ended it then updates the UI to show the user that the game has ended. \

```
private void endGame() {
  logger.info("Game Finished!");
  boolean gameFinished = sudokuBoard.checkEndGame();
  for (Node node : sudokuBoardGridPane.getChildren()) {
      if (node instanceof TextField) {
          TextField textField = (TextField) node;
          textField.setStyle("-fx-text-fill: green; -fx-alignment: center; -fx-font-weight: bold;");
          textField.setDisable(gameFinished);

      }
  }
}
```

Another spot where we can see separation of UI and logic is again, in the GameController. The GameController when called creates the new game 
or one from a passed file and sets up all the UI and Sudoku Fields for the newly created Sudoku Board. The Sudoku Board then listens for any changes 
to the UI elements and does any logic, checking for valid values and game end, and the GameController then appropriately updates the UI for those changes. 

### Coupling and Cohesion
There is very high coupling between the SudokuBoard.java, SudokuBox.java, SudokuColumn.java, SudokuRow.java, 
SudokuBaseContainer, and SudokuFiled.java. \
We can look at the below diagram to see the dependencies. \
ADDDDD \
The SudokuBoard depends on the SudokuRows, SudokuColumn, and SudokuBox which all depend on SudokuFiled and SudokuBaseContainer which have a 
dependency on the SudokuBoard. This is highly coupled code, but is cohesive. It makes sense the smaller parts of the SudokuBoard, rows, columns, box,
and baseContainers, depend on the board as a whole. This dependency chart is just a break down of the SudokBoard which is altogether highly cohesive and 
makes sense that it has high coupling. \
\
I would like to point out that there are also examples of low coupling that can be seen in this code base. The codebase uses the strategy pattern to 
select how it saves the game. This can be seen in the strategies folder of the view module and its implementation in the code below from the 
GameController.
```
private void saveSudokuGame(SaveSudokuBoardStrategy strategy) {
  Stage stage = (Stage) saveGameToFileButton.getScene().getWindow(); // Or any node to get the window
  try {
      strategy.save(sudokuBoard, stage);
  } catch (Exception e) {
      logger.error("Failed to save the SudokuBoard", e);
  }
}
```

### Reflection
The architecture of the application makes maintenance easy. The code is clearly divided up based on purpose through the code modules and the 
MVC architecture. The view module handles all UI and controller code. The Model module handles all model objects and their respective logic. The 
JdbcDao module handles the database and its logic and the Dao module handles saving to the file system. Within each of these modules there 
are no god classes and dependencies are injected appropriately to keep coupling low, except in the model module which makes sense for this application 
as explained above. \
There is also a very clear entry point to the application through App.java and a clear call chain: \
App.java -> MainMenuController -> GameController -> SudokuBoard \
And under the MVC architecture the GameCoontroller has subscribed to each field in the SudokuBoard to listen for any changes to then be able to 
appropriately update the UI. \
All of this put together, this code makes maintenance much easier than it could have been if there was not clear separation of responsibilities and 
MVC architecture implementation follow through.

## Testing and Build State
There are tests in this repository. The tests live in a test folder under each module's parent folder except for the View as the UI layer is not 
tested in this application. 

### Running the Tests
At first I could see that the tests were being run when I ran the tests and no tests were failing. Below is a screenshot of all the tests 
passing with the debug and compiler output removed for readability. \
ADDDDDD \
\
Upon referencing [this](https://www.baeldung.com/maven-jacoco-multi-module-project) website and [this](https://www.javathinking.com/blog/maven-multi-module-project-coverage-with-jacoco/) website I aggregated all of the code coverage reports together and the data gathered can be seen in the image. \
ADDDDDDDDD
Seeing the code coverage at first I was pleased to see that there was high code coverage of the model module. However, the Dao module and the 
JdbcDao module had much lower coverage. Upon investigating the JbdcDao module I discovered that the code written by the original author was 
well tested, but code called by the jooq library was not well tested as seen in the image below. I don't see this as being an issue since the 
library inner workings should have already been well tested and can be left to its original authors. \
ADDDDDD \
The Dao module was not as well tested and I discovered that this is due to the largest function in the Dao module, Names() in FileSudokuBoardDao is not 
being tested in the Dao module, but is being tested in the JbdcDao module and the coverage report does not catch this. \
Overall I would say that this repository has good code coverage. 

### Test I Wrote
