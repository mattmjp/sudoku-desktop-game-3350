---
title: Maintaining a Legacy System
author: Matthew Peters - 8032041
date: December 4, 2026

colorlinks: true
linkcolor: DarkBlue
urlcolor: DarkBlue
citecolor: DarkBlue
geometry:
  - top=1in
  - bottom=1in
  - left=1.25in
  - right=1.25in
---

## Getting the System Running
This section will explain how I got the legacy [Sudoku Game](https://github.com/Oskarowski/sudoku-desktop-game/tree/master) running on 
my system. \

### Link to My Fork of the Project
The link above is to the original Sudoku Game. Click [**HERE**](https://github.com/mattmjp/sudoku-desktop-game-3350) to go to my fork of the game for this 
assignment.

### Dev Environment
IDE: Neovim \
Java Version: 21 \
Maven Version: 3.9.6 \
OS: Arch Linux \
My dev environment is all terminal based. I use Neovim as my code editor, mise to manage all dev tools, 
and tmux as my multiplexer. 

### Steps to Get Running
Upon following the README instructions and setting up my def environment upon running 
```
mvn install
```
as instructed by the README I ran into the error in the screenshot below: \

![Error 1](./imgs/Error1.png) \

Upon reading the error messages I could see that the jooq dependency was causing the compilation issue. After 
poking around in the pom.xml files throughout the project I found that the JdbcDao module was the only module 
that uses jooq. After adjusting the pom.xml file for the JdbcDao module I ended up getting further in the compilation 
process but still couldn't fully compile the project. The next error is shown below. \

![Error 2](./imgs/Error2.png) \

I did some more investigation and reading in the [maven documentation](https://maven.apache.org/pom.html#Plugins) and 
the [jooq documentation](https://www.jooq.org/doc/latest/manual/code-generation/codegen-execution/codegen-maven/) and I discovered 
that the source of my issues was that the JdbcDao module was not properly inheriting the jooq plugin 
through maven's pluginManagement system. After adding jooq to the parent pom.xml the project properly compiled. \
![Compilation](./imgs/compilation.png) \

## Understanding the System
This project is the classic Sudoku game played to pass time, build problem solving skills, and for many other reasons 
one would be inclined to try their hand at Sudoku. This particular build of the game allows the user to play the game 
on three levels of difficulty, save and load games manually in their file system, or through the games database, and supports 
both the english and polish languages. The game is built with the JavaFX platform to build the GUI that the user interacts with. It 
has a very simple UI to make the users interaction with the game as simple as possible. \
\
Below is a screenshot of the easy difficulty being changed to the Matt difficulty, its an easy difficulty. \
![Name in UI](./imgs/name_in_ui.png) \

## Architecture Exploration and Reflection
The application appears to use an MVC architecture which is also stated in the README file. There are some clear separation of code in 
the different modules. The View module contains the View and Controller code for the application and is also contains the launch point 
for the application in App.java which initializes the application before handing over control to the MainMenuController.java controller. \

### Separation Between UI and Logic
Below the function endGame in the GameController.java file that show separation of UI and Logic. \
The endGame function calls to the sudokuBoard object to check if there is an end to the game. The logic of checking for a game end is 
done in the sudokuBoard object, not in the GameController.
If the game has ended the GameController then updates the UI to show the user that the game has ended. In this example we can 
see that the sudokuBoard object is doing logic and the GameController is doing UI work. \

```
private void endGame() {
  logger.info("Game Finished!");
  boolean gameFinished = sudokuBoard.checkEndGame();
  for (Node node : sudokuBoardGridPane.getChildren()) {
      if (node instanceof TextField) {
          TextField textField = (TextField) node;
          textField.setStyle("-fx-text-fill: green; 
                              -fx-alignment: center;
                              -fx-font-weight: bold;");
          textField.setDisable(gameFinished);
      }
  }
}
```

Another spot where we can see separation of UI and logic is again, in the GameController. The GameController when called creates the new game 
or creates it from data passed to the controller. It then creates the SudokuBoard which does the logic for the game and creates all of the UI 
elements for the game. Upon an elements state changing the controller then updates the UI appropriately. This shows a separation of UI and logic 
in the GameController class.

### Coupling and Cohesion
There is very high coupling between the SudokuBoard.java, SudokuBox.java, SudokuColumn.java, SudokuRow.java, 
SudokuBaseContainer, and SudokuFiled.java. \
We can look at the below diagram to see the dependencies. \
![Model Dependencies](./imgs/dependancies.png) \

The SudokuBoard depends on the SudokuRows, SudokuColumn, and SudokuBox which all depend on SudokuFiled and SudokuBaseContainer which have a 
dependency on the SudokuBoard. This is highly coupled code, but is very cohesive. It makes sense the smaller parts of the SudokuBoard, rows, columns, box,
and baseContainers, depend on the board as a whole. This dependency chart is just a break down of the SudokBoard which is altogether highly cohesive and 
makes sense that it has high coupling. \
\
I would like to point out that there are also examples of low coupling that can be seen in this code base. The codebase uses the strategy pattern to 
select how it saves the game. This can be seen in the strategies folder of the view module and its implementation in the code below from the 
GameController.

```
private void saveSudokuGame(SaveSudokuBoardStrategy strategy) {
  Stage stage = (Stage) saveGameToFileButton.getScene().getWindow();
  try {
      strategy.save(sudokuBoard, stage);
  } catch (Exception e) {
      logger.error("Failed to save the SudokuBoard", e);
  }
}
```

In general each module in this project is highly cohesive. There are modules for each type of database and or saving mechanism, a module for the 
model objects, and a module for the view and controllers. Each module is cohesive and highly coupled with itself, as seen in the 
model class. We can see that in the controller classes there is a de-coupling between saving and loading mechanisms, but a high coupling to the model 
classes. This is appropriate since the view gives a visual representation of the model.

### Reflection
The architecture of the application makes maintenance easy. The code is clearly divided up based on purpose through the code modules and the 
MVC architecture. The view module handles all UI and controller code. The Model module handles all model objects and their respective logic. The 
JdbcDao module handles the database and its respective logic and the Dao module handles saving and loading from the file system. Within each of these modules there 
are no god classes and dependencies are injected appropriately to keep coupling low, except in the model module which makes sense for this application 
as explained above. \
\
There is also a very clear entry point to the application through App.java and a clear call chain: \
App.java -> MainMenuController -> GameController -> SudokuBoard \
\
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

```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running helpers.UniqueCheckerTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.026 s 
        -- in helpers.UniqueCheckerTest
[INFO] Running models.SudokuFieldTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s 
        -- in models.SudokuFieldTest
[INFO] Running models.SudokuBoardTest
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.182 s 
        -- in models.SudokuBoardTest
[INFO] Running models.SudokuBaseContainerTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s 
        -- in models.SudokuBaseContainerTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 44, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running sudoku.dao.FileSudokuBoardDaoTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.130 s 
        -- in sudoku.dao.FileSudokuBoardDaoTest
[INFO] Running sudoku.dao.SudokuBoardDaoFactoryTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s 
        -- in sudoku.dao.SudokuBoardDaoFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running sudoku.jdbcdao.JdbcSudokuBoardDaoTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.749 s 
        -- in sudoku.jdbcdao.JdbcSudokuBoardDaoTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for SudokuGameProject 2.0-SNAPSHOT:
[INFO] 
[INFO] SudokuGameProject .................................. SUCCESS [  0.001 s]
[INFO] ModelProject ....................................... SUCCESS [  0.877 s]
[INFO] DaoProject ......................................... SUCCESS [  0.446 s]
[INFO] JdbcDaoProject ..................................... SUCCESS [  1.640 s]
[INFO] ViewProject ........................................ SUCCESS [  0.014 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  3.016 s
[INFO] Finished at: 2026-11-26T15:54:58-05:00
[INFO] ------------------------------------------------------------------------
```

\
Upon referencing [this](https://www.baeldung.com/maven-jacoco-multi-module-project) website and [this](https://www.javathinking.com/blog/maven-multi-module-project-coverage-with-jacoco/) website I aggregated all of the code coverage reports together and the data gathered can be seen in the image to make viewing test coverage easier. \
\
![Code Coverage](./imgs/code_coverage.png) \

Seeing the code coverage at first I was pleased to see that there was high code coverage of the model module. However, the Dao module and the 
JdbcDao module had much lower coverage. Upon investigating the JbdcDao module I discovered that the code written by the original author was 
well tested, but code called by the jooq library was not well tested as seen in the image below. I don't see this as being an issue since the 
library inner workings should have already been well tested and can be left to its original authors. \
\
![JdbcDaoModule Code Coverage](./imgs/jdbcdao_code_coverage.png) \
The Dao module was not as well tested and I discovered that this is due to the largest function in the Dao module, Names(), in FileSudokuBoardDao is not 
being tested in the Dao module, but is being tested in the JbdcDao module and the coverage report does not catch this. \


### Test I Wrote
I chose to write a unit test for the CheckEndGame function in the SudokuBoard class. I chose to test this function since it was one of the few 
functions not being tested in the model module and it would end up testing checkBoardFilled and isValidSudoku as well. Refactoring was not required to 
test this function and I was able to take advantage of helper functions that the original author created to make testing easier. 
The test lives in the model module in the test folder in the class SudokuBoardTest.java on lines 90-104 and is shown below. \

```
@ParameterizedTest
@MethodSource("provideInitiallyCorrectBoards")
void testCheck_EndGame(int[][] initialBoard) { 
  SudokuBoard emptySudokuBoard = new SudokuBoard(new BacktrackingSudokuSolver());
  SudokuBoard filledSudokuBoard = new SudokuBoard(new BacktrackingSudokuSolver());

  for (int y = 0; y < initialBoard.length; y++) {
      for (int x = 0; x < initialBoard[y].length; x++) {
          filledSudokuBoard.setField(x, y, initialBoard[y][x]);
      }
  }

  assertFalse(emptySudokuBoard.checkEndGame());
  assertTrue(filledSudokuBoard.checkEndGame());
}
```

## Maintenance Opportunity
I found a design flaw in the application which is that after starting a game there is no way to go back to the main menu to 
play again or start a new game in the middle of another one. This was annoying while testing and I can imagine would be
annoying to more users than just me. \

### Investigation
At first I thought it was odd that there was no back button and initially concluding that it might be in a menu that was not 
showing up since I am using 
Wayland, not X11. To test my hypothesis, I spun up a Windows VM and then ran the program on the windows VM and 
there was no back button on windows either. I did some poking around in the resources folder in the view module and found a 
file called primary.fxml that appears to have the code for a menu bar that adds a back button. I thought this was odd so I 
deleted the file, recompiled, and the application ran just fine so I can only conclude that there was supposed to be a menu 
bar that allowed the user to go back to the menu main once in a game, but this was scrapped for the two different .fxml 
resource files that the application now uses which lack a menu bar or a button to go back to the main menu.

### Implementation of Back To Main Menu
This feature would be quite easy to implement. I would add the button in the top corner 
in the SudokuGame.fxml file found in the view module resources folder and give it an identifier. In the GameController.java 
in the view module I would then add the functionality that if that back button is pressed it would ask for confirmation prompting 
the user to go back and save their current game first. The user could then proceed to the main menu without saving upon which
the application would clean up the game that was being played or the user could stay and not go back to the main menu. 
The flow would look like: \
\
hit back button -> prompt for confirmation \
if -- yes --> discard old game -> back to main menu \
else -- No --> continue current game \
\
This same going back to the main menu feature would also be used once a game is completed. There is currently no way to go 
back to the main menu once a game is complete in the current state of the application. When a game has been completed the 
app would prompt the user to go back giving no other options. The flow would be: \
\
won game -> prompt user to go back to main menu \
-- Yes --> main menu \
-- No --> do nothing \
\
The only files that would have to change are SudokuGame.fxml and GameController.fxml. There would be no need to introduce 
any seam into the system as the system is already well segmented and in a state that is easy to maintain. There is also very 
little to no architectural risk as we are just adding a button that in my opinion should've been there from the start and 
adding the ability to go back to the main menu after a game is complete which reuses the code from the button added. 

## Overall Maintainability Assessment

This repository is not currently being maintained. We know this as the last commit was two years ago and the original repo 
has been archived on github. However, the author left the application in an overall good condition for someone new to come 
into the codebase and maintain the application and add onto the application. 

### Technical Debt Observed

#### Dead Code \
The file primary.fxml not being used in any way in the application. This file should be removed since it is currently dead code. 
It is most likely dead code as the original author had an initial implementation idea, decided on a better way to build the UI 
and didn't fully remove the old way of using the UI. 

#### Duplicated Code \
In the file JdbcSudokuBoardDao.java in the JbdcDao module there are two almost identical close functions that do almost the 
same thing, however one does error handling and one does not. This appears to be technical debt from a rushed implementation.

#### Code Comments \
There is very little in the way of code comments. Occasionally there are like in the case of the JdbcDaoConnectionException.java 
file in the JbdcDao module where there are nicely formatted javadocs, but most of the code is not commented. Most likely due 
to lack of time in my estimation. 

#### Inconsistent File Naming and Structure \
In the model module we have some files that are not interfaces in the interfaces folder and some interfaces that are not 
in the interfaces folder. This is inconsistent and should be fixed to clear up any confusion. I would also name my interface 
files with some indication that they are interface files.

#### Undocumented/Inconsistent Error Handling \
There is an instance in MainMenuController in the loadSavedSudokuGameFromDB function where an error is handled like \
```
logger.error("Unexpected error occurred E23635", e);
```
What is E23635? I don't know, I can't find the documentation and it is not clear. In most other instance there is a clear 
log message. 

### SOLID Principles Respected

#### Dependency Inversion \
In multiple places in the code base dependency inversion is followed. Some examples include:
- The MainMenuController passes the selected difficulty to the GameController
- The GameController passes the SudokuSolver to the SudokuGame
- When saving a game a strategy is passed for game saving and loading

#### Interface Segregation Principle \
The Verify interface in the model module enforces one type of behaviour and each class that implements it properly implements 
the verify behaviour. 

### SOLID Principles Violated

#### Single Responsibility and Open Closed Principle \
Anytime the application is switching to a new game the same logic is used, but is used in different functions in the 
MainMenuController. This means that if we want to adapt or change the way that we switch to a new game the code 
would have to be changed in three different functions currently. And some of these functions also do multiple 
different things like fetching data from a database and is doing too much.

#### Open Closed and Single Responsibility Principle \
The classes SudokuBox, SudokuRow, and SudokuColumn all have the exact same functionality and all extend the same 
SudokuBaseContainer class. This means that any change to a row, box, or column most likely means that the change needs 
to be made in all three places. I would say this is also a violation of the single responsibility principle as all 
three classes do the exact same single responsibility which is not needed and confusing.

#### Interface Segregation Principle \
The Dao interface enforces that objects must implement a close function, however, the FileSudokuBoardDao implements this 
interface, but does nothing in the close method. This is a clear violation of the interface segregation principle. The other 
file that implements this interface is the JdbcSudokuBoardDao and it implements the close method as well as its own 
close method as I had mentioned above in the tech debt section. 

### Refactoring
I would recommend some incremental refactoring to make improvements to this project. And I would do them in this order: 
1. Remove all dead code
2. Address the MainMenuController having duplicated code for new game creation by using a shared interface
3. Refactor the Dao interface and classes that implement the interface to do proper error handling and 
not break the Interface Segregation principle
4. Refactor the model module to remove duplicated classes like SudokuRow and SudokuColumn as they are both not needed
5. Begin implementing new features like the back button \
The reason that I would recommend incremental improvements is that the code base is in pretty good shape and just needs 
small adjustments (except for the model module in my opinion, which should still be a relatively small refactor) there 
is no need to do a large overhaul of the application. By doing these small adjustments the code base can come in alignment 
with all SOLID principles and then become much easier to add to.

### Future Development
As outlined above in refactoring the future of this code base looks very bright. With some small changes the code base has 
the potential to be easily extensible and maintainable. It is nicely separated by functionality and there is a clear 
architecture so future development will not be difficult at all.
