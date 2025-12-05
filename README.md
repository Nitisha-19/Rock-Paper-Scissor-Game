# Rock-Paper-Scissor-Game
Java program for Rock Paper Scissor Game
Rock Paper Scissors Game – Java Console Application

This Java console application allows a user to play the classic Rock–Paper–Scissors game against the computer.
The computer generates a random choice, and the program determines the winner based on the standard game rules.

🎮 Features

Interactive user input

Validates choices to avoid invalid selections

Random computer move generation

Implements full Rock–Paper–Scissors game logic

Displays results clearly (win, lose, or tie)

📝 Game Rules

Rock (0) beats Scissors (2)

Paper (1) beats Rock (0)

Scissors (2) beat Paper (1)

Same choices → Tie

🧠 How It Works

The user selects:

0 = Rock
1 = Paper
2 = Scissors


Input is validated — if outside the range 0–2, the program stops.

The computer randomly picks one of the three choices using:

new Random().nextInt(3);


The program compares both choices and prints:

Tie

User wins

Computer wins

📂 Code Structure
Day4/
 └── RockPaperSissorsGame.java


The code handles:

User input via Scanner

Input validation

Random number generation

Game logic (win/lose/tie conditions)

Closing of system resources

▶️ Running the Program
Prerequisites

Java Development Kit (JDK) 8 or above

Steps

Open terminal/command prompt

Navigate to the folder containing RockPaperSissorsGame.java

Compile the program:

javac RockPaperSissorsGame.java


Run it:

java RockPaperSissorsGame

📝 Example Output
Welcome to ROCK PAPER SCISSOR Game!!!
Enter your choice
0: Rock, 1: Paper, 2: Scissors
0
2
You WIN!! Congratulations

💡 Possible Enhancements

Add loop to play multiple rounds

Add score tracking for user and computer

Improve UI with icons (🪨 📄 ✂️)

Validate non-integer inputs

Provide user-friendly explanation of choices
