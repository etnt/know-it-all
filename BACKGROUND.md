# Know-It-All - a web trivia game

Implement the turn-based loop as a simple state machine:
1. Setup Phase: User adds 2–6 players and sets the winning score. Clicking Start Game populates state.players, hides #setup-screen, and shows #game-screen.
2. Topic Selection: Display the active player's name and render buttons for each topic in QUESTIONS. (Tip: Disable a topic button if all its questions have been used).
3. Question Phase: Pick a random, unasked question from the chosen topic. Render the question text and 4 answer buttons.
4. Resolution & Turn Passing:
	• Correct Answer: Add +1 point to state.players[state.currentPlayerIndex]. Check if score >= state.targetScore. If yes, switch to #winner-screen. If no, advance currentPlayerIndex (using (currentPlayerIndex + 1) % players.length) and return to Topic Selection.
	• Wrong Answer: Highlight the correct answer briefly (using setTimeout for ~1.5 seconds so players learn the answer), then advance to the next player without awarding points.

4. Polish & Extra Features (Optional)

Once the core loop works, consider adding:
• Open Trivia DB API Fallback: Fetch free, live trivia questions via fetch('https://opentdb.com') if you don't want to write hundreds of questions yourself, keeping your hardcoded list as an offline backup.
• localStorage Persistence: Save state to localStorage after every turn so an accidental browser refresh doesn't wipe out a close game.
• Pass-and-Play Confirmation: Add a quick "Pass the device to [Next Player]" modal between turns if players are sharing one screen.
