DANK CHESS

Dank chess is a console-based chess game written in the C-programming language. The game offers the standard chess experience through the use of console commands.
The game supports 2 player mode or a player vs AI mode where you can test your skills against the Dank Zero engine.
You can save or load the game at any time, undo or redo moves. The game’s progression is recorded all the time.

Features
•  The progression of the game is continuously recorded. Thus, allowing the ability to undo and redo.
•  Detects checkmates, stalemates and draws by insufficient material.
•  Detects checks and displays a message accordingly.
•  Supports promotion from pawn to any correct type of piece.
•  Supports castling move.
•  Supports saving and loading the game at any time.
•  The game includes its own chess engine (Dank Zero)











Overview of design

In Dank Chess, the design mainly utilizes ASCII characters to represent the chess pieces according to the following table:
p	Pawn	q	Queen	n	Knight
b	Bishop	k	King	r	Rook
Upper-case letters indicate black pieces while lower-case ones indicate white pieces.
 
‘-’ Refers to black squares while empty squares refer to white squares.
The pieces already taken throughout the game are displayed on the right of the board.
Column and row indexes are clearly displayed throughout the entire game.











Data structures used
The game uses a structure, with the name chess that has the following members:
⦁	The game board which is a 2D char array. (char)
⦁	Taken pieces array. (char)
⦁	Player’s turn. (1 for white, -1 for black)
⦁	White and black king’s states. (integer)
⦁	Castling flags which indicate if a castling move is valid. (1 for valid, 0 for invalid)
The game stores multiple structures in an array to allow undo and redo by keeping a counter of number of turns played in a counter.


AI data structures:
The Dank Zero engine uses the following data structures:
⦁	The main structure of the game mentioned above.
⦁	A 2D array of all possible valid moves. (char)
⦁	Alpha, Beta and Score evaluation for positions. (integers)









Important functions and modules.

Main game loop: 
⦁	Takes an input from the user or activates Dank Zero if multiplayer is activated.
⦁	Validates the input using check functions.
⦁	Changes the board.
⦁	Checks if there’s a check on any of the kings.
⦁	Checks for checkmate/stalemate
⦁	Checks for draw by insufficient material
⦁	Changes turn and loops.


Legal moves:
⦁	Position check: Checks if the input is in the board boundaries.
⦁	Piece check: Checks if the origin location has a piece that belongs to the current player.
⦁	Go to check: Checks if the destination is empty or has a piece that belongs to the opponent.
⦁	Checks if the move of the current piece is valid according to its type.
⦁	Checks if the move results in endangering the player’s king.
⦁	Returns 1 only if all the above checks are valid.


Game ending:
⦁	Checks for insufficient material.
⦁	Checks for checkmate/stalemate

Dank Zero:
⦁	Operates at depth of 4
⦁	Evaluates all positions at the depth 4.
⦁	Performs alpha & beta pruning to cutoff required evaluations
⦁	Compares the scores of each tree branch(position)
⦁	Returns the most profitable move to each simulated player
⦁	Picks the branch most suitable to the AI.

Position Evaluation:
⦁	Loops through all the board
⦁	Assigns values to all pieces
⦁	Assigns values to positions of pieces
⦁	Adds up the board values and returns the position score.


USER MANUAL
TABLE OF CONTENTS

⦁	Start menu.
⦁	Program modes:
⦁	 Human – Human.
⦁	 Human – machine.

⦁	Interacting with the UI:
⦁	 Entering moves.
⦁	 Save and load.
⦁	 Undo and Redo.
⦁	 Exiting the game.












⦁	Start menu:

. When running the program there are screen containing
	The name of the program (DANK CHESS).
	Three options to choose from:

⦁	Click 1 and ENTER to start a new HUMAN – HUMAN game.
⦁	Click 2 and ENTER to load a previously saved game.
⦁	Click 3 and ENTER to start a new HUMAN – COMPUTER game.
Entering any other input will result in the user being re-prompted for a valid input.
	. When choosing 2 the user should choose one of four save files
If chosen file doesn’t exist the program will display an error massage and re-prompt the user for input.
⦁	Program modes:
. The program supports 2 modes (HUMAN – HUMAN / HUMAN – COMPUTER).
. In both modes the user is required to enter legal moves for either side
	In COMPUTER user always plays with black.

⦁	Interacting with the UI:
. 3.1: Entering moves:
As each square is indexed by a character and a number shown at all times on each side of the board.
The user should specify his next move by entering the index of the piece he wishes to move, followed by the index of the square he wishes to move it to.
In case of promotion user must indicate the desired piece by adding a character referring to it.
Players should continue to enter moves until checkmate or stalemate.
All characters should be entered in caps.

		For example: E2E4, E2E1Q.
	. 3.2: Save:
To save the game at any point enter 3 and should one of four available files to save the game.
Choosing an already used file will overwrite previously saved game.
	
. 3.3: Undo and Redo:
	To undo a move enter 1.
	To redo a move enter 2.
	If there’s no move to undo or redo the program will produce an error massage.
	Any game can be undone until first move.
. 3.4: Exiting:
	To exit the game at any point user should enter 4.





PSEUDOCODE / FLOWCHART
FOR MAIN FUNCTIONS

Main function:
Start 
	Initialize new chess structure.
	Initialize turn to 1.
	Get input (starting)
	
If starting = 1
		Start new game.
		Print game board.
	Else if starting = 2
		Load previous game.
		Print game board.
	Else if starting = 3
		Start new game.
		Print game board.
		Initialize AI.
	Set undos to 0.
	Set checkmate to 0.
	
	While (no checkmate)
		If (AI enabled)
			Get dank engine move.
		Else
			Get input (move).
			If (move = 1) undo.
			Else if (move = 2) redo.
			Else if (move = 3) save.
Else if (move = 4) exit.
Else
	Check for a piece
	If there’s no piece:
 print “Invalid”.
Re-prompt for input.
	Check move
	If move is invalid:
print “Invalid”.
Re-prompt for input.
				Else:
					Play move.
				
				If there’s a check:
					If checkmate:
						If (turn = 1): print “congratulations white”.
						If (turn = 2): print “congratulations black”.
						Break loop.
					If no checkmate:
						If (turn = 1): print “black is in check”.
						If (turn = 2): print “white is in check”.
				If there’s no legal moves:
					Print “stalemate”.
					Break loop.
				If insufficient material:
					Print “draw by insufficient material”.
					Break loop.
Print board.
End.

 