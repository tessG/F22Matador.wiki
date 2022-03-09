### StartGame:
The system checks to see if there is any game data saved from previous session. If there is game data, the user is given the option to continue game(See use case TakeTurn) or start new one (see use case RegisterPlayers). If there is no game data, the user is asked to start a new one (see use case RegisterPlayers)

### RegisterPlayers
The user is asked to provide the name of a Player. The system uses the input to create a new Player. An Account is created associated with the Player. The game makes a random listing of the players to determine which player will start (see TakeTurn)

### TakeTurn:
The system shows the name of the Player whose turn it is, along with a message to either throw the dice or quit the game (see use case QuitGame). If the Player accepts to throw the Dice, the system generates two random numbers each between 1 and 6.  The sum value determines which Field is activated(see use case LandOnField).

### LandOnField:
The system checks if the Start Field has been passed (see LandOnOrPassStartField). Then updates the players position to the index number of the Field, and displays the message associated with the field. (See LandOnField[Type]) 

### LandOnProperty
The system checks if the Field is owned by another Player. If the Property is not owned, the system will check the Players account for sufficient funds and display an option to buy. If the player choose to buy the negative value will be withdrawn from the Player’s account and a deed will be added to the account. If the funds are not sufficient the option will not be displayed. If the Player choses to buy (see use case DoTransaction). Otherwise the game continues (see TakeTurn).
Alternate course:
The property is owned by the Player: the system will check if there is an option to build and if there is sufficient funds on the Player’s account. If both is the case, the system will display the option to buy.  
The property is owned by another Player: The system displays the owner and the amount to pay, and withdraws the amount (see use case DoTransaction).

### LandOnConsequence
If the field invokes a withdrawal (Player must pay) or a deposit (the Player will receive) the system will inform the user and display an option to continue the game. The system will withdraw or deposit the amount (see use case DoTransaction). 
Alternatively, if the field invokes a choice, the options are displayed and the Player must choose.(see SpecialConsequence)

### LandOnTax
System asks player to pay a fixed amount. Player accepts and the system withdraws the amount from the users BankAccount.
Player rejects, and the system shows a dialog informing the Player that instead, 10 % of his assets(cash, value of buildings and properties included) will be withdrawn from his BankAccount. 


### DoTransaction
The system adds the amount to the Player's account and displays the new balance. The system checks if the balance is a negative number. If it is, the message informs that the Player has lost and cannot continue the game. Otherwise, the system displays option to continue (see TakeTurn).

### QuitGame  
If the Player quits, the system displays option to 1) quit and save game, 2) quit and start new game (see RegisterPlayers) or to 3) remove current Player from game and continue.(see use case TakeTurn). If the Player chooses to quit and save, the system saves the game data and the program ends.

### SpecialConsequence