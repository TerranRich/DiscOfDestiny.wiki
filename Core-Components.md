[[« Back to Home|Home]]

The **core components** of the *Disc of Destiny* game project consist of the Wheel System and the Puzzle Board System. This page also contains an explanation of the flow of a typical playthrough.

## Wheel System
The physical Wheel itself is simply a cylinder (with a smaller cylinder in the center), but it's the **Pegs** that are dynamically generated, and the **Wheel Wedges** that are dynamically spawned, that provide the bulk of the functionality for the Wheel.

### Pegs
The Pegs are capsule-shaped static meshes that are placed dynamically around the outer wedge of the Wheel, and interact with the Pointer (see below) to turn it. The number of Pegs can be changed and, because the generation of the meshes is done at construction, the result will be visible in the Viewport tab.

### Wheel Wedges
The Wheel Wedges (or Spaces) are dynamic 2D static meshes that are generated during the `Initialize` custom event (itself called by the Game Mode when starting gameplay). The Construction event could not be used, as the Wedges themselves are actor blueprints and can only be rendered during runtime.

The contents of each Wedge are stored as the `Wheel Spaces` array in the Wheel blueprint (see [[Technical Reference » Wheel Variables|Technical Reference#wheel-variables]]). This array consists of several (24 by default) *Wheel Space Data* Structs (`S_WheelSpaceData`), each of which consisting of 6 fields:
* Space Text
	* e.g. "BANKRUPT"
* Background Color
* Text Color
* Action Type
	* *Space Action Type* Enum value (see [[Technical Reference » Space Action Types|Technical Reference#space-action-types]] for more information)
* Money Value
	* Usually the cash value of a money space, but can be used for custom Space Action Types and other behavior
* Text World Size
	* Relative float value that determines how large the text is rendered atop the Wheel Wedge

### Spinning
When the player spins the Wheel, the `Spin` event in this blueprint is called. Here, the wheel is rotated by a random rotation (between 450° and 900°), which is handled by a Timeline with a hand-crafted curve that is meant to mimic the spinning of the wheel in the actual game show on which this project is based. Upon completion, the Wheel Pointer is referenced, so that the Wheel Wedge actor blueprint can be detected via line trace. Once detected, its [[Space Action Type|Technical Reference#space-action-types]] is retrieved and this data is passed on to the Game Mode (`GM_DiscOfDestiny`), which handles what happens upon landing on each type of Wheel Wedge.

In the rare case that the Wheel Wedge cannot be detected by the Wheel Pointer, an error message is printed to both the screen and the log, and the wheel is re-spun. Note that this should only happen if, say, the Wheel Pointer is too close to the Wheel and/or points too far away to detect the Wheel Wedge below the tip of the Pointer. This has never happened in my extensive playtests of the default game, but one can never be too sure.

## Puzzle Board System
Because the **Technical Reference** section below contains extensive details about the Puzzle Board blueprint, this section will only contain a brief overview.

### Setup
The Puzzle Board stores an array of integers (`Row Lenghts`) representing the number of tiles in each row of the board (by default, 12-14-14-12), and its length can be used to determine the number of rows total. In the Construction method, only the backplate(s) can be rendered, as they are simple planes, and not actor blueprints like each of the Letter Tiles (see below). However, even a simple backplate in the shape of the end result can be helpful in properly placing the Puzzle Board in a new or altered game level world. Without this backplate, the blueprint when placed would simply render blank, and would be quite difficult to properly place.

### Letter Tiles
Each Letter Tile (`BP_LetterTile`) is an Actor blueprint that is rendered and placed vertically along the front of the backplate of the Puzzle Board. Each tile can have its own value, from letters to the forms of punctuation allowed by the real-world *Wheel of Fortune* game (as they are the puzzle answers imported into the project and used in the default game). Each Letter Tile contained shared functionality to:
* Populate the tile with a character
* Hide or reveal the content
* Highlight the tile during letter reveals

## Game Flow
Here is a basic outline of how the default game (as it currently is) runs:
1. Main Menu level is started by default, which creates and displays the Main Menu UI. This starts up the background music and displays the mouse cursor.
2. Upon starting the game, the Studio Set level is loaded in (with the camera facing all 3 stand-in contestant models) , and the Player Names Input UI appears, requesting the names of all 3 contestants.
3. Once entered in (the game won't let you submit without all 3 names filled in), the game checks the toggle value ("Show Contestant Intros?"). If true, a short intro of each contestant is shown, where each model animates a random "greeting" (e.g. head bowing, waving) as the camera stays on them for a few seconds. If false, it skips this sequence entirely (because I found it annoying to sit through during each playtest and, let's face it, so will you).
4. *Each game restart begins here.* Now the real fun begins. The first player is chosen by random, and the first round is started (i.e. Round Number set to 1). For each round, gameplay begins with the next step.
5. *Each round begins here.* The current Round Number is displayed in a UI that is shown for a few seconds, then a random puzzle is generated (i.e. a random row retrieved from the corresponding datatable) and fed to the Puzzle Board, which uses a custom-made algorithm to populate the tiles accordingly, hiding all tiles initially.
6. *Each turn begins here.* The Player Action Input UI is displayed (i.e. Spin/Buy/Solve) for the current player. If the player doesn't have at least $250, or if all vowels in the puzzle have been revealed, then the Buy button is disabled.
7. Depending on the action selected (Spin Wheel, Buy Vowel, or Solve Puzzle):
	1. **Spin Wheel:**
		* The player is shown spinning the wheel (using a crude animation from Mixamo that I spliced to make it look kind of like the player is spinning the wheel).
		* Depending on the Space Action Type of the Wheel Wedge detected below the tip of the Wheel Pointer:
		1. **Money:**
			* The current letter value is set to whatever the Money Amount value is, and the Guess Consonant UI is displayed, prompting the player to guess a consonant.
			* If the guess was correct, the game reveals each occurrence of the letter in the Puzzle Board, then gameplay returns to step **6** above, where the current player's turn continues.
			* If it was incorrect, the game lets the player know (Incorrect Letter Guess UI), then the Player Number stored in the GameMode is incremented (or reset to 1 if player 3 just played) and gameplay returns to step **6** above, where the next player's turn begins.
		2. **Lose Turn:**
			* The Lose A Turn UI is displayed. When the Continue button is clicked, the current Player Number increments (or flips back over to player 1 after player 3's turn) and gameplay returns to step **6** above.
		3. **Bankrupt:**
			* The Bankrupt UI is displayed, and the current player's money for the current round is reset to $0. Similar to *Lose Turn* above, the current Player Number is set to the next player and gameplay returns to step **6** above.
	2. **Buy Vowel:**
		* The Buy Vowel UI is displayed, prompting the player to select a vowel to buy.
		* When a vowel is selected, the Vowel Cost (stored in the GameMode as a variable) is deducted from the current player's money value.
		* If the guess was correct, the game reveals each occurrence of the letter in the Puzzle Board, then gameplay returns to step **6** above, where the current player's turn continues.
		* If incorrect, the game displays the same Incorrect Letter Guess UI as above, the Player Number increments to the next player, and gameplayer returns to step **6** above, where the next player's turn begins.
	3. **Solve Puzzle:**
		* The Solve Puzzle Text Input UI is displayed, prompting the player to solve the puzzle by entering in their guess of the answer.
		* If their guess is correct, then several things occur:
			* The current player's money is "banked" (i.e. added to a separate variable representing all money earned thus far) while all other player's money values are set to $0.
			* The Round End UI is displayed, showing the winner and the money they earned in the current round, as well as all money earned up until this point.
			* The Round Number is incremented. If it's > 3, that means the game is over! Skip to step **8** below, where the results are shown and choices give to restart or quit.
			* Otherwise, gameplay returns to step **5** above, where the next puzzle is generated and put up on the board.
		* If their guess is incorrect, then gameplay returns to step **5** above, where the next player's turn begins.
8. After all is said and done, and the game is over, the Game End UI is displayed, showing all player's names and total money amounts, as well as buttons giving you the option to restart or quit. If the player restarts, gameplay returns to step **4** above, where everything that needs to be is re-initialized and Round 1 begins all over again with a new puzzle and all money amounts reset to $0.
