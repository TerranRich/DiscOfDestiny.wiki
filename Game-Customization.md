[[« Back to Home|Home]]

Customizing the experience of the default game that ships with the project is easy to do! The Wheel, Puzzle Board, UI, and other aspects can be changed or added to. Read on below.

## Wheel Customization
### Adding New Wedges
If you want to add new wedges, edit existing wedges, or remove wedges from the list, look no further than the Wheel blueprint's `Wheel Spaces` array, the default value of which is what is displayed on the wheel in the default game that ships as part of the system.

Each element of the array is a *Wheel Space Data* Struct, which consists of the following fields:
* **Space Text:** The text displayed on the wedge itself. For example, "BANKRUPT" or "$750".
* **Background Color:** The background color of the wedge.
* **Text Color:** The foreground/text color of the wedge.
* **Action Type:** An Enum value that is checked against in the GameMode when a wheel spin completes and the pointer detects the wedge below its tip. The GameMode controls the functionality that occurs when each type is detected.
	* If you use one of the unused values here, remember to attach functionality to the `Switch` node, and ensure that any UI displayed at the end has an option to continue gameplay (or does so automatically after a Delay).
* **Money Value:** This is used mainly for Money type wheel spaces, but can be used for other Space Action Types as well. For example, if you implement the Free Spin type, the Money Value can be what the space turns into after landing on it.
	* To change a wheel wedge's entire appearance and value, simply access the Wheel Spaces array in the Wheel blueprint and change the relevant element in the array to the new value. The best way to do this is to add a Custom Event in the Wheel blueprint that changes the value, add a function to the GameMode Functionality Interface (`BPI_GameModeFunctionality`), then implement this in the GameMode where you can use the stored Wheel reference variable to  call the previous events. This way, you can use the built-in `Get Game Mode` node and call the event directly (which is done throughout the project for other cross-blueprint functionality).
* **Text World Size:** This is a relative value (float) that determines how large (or small) the Wheel Wedge's text appears. For a 24-space wheel, a good value for, say, *BANKRUPT* is 8 (7 for *LOSE TURN*), while a three-digit cash value (e.g. *$650*) is 15. The provided *$5000* space has a size value of 13. When customizing, you can open up the Wheel Wedge blueprint directly and play around with the values to see how it would look. Don't forget: not only should you reset your changes, but there is a smaller wheel slightly atop the larger wheel that "cuts out" a section of the bottom of each wedge, so not all of the text will be displayed if the entire radius (text height) is occupied. Try out the settings for other space values (e.g. *Bankrupt*, *$5000*) to determine roughly where your space's text should end.

### Changing Wedges Between Rounds
Currently there is no functionality in place to have certain Wheel Wedges change their value/type between rounds. While we work on adding this feature to the system, this can be done like so:
1. Create a new struct, say `S_WheelSpaceChangeData`, that stores a Round #, Wedge Index (0-23 if using the default 24-space wheel), and New Wedge (using the existing `S_WheelSpaceData` struct to represent the new wedge to put in its place).
2. Create a new variable in the GameMode, say `Wedge Changes`, which is an array of the struct created above.
3. We'll use the *$5000* space as an example, which occupies index #11 in the default wheel space arrangement. If we wanted this wedge to change to, say, a $10,000 wedge just before the third round, we could store in this array: *3* for the round number; *11* for the wedge index; and the wedge struct consisting of "$10000" for the text, a custom background color, black for the text color, a money value of 10,000, and a text world size slightly smaller (perhaps 12 or 11).
4. Create a custom function or event within the GameMode, say `Alter Wheel Space`, which will handle changing any space in the Wheel object (via its reference) to any given value. With the given input values, access the Wheel object reference and alter the `Wheel Spaces` array accordingly. It might be best to first create the event in the Wheel blueprint itself, make the changes there, and call this event from the GameMode via the Wheel object reference.
5. At the very beginning of the GameMode's `Event Begin New Round` interface event, just after switching to the Puzzle Board camera, loop through the `Wedge Changes` array and check if each one's round number matches the current one. If so, call the `Alter Wheel Space` event/function accordingly; otherwise, do nothing. This loop check itself may even exist in its own separate event/function.

### Wheel Design
The Wheel itself has a rather simple design, which can be easily customized with additional materials and textures to, say, add a center logo (although seeing it rotate might be dizzying for some players). Any number of Wedges can be stored in the Wheel Space data array. Your only limitation (*for now*) is that all text is displayed in one direction (vertically) as one unit in one font size.

### Customizing the Spin
To modify the curve that animates the rotation of the wheel (and its spaces), open up the Wheel blueprint (`BP_Wheel`) and, in the `Spin` custom event, double-click the `Wheel Spin` timeline node to edit it. 

The choice to set the total time to 10 seconds was based entirely on vibes, and how the spin itself was timed during various playtests. This value can be changed, although you would have to move the nodes in the curve accordingly to match the original shape. Or, you can change this entirely and have a completely different animation curve that gives the spin any look and feel you want.

As for the default value of 720 (representing exactly 2 full spins of the wheel), this can be altered by the values passed to the `Random Float in Range` node in the `Event Spin` interface event. The Min and Max values passed in by default result in a random range of 450° and 900°, so changing these float values will alter the minimum and maximum rotation values of the wheel.

## Puzzle Customization
All puzzles are stored in the `DT_PuzzleAnswers` datatable (each row of which uses the `S_PuzzleAnswerData` struct) and were sourced from the *Wheel of Fortune* game show itself, thus ensuring that *all* puzzles in this table fit properly into the Puzzle Board's default 12-14-14-12 row structure.

> *When adding new puzzles, I would recommend using my [Puzzle Board Fit Algorithm tool](https://xylot.com/puzzlefit/) to make sure it will fit onto the board. It's a web version of the same algorithm I used in this project for fitting a puzzle answer onto the Puzzle Board.*

### Tile Appearance
Because textures are loaded in through the material instance in use (`M_LetterTile_Screen_Filled_Instance`), customizing the tileset in use for all letters and punctuation isn't as easy as placing it onto the letter tile static mesh in the editor. It is recommended to compare your tileset to the textures currently in use to determine whether they will fit/appear properly on the Puzzle Board.

### Puzzle Board
While technically it is possible to customize the number of tiles per row, and even the number of rows, it is not recommended, as this would most likely cause some puzzles to no longer be able to fit onto the board.

## UI Customization

### Main Menu
The Main Menu UI has three buttons, only one of which does nothing, as it is meant to be extended for your own purposes: the Settings button. In the future, however, we plan to add an example Settings Menu UI for customization and extension. The Quit button itself can also lead to a custom confirmation dialog UI which then quits (passing an event to a handler in the UI that runs whenever OK/Confirm is clicked). This is also planned for a future release, to further aide in the customization process.

### Display HUD
Every UI except for the Main Menu is controlled by the *Display HUD* UI, where you can find the player scores, round # header text, puzzle category footer text, pause button, and "No More Consonants/Vowels" indicators that appear when all consonants/vowels in a puzzle answer have been guessed and revealed. All of these elements can be customized as needed.

### Pause Menu
The bottom-left "Pause Game" button demonstrates a working Pause Menu, complete with the ability to go back to the Main Menu screen, thus ending the current game.

### Message Widgets
The user interface system in Disc of Destiny consists in part of a "Message Widget" system — a collection of User Widgets that implement the Message Widget Functionality blueprint interface, which allows for proper implementation into the Widget Switcher on the main Display HUD UI. When customizing any of the Message Widgets, keep intact any functionality within the `Message Widget Displayed` interface event as well as any UI element(s) referenced therein. See [[Technical Reference » User Interface|Technical Reference#user-interface]] for more information on each individual UI widget.

## Sounds & Music
Any of the sound cues and background music can be customized by simply adding your own and replacing the references to the default sound and music. Here is a list of every occurrence of `Play Sound 2D`:

1. Player Names Input UI — called when the toggle widget's value is changed (separate [CC0-licensed](https://www.kenney.nl/assets/interface-sounds) On and Off sounds)
2. Puzzle Board — called within the `Check Tile & Reveal if Highlighted` custom event, playing a custom "Ding" sound for each occurrence of a correct letter guess
3. GameMode (`GM_DiscOfDestiny`):
	1. Custom event `Show Incorrect Guess` — called when player guesses a letter not present in the puzzle answer (plays a custom buzzer sound)
	2. Interface event `Event Letter Reveals Completed` — called when there are no more consonants *or* no more vowels in the current puzzle answer (plays a custom jingle for each)
	3. Custom event `Player Wins Round` — called after a player has successfully solved a puzzle and won the round (plays a custom stinger)
	4. Interface event `Event Show Incorrect Solve` — called after a player fails to solve the puzzle correctly (plays a custom sound effect)
	5. Custom event `End Game` — called at the end of all 3 rounds once the game has ended (plays a custom fanfare stinger)
	6. Custom event `Landed on Bankrupt` — called when a player spins the wheel and it lands on a Bankrupt space (plays a custom sound effect)
	7. Custom event `Landed on Lose Turn` — called when a player spins the wheeland it lands on a Lose A Turn space (plays a custom sound effect)
	8. Interface event `Event Generate & Display New Puzzle` — called at the start of each round to generate and display a new random puzzle on the Puzzle Board (plays a custom jingle)

### Wheel Pointer Click
The clicking sound effect that the Wheel Pointer makes is itself a Sound Cue that takes three "click" sound effects (custom made) and plays one at random, with a slight random modulation in pitch and volume. You can add more "click" sounds by importing them into Unreal Engine and adding them to the `SFX_WheelSpinClick` Sound Cue. To alter the modulation values, open up the Sound Cue and look for the Pitch Min/Max and Volume Min/Max variables.

## Additional Features
Currently, the Disc of Destiny game system only include regular run-of-the-mill rounds where the players take turns spinning, buying, or solving. In the future, we plan to implement Toss-Up, Speed-Up and Bonus Rounds, as well as a customizable Round schedule. We wanted to get the basics up and running first, demonstrating the core functionality like wheel spinning and puzzle board population before adding these additional features.
