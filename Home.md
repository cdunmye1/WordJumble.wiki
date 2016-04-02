Basic Design Words ArrayList words = new ArrayList "stair", " getRandom() return String;

WordScrambler(String word) getWord() scramble() compareWord(String word) boolean;

Log: 3/13/2016 - Chris and Chris met up from 2-2:45 to go over the project. We discussed the overall architecture and design of the application. Chris Yan is going to create the WordScrambler class. Chris Dunmyer is going to create the Words class. They will meet up to review and discuss Wednesday at 8pm EST.

Log 3/16/2016 - Chris and Chris met from 8:15-9:45. We started implementing functionality in the application. Using peer programming, they were able to work on the "WordScrambler" class that keeps track of a Word and a Scrambled word. We created jUnit classes to validate this functionality. We also created a skeleton for the user interface as well as a simple class that will keep track of words to be used in the application.

Log 3/23/2016
Chris Dunmyer - Added the GUI functionality to actually implement the workflow of the app work.  This included the implementation of the Enter and Play Again buttons.

Chris Yan - Added functionality to display hint on screen using Toast and ability to access file. Added JUnit tests to tests the new functionality

Chris and Chris refactored code

Log 3/30/2016
Chris Dunmyer - Worked 2 hours on getting the 5 and 6 letter radio buttons to work, added tests to validate.

Chris Yan - Changed formatting of portrait view. Added JUnit testing for the word displayed when the Hint button is displayed. Added JUnit tests to verify if the correct text is displayed when the user enter the correct and incorrect word.

Chris and Chris had a meeting for 1 hour to discuss next steps.

Chris Dunmyer - (4/1/2016 1 hour) (4/2/2016 2 hours): Worked on making sure the New Game button and the 5 and 6 letter radio buttons were working appropriately.  Updated the testing the validate that the state of the app was maintained when switching orientations.

Chris and Chris met for about 30 minutes to discuss what was left on 4/2/2016.

Chris Dunmyer - (4/2/2016) - Spent about 4 hours making sure that the state was saved when the orientation was changed.  Fixed all of the test methods up till this point.

Next due:
Chris Yan:
- Make sure it works in landscape (3.7 / 5/  tablet)
- Validate all requirements are made (both from email and project description)
- Test reading the file
- Test more cases for getHint

Chris Dunmyer:
State:
- Save scrambled word
- save hints
- save guess (edit text)
- radio button
- set to what they have it
- 5/6 radio button
- New Game

Log 3/30/2016
Chris Dunmyer:
Adding feature to save state for all the objects and native variables like buttons, radiobuttons, unjumbled word and jumbled word. Created some tests to validate landscape view saved state. Set the New Game button to generate a new word. Replaced Start Game button to New Game to generate a new word whose size is based on the radio button that was chosen.

Chris Yan:
Added additional getHint test in landscape and portrait view. Added test to validate readFromFile method was correctly reading text file. Added test to validate state was being saved in landscape view. Cleaned up some dead code and refactored readFromFile method.

Next due:
Chris Yan/Chris Dunmyer:
- Clean up code. Validate all test pass (JUnit / Instrumentation) 
- Copy log onto a Word doc
- Make final commit
- Add Will Lloyd as user to repository
