1. Card: As a player, I want to see what ships I have left to place when I'm setting up the game.
2. Card: As a player, I want to fire by clicking the intended square on a grid to make firing more convenient.  
3. * Card: As a player, I want to see row and column numbers, similar to what's displayed on a physical Battleship game board.  
* Conversation: game board labeled similarly to an physical battleship game board.  
* Confirmation: To the left of the visual of the visual display for any game grid, are A-J, one letter aligned with each row. Same for columns but 1-10 instead on top.  
4. Card: As a player, I want to see side by side game boards of ship placement and fire history.  
5. * Card: As a player, I want to place my ships so that I can start the game.  
* Conversation: place a battleship, aircraft carrier, cruiser, destroyer, and submarine, placed in GSON object.  
* Confirmation:To verify, the placed ship will appear on the JSON object. The game has valid coordinates for the ship object.  
6. * Card: As a player, I want my opponent to have some intelligence so that the game is challenging.   
* Conversation:computer opponent makes strategic moves. Increases likelihood of winning. Doesn't just fire randomly. 
* Confirmation: The opponent does not fire at same location more than once. Upon a successful hit, computer will fire at an adjacent square. If an adjacent shot hits, will fire along that line until it has sunk.   
7. Card: As a player, I want the interface to not allow illegal moves so that I don't have to remember them.  
8. * Card: As I player, I want to fire at my opponents' ships so I can play the game.  
* Conversation:
1. Select an x,y coordinate on the grid to fire at.  
2. Game changes board state.  
* Confirmation:  
1. Board state for that tile has changed to reflect the shot.  
2. Coordinates of the shot has been recorded by the game.   
3. Changes the state of the board  
9. Card: As a player, I want to know if my shot hit or missed so I can strategize where to shoot next.  
10. Card: As a player I want my opponent to set up their ships in an unpredictable way to make the game have replay value.  
11. Card: As a player I want the game to remember where I've fired so I can better plan my next move.  


