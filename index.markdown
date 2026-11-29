# Build-A-Bear
You will be building a customized version of Hangman. You will practice your String tracing and computational thinking skills, and you will not be required to write most of the code yourself.

## reset() method: Setting up your game

Say you're (A) playing Hangman with a friend (B). A needs to pick a word, write out as many dashes as there are characters, and be ready for the player (B) to start guessing. 

The steps below (which are also comments in the code) represent how to do that in code. Rearrange the blocks using these steps, and make sure to indent properly!

1. Generate a random index into the word bank.
2. Use the index to assign an element of wordBank to mysteryWord.
4. Initialize correctGuesses to a char array with the same number of elements as there are letters in mysteryWord.
5. Using a for-loop, set all elements of correctGuesses to the char ‘_’.
6. Initialize incorrectGuesses to an empty string.
  
<div id="reset-sortableTrash" class="sortable-code"></div> 
<div id="reset-sortable" class="sortable-code"></div> 
<div style="clear:both;"></div> 
<p> 
    <input id="reset-feedbackLink" value="Get Feedback" type="button" /> 
    <input id="reset-newInstanceLink" value="Reset Problem" type="button" /> 
</p> 
<script type="text/javascript"> 
(function(){
  var initial = "private void reset(){\n" +
    "  // Generate a random index.\n" +
    "  Random rand = new Random();\n" +
    "  int index = rand.nextInt(wordBank.length);\n" +
    "  \n" +
    "  // Use the index to assign an element of wordBank to mysteryWord.\n" +
    "  mysteryWord = wordBank[index];\n" +
    "  \n" +
    "  // Initialize correctGuesses to a String array with the\n" +
    "  // same number of elements as there are letters in mysteryWord.\n" +
    "  correctGuesses = new char[mysteryWord.length()];\n" +
    "  \n" +
    "  // Using a for-loop, set all elements of \n" +
    "  // correctGuesses to the string &quot;_&quot;.\n" +
    "  for (int i = 0; i &lt; correctGuesses.length; i++){\n" +
    "    correctGuesses[i] = &#039;_&#039;;\n" +
    "  }\n" +
    "  \n" +
    "  // Initialize incorrectGuesses to an empty string.\n" +
    "  incorrectGuesses = &quot;&quot;;\n" +
    "}";
  var parsonsPuzzle = new ParsonsWidget({
    "sortableId": "reset-sortable",
    "max_wrong_lines": 10,
    "grader": ParsonsWidget._graders.LineBasedGrader,
    "exec_limit": 2500,
    "can_indent": true,
    "x_indent": 50,
    "lang": "en",
    "show_feedback": true,
    "python3": true
  });
  parsonsPuzzle.init(initial);
  parsonsPuzzle.shuffleLines();
  $("#reset-newInstanceLink").click(function(event){ 
      event.preventDefault(); 
      parsonsPuzzle.shuffleLines(); 
  }); 
  $("#reset-feedbackLink").click(function(event){ 
      event.preventDefault(); 
      parsonsPuzzle.getFeedback(); 
  }); 
})(); 
</script>

## keyPressed() method: B plays the game!
This method contains everything that happens when B guesses. What happens in plain English?
* B guesses.
* A keeps track of the incorrect guesses. They must also keep track of how many guesses are incorrect; after 6 guesses (it can be any number you choose), B doesn't have any guesses left over.
* If it's the correct guess, we fill in the blanks with that guess.

The steps below (which are also comments in the code) represent how to do that in code. Rearrange the blocks using these steps, and make sure to indent properly!
1. If the user has guessed the maximum number of times incorrectly, do nothing.
2. Otherwise... If the guess is incorrect and has not been guessed before, add it to the incorrect guesses string.
3. Else if the guess is correct, use a while loop to find each element of correctGuesses where the letter belongs, and replace ‘_’ with the letter.

<div id="keyPressed-sortableTrash" class="sortable-code"></div> 
<div id="keyPressed-sortable" class="sortable-code"></div> 
<div style="clear:both;"></div> 
<p> 
    <input id="keyPressed-feedbackLink" value="Get Feedback" type="button" /> 
    <input id="keyPressed-newInstanceLink" value="Reset Problem" type="button" /> 
</p> 
<script type="text/javascript"> 
(function(){
  var initial = "private void reset(){\n" +
    "  // Generate a random index.\n" +
    "  Random rand = new Random();\n" +
    "  int index = rand.nextInt(wordBank.length);\n" +
    "  \n" +
    "  // Use the index to assign an element of wordBank to mysteryWord.\n" +
    "  mysteryWord = wordBank[index];\n" +
    "  \n" +
    "  // Initialize correctGuesses to a String array with the\n" +
    "  // same number of elements as there are letters in mysteryWord.\n" +
    "  correctGuesses = new char[mysteryWord.length()];\n" +
    "  \n" +
    "  // Using a for-loop, set all elements of \n" +
    "  // correctGuesses to the string &quot;_&quot;.\n" +
    "  for (int i = 0; i &lt; correctGuesses.length; i++){\n" +
    "    correctGuesses[i] = &#039;_&#039;;\n" +
    "  }\n" +
    "  \n" +
    "  // Initialize incorrectGuesses to an empty string.\n" +
    "  incorrectGuesses = &quot;&quot;;\n" +
    "}\n" +
    "public void keyPressed(){\n" +
    "  // If the user has guessed incorrectly the maximum\n" +
    "  // number of times, do nothing. Otherwise...\n" +
    "  if (getIncorrectGuessCount() &lt; 6){\n" +
    "    // If the guess is incorrect and has not been guessed\n" +
    "    // before, add it to the incorrect guesses string.\n" +
    "    int index = mysteryWord.indexOf(key);\n" +
    "    if (index == -1 &amp;&amp; (incorrectGuesses.indexOf(key) == -1)){\n" +
    "      incorrectGuesses = incorrectGuesses + key;\n" +
    "    } else {\n" +
    "      // Else if the guess is correct, use a while loop\n" +
    "      // to find each element of correctGuesses where\n" +
    "      // the letter belongs, and replace &quot;_&quot; with the letter.\n" +
    "      while (index &lt; mysteryWord.length() &amp;&amp; index != -1){\n" +
    "        correctGuesses[index] = key;\n" +
    "        index = mysteryWord.indexOf(key, index + 1);\n" +
    "      }\n" +
    "    }\n" +
    "  }\n" +
    " \n" +
    "}";
  var parsonsPuzzle = new ParsonsWidget({
    "sortableId": "keyPressed-sortable",
    "max_wrong_lines": 10,
    "grader": ParsonsWidget._graders.LineBasedGrader,
    "exec_limit": 2500,
    "can_indent": true,
    "x_indent": 50,
    "lang": "en",
    "show_feedback": true,
    "python3": true
  });
  parsonsPuzzle.init(initial);
  parsonsPuzzle.shuffleLines();
  $("#keyPressed-newInstanceLink").click(function(event){ 
      event.preventDefault(); 
      parsonsPuzzle.shuffleLines(); 
  }); 
  $("#keyPressed-feedbackLink").click(function(event){ 
      event.preventDefault(); 
      parsonsPuzzle.getFeedback(); 
  }); 
})(); 
</script>

## getIncorrectGuessCount() method

## Display the gameplay (display the incorrect and correct guesses, draw the person, indicate when they've lost or won).

