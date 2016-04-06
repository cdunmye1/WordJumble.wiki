Log:
Chris and Chris (3/13/2016) - met up from 2-2:45 to go over the project. We discussed the overall architecture and design of the application. Chris Yan is going to create the WordScrambler class. Chris Dunmyer is going to create the Words class. They will meet up to review and discuss Wednesday at 8pm EST.

Chris and Chris (3/16/2016) met from 8:15-9:45. We started implementing functionality in the application. Using peer programming, they were able to work on the "WordScrambler" class that keeps track of a Word and a Scrambled word. We created jUnit classes to validate this functionality. We also created a skeleton for the user interface as well as a simple class that will keep track of words to be used in the application.

Chris Dunmyer (3/23/2016) - Added the GUI functionality to actually implement the workflow of the app work.  This included the implementation of the Enter and Play Again buttons.

Chris Yan (3/23/2016) - Added functionality to display hint on screen using Toast and ability to access file. Added JUnit tests to tests the new functionality

Chris and Chris (3/23/2016) - Refactored code

Chris Dunmyer (3/30/2016) - Worked 2 hours on getting the 5 and 6 letter radio buttons to work, added tests to validate.

Chris Yan (3/30/2016)- Changed formatting of portrait view. Added JUnit testing for the word displayed when the Hint button is displayed. Added JUnit tests to verify if the correct text is displayed when the user enter the correct and incorrect word.

Chris and Chris (3/30/2016) - Had a meeting for 1 hour to discuss next steps.

Chris Dunmyer (Later on 3/30/2016) - Added feature to save state for all the objects and native variables like buttons, radiobuttons, unjumbled word and jumbled word. Created some tests to validate landscape view saved state. Set the New Game button to generate a new word. Replaced Start Game button to New Game to generate a new word whose size is based on the radio button that was chosen.

Chris Yan (Later on 3/30/2016) - Added additional getHint test in landscape and portrait view. Added test to validate readFromFile method was correctly reading text file. Added test to validate state was being saved in landscape view. Cleaned up some dead code and refactored readFromFile method.

Chris Dunmyer - (4/1/2016 1 hour) (4/2/2016 2 hours) - Worked on making sure the New Game button and the 5 and 6 letter radio buttons were working appropriately.  Updated the testing the validate that the state of the app was maintained when switching orientations.

Chris and Chris (4/2/2016) - Met for about 30 minutes to discuss what was left on.

Chris Dunmyer (4/2/2016) - Spent about 4 hours making sure that the state was saved when the orientation was changed.  Fixed all of the test methods up till this point.

Chris and Chris has a 2 hour meeting to finish testing and fix odds and ends

Chris Dunmyer (4/2/2016) Spent about 2 hours working on saving the state of the result String and fixed errors where the button state was not being maintained.

Chris Yan (4/2/2016) Added tests to validate that all needed states are maintained when the application orientation is rotated.