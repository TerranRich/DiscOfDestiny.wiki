[[« Back to Home|Home]]

This section goes deeper into the technical details of the Disc of Destiny game system, explaining the blueprints, interfaces, and other core components that developers will interact with and possibly customize.

## Game Mode
The project's Game Mode, `GM_DiscOfDestiny`, contains the bulk of the functionality for the core gameplay. Implements the *Game Mode Functionality Interface* (`BPI_GameModeFunctionality`).

### Game Mode Events
| Event Name | Description |
| :--------: | ----------- |
| **Gameplay Level Loaded <sup>BPI</sup>** | Called from the Main Menu UI (`UI_MainMenu`) after loading in the main level, this calls both the `Initialize Variables & UI` function and the `Start New Game` custom event. See below for both. |
| **Tick** | The `Tick` event for this blueprint checks for the validity of the Pointer object reference variable (set during function `Initialize Variables & UI`) and, if it's valid, calls its `Check Pointer Click` event, which itself handles the detection of conditions warranting a "click" sound effect, to mimic the show's own mechanical pointers. |
| **Set New Puzzle** | **Inputs:**<br>➡️ Full Phrase — *String*<br><br>Passes a given puzzle answer text to the Board object's `Set Puzzle Contents`  function. Called from only within this blueprint, from the `Generate & Display New Puzzle` interface event (see below). |
| **Start New Game** | Called only from within this blueprint (in the `Gameplay Level Loaded` interface event above), this event adds both the Display HUD (stored as the `HUD` variable) and the Fade Overlay UI (retrieved from the GameInstance. After a short ½-second delay (to allow everything to finish loading in properly), a collapsed graph `Store Actor References` is called, which stores the game level's existing Puzzle Board, Wheel, and Wheel Pointer actors as corresponding object references, for later use.<br><br>Then, all Disc of Destiny CineCameras in the level are stored in the Player Controller (`PC_DiscOfDestiny`) and the active camera is set to show all players. The Wheel's `Initialize` event is then run, and then the Fade Overlay's `Reveal` event is called, which fades the overlay out, thus "fading in" the scene. (This is also where the Restart functionality eventually picks up.) The mouse cursor is displayed, the current round number set to 1, a random starting player # chosen (between 1 and 3), and the Player Names Input UI is then displayed via the HUD object reference. |
| **Introduce Players <sup>BPI</sup>** | If the "Show Contestant Intros?" toggle on the Player Names Input UI is set to **ON**, then this event will be run. All it does is call the next event with a value of 1 (the first contestant), which starts the contestant introduction sequence. |
| **Introduce Player** | **Inputs:**<br>➡️ Player Number — *Integer*<br><br>Handles the visual introduction of each contestant, which consists of their name fading in then out at the bottom of the screen and a character animation, randomly chosen from a group of animations sourced from Mixamo that roughly represent a greeting of some sort to the camera/crowd. This event is recursive; at the end of each call, the number passed to it is incremented by 1 and then passed to itself. At the start of the event, however, this number is checked and if it is greater than 3, then the introductions stop (as there are no more contestants) and this blueprint's `Begin New Round` interface event is called instead. |
| **Begin New Round <sup>BPI</sup>** | Called from either the `Introduce Player` event above (once introductions are complete) or the Player Names Input UI (if introductions are bypassed). The Puzzle Board camera is set as the active one, then the Round Start UI is displayed while the round # is displayed at the top. The "No More Consonants/Vowels" flags are reset to false, the current letter monetary value reset to $0, and the Guessed Letters array reset to empty. After a delay of 3 seconds the Round Start UI is then hidden. A new puzzle gets generated and gameplay goes to the first (random) player. |
| **Begin Player Turn** | Called only from within, from the `Go To Next Player` interface event. The Player Actions UI (Spin/Buy Solve) is displayed for the player to choose their action. The current player is set as the active one in the Display HUD (i.e. current player's name and dollar amounts are fully opaque while the other 2 are semitransparent). The Puzzle Board camera is set to the active one, and then the Round # and Category are displayed on the HUD. |
| **Spin Wheel <sup>BPI</sup>** | Called from the Spin/Buy/Solve UI when the player chooses Spin Wheel (or called again if the Wheel Pointer fails to detect a Wheel Wedge after spinning). The round # and category text are temporarily hidden while the camera changes to show all players. All 3 players are looped through, and the active player gets the "spin wheel" animation applied to them, while the other 2 have their "clapping" state set to true (a variable that the Animation Blueprint looks for as a trigger for the corresponding clapping animation. After this loop, and a delay of 1 second, the `Spin` event in the Wheel object is called, with a random float between 0.625 and 1.25 passed as the Modifier value (which is then used in calculating the final rotation value of the wheel). |
| **Prompt Guess Letter <sup>BPI</sup>** | **Inputs:**<br>➡️ Vowel? — *Boolean*<br>➡️ Ltr Value — *Integer*<br><br>Called when the player either lands on a cash value space, or chooses to buy a vowel. The Game Mode's internal `Current Letter Value` variable is set to the given *Ltr Value* number, then the Puzzle Board camera is set to active. Either the Guess Consonant or the Guess Vowel UI is displayed (depending on the value of the *Vowel?* flag), and the round # and puzzle category text elements are displayed again. |
| **Process Letter Guess <sup>BPI</sup>** | Called once the player selects a letter, this event handles what happens afterward. If a vowel was guessed, then the game's Vowel Cost (set to $250 by default) is deducted. Regardless, the guessed letter is stored internally as the Last Guessed Letter and is added to the internal list of Guessed Letters. If the letter exists in the puzzle answer, then the Puzzle Board highlights all tiles containing that letter, then — one by one, a second or so apart — each tile is revealed to the player, along with the Correct Letter Guess UI. If the letter does not exist, then the internal `Show Incorrect Guess` event is triggered. |
| **Letter Reveals Completed <sup>BPI</sup>** | **Inputs:**<br>➡️ Number Of Highlighted Tiles — *Integer*<br><br>Called once the aforementioned correct tile highlighting has completed, the total cash award value (the *Number Of Highlighted Tiles* × the *Current Letter Value*) is given to the player if a consonant was guessed (none if it was a vowel, as the value has already been deducted at this point), and then a sequence of events occurs:<br><ol><li>The conditions for "No More Consonants" are checked and, if the corresponding flag hasn't already been set, it  is then set to true (so that it is only triggered once). The "No More Consonants" sound is then played, followed by the display of the corresponding text in the upper-right corner of the screen.</li><li>The conditions for "No More Vowels" are checked and, if the corresponding flag hasn't already been set, it is then set to true. The "No More Vowels" sound is played, followed by the display of the corresponding text in the HUD.</li><li>If all letters have been revealed, then the player wins this round. Otherwise, the Spin/Buy/Solve UI is shown and gameplay continues.</li></ol> |
| **Update Player Amounts <sup>BPI</sup>* | Called whenever the player earns money for a correct letter guess (from within each Contestant actor's blueprint), lands on bankrupt (and thus has their dollar amount cleared), or at the end of each round when the winning player's money is banked and all current amounts are cleared. The dollar amount won this round and the amount won in the game so far, for each of the 3 players, are passed to the HUD so that all player dollar amount text widgets can be updated properly. |
| **Show Incorrect Guess** | Called only from within the internal `Process Letter Guess` interface event when a player guesses a letter that does not exist in the current puzzle. Shows the Incorrect Letter Guess UI and plays the custom-made "buzzer" sound effect. |
| **Prompt Solve Puzzle <sup>BPI</sup>** | Called when the player chooses to Solve the Puzzle from the Spin/Buy/Solve UI. Focuses on the Puzzle Board camera, [re-]displays the round # and category text, then shows the Solve Puzzle Input UI to allow the player to enter their guess. |
| **Process Solve Attempt <sup>BPI</sup>** | **Inputs:**<br>➡️ Guess — *String*<br><br>Called after a guess is submitted for a puzzle solve attempt. Clears any Message Widgets, then checks to see if the player entered text that matches the puzzle text (case-insensitive). If so, the `Player Wins Round` event (see next below) is triggered; otherwise, the `Show Incorrect Solve` interface event is triggered (see below). |
| **Player Wins Round** | Called when the player submits a correct guess when solving the puzzle. Banks the winner's money (see next event below), then reveals the entire puzzle to the players as the "Round Win" jingle/stinger is played and the Round End UI is displayed, from where the player can continue gameplay manually. |
| **Bank Winner's Money** | Loops through each of the 3 players and, if the selected one is the active player, their money is banked and cleared; otherwise, their money is simply cleared (unless you want to award consolation prizes or some kind of bonus for something). Afterward, the `Update Player Amounts` interface event (see above) is triggered, so that the HUD has its text values updated. |
| **Prep For Next Round <sup>BPI</sup>** | Called when the player clicks "Continue" from the Round End UI. The Puzzle Board is cleared and any Message Widgets are cleared from their container. If this is the last round, then the `End Game` event (see below) is triggered and nothing else happens in this event. Otherwise, the Current Round number value is incremented by 1, the "No More..." indicators are hidden from the HUD, and `Begin New Round` is triggered (see far above). |
| **Show Incorrect Solve <sup>BPI</sup>** | Called when the player either gives up solving, or submits an incorrect guess at the puzzle answer. The corresponding sound effect is played as the Incorrect Solve Guess UI is displayed. From there, the player continues gameplay manually, and the next player begins their turn. |
| **End Game** | Called after the final round has ended. All players are shown as the Game Over musical stinger (royalty- and copyright-free) is played, the round # and category text are hidden, and the Game Over UI is displayed, which allows the player to either restart the game or quit to desktop. |
| **Restart Game <sup>BPI</sup>** | Called when the player chooses to start a new game after the current one has ended. Each player's "Clapping" flag is set to false (stopping any clapping animation and resetting them to pre-Game Over state), then all Message Widgets are cleared out. We wait a second, fade to black, wait a second to allow the fade to play out, reset all dollar amount values (and update the HUD's text values accordingly), then trigger `Start New Game After Restarting` (see far below). |
| **Pause Game <sup>BPI</sup>** | Called whenever the "Pause Game" button (in the lower-left corner of the screen) is clicked. The Pause Menu is displayed as the game itself itself is paused. |
| **Unpause Game <sup>BPI</sup>** | Called whenever "Resume" is selected from the Pause Menu. The Pause Menu is hidden and the game itself is un-paused. |
| **Handle Wheel Space Landed On <sup>BPI</sup>** | **Inputs:**<br>➡️ Space — *Wheel Space Data (Struct)*<br>➡️ Action Type — *Space Action Types (Enum)*<br>➡️ Money Value — *Integer*<br><br>A `Switch` node is used to split out the functionality depending on which type of space the last spin landed on, which is determined by the Wheel Wedge type detected by the Wheel Pointer at a point past and below its tip. Currently, only three cases are handled: `Money`, `Lose Turn`, and `Bankrupt`. Many others can easily be plugged in, with the existing values planned to be handled in later updates of this game system. For *Money* space types, the Space Money Value is passed as the *Ltr Value* parameter (and *false* as the `Vowel?` flag) to the internal `Prompt Guess Letter` interface event so that the player can guess a consonant. For both *Lose Turn* and *Bankrupt*, the respective one of the two following events are triggered. |
| **Landed on Bankrupt** | Called in the previous event above, when the player lands on a Bankrupt-type space on the wheel. The "Bankrupt" sound effect is played, the current player's money (from the current round) is wiped out, and the Bankrupt UI is displayed. From there, the player can continue gameplay manually, and the next player's turn begins. |
| **Landed on Lose Turn** | Called in the `Handle Wheel Space Landed On` interface event above, when the player lands on a Lose Turn-type space on the wheel. The "Lose a Turn" sound effect is played, and the Lose Turn UI is displayed. From there, the player can continue gameplay manually, and the next player's turn begins. |
| **Go To Next Player <sup>BPI</sup>** | The current player number is incremented (or set to 1 if player 3's turn just ended), and the `Begin Player Turn` event (see above) is triggered. |
| **Set Player Names <sup>BPI</sup>** | **Inputs:**<br>➡️ Player 1 Name — *String*<br>➡️ Player 2 Name — *String*<br>➡️ Player 3 Name — *String*<br><br>Called once each player's name has been set and submitted. Sets an internal map of Integers to Strings (`Player Names`) such that the String stored in key 1 is set to *Player 1 Name*, and so on for the other two players. Then, the HUD's corresponding `Set Player Names` event is triggered, with each *Player _ Name* variable above passed along. |
| **Close Message Widgets <sup>BPI</sup>** | **Inputs:**<br>➡️ End Turn? — *Boolean*<br><br>Called when clicking the "Continue" button to resume gameplay on the Bankrupt, Lose Turn, Incorrect Letter Guess, and Incorrect Solve Attempt UIs; or, when clicking either of the Spin, Buy, or Solve action buttons in the Spin/Buy/Solve UI. The HUD's own `Clear Message Widgets` event is triggered (*Fade Out?* set to *true*). Then, if *End Turn?* is *true*, wait a second and then trigger the internal `Go To Next Player` interface event (see above). |
| **Generate & Display New Puzzle <sup>BPI</sup>** | Called only from the internal `Begin New Round` interface event (see above). The Puzzle Board is cleared, then a random (non-Bonus *for now*) puzzle answer is chosen from the datatable and stored as the *Current Puzzle* (a `Puzzle Answer Data` Struct), and the Answer is passed along to `Set New Puzzle` (see above). The puzzle's Category is converted to a user-friendly string that is then passed to the HUD's `Show Puzzle Category` event before the "New Puzzle" jingle/stinger is played. |
| **Set Player Objects <sup>BPI</sup>** | **Inputs:**<br>➡️ Player Refs — *Map: Integers → Game Contestant Actor Object References*<br><br>Called from the Player Controller's `Store Cameras` event, which also handles the detection of each contestant's actor in the game level. The map of *Player Refs* passed along from the Player Controller here is stored as an internal variable, called *Player Objects*. |
| **Start New Game After Restarting** | Called after starting a new game once the current game has ended. Delays half a second, just in case anything needs to finish reloading, then branches into the `Start New Game` event (see above), at the point where the Fade Overlay fades us back in. |

### Game Mode Functions
| Function Name | Description |
|:-------------:|-------------|
| **Get Consonant or Vowel Message Type <sup>PURE</sup>** | **Inputs:**<br>➡️ Vowel? — *Boolean*<br><br>**Outputs:**<br>⬅️ Widget Type — *Game UI Message Widgets (Enum)*<br><br>Returns the `PlayerGuessVowel` enum value if *Vowel?* is *true*; otherwise, `PlayerGuessConsonant` is returned. This is used to determine which "Guess" UI to show when a player chooses to either spin and guess a consonant, or buy and guess a vowel. |
| **Get Random Puzzle <sup>PURE</sup>** | **Inputs:**<br>➡️ Must be Bonus? — *Boolean*<br><br>**Outputs:**<br>⬅️ Puzzle Row — *Puzzle Answer Data (Struct)*<br><br>Returns a random row from the Puzzle Answers datatable (`DT_PuzzleAnswers`) with its *Is Bonus?* value matching the *Must be Bonus?* value passed into this function. |
| **Hide Mouse** | Sets the Player Controller's input mode to "Game Only" and mouse cursor visibility state to *false*. |
| **Initialize Variables & UI** | Instantiates the Fade Overlay UI and stores it into the Game Instance, where it can be used in any level. Instantiates the Display HUD and Pause Menu UIs and stores them each as a private object reference variable. |
| **Reset All Money Values** | For each Game Contestant actor object reference stored in the internal Player Objects array, its `Clear All Money Values` function is run, which does as it says for that contestant. |
| **Set Next Active Player** | Increments the internal Active Player integer counter by 1. If it's greater than 3, sets it back to 1. |
| **Show Mouse** | Sets the Player Controller's input mode to "Game and UI" and mouse cursor visibility state to *true*. |
| **Should Alert No More Consonants? <sup>PURE</sup>** | **Outputs:**<br>⬅️ Alert? — *Boolean*<br><br>Returns whether or not both: the current puzzle's consonants have all been solved; *and*, the internal flag *Alerted No More Consonants?* hasn't already been set to *true*. (Basically, returns whether or not we should now alert the players that there are no more consonants left in the puzzle to guess.) |
| **Should Alert No More Vowels? <sup>PURE</sup>** | **Outputs:**<br>➡️ Alert? — *Boolean*<br><br>Returns whether or not both: the current puzzle's vowels have all been solved; *and*, the internal flag *Alerted No More Vowels?* hasn't already been set to *true*. (Basically, returns whether or not we should now alert the players that there are no more vowels left in the puzzle to guess.) |
| **String Contains <sup>PURE</sup>** | **Inputs:**<br>➡️ Haystack — *String*<br>➡️ Needle — *String*<br><br>**Outputs:**<br>⬅️ Found? — *Boolean*<br><br>Simply a (better-looking) shortcut for the String `Contains` node (with both *Use Case* and *Search from End* left set to *false*), returning its return value with *Haystack*'s value passed to its *SearchIn* input and *Needle*'s passed to *Substring*. I just disliked how big and clunky the `Contains` node looked among the other, cooler-looking nodes. |

### Game Mode Variables
| Variable Name | Type | Description |
|:-------------:|:----:|-------------|
| **Board** | Puzzle Board (`BP_PuzzleBoard`) | A reference to the single Puzzle Board actor in the game level. |
| **HUD** | Display HUD (`UI_DisplayHUD`) | A reference to the ever-present Display HUD UI in the game. |
| **Main Menu** | Main Menu (`UI_MainMenu`) | A reference to the Main Menu UI displayed at the start of the game. |
| **Pointer** | Wheel Pointer (`BP_WheelPointer`) | A reference to the single Wheel Pointer actor in the game level. |
| **Wheel** | Wheel (`BP_Wheel`) | A reference to the single Wheel actor in the game level. |
| **Pause Menu** | Pause Menu (`UI_PauseMenu`) | A reference to the Pause Menu UI displayed when the game is paused. |
| **Active Player** | Integer | The number of the player whose turn it currently is. |
| **Alerted No More Consonants?** | Boolean | Whether or not we have already alerted the players in this round that the puzzle no longer contains consonants to be guessed. |
| **Alerted No More Vowels?** | Boolean | Whether or not we have already alerted the players in this round that the puzzle no longer contains vowels to be guessed. |
| **Current Letter Value** | Integer | The current cash award value for each correctly guessed letter. Reset to 0 at the start of each round (internal `Begin New Round` interface event). |
| **Current Puzzle** | Puzzle Answer Data Structure (`S_PuzzleAnswerData`) | The data for the current puzzle selected for this round. |
| **Current Round** | Integer | The current round number. |
| **Guessed Letters** | Array of Strings | All letters guessed by any contestant in this round. Used for determining the Enabled state for each consonant/vowel button in the respective UI (i.e. any letters in this array have their input buttons disabled). |
| **Last Guessed Letter** | String | The last letter guessed by any contestant. Used by both the Correct and Incorrect Letter Guess UIs to show which letter we are either revealing in the puzzle or telling the player was incorrect. |
| **Number of Correct Letters** | Integer | The number of occurrences revealed in the last correct letter guess. |
| **Player Names** | Map of Integers to Strings | The name entered in (value) for each player number (key). |
| **Player Objects** | Map of Integers to Game Contestant Actor (`BP_Contestant`) Object References | References to each player's (key) Contestant actor object (value) that exists in the game level. |
| **Player Text Colors** | Map of Integers to Linear Color Structures | The text color (value) for each player number (key). Set by default to red, yellow, and blue (similar to the real game show). |
| **Last Guessed Was Vowel?** | Boolean | Whether or not the last letter guessed was a vowel. |
| **Vowel Cost** | Integer | The cost to purchase each vowel. Set by default to 250 (dollars), to match the real game show. |

## Game Instance
The project's Game Instance, `GI_DiscOfDestiny`, contains functionality and references that are needed game-wide (i.e. across levels). Implements the *Game Instance Core Functionality Interface* (`BPI_GameInstanceFunctionality`).

### Game Instance Events
| Event Name | Description |
|:----------:|-------------|
| **Set Intro Song Playing State <sup>BPI</sup>** | **Inputs:**<br>➡️ State — *Boolean*<br><br>Sets the internal boolean flag (`Intro Song Playing?`) that determines whether or not the intro background music is currently playing, as determined by the given *State* value. |
| **Set Fade Overlay Widget <sup>BPI</sup>** | **Inputs:**<br>➡️ Fade Overlay — *Fade Overlay* (`UI_FadeOverlay`) Object Reference<br><br>Stores the given *Fade Overlay* references locally, as `Fade`. |

### Game Instance Functions
| Function Name | Description |
|:-------------:|-------------|
| **Get Fade Overlay Widget <sup>BPI</sup>** | **Outputs:**<br>⬅️ Fade Overlay — *Fade Overlay* (`UI_FadeOverlay`) Object Reference<br><br>Returns the internally stored Fade Overlay object reference. |
| **Is Intro Song Playing? <sup>BPI</sup>** | **Outputs:**<br>⬅️ State — *Boolean*<br><br>Returns the value of the internal flag (`Intro Song Playing?`) that stores whether or not the Main Menu intro song is currently playing. |

### Game Instance Variables
| Variable Name | Type | Description |
|:-------------:|:----:|-------------|
| **Intro Song Playing?** | Boolean | Whether or not the Main Menu intro song is currently playing. |
| **Fade** | Fade Overlay (`UI_FadeOverlay`) Object Reference | A reference to the Fade Overlay UI used throughout the game to fade in and out to black. |

## Player Controller
The project's Player Controller, `PC_DiscOfDestiny`, contains functionality and references that are relevant on a contestant level, as well as camera functionality.

### Player Controller Events
| Event Name | Description |
|:----------:|-------------|
| **Store Cameras <sup>BPI</sup>** | Called by the Game Mode's `Start New Game` event. Resets the internal variable storing all game level camera references (`Cameras`). Then, all actors in the game level of the type *Disc of Destiny CineCamera* (`BP_GameCineCamera`) are checked. If none are found, then every ½-second we check again until we find that they have finally loaded. These actors are then stored in the *Cameras* array.  Next, the player colors array from the Game Mode is copied over to an internal variable here. Finally, all 3 Contestant actors in the level are stored internally and then passed on to the Game Mode via its `Set Player Objects` interface function. |
| **Switch To Camera** | **Inputs:**<br>➡️ Active Camera — *Camera Placements (Enum)* (`E_CameraPlacements`)<br><br>Called whenever a camera switch is needed (quite often and throughout various blueprints in the project). Finds the given *Active Camera* enum value in the internal *Cameras* map (as a key). It is then set as the active camera (i.e. View Target). |
| **Trigger Animation Type <sup>BPI</sup>** | **Inputs:**<br>➡️ Player Number — *Integer*<br>➡️ Animation Type — *Player Animation Categories (Enum)* (`E_PlayerAnimationCategories`)<br><br>Finds the Contestant actor stored with the key value matching *Player Number*, then (if found) plays a random greeting animation of the type *Animation Type* via the Contestant's `Play Random Animation` event. |
| **Set Active Camera on Player** | **Inputs:**<br>➡️ Player Number — *Integer*<br><br>Calls the internal `Switch to Camera` event (see above) with the player camera matching the given *Player Number* (1 to 3), or the "All Players" camera if 0 (i.e. no value) was passed. |

### Player Controller Functions
| Function Name | Description |
|:-------------:|-------------|
| **Get Player Objects <sup>BPI</sup>** | **Outputs:**<br>⬅️ Player Objects — *Map: Integers → Game Contestant Actor (`BP_Contestant`) Object References*<br><br>Returns the internal `Player Objects` variable's contents. |

### Player Controller Variables
| Variable Name | Type | Description |
|:-------------:|:----:|-------------|
| **Cameras** | Map of Camera Placements (Enum) (`E_CameraPlacements`) to Disc of Destiny CineCamera (`BP_GameCineCamera`) Object References | Stores all game camera objects in the game level, with the camera placement enum value as each key. See [[Camera Placements\|Technical Reference#camera-placements]] below for more information. |
| **Active Camera** | Camera Placements (Enum) (`BP_GameCineCamera`) | Stores the camera placement that is currently the active view. |
| **Player Objects** | Map of Integers to Game Contestant Actor (`BP_Contestant`) Object References | Stores a reference to each contestant actor present in the game level. |
| **Player Text Colors** | Map of Integers to Linear Color Structures | Stores the text color for each player.<br><br><blockquote>**NOTE:** *Do* not *use this to set the color values. Do so in the Game Mode. See [[Game Mode\|Technical Reference#game-mode]] above for more information.*</blockquote> |

## Game Contestant
Each of the three players in-game are each represented by the project's Game Contestant actor blueprint, `BP_Contestant`, which has its own set of events, functions, and variables relevant to the contestant's skeletal mesh or per-player data like money and text color.

### Game Contestant Events
| Event Name | Description |
|:----------:|-------------|
| **Play Random Animation** | **Inputs:**<br>➡️ Animation Type — *Player Animation Categories (Enum)* (`E_PlayerAnimationCategories`)<br><br>Sets the internal `Is Currently Animating?` flag to *true* before playing a random animation from the list of animations stored internally in the `Player Animations` map variable, with the *Animation Type* value as the key. Once the animation has completed (or is interrupted for whatever reason) the internal flag is set back to *false*. |
| **Set Clapping State** | **Inputs:**<br>➡️ Clapping? — *Boolean*<br><br>Sets the internal `Is Clapping?` flag to the same value as the *Clapping?* value passed here.<br><br><blockquote>**NOTE:** *This value is checked by the Animation Blueprint used for contestants, which switches to the Clapping animation state if this value is* true *.*</blockquote> |
| **Trigger Spin Wheel Animation** | Plays the animation montage responsible for the cruddy placeholder "spinning the wheel" animation we have set for contestants (`AM_Player_Gesture_SpinWheel_Montage`). |
| **Award Money** | **Inputs:**<br>➡️ Money Offset — *Integer*<br><br>Alters the contestant's current money amount by the *Money Offset* value passed in. So, if the number passed in negative, money will be taken *from* the contestant's current round dollar amount. After, the Game Mode's `Update Player Amounts` interface event is triggered, which then updates the dollar amounts shown on the Display HUD. |

### Game Contestant Functions
| Function Name | Description |
|:-------------:|-------------|
| **Clear Action** | Resets the internally stored `Current Action` to *- none -* (i.e. blank, for all intents and purposes). |
| **Clear All Money Values** | Resets the dollar amount won in this current round to 0. |
| **Clear/Bank Money** | **Inputs:**<br>➡️ Bank? — *Boolean*<br><br>If we are banking the money (i.e. *Bank?* is set to *true*), then the dollar amount won in this round is added to the dollar amount won so far. Regardless, the dollar amount won in this round is reset to 0. |
| **Get Money & Total <sup>PURE</sup>** | **Outputs:**<br>⬅️ Player Money — *Integer*<br>⬅️ Player Total — *Integer*<br><br>Returns the internal variables for the dollar amount won this round and won in total, respectively, as the values for *Player Money* and *Player Total*. |
| **Get Money Won Last Round <sup>PURE</sup>** | **Outputs:**<br>⬅️ Amount -- *Integer*<br><br>Returns the internal variable that stores the amount won in the last round (`Amount Won in Last Round`). |
| **Get Money Last Round & Total <sup>PURE</sup>** | **Outputs:**<br>⬅️ Player Money — *Integer*<br>⬅️ Player Total — *Integer*<br><br>Returns the internal variables for the dollar amount won in the last round and won in total, respectively, as the values for *Player Money* and *Player Total*. |
| **Get Is Currently Animating <sup>BPI</sup>** | **Outputs:**<br>⬅️ Animating? — *Boolean*<br><br>Returns the internal variable storing whether the player is currently animating (beyond what the Animation Blueprint dictates) or not (`Is Currently Animating?`). |
| **Get Is Clapping <sup>BPI</sup>** | **Outputs:**<br>⬅️ Clapping? — *Boolean*<br><br>Returns the internal variable storing whether or not the player is currently clapping (`Is Clapping?`). Called by the Contestant Animation Blueprint (`ABP_Contestant`) to detect whether the animation state itself should be entered or not. |

### Game Contestant Variables
| Variable Name | Type | Description |
|:-------------:|:----:|-------------|
| **Player Model** | Skeletal Mesh | A reference to the blueprint's *Player Model* skeletal mesh. |
| **Root** | Scene Component | A reference to the blueprint itself. |
| **Amount Won In Last Round** | Integer | The dollar amount that this contestant has won so far in this round.<br><br>Normally, this variable matches the Dollar Amount This Round exactly. However, at the end of each round all players' dollar amounts (for the current round) are reset during the banking process, so a separate variable is needed to keep track of what the dollar value *was* before it was banked and thus cleared, to display on the End Game UI. |
| **Current Action** | Player Animation Categories (Enum) (`E_PlayerAnimationCategories`) | The animation type that this contestant's skeletal mesh is currently playing. The usage of an Enum allows us to define additional animations, as seen in the default value for `Player Animations` (see below). |
| **Dollar Amount This Round** | Integer | The dollar amount that this contestant has won so far in this round. For more information, see `Amount Won In Last Round` two entries above. |
| **Dollar Amount Total** | Integer | The dollar amount that this contestant has won so far in this game. When money is banked for the winning player at the end of each round, the `Dollar Amount This Round` is added to this integer value. |
| **Gender** | Player Genders (Enum) (`E_PlayerGenders`) | The contestant's "gender". This determines the player model used, and can be used for categorization of additional player models that you might add to your project. |
| **Is Clapping?** | Boolean | Whether or not the contestant's skeletal mesh should be playing the "clapping" animation. |
| **Is Currently Animating?** | Boolean | Whether or not the contestant's skeletal mesh is currently playing an animation montage. |
| **Player Animations** | Map of Player Animation Categories (Enum) (`E_PlayerAnimationCategories`) to Player Animations List (Struct) (`S_PlayerAnimationsList`) | The master list of all player animations, categorized by Player Animation Categories. For each entry to be an array of animations, the element that each key points to has to be a Struct, in this case the Player Animations List (which is simply one variable: an array of Anim Montage object references). The animations stored as the default values are all available in the project to use as needed, and will most likely be implemented into the default game in future updates. |
| **Player Number** | Integer | The number assigned to this contestant (1 to 3). |
| **Player Text Color** | Linear Color | The text color assigned to this contestant. |

## Game Objects
The rest of the blueprints in this project comprise the "physical" aspects of the gameplay: the puzzle board, wheel, and all parts associated with them.

### Letter Tile
Each of the 32 letter tiles is represented by the Letter Tile actor blueprint (`BP_LetterTile`), which implements the Letter Tile Behavior Interface (`BPI_LetterTileBehavior`), allowing for shared behavior among all tiles.

#### Letter Tile Events
| Event Name | Description |
|:----------:|-------------|
| **Set Tile Index** | **Inputs:**<br>➡️ New Index — *Integer*<br><br>Sets this tile's internal `Tile Index` to the *New Index* value passed here. This allows us to reference a specific tile as long as we know its index (0-51, assuming a 52-tile board). |
| **Highlight Tile <sup>BPI</sup>** | Sets the tile's current texture to the "highlighted" texture and marks the tile's internal `Is Highlighted?` flag to *true*. |
| **Reveal Letter <sup>BPI</sup>** | Using the internal `Tile Character` enum's display name as the key, the matching texture is pulled from the Letter Tile Character Textures datatable (`DT_LetterTileCharacterTextures`) and used for this tile's texture. Then, both the `Is Hidden?` and `Is Highlighted?` flags are reset to *false*. |
| **Hide Letter <sup>BPI</sup>** | If this tile's internal `Tile String` is set to *something*, then the "Hidden Blank" texture is applied to the tile's screen (showing a blank white tile) and the `Is Hidden?` flag is set to *true*. |
| **Clear Value <sup>BPI</sup>** | Sets the `Tile Character` enum to *- none -* (blank), the `Tile String` to an empty string, and the tile screen's texture to the "Unused With Logo" texture (the green cloudy background with the Disc of Destiny logo). Basically, this resets the tile to the default "unused" state. |

#### Letter Tile Functions
| Function Name | Description |
|:-------------:|-------------|
| **Get Letter String <sup>PURE</sup>** | Returns the internal `Tile String` value, which represents the letter/character stored in this tile as part of the current puzzle. |
| **Has Consonant? <sup>PURE</sup>** | Returns whether the internal `Tile String` value is a consonant using a string of consonants for comparison. |
| **Has Vowel? <sup>PURE</sup>** | Returns whether the internal `Tile String` value is a vowel using a string of vowels for comparison. |
| **Is Tile Character Value Set? <sup>PURE</sup>** | Returns whether or not the internal `Tile Character` enum value is anything other than *- none -* — i.e., it's not blank. |
| **Is Tile Highlighted? <sup>PURE</sup>** | Returns the value of the internal `Is Highlighted?` flag — i.e., whether or not this tile is in a "highlighted" state during the letter reveal process. |
| **Is Tile Revealed? <sup>PURE</sup> | Returns the opposite value of the internal `Is Hidden?` flag — i.e., whether or not this tile is "revealed" (simply the opposite of "hidden"). |
| **Update Tile Visually** | Applies the stored `Tile Screen Texture` to the Material Instance used for all letter tiles, thus updating the tile visually to reflect the desired texture at any given time. |

#### Letter Tile Variables
| Variable Name | Type | Description |
|:-------------:|:----:|-------------|
| **Tile** | Static Mesh Component | Reference to the blueprint's Tile static mesh. |
| **Root** | Scene Component | Reference to the blueprint itself. |
| **Is Highlighted?** | Boolean | Whether or not this tile is in a "highlighted" state (i.e. plain blue background), during the letter reveal process. |
| **Tile Index** | Integer | The index of this tile among the others in the Puzzle Board. This allows us to references specific tiles by it's index number in the array stored by the board's blueprint. |
| **Tile Screen Texture** | Texture | The texture used in the dynamic material applied to the tile's screen material slot. |
| **Tile String** | String | The character that this tile is set to within the puzzle answer, or empty if tile is unused.<br><br><blockquote>**NOTE:** *Empty ("") is treated very different than a space (" "), which represents an actual space character in a puzzle answer (i.e. the space between words).*</blockquote> |
| **Tile Character** | Letter Tile Characters (Enum) (`E_LetterTileCharacters`) | The character that this tile is set to within the puzzle answer, in Enum form. The value *- none -* is used for blank tiles. Each Enum value's display string is used as a row name in the datatables for letter string value (`DT_LetterTileCharacterStrings`) and associated tile texture (`DT_LetterTileCharacterTextures`). See [[below\|Technical Reference#tables]] for more information on both. |
| **Is Hidden?** | Boolean | Whether or not this tile is "hidden" — i.e., there is a value set, but the tile has not been revealed yet to the players. |

### Puzzle Board
The game's Puzzle Board actor blueprint, `BP_PuzzleBoard`, handles most of the logic and functionality for the puzzle board or the individual tiles stored within.

#### Puzzle Board Events
| Event Name | Description |
|:----------:|-------------|
| **BeginPlay** | Since Letter Tiles are actors, we must spawn them at runtime (not at construction). All we can do during construction is instantiate all 52 tiles and set the data that we know (world location and row/position values), storing them in the internal array `Tile Contents`.<br><br>But here, we loop through this array. Taking the World Location value of each tile, we spawn the Letter Tile actor in each position and then store a reference to it in the `Tile Contents` array. We also set each tile's `Tile Index` to the index of the loop iteration we're in. |
| **Reveal Highlighted Tiles** | Called after the tiles with occurrences of the correctly guessed letter have been highlighted. The next step would be to then reveal them, one by one. This event sets the internal variable `Number Of Highlighted Tiles` to 0, then triggers the next event `Check Tile & Reveal If Highlighted`, passing 0 as the first *Tile Index* to check. |
| **Check Tile & Reveal if Highlighted** | **Inputs:**<br>➡️ Tile Index — *Integer*<br><br>Called by the above event. This recursive event first sets the internal variable `Currently Checking Tile Index` to the given *Tile Index*, so we can keep track of this more easily. As long as *Tile Index* is a valid index value (i.e. it's less than 52), we run a check to see if this Letter Tile is in a "highlighted" state (i.e. it was highlighted during the letter reveal process and we must now reveal it to the players dramatically); if it is, then we increment the `Number Of Highlighted Tiles` counter and reveal the tile's content. We wait 1.5 seconds (seems to be the sweet spot when playing) before running this event recursively with the value of *Tile Index* incremented by 1.<br><br>If we have been passed a *Tile Index* value of 52, then we have checked all tiles and the Game Mode's `Letter Reveals Completed` interface event is called, with the value of `Number Of Highlighted Tiles` passed to the event parameter of the same name. |

#### Puzzle Board Functions
| Function Name | Description |
|:-------------:|-------------|
| **Are All Consonants Solved? <sup>PURE</sup>** | **Outputs:**<br>⬅️ All Solved? — *Boolean*<br><br>Goes through each tile in the `Tile Contents` array and, if the tile both contains a consonant and is hidden, then we return *false* to signify that there is at least one consonant in the puzzle that has yet to be solved. Otherwise, if we have completed the loop, that means we have not found any unsolved consonants, so we return *true* to signify that all consonants have been solved. |
| **Are All Letters Revealed? <sup>PURE</sup>** | **Outputs:**<br>⬅️ All Revealed? — *Boolean*<br><br>Goes through each tile in the `Tile Contents` array and, if the tile is hidden, then we return *false* to signify that there is at least one letter in the puzzle that has yet to be solved. Otherwise, if we have completed the loop, that means we have not found any unsolved letters, so we return *true* to signify that all letters have been solved. |
| **Are All Vowels Solved? <sup>PURE</sup>** | **Outputs:**<br>⬅️ All Solved? — *Boolean*<br><br>Goes through each tile in the `Tile Contents` array and, if the tile both contains a vowel and is hidden, then we we return *false* to signify that there is at least one vowel in the puzzle that has yet to be solved. Otherwise, if we have completed the loop, that means we have not found any unsolved vowels, so we return *true* to signify that all vowels have been solved. |
| **Clear Board** | Loops through each stored tile and clears its value by calling each Letter Tile's `Clear Value` interface event. |
| **Does String End In Hyphen? <sup>PURE</sup>** | **Inputs:**<br>➡️ String To Check — *String*<br><br>**Outputs:**<br>⬅️ Ends In Hyphen? — *Boolean*<br><br>Used during the process that populates the board's tiles with a given puzzle answer's text, and allows us to split up hyphenated words as though they were separate words (but *not* add a space in between) to better fit compound words and phrases. Does what it says on the tin, and returns whether or not the *String To Check* ends with the hyphen character ("-"). |
| **Fill String Array <sup>PURE</sup>** | **Inputs:**<br>➡️ Count — *Integer*<br>➡️ Contents — *String*<br><br>**Outputs:**<br>⬅️ Array — *Array: Strings*<br><br>Fills a temporary array of strings with *Count* occurrences of *Contents* and returns the result. |
| **Fit Phrase To Rows** | **Inputs:**<br>➡️ Phrase — *String*<br><br>**Outputs:**<br>⬅️ Success? — *Boolean*<br>⬅️ Filled Rows — *Array: Strings*<br><br>Takes a puzzle answer (*Phrase*) and breaks it apart into an array of words (including compound word/phrase segments), then uses a simple algorithm to attempt to fit each word into each row until it either runs out of words or rows to fill. If it runs out of words, the fit algorithm has completed successfully and *Success?* is set to *true* with an array of strings, each string representing the text in a row of the puzzle board (including spaces), passed as the result. If at any point it fails, *Success?* is set to *false* and an empty array is passed as the result. |
| **Get Currently Checking Tile Actor <sup>PURE</sup>** | **Outputs:**<br>⬅️ Tile — *Letter Tile* (`BP_LetterTile`)<br><br>Returns a reference to the Letter Tile actor stored at the `Currently Checking Tile Index` (referenced above; defined below) of the `Tile Contents` array of tiles. |
| **Get Letter Tile Actor At Index <sup>PURE</sup>** | **Inputs:**<br>➡️ Index — *Integer*<br><br>**Outputs:**<br>⬅️ Actor Ref — *Letter Tile* (`BP_LetterTile`)<br><br>Looks up the given *Index* as the key in the `Tile Contents` array and returns the Actor Ref stored therein. |
| **Get Number Of Rows In Puzzle <sup>PURE</sup>** | **Outputs:**<br>⬅️ Count — *Integer*<br><br>Returns the length of the `Row Lengths` array, which stores the number of tiles in each row (i.e. `[12, 14, 14, 12]`). |
| **Get Number Of Tiles On Board <sup>PURE</sup>** | **Outputs:**<br>⬅️ Count — *Integer*<br><br>Returns the sum of each value stored in the `Row Lengths` array, which stores the number of tiles in each row (i.e. `[12, 14, 14, 12]`). In our case, this would be *52*. |
| **Get Tile Character Enum From String <sup>PURE</sup>** | **Inputs:**<br>➡️ Character Str — *String*<br><br>**Outputs:**<br>⬅️ Character Enum — *Letter Tile Characters (Enum)* (`E_LetterTileCharacters`)<br><br>Returns the enum value in Letter Tile Characters that has a matching Row Name in the Letter Tile Character Strings datatable (`DT_LetterTableCharacterStrings`), or *- none -* if not found (and thus an unused tile set for the tile in question). |
| **Get Tile Index From Row, Pos <sup>PURE</sup>** | **Inputs:**<br>➡️ Row Index — *Integer*<br>➡️ Position in Row — *Integer*<br><br>**Outputs:**<br>⬅️ Tile Index — *Integer*<br><br>Calculates the *Tile Index* value that would exist in the given *Row Index* at the given *Position in Row* (thus allowing us to select an individual Letter Tile if we know the row number and position within that row) and returns that value. |
| **Hide Entire Puzzle** | Loops through each stored tile and hides it by calling each Letter Tile's `Hide Letter` interface event. |
| **Highlight All Tiles Containing Letter** | **Inputs:**<br>➡️ Letter — *String*<br><br>**Outputs:**<br>⬅️ Number Highlighted — *Integer*<br><br>Loops through each stored tile and checks its letter value (via its `Get Letter String` function) against the given *Letter*. If it's a match, highlight it by calling its `Highlight Tile` interface event, then increment a local variable we use to keep track of how many we have highlighted so far. Upon completion of the loop, return the local counter's value as the *Number Highlighted*. |
| **Reveal Entire Puzzle** | Loops through each stored tile and reveals its contents by calling each Letter Tile's `Reveal Letter` interface event. |
| **Reveal Tile At Index** | **Inputs:**<br>➡️ Tile Index — *Integer*<br><br>Retrieves the Letter Tile actor at the given *Tile Index* via `Get Letter Tile At Index` (see above) and reveals it by calling the tile's `Reveal Letter` interface event. |
| **Set Puzzle Contents** | **Inputs:**<br>➡️ Full Phrase — *String*<br><br>Takes the given *Full Phrase* (the entire puzzle answer in one string) and attempts to `Fit Phrase To Rows` (see above). All puzzles in the game should work, so the *false* condition does not currently have any functionality other than a `Print String` to both the screen and the log (in red, shown for 10 seconds).<br><br>In most (*all*, but one can never truly be absolutely 100% sure about anything other than the statement "I exist") cases, the empty rows are removed, the letters centered by adding row offsets, and each Letter Tile on the board has its value set to the corresponding letter in the puzzle answer. If a tile has a letter, it is hidden (displayed as a blank white screen); otherwise, it is displayed (e.g. punctuation). Spaces in the puzzle are shown as unused tiles. |

#### Puzzle Board Variables
| Variable Name | Type | Description |
|:-------------:|:----:|-------------|
| **Currently Checking Tile Index** | Integer | The Tile Index we are currently checking for in the `Check Tile & Reveal if Highlighted` interface event (see above) while we are checking for the tiles we highlighted so that we can reveal them to the players one by one. |
| **Number of Highlighted Tiles** | Integer | The number of tiles that have been highlighted as part of the letter reveal process (see `Check Tile & Reveal if Highlighted` above). |
| **Tile Contents** | Array of Letter Tile Data (Struct) types | The contents of each tile that exists on the board (all 52 of them in the default game). See [[`Letter Tile Data`\|Technical Reference#letter-tile-data-structure]] below for more information. |
| **Origin** | Scene Component | A reference to the blueprint's root Scene Component. |
| **Backplate Padding** | Float | **Default:** 0.05<br><br>Used in the Construction Script to generate the backplate (which acts as both a visual aid as well as an actual backplate behind the Letter Tile actors. |
| **Row Lengths** | Array of Integers | **Default:** [12, 14, 14, 12]<br><br>Represents the number of tiles in each row of the board. |
| **Tile Height** | Float | **Default:** 106.68<br><br>Height modifier for rendering each Letter Tile. If customizing anything about the size of each tile, pay attention to both this variable and `Tile Width` below.<br><br><blockquote>*This is sort of a "magic number", so my apologies for this vagueness in what this number defines. I plan on revisiting each model and reimporting with a different scale as (and if) needed.*</blockquote> |
| **Tile Width** | Float | **Default:** 86.36<br><br>Width modifier for rendering each Letter Tile. If customizing anything about the size of each tile, pay attention to both this variable and `Tile Height` above.<br><br><blockquote>*This is sort of a "magic number", so my apologies for this vagueness in what this number defines. I plan on revisiting each model and reimporting with a different scale as (and if) needed.*</blockquote> |
| **Letters** | Scene Component | A reference to the Scene Component that stores all Letter Tiles. |
| **Backdrop** | Scene Component | A reference to the Scene Component that contains the backplate. |

### Wheel
The game wheel itself, `BP_Wheel`, contains the logic and functionality necessary for spinning the wheel, as well as generating the pegs and wedges on the surface.

#### Wheel Events
| Event Name | Description |
|:----------:|-------------|
| **Initialize** | Called at the start of the game (only once) to initialize the spaces atop the wheel. For each Wheel Space Data structure stored in `Wheel Spaces` (see below), each wheel space's rotation is calculated and each Wheel Wedge actor is spawned and positioned properly, such that each space occupies an equal amount of real estate atop the wheel, adding up to an even 360° (to fill up the entire wheel and leave no gaps between wedges). Each Wheel Wedge is then added to the `Wedges` variable (see below). |
| **Spin** | **Inputs:**<br>➡️ Modifier — *Integer*<br><br>Responsible for actually spinning the wheel's static mesh. Called whenever a player chooses to spin the wheel when it is their turn.<br><br>Before anything happens, the current rotation of the wheel is stored (in `Wheel Rotation Offset`), so that we can start the spin at its current rotation (and not at 0°). First, the Timeline `Wheel Spin` (see [[Wheel Variables\|Technical Reference#wheel-variables]] below for more information) is used to animate the Z-rotation of the wheel mesh. The *Modifier* (a float representing a factor by which we multiply the default 720° rotation represented by the return value of the Timeline node. The value between 0 and 720 is multiplied by this number, then added to the `Wheel Rotation Offset`, to give us the rotation to use at each *Update* execution path (from the Timeline node), where the wheel mesh's relative rotation is set to this value.<br><br>Concurrently with this Timeline call (as accomplished using the Sequence node), Delays and camera changes are used for cinematic effect, similar to the real world game show's production — and for demonstration purposes as well. This is easy to customize; add new cameras if needed, and alter the Delay amounts and order of camera changes. Keep in mind that the Sequence ensures that each execution path is run one after the other without waiting for completion of the previous iteration, so keep this in mind when setting your custom Delay duration values.<br><br>Once the Timeline animation completes (set to 10 seconds), we retrieve a reference to the game's Wheel Pointer  (via the Game Mode) and react to the space that the spin landed on by calling the Pointer's `Detect Wedge And Act` event. |

#### Wheel Functions
| Function Name | Description |
|:-------------:|-------------|
| **Get Wedge Angle <sup>PURE</sup>** | **Outputs:**<br>⬅️ Angle — *Float*<br><br>Returns the angle of the wedge (360° divided by the number of wheel spaces). In the default game there are 24 spaces on the wheel, so each wedge would have an *Angle* of 15° (360° ÷ 24). |
| **Get Wedge Location <sup>PURE</sup>** | **Outputs:**<br>⬅️ Location — *Vector*<br><br>Returns a location that is at world center, with a Z-offset (height) of 0.2 units above the `Wedges` Scene Component's Z-offset, so the wedges show up *just* atop the wheel (and to avoid polygon jumbling). |
| **Is Wheel Spinning? <sup>PURE</sup>** | **Outputs:**<br>⬅️ Spinning? — *Boolean*<br><br>Returns the value of the internal flag `Is Spinning?` (which is set to true during the 10-second wheel spin process). |
| **Render Outer Pegs** | Adds `Number of Pegs` (see below) instances of the peg static mesh to the `Pegs` Instanced Static Mesh Component, positioned at evenly-spaced locations along (but just inside) the outer rim of the wheel mesh. This allows us to not only quickly calculate the locations of all 72 pegs (the default value of `Number of Pegs`) for you, but lets you customize this value as well. You can have more pegs, or fewer pegs, or a different mesh altogether. |

#### Wheel Variables
| Variable Name | Type | Description |
|:-------------:|:----:|-------------|
| **Wheel Rotation Offset** | Float | The current rotational offset of the wheel so that future spins are based on this value. |
| **Pegs** | Instanced Static Mesh Component | Parent for all wheel pegs. The static mesh used for the pegs are stored in this component's settings (not in any blueprints), so if you want to customize the appearance of the pegs, do so here. |
| **Wedges** | Scene Component | Parent for all Wheel Wedge (`BP_WheelWedge`) actors generated at runtime. |
| **Inner Wheel** | Static Mesh Component | Reference to the green inner wheel mesh, which is just a cylinder with a metallic material applied. |
| **Wheel** | Static Mesh Component | Reference to the main wheel mesh. |
| **Base** | Scene Component | Reference to the root Scene Component of this blueprint. |
| **Wheel Spin** | Timeline Component | The Timeline graph used to animate the spinning of the wheel in a realistic manner, from 0 to 720° (by default) over the course of 10 seconds (again by default). |
| **Radial Distance** | Float | **Default:** 113.0<br><br>The distance from the center of the wheel at which point the wheel pegs should be placed. |
| **Total Number of Pegs** | Integer | **Default:** 72<br><br>The total number of pegs you want to render. The default value of 72 matches that of the real world game show. |
| **Wedge Radius** | Float | **Default:** 112.0<br><br>The radius of each Wheel Wedge (basically the length of the sides). Smaller values leave a larger gap around the outer edge of the Wheel. |
| **Wheel Spaces** | Array of Wheel Space Data (`S_WheelSpaceData`) Structures | *This* is where all of the Wheel spaces are defined. Each [[Wheel Space Data Structure\|Technical Reference#wheel-space-data-structure]] contains the necessary information for each Wheel Wedge, and any customizations to the spaces can be done here. The Action Type in each struct is where you can set how the game reacts to the space in question. |
| **Is Spinning?** | Boolean | Whether or not the Wheel is currently spinning. This should only be true for the 10-second period during which the wheel's rotation value is controlled by the *Wheel Spin* Timeline. |

### Wheel Pointer
The Wheel Pointer, `BP_WheelPointer`, is the meat and potatoes of the wheel spin functionality. Not only is it responsible for detecting and reporting the type of space that the wheel spin has landed on, but it also rotates and plays a "click" sound effect that changes slightly each time it's played, for a realistic effect.

For the values that control the rotational thresholds for pull and release to simulate the clicking sound effect, see the [[Wheel Wedge Variables|Technical Reference#wheel-wedge-variables]] below.

#### Wheel Pointer Events
| Event Name | Description |
|:----------:|-------------|
| **BeginPlay** | Here we simply store the current world rotation of the `Pointer` static mesh into the `Starting Rotation` variable (see below), to act as an offset when detecting rotation compared to its starting rotation. |
| **Check Pointer Click** | Called on [[every `Tick` of the game\|Technical Reference#game-mode-events]]. Checks the rotation of the Pointer against the `Springback Tolerance` and `Pullaway Tolerance` values, as well as the Boolean flag we use (`Has Sprung Back?`) to determine if we need to play the click sound effect (`SFX_WheelSpinClick`) accordingly.<br><br>The `Has Sprung Back` flag starts at *true* to allow for "cocking" of the imaginary "mechanism" that is simulated using the two `Tolerance` variables (see below). The flag is set to *false* once the Pointer has been pushed past the `Pullaway Tolerance` value, then set to *true* again when the Pointer rotates back below the `Springback Tolerance` value.<br><br>You can play with these values to achieve different clicking effects and frequencies. |
| **Detect Wedge and Act** | Using the `Wedge Detection Origin` Scene Component's world location as a baseline, a line trace aiming downward detects if we've hit a Wheel Wedge actor (`BP_WheelWedge`) — which we should every single time, if the Pointer is placed correctly in the game level in comparison to the Wheel (`BP_Wheel`). If we don't hit a wheel space, then we re-spin and the process repeats itself. Otherwise, if we do, get the data for this space (via the `Get Wheel Space Data` function of the Wheel Wedge we hit. This data is passed along to the Game Mode's `Handle Wheel Space Landed On` interface event (see above), which handles the functionality that runs for each space type. |

#### Wheel Pointer Functions
| Function Name | Description |
|:-------------:|-------------|
| **Get Pointer Rotation <sup>PURE</sup>** | **Outputs:**<br>⬅️ Rotation — *Float*<br><br>Returns the relative rotation of the Pointer compared to how it was placed in the game level (i.e. compared to `Starting Rotation`, set in `BeginPlay` above). |
| **Get Pointer Detector Origin <sup>PURE</sup>** | Called by the line trace that is run in `Detect Wedge and Act` above. Simply returns the world location of the Wedge Detection Origin. |

#### Wheel Pointer Variables
| Variable Name | Description |
|:-------------:|-------------|
| **Has Sprung Back?** | Boolean | **Default:** *True*<br><br>Internal flag representing whether or not the Pointer has "sprung back". For more information on how this flag is utilized, see the `Check Pointer Click` event above. |
| **Starting Rotation** | Float | The rotation at which the Pointer lies at the start of the game. Used for calculations in Pointer rotation for the clicking sound effect. |
| **Constraint** | Physics Constraint Component | This... was a headache and a half. This component and its settings control how the Pointer rotates and reacts to being moved, as well as how quickly it releases back. Too slow and it looks like molasses has gummed up the works. Too fast and it passes right through most of the pegs. The values that this component is set to might still need further tweaking, but... there's only so much time one can spend on a particular thing before it resembles banging one's head against a wall.<br><br>Good luck with this one! |
| **Pointer** | Static Mesh Component | Reference to the teardrop-shaped pointer mesh that rotates against the Physics Constraint. |
| **Pivot Point** | Static Mesh Component | Reference to the base cylindrical mesh that sits beneath the Pointer. Mostly for show. |
| **Scene Root** | Scene Component | Reference to this blueprint's root component. |
| **Wedge Detection Origin** | Scene Component | Reference to a Scene Component, the location of which is used as the origin point for the line trace during Wheel Wedge detection (see `Detect Wedge and Act` above for more information). |
| **Springback Tolerance** | Float | **Default:** 5.0<br><br>If the Pointer's rotation falls below this value while the `Has Sprung Back?` flag is set to *false*, the "click" sound effect is played (see `Check Pointer Click` above for more information) and the flag is reset to *true*. See next entry for more information. |
| **Pullaway Tolerance** | Float | **Default:** 7.5<br><br>If the Pointer's rotation increases above this value while the `Has Sprung Back?` flag is set to *true*, then we can reset the check for whether we should play the "click" sound effect by setting this flag to *false*. See previous entry for more information. Just don't, like, go back and forth in some kind of infinitely regressing loop or anything. |

### Wheel Wedge
Each space on the wheel is represented by an instance of a Wheel Wedge, `BP_WheelWedge`. When instantiated, each Wheel Wedge has its corresponding data from the `Wheel Spaces` array (in the Wheel actor blueprint; see above) stored internally.

#### Wheel Wedge Functions
| Function Name | Description |
|:-------------:|-------------|
| **Calculate Vertices** | **Outputs:**<br>⬅️ Vertices — *Array: Vectors*<br><br>Called during Construction of this Wheel Wedge when rendering wedge mesh. Starting with the center point as the first element, compile an array of vertex locations (Vectors) along the outer edge of the wedge's curve, and return this as *Vertices*. |
| **Calculate Normals** | **Outputs:**<br>⬅️ Normals — *Array: Vectors*<br><br>Called during Construction of this Wheel Wedge when rendering the wedge mesh. Returns an array of Vectors of value *(0, 0, 1)* with a count matching the number of vertices (calculated in the previous function). |
| **Calculate Triangles** | **Outputs:**<br>⬅️ Triangles — *Array: Integers*<br><br>Called during Construction of this Wheel Wedge when rendering the wedge mesh. Constructs an array of triangles in the form of triples of float values and returns this as *Triangles*. |
| **Calculate UVs** | **Outputs:**<br>⬅️ UVs — *Array: Vector 2D Structures*<br><br>Called during Construction of this Wheel Wedge when rendering the wedge mesh. Compiles an array of 2D (UV) locations required by the Create Mesh Section node. |
| **Get Center Vertex** | **Outputs:**<br>⬅️ Array — *Array: Vectors*<br><br>Simply a shorthand for an array consisting solely of a center coordinate (`(0, 0 ,0)`), used in the instantiation of the *Vertices* local variable within the `Calculate Vertices` function (see above). |
| **Get Wheel Space Data** | **Outputs:**<br>⬅️ Data — *Wheel Space Data Structure* (`S_WheelSpaceData`)<br><br>Called after spinning the wheel and upon landing on a valid Wheel Wedge. Returns a constructed Wheel Space Data variable consisting of values from this Wheel Wedge's internal variables: `Text Content`, `Color`, `Text Color`, `Action on Land`, `Cash Value`, and `Text World Size` (see below for all). Data then gets passed on to the Game Mode's `Handle Wheel Space Landed On` interface event (see above). |
| **Set Wedge Material** | Called during Construction of this Wheel Wedge when rendering the wedge mesh. Creates a Dynamic Material Instance to which we then apply the background `Color` as the parameter, thus coloring the wedge mesh. |
| **Set Wedge Text and Positioning** | Called during Construction of this Wheel Wedge when rendering the wedge mesh. Calculates where the Wheel Wedge's text should be positioned and how large it should be. |
| **Get Index In Wheel** | **Outputs:**<br>⬅️ Index — *Integer*<br><br>Returns the index of this tile in the wheel (0-23 in the default 24-space wheel), stored in the internal `Index In Wheel` variable (see below). |

#### Wheel Wedge Variables
| Variable Name | Type | Description |
|:-------------:|:----:|-------------|
| **Space Text** | Text Render Component | Reference to the component responsible for rendering the text atop the Wheel Wedge. |
| **Procedural Mesh** | Procedural Mesh Component | Reference to the actual [procedural] mesh that forms the basis for the visual aspect of this Wheel Wedge. |
| **Root** | Scene Component | Reference to the root component of this blueprint. |
| **Angle Step** | Float | Represents the increment in degrees of each segment in the *Vertices* array. |
| **Dynamic Material** | Material Instance Dynamic | Material applied to the mesh of this Wheel Wedge (just a solid color). |
| **Normals** | Array of Vectors | List of Normals generated by `Calculate Normals` above. }
| **Num Vertices** | Integer | Number of vertices/segments, calculated within `Calculate Vertices` (see above). |
| **Triangles** | Array of Integers | List of triangle values generated by `Calculate Triangles` above. |
| **UVs** | Array of Vector 2D Structures | List of UV coordinates generated by `Calculate UVs` above. |
| **Vertices** | Array of Vectors | List of Vertices generated by `Calculate Vertices` above. |
| **Action on Land** | Space Action Types (Enum) (`E_SpaceActionTypes`) | **Default:** *Money*<br><br>Stores the Space Action Type value for this Wheel Wedge, which determines what happens when the player's spin lands on it. |
| **Angle** | Float | **Default:** 15.0<br><br>Populated during spawning of Wheel Wedge actors by the Wheel at runtime. Represents the angle of this Wheel Wedge's arc. |
| **Cash Value** | Integer | The monetary value assigned to correct consonant letters. Only applies to *Money*-type Wheel Wedges — or any other you might decide to apply it to. |
| **Color** | Linear Color | Background color set for this Wheel Wedge. |
| **Granularity** | Float | **Default:** 72.0<br><br>Number of segments total. Used in calculation of Vertices (see `Calculate Vertices` above). |
| **Radius** | Float | **Default:** 112.0<br><br>Populated during spawning of Wheel Wedge actors by the Wheel at runtime. Radius, in units, of this Wheel Wedge. |
| **Rotation Offset** | Float | Populated during spawning of Wheel Wedge actors by the Wheel at runtime. Rotation offset, in degrees, by which this Wheel Wedge is rotated, so that each wedge occupies a different space on the wheel. |
| **Index in Wheel** | Integer | Index of this Wheel Wedge in the Wheel (0-23 for the default 24-space wheel). |
| **Text Color** | Linear Color | **Default:** *(0, 0, 0)* [black]<br><br>Populated during spawning of Wheel Wedge actors by the Wheel at runtime. Color of the text rendered atop this wedge. |
| **Text Content** | Text | **Default:** "$500"<br><br>Populated during spawning of Wheel Wedge actors by the Wheel at runtime. Content of the text rendered atop this wedge. |
| **Text Radial Offset** | Float | **Default:** 112.0<br><br>Radial offset in degrees of the text renderer. Same as the `Radius` value (see above). |
| **Text World Size** | Float | **Default:** 16.0<br><br>World size, in units, of the rendered text. |

## Blueprint Interfaces
To avoid resource-intensive references to the custom Game Mode, Game Instance, and Player Controller blueprints used in this project, Blueprint Interfaces are utilized instead. We also use BPIs for shared functionality that must be called on a number of separate objects — for example, Contestants, Message Widgets, and Wheel Wedges. The full list is below.

### Game Contestant Functionality Interface
**Name:** `BPI_ContestantFunctionality`
* `Get Is Clapping`
* `Get Is Currently Animating`

### Game CineCamera Interface
**Name:** `BPI_GameCineCameraFunctionality`
* `Get Camera Label`
* `Get Self Reference`

### GameMode Core Functionality Interface
**Name:** `BPI_GameModeCoreFunctionality`

**Events:**
* `Begin New Round`
* `Gameplay Level Loaded`
* `Handle Wheel Space Landed On`
* `Letter Reveals Completed`
* `Pause Game`
* `Prep For Next Round`
* `Prompt Guess Letter`
* `Prompt Solve Puzzle`
* `Process Letter Guess`
* `Process Solve Attempt`
* `Restart Game`
* `Show Incorrect Solve`
* `Spin Wheel`
* `Unpause Game`

**Gameplay:**
* `Get Current Letter Value`
* `Get Current Round #`
* `Get Vowel Cost`
* `Get Wheel Pointer Object`

**Players:**
* `Get All Player Amounts & Totals`
* `Get All Player Last Amounts & Totals`
* `Get Current Player #`
* `Get Current Player Ref`
* `Get List of Guessed Letters`
* `Get Player Name & Color`
* `Get Player Text Colors`
* `Go to Next Player`
* `Introduce Players`
* `Set Player Names`
* `Set Player Objects`

**Puzzle:**
* `Generate & Display New Puzzle`
* `Get Last Guessed Letter`
* `Get Number of Correct Letters`

**User Interface:**
* `Close Message Widgets`
* `Get HUD`
* `Update Player Amounts`

### Letter Tile Behavior Interface
**Name:** `BPI_LetterTileFunctionality`

**Behavior:**
* `Clear Value`
* `Hide Letter`
* `Highlight Tile`
* `Reveal Letter`
* `Set Tile Value`

### Message Widget Functionality Interface
**Name:** `BPI_MessageWidgetFunctionality`

**Events:**
* `Message Widget Displayed`

### GameInstance Core Functionality Interface
**Name:** `BPI_PersistentGameCoreFunctionality`

**Main Menu:**
* `Is Intro Song Playing?`
* `Set Intro Song Playing State`

**User Interface:**
* `Get Fade Overlay Widget`
* `Set Fade Overlay Widget`

### Player Controller Functionality Interface
**Name:** `BPI_PlayerControllerFunctionality`

**Animation:**
* `Trigger Animation Type`

**Camera:**
* `Set Active Camera`
* `Set Active Camera on Player`

**Events:**
* `Store Cameras`

**Players:**
* `Get Player Objects`

### Wheel Wedge ID Interface
**Name:** `BPI_WheelWedgeIdentification`
* `Get Index in Wheel`

## Data

### Enums
Most Enums here have a *-- none --* value, which is useful when using an Enum as a map key. The *-- none --* option should not be used for a key in your final product, but merely as a placeholder to allow you add new map elements, as Unreal does not allow duplicate keys for maps (nor should it).

#### Camera Placements
**Name:** `E_CameraPlacements`

Each value here represents a Disc of Destiny CineCamera placed in the game level.
* -- None --
* Wheel, Angled
* Wheel, Overhead
* Wheel, Active Wedge
* Host
* Players (All)
* Player 1
* Player 2
* Player 3
* Puzzle Board
* DEBUG
 * *Useful for, say, looking up close at the Pointer*

#### Game UI Message Widgets
**Name:** `E_GameUIMessageWidgets`

Each value corresponds to a User Widget starting with UI_ and ending with the Enum display name (e.g. GameOver → UI_GameOver).

<dl>
	<dt>-- none --</dt>
	<dd>*(None selected)*</dd>
	<dt>PlayerNamesInput</dt>
	<dd>*Player input: Enter all 3 names*</dd>
	<dt>PlayerSpinBuySolve</dt>
	<dd>*Player input: Choose to Spin wheel, Buy vowel, or Solve puzzle*</dd>
	<dt>PlayerGuessConsonant</dt>
	<dd>*Player input: Guess a consonant (awarded wedge $ amount per correct letter)*</dd>
 	<dt>PlayerGuessVowel</dt>
	<dd>*Player input: Guess a vowel ($250 deducted after selection)*</dd>
 	<dt>PlayerAttemptSolve</dt>
	<dd>*Player input: Attempt to solve puzzle*</dd>
	<dt>IncorrectSolveGuess</dt>
	<dd>*Message: Incorrect solve guess, or user gave up on solve attempt (show message, end turn)*</dd>
 	<dt>RoundStart</dt>
	<dd>*Message: Round start (announce which round we're in)*</dd>
	<dt>RoundEnd</dt>
	<dd>*Message: Round end (declare correct guess, winner of round, prompt to continue)*</dd>
 	<dt>IncorrectLetterGuess</dt>
	<dd>*Message: Incorrect vowel or consonant guess (show message, end turn)*</dd>
	<dt>CorrectLetterGuess</dt>
	<dd>*Message: Correct vowel or consonant guess (highlight matching letter tile[s], reveal one at a time, repeat turn)*</dd>
 	<dt>FreeSpinSpace</dt>
	<dd>*Message: Landed on a Free Spin space (show graphic, add FS to player's inventory, repeat turn)*</dd>
	<dt>BankruptSpace</dt>
	<dd>*Message: Landed on a Bankrupt space (show graphic, current player loses all money, end turn*</dd>
	<dt>LoseTurnSpace</dt>
	<dd>*Message: Landed on a Lose Turn space (show graphic, end turn)*</dd>
	<dt>WildCardSpace</dt>
	<dd>*Message: Landed on a Wild Card space (TODO)*</dd>
	<dt>PrizeSpace</dt>
	<dd>*Message: Landed on a Prize space (TODO)*</dd>
	<dt>GameOver</dt>
	<dd>*Message: Game over! (show results, final total, prize(s), then let player choose Replay or Quit)*</dd>
</dl>

#### Letter Tile Characters
**Name:** `E_LetterTileCharacters`

This is a list of possible letters and other characters, with way more symbols than needed (just in case you might want to utilize them and include them in puzzles with their own Letter Tile textures). These values are used as Row Names in the datatables for Letter Tile character strings (`DT_LetterTileCharacterStrings`) and textures (`DT_LetterTileCharacterTextures`).

#### Player Animation Categories
**Name:** `E_PlayerAnimationCategories`

Useful for playing one random animation out of a categorized group.
* -- none --
* Greeting
 * *This is used when introducing each contestant*
* Guessing
* Timed Out
* Defeated, Small
* Defeated, Big
* Celebrating, Small
* Celebrating, Big

#### Player Genders
**Name:** `E_PlayerGenders`
* -- none -- — *(i.e. none selected)*
* Male
* Female
* Ambiguous

#### Puzzle Categories
**Name:** `E_PuzzleCategories`

These are all taken from the real world game show and have all appeared as puzzle categories at least once.
* -- none --
* Around the House
* Before and After
* Book Title
* Classic Movie
* Classic TV
* College Life
* Event
* Family
* Fictional Character(s)
* Fictional Place
* Food and Drink
* Fun and Games
* Headline
* In the Kitchen
* Landmark
* Living Thing
* Married Couple
* Megaword
* Movie Quote
* Movie Title
* Occupation
* On the Map
* People
* Person
* Phrase
* Place
* Proper Name
* Quotation
* Rhyme Time
* Rock On
* Same Letter
* Same Name
* Show Biz
* Slogan
* Song/Artist
* Song Lyrics
* Song Title
* Star and Role
* The 50's
* The 60's
* The 70's
* The 80's
* The 90's
* The Office — *(bonus category!)*
* Thing
* Title/Author
* Title
* TV Show Title
* What Are You Doing?
* What Are You Wearing?
* Where Are We Going?

#### Space Action Types
**Name:** `E_SpaceActionTypes`

The *Space Action Types* Enum is a list of wheel space types, each of which can be handled separately (in the Game Mode's `Event Wheel Space Landed On` interface event). Among the following values, only *Money*, *Lose Turn*, and *Bankrupt* are handled by the default game, with the rest being planned for future updates. More can be added, then handled in the Game Mode blueprint — don't forget to refresh the *Switch on E_SpaceActionTypes* node afterward, though, first.

The following list contains all of the wheel space types that are available to use.

<dl>
	<dt>Money</dt>
	<dd>Player is awarded `Money Value` dollars for each instance of a correct letter guess</dd>
	<dt>Prize</dt>
	<dd><strong>TODO:</strong> Player is awarded a prize (randomized, collect all for achievement or something) on correct letter</dd>
	<dt>Lose Turn</dt>
	<dd>Player immediately loses their turn</dd>
	<dt>Bankrupt</dt>
	<dd>Player loses all of their money, then immediately loses their turn</dd>
	<dt>Free Vowel</dt>
	<dd><strong>TODO:</strong> Player gets a free vowel guess (no money awarded, but no money taken either)</dd>
	<dt>Free Spin</dt>
	<dd><strong>TODO:</strong> Player is awarded a Free Spin token that can be used only once at the end of any turn in order to have another turn to Solve or Spin. Player is then awarded `Money Value` dollars for each instance of a correct consonant guess (set to *-1* to skip consonant guess)</dd>
	<dt>Surprise</dt>
	<dd><strong>TODO:</strong> Player is either: (a) awarded `Money Value` on the spot; or (b) shown a Bankrupt message. 50/50 random chance on landing to reveal which action is taken.</dd>
	<dt>Wild Card</dt>
	<dd><strong>TODO:</strong> Player is awarded a Wild Card token that gives them an extra consonant selection in the Bonus Round, if they get there. Player is then awarded `Money Value` dollars for each instant of a correct consonant guess (set to -1 to skip consonant guess)</dd>
	<dt>Free Play</dt>
	<dd><strong>TODO:</strong> Player is allowed to call any consonant OR a free vowel, with no penalty if the letter isn't in the puzzle. Player is awarded `Money Value` dollars for each correct consonant (not vowel) guess (set to -1 for ???)</dd>
	<dt>Jackpot</dt>
	<dd><strong>TODO:</strong> At start of each Round, Jackpot Amount set to $5,000. With each spin that lands on a dollar amount, that amount is added to the Jackpot Amount (multiplied by the number of consonant occurrences). Upon landing on the Jackpot space, Player is awarded `Money Value` for each correct consonant (0 for no award). If Player then solves the puzzle correctly in the same turn, they win the Jackpot Amount! Otherwise, they lose their turn. Play then proceeds normally.</dd>
</dl>

### Structs
#### Letter Tile Character String Structure
**Name:** `S_LetterTileCharacterString`
* **Character String** — *String*
#### Letter Tile Character Texture Structure
**Name:** `S_LetterTileCharacterTexture`
* **Character Texture** — *Texture*
#### Letter Tile Data Structure
**Name:** `S_LetterTileData`
1. **Content** — *Letter Tile Characters Enum* (`E_LetterTileCharacters`)
	* Content of this tile (e.g. *Letter-A* for "A", *Period* for ".")
2. **Actor Ref** — *Letter Tile* (`BP_LetterTile`) *Object Reference*
	* Reference to the actual Letter Tile actor BP spawned
3. **World Location** — *Vector*
	* Position of Letter Tile actor blueprint in game world
4. **Row Position** — *Integer*
	* Index of tile's position in row (0-11 or 0-13, depending on which row)
5. **Row Index** — *Integer*
	* Index of row in which tile appears

#### Player Animations List Structure
**Name:** `S_PlayerAnimationsList`
* **Animations** — *Array: Anim Montages*

#### Puzzle Answer Data Structure
**Name:** `S_PuzzleAnswerData`
1. **Category** — *Puzzle Categories Enum* (`E_PuzzleCategories`)
2. **Answer** — *String*
3. **Letter Count** — *Integer*
	* Number of letters (A-Z only) in the Answer
4. **Is Bonus?** — *Boolean*
	* Is this puzzle short enough to be a Bonus (final round) Puzzle?

#### Wheel Space Data Structure
**Name:* `S_WheelSpaceData`
1. **Space Text** — *Text*
2. **Background Color** — *Linear Color*
3. **Text Color** — *Linear Color*
4. **Action Type** — *Space Action Types Enum* (`E_SpaceActionTypes`)
5. **Money Value** — *Integer*
6. **Text World Size** — *Float*

### Tables
#### Letter Tile Character Strings Table
**Name:** `DT_LetterTileCharacterStrings`

List of each allowed character's string.
* Row Structure: `S_LetterTileCharacterString`
* Number of Rows: **61**

#### Letter Tile Character Textures Table
**Name:** `DT_LetterTileCharacterTextures`

List of each allowed character's texture.
* Row Structure: `S_LetterTileCharacterTexture`
* Number of Rows: **57**

#### Puzzle Answers Table
**Name:** `DT_PuzzleAnswers`

List of all possible puzzle answers to choose from.
* Row Structure: `S_PuzzleAnswerData`
* Number of Rows: **79,006**

## User Interface
* **Player Message UI: Landed on Bankrupt Space** (`UI_BankruptSpace`) is displayed whenever the player lands on the Bankrupt space after spinning the wheel. The "Continue" button (a type of *Styled Button w/ Text* custom shared UI element) calls the Game Mode's `Close Message Widgets` interface event (with "End Turn?" set to *true*), allowing for the game to continue (after ending the current player's turn).
* **Player Message UI: Start of New Round** (`UI_BeginRoundMessage`) is displayed at the start of each round, displaying the current round number as stored in the GameMode blueprint for a several seconds before being removed by the same script responsible for its instantiation.
* **Player Message UI: Correct Letter Guessed** (`UI_CorrectLetterGuessMessage`) is displayed whenever the player guesses a correct letter (whether consonant or vowel), showing the letter itself and the number of occurrences of this letter in the puzzle answer.
* **Player Message UI: Player Wins Round** (`UI_EndRound`) is displayed at the end of a round once a player has solved the puzzle. The round number and winning contestant's name, amount won in the round, and amount won so far in the game are displayed. The "Continue" button calls the Game Mode's `Prep For Next Round` interface event, which removes this UI and continues gameplay with either the next round, or the Game Over Menu UI (if that was the last round).
* **Player Message UI: Game Over Menu** (`UI_GameOverMenu`) is displayed at the end of the game, after the Player Wins Round UI (`UI_EndRound`) for the final round is dismissed. The winning contestant's name and all final cash values are displayed. The "Start Over" button restarts with a fresh new game, while the "Quit Game" button quits the game.
* **Player Input UI: Guess a Consonant** (`UI_GuessConsonant`) is displayed after a player chooses to spin the wheel and it lands on a *Money*-type Wheel Wedge. The dollar amount that they landed on is displayed, as well as their player number and name. The buttons of any already-guessed consonants are disabled and the player must guess a letter by clicking one of the remaining enabled buttons.
* **Player Input UI: Guess a Vowel** (`UI_GuessVowel`) is displayed after a player chooses to buy a vowel. The buttons of any already-guessed vowels are disabled and the player must guess a letter by clicking the button representing one of the remaining enabled buttons.
* **Player Message UI: Incorrect Letter Guessed** (`UI_IncorrectLetterGuess`) is displayed after a player guesses a letter that is *not* present in the puzzle answer. The "Continue" button calls the Game Mode's `Close Message Widgets` interface event (with "End Turn?" set to *true*), allowing for the game to continue (after ending the current player's turn).
* **Player Message UI: Incorrect Solve Attempt** (`UI_IncorrectSolveAttempt`) is displayed after a player makes an incorrect attempt at solving the puzzle. The "Continue" button calls the Game Mode's `Close Message Widgets` interface event (with "End Turn?" set to *true*), allowing for the game to continue (after ending the current player's turn).
* **Player Message UI: Landed on Lose Turn Space** (`UI_LoseTurn`) is displayed after a player chooses to spin the wheel and it lands on a *Lose Turn*-type Wheel Wedge. The "Continue" button calls the Game Mode's `Close Message Widgets` interface event (with "End Turn?" set to *true*), allowing for the game to continue (after ending the current player's turn).
* **Player Text Input UI: Players Enter Names** (`UI_PlayerNamesInput`) is displayed at the start of every game, prompting the players to enter their names into the 3 available text input fields. The ON/OFF toggle determines whether or not we introduce the contestants before gameplay. This toggle is set to *On* by default. The "Start the Game!" button... well... starts the game. All three names are passed along to the Game Mode's `Set Player Names` and `Close Message Widgets` (with *End Turn?* set to *false*) interface events, in that order. After the player names are displayed on the Display HUD, we either introduce the contestants or go right into the first round of gameplay.
* **Player Input UI: Spin Wheel / Buy Vowel / Solve Puzzle** (`UI_PlayerSelectActionInput`) is displayed at the start of each player's turn. If the player has less than $250 (or whatever the Game Mode's `Vowel Cost` is set to), or there are No More Vowels left in the puzzle to uncover, the "Buy a Vowel" button is disabled. If there are No More Consonants left in the puzzle to uncover, the "Spin the Wheel" button is disabled. When either of the 3 buttons are clicked, the Game Mode's `Close Message Widgets` interface event is triggered. If the player clicks "Spin the Wheel", the Game Mode's `Spin Wheel` interface event is then triggered. If the player clicks "Buy a Vowel", the Game Mode's `Prompt Letter Guess` interface event is triggered, with Game Mode's `Vowel Cost` value passed as the event's *Ltr Value* argument. If the player clicks "Solve the Puzzle", the Game Mode's `Prompt Solve Puzzle` interface event is triggered.
* **Player Input UI: Solve Puzzle (Freeform Text)** (`UI_PlayerSolvePuzzleTextInput`) is displayed after the player chooses to solve the puzzle. Submitting an empty response or clicking on the "Cancel / Forfeit" button will trigger the Game Mode's `Show Incorrect Solve` interface event. Otherwise, the Game Mode's `Process Solve` interface event is triggered, with the entered text passed as the event's *Guess* argument, where the player's guess is then evaluated.
