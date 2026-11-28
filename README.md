# 🎮 Number Quest — Number Guessing Game in C

\<p align="center">
&#x20; \<img src="[https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=32&pause=1000&color=00D9FF&center=true&vCenter=true&width=600&lines=NUMBER+QUEST;Think.+Guess.+Conquer.;Can+You+Find+The+Secret+Number%3F](https://readme-typing-svg.demolab.com?font=Orbitron\&weight=700\&size=32\&pause=1000\&color=00D9FF\&center=true\&vCenter=true\&width=600\&lines=NUMBER+QUEST;Think.+Guess.+Conquer.;Can+You+Find+The+Secret+Number%3F)" alt="Number Quest Animated Title"/>
\</p>

\<p align="center">
&#x20; A simple yet exciting number guessing game developed using the C programming language.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge\&logo=c\&logoColor=white)"/>
&#x20; \<img src="[https://img.shields.io/badge/Subject-FOCP-7B2CBF?style=for-the-badge](https://img.shields.io/badge/Subject-FOCP-7B2CBF?style=for-the-badge)"/>
&#x20; \<img src="[https://img.shields.io/badge/Project-Number%20Quest-00BFA6?style=for-the-badge](https://img.shields.io/badge/Project-Number%20Quest-00BFA6?style=for-the-badge)"/>
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-success?style=for-the-badge](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)"/>
\</p>

---

## 🕹️ About The Project

**Number Quest** is a console-based number guessing game developed as part of the **Fundamentals of C Programming (FOCP)** course.

The game challenges players to discover a randomly generated secret number within a limited number of attempts.

Players can choose between three difficulty levels, each offering a different number range and attempt limit.

With every guess, the game provides helpful hints indicating whether the entered number is too high or too low.

**The objective is simple: Guess the secret number before running out of attempts!**

## ⚡ Game Modes

Choose your challenge:

| Difficulty | Number Range | Maximum Attempts |
| :--------: | :----------: | :--------------: |
|   🟢 Easy  |    1 – 100   |        10        |
|  🟡 Medium |    1 – 200   |         7        |
|   🔴 Hard  |    1 – 300   |         5        |

## ✨ Key Features

- 🎲 **Random Number Generation** – A different secret number is generated for every game.
- 🎯 **Three Difficulty Levels** – Easy, Medium and Hard modes.
- 💡 **Smart Hints** – Get feedback through "Too High!" and "Too Low!" messages.
- ⏳ **Limited Attempts** – Complete the challenge before your attempts run out.
- 📊 **Attempt Tracking** – Displays the number of remaining attempts.
- 🏆 **Winning Message** – Shows how many attempts were required to guess correctly.
- ❌ **Game Over Detection** – Reveals the correct number when all attempts are exhausted.
- ⚠️ **Mode Validation** – Detects invalid difficulty selections.

## 🎮 How The Game Works

1. Launch Number Quest.
2. Select a difficulty level.
3. The computer generates a random secret number.
4. Enter your guess within the specified range.
5. Receive a hint:
   - Too Low! – Try a higher number.
   - Too High! – Try a lower number.
6. Continue guessing until you find the correct number or exhaust your attempts.
7. Win the game or discover the secret number after Game Over.

## 🧠 Game Logic & Flow

```mermaid
flowchart TD
    A([Start Game]) --> B[Select Difficulty]
    B --> C{Valid Mode?}
    C -->|No| D[Display Invalid Mode]
    D --> Z([End])
    C -->|Yes| E[Generate Random Number]
    E --> F[Enter Guess]
    F --> G[Compare Guess]
    G -->|Correct| H[Display Congratulations]
    G -->|Too Low| I[Display Too Low]
    G -->|Too High| J[Display Too High]
    I --> K{Attempts Remaining?}
    J --> K
    K -->|Yes| F
    K -->|No| L[Display Game Over]
    L --> M[Reveal Secret Number]
    H --> Z
    M --> Z
```

## 🛠️ Technologies Used

| Technology           | Purpose                                          |
| -------------------- | ------------------------------------------------ |
| C Programming        | Core game development                            |
| GCC Compiler         | Compiling the source code                        |
| Visual Studio Code   | Writing and editing code                         |
| Standard C Libraries | Input, output, random number generation and time |

## 💻 C Programming Concepts Applied

This project demonstrates the practical application of fundamental C programming concepts:

- **Variables and Data Types** – Storing guesses, attempts and game settings.
- **Conditional Statements** – Comparing guesses with the secret number.
- **Switch Statement** – Selecting the game difficulty.
- **While Loop** – Repeating the guessing process.
- **Functions from Standard Libraries** – Using `rand()`, `srand()` and `time()`.
- **User Input and Output** – Using `scanf()` and `printf()`.
- **Operators and Expressions** – Performing comparisons and calculating remaining attempts.

##

## 📁 Project Structure

```text
Project_Number_Quest/
│
├── SourceCode.c
├── SourceCode.exe
│
├── Doc/
│
├── Screenshot/
│
└── README.md
```

## 👥 Project Team

Developed collaboratively as an academic project for **Fundamentals of C Programming (FOCP)**.

| Team Member           | Roll Number |
| --------------------- | ----------- |
| **Shrujal Panat**     | 26CSU300    |
| **Priyanshu Sheoran** | 26CSU221    |
| **Ansh Yadav**        | 26CSU282    |

## 🎯 Learning Outcomes

Through this project, we gained practical experience in:

- Understanding random number generation in C.
- Implementing conditional logic and loops.
- Working with switch-case statements.
- Managing user input and output.
- Developing game logic using basic programming concepts.
- Improving logical thinking and problem-solving abilities.
- Collaborating on a programming project.

## 🔮 Future Enhancements

Some possible improvements for future versions include:

- 🔄 Play Again functionality.
- 🏅 Scoreboard and high-score tracking.
- 👤 Player name registration.
- 📈 Performance statistics.
- 🎨 Improved terminal interface and animations.

## 🏁 Conclusion

**Number Quest** demonstrates how fundamental C programming concepts can be combined to create an interactive and entertaining application.

Through this project, we applied our theoretical knowledge of C programming to a practical problem while strengthening our understanding of programming logic, decision-making and problem-solving.

---

\<p align="center">
&#x20; \<b>🎮 THINK SMART. GUESS RIGHT. WIN THE QUEST! 🎮\</b>
\</p>

\<p align="center">
&#x20; Made with ❤️ and C by the Number Quest Team.
\</p>

