
## 1. Game Selection & Scope (Sprint 0)

> Planning is going to be an iterative process through the sprints so you don't have to have all the details now. Focus on big overview concepts. You will be updating the SOW as we plan.
> You have a lot of freedom to choose a game. There are a couple caveats.  

> - It must run in the console. The lab nodes won't be able to handle extensive graphics.
> - It has to be self-contained. You can use a internet-connector to download you code, but because the architecture must run 5 nodes you won't be able to run 
> - You are encouraged to use python, but I'm not going to make it a strict requirement. The instructor and TA's ability to help with C or Rust, etc will be diminished in other languages.

### 1.1 Game Overview
- **Chosen Game:** Tic-Tac-Toe
- **Player Capacity:** 2 Players (Simulated via 2 CML Client nodes)
- **Game Summary:** Two players take turns to mark squares on a grid till a play gets 3 in a row or the grid is filled without a winner.

### 1.2 Core Game Rules & Win/Draw Conditions
- **Turn Mechanics:** Player 1 marks a square, then player 2 marks a square, and so on till someone wins or there is a tie.
- **Victory Condition:** A play gets 3 marks in a row (horizontal, vertical, or diagonal)
- **Draw/Tie Condition:** when all squares are filled and there is no valid winner.
