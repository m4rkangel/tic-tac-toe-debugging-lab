# JavaScript Tic Tac Toe Debugging Lab

## Scenario Overview

This lab involved taking a partially completed Tic‑Tac‑Toe web game written in HTML and JavaScript and determining why it behaved incorrectly.  The game contained an obvious syntax error that prevented it from running at all, and once corrected there were still logical problems that caused strange behaviour during play.  The goal was to identify the initial error, observe the odd behaviours while playing, locate the cause of the logic bug and outline a plan to fix it.

## Objectives

- Identify and correct a JavaScript syntax error so the game loads correctly.
- Play through several games to note any strange behaviours.
- Examine the code to determine why those behaviours occur.
- Outline a plan for correcting the logic so the game plays correctly.

## Tools Used

- **Web browser developer tools:** to view the JavaScript console and see error messages.
- **Text editor (Notepad++):** to inspect and edit the HTML/JavaScript file.
- **Console search (Ctrl+F):** to quickly jump to the line numbers identified by the error.

## Steps Overview

1. Fix the syntax error that prevented the game from loading.
2. Test the game by playing multiple rounds to identify odd behaviours.
3. Read through the code to determine where the logic bug occurs.
4. Suggest a repair plan to prevent the identified problems.

## 1. Fix the Syntax Error

When first opened in the browser the game did not load.  Opening the developer console revealed an `Uncaught SyntaxError: Invalid or unexpected token` at line 72 of the HTML file.  Line 72 contained:

```js
this.innerHTML = "X;
```

The string for `X` was missing its closing quotation mark.  Correcting the line to:

```js
this.innerHTML = "X";
```

allowed the script to load.  The screenshots below show the file before and after the fix:

|  |  |
|---|---|
| **Before fixing line 72** | **After fixing line 72** |
| ![Before fix – line 72 missing quote](1.png) | ![After fix – closing quote added](2.png) |

## 2. Test the Game

With the syntax error fixed the game loaded, but playing several rounds revealed multiple issues:

- **O overwrites X’s moves:** sometimes the O player would place its mark on top of an already occupied square.
- **O takes multiple turns:** in some games the computer player moved twice before X’s next turn.
- **Win detection is unreliable:** occasionally the game declared a winner too early or failed to recognise a winning combination.

## 3. Find Out Why

The behaviour in step 2 suggested that the computer player was not checking whether a square was empty before placing its mark.  Examining the function used for O’s turn revealed the issue:

```js
function take_O_turn() {
  // Choose a place to put the 'O'
  var val = findOpenSquare();

  // Set that square's text to 'O'
  document.getElementById(val).innerHTML = "O";
  
  // Add that square to the list of squares 'O' controls
  oArray.push(val.toString());

  //Check if anybody has won yet
  checkWin(oArray, oArray.length + xArray.length, "O", true);
}

function findOpenSquare() {
  //Choose a random position to play an 'O'
  //Each box has its own number from 1 to 9
  return Math.floor(Math.random()*9 + 1);
}
```

The helper function `findOpenSquare()` simply returns a random number between 1 and 9 without checking whether that square is already occupied.  Consequently, O may select the same square more than once or overwrite an existing X, leading to the observed behaviours.  A portion of the code highlighting this issue is shown below:

![Code snippet showing take_O_turn and findOpenSquare](3.png)

## 4. Repair Plan

To correct the game logic, the computer player must verify that the chosen square is empty before playing.  One simple approach is to modify `findOpenSquare()` so that it loops until it finds an empty cell:

```js
function findOpenSquare() {
  let val;
  do {
    val = Math.floor(Math.random() * 9 + 1);
  } while (document.getElementById(val).innerHTML !== "");
  return val;
}
```

Alternatively, `take_O_turn()` could check whether the chosen square is blank before placing an ‘O’ and pick again if necessary.  Adding this validation prevents the computer from overwriting existing moves, ensures turns alternate correctly, and allows the win detection logic to work reliably.

## 5. Final Result

After correcting the syntax error and identifying the logic bug, the game still requires code changes to fully repair the computer player’s logic.  However, once implemented as outlined above the Tic‑Tac‑Toe game should play correctly, alternating between X and O, preventing overwriting, and correctly detecting wins.  A screenshot of the game board during testing is shown below:

![Game board after playing a round](4.png)
