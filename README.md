# black-jack-simulator-python
Process Control System: The central game class acts as a clear process control engine, strictly defining and enforcing the operational flow of a single round: Betting → Dealing → Player Turn → Dealer Turn → *Payout.
Game rules: (e.g., Dealer must hit on Soft 17, using 6 decks, 3:2 Blackjack payout) are centralized in a rules class. 
Financial & Risk Modeling The program accurately tracks the player's Bankroll and enforces table limits (max bet of $500).
Architecture: The system is divided into 8 classes (Card, Deck, Hand, Player, Dealer, Bankroll, Rules, Game), ensuring reusability.
Required to run: Requires a standard Python environment with random and Jupyter/IPython installed.
Execution: Open the notebook and run all cells sequentially. The game will prompt you for bets and actions.
