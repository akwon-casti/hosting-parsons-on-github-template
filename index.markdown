# Build-A-Bear Helper

## reset() method
Re-arrange the blocks so it accomplishes the following:
  // Generate a random index into the word bank.
  
  // Use the index to assign an element of wordBank to mysteryWord.
  
  // Initialize correctGuesses to a char array with the
  // same number of elements as there are letters in mysteryWord.
  
  // Using a for-loop, set all elements of 
  // correctGuesses to the char ‘_’.

  // Initialize incorrectGuesses to an empty string.

  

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
