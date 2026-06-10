# Wordle Java

A Java implementation of the popular word-guessing **Wordle**, built with a Swing GUI.

> Course: **CISC 230 - Object Oriented Design & Programming (Java)**
> University of St. Thomas

![Wordle GUI](wordle.png)

---

## About

The player has **6 attempts** to guess a secret 5-letter word. After each guess, the tiles change color to indicate how close the guess was:

- 🟩 **Green** - correct letter, correct position
- 🟨 **Yellow** - correct letter, wrong position
- ⬛️ **Gray** - letter not in the word

--- 


## Project Structure

```
parent_wordle/
├── wordle/
│   ├── WordleApp.java        # Entry point — launches the game
│   ├── WordleGame.java       # Core game logic (guessing, feedback, win/loss)
│   ├── WordleGUI.java        # Swing GUI — grid, keypad, input handling
│   ├── WordleGUIOrig.java    # Original GUI version
│   ├── KeyPad.java           # On-screen keyboard component
│   ├── KeyPadClient.java     # Interface for keypad callbacks
│   └── Squares.java          # Grid panel component
├── FiveLetterWords.txt       # Dictionary of valid 5-letter words
└── testCrane.txt             # Word pool for target word selection
```

---

## How to Run

### Prerequisites
- Java JDK 17+ (tested with OpenJDK 25)

### Compile
```bash
cd wordle
javac *.java
cd ..
```

### Run
```bash 
java wordle.WordleApp
```

---

## Features

- 6x5 interactive letter grid
- Color-coded feedback after each guess
- On-screen keyboard (click or type)
- Win/loss popup dialogs
- Random target word selected from word list

--- 

## Classes Overview

| Class | Description |
|-------|-------------|
| `WordleApp` | Main entry point, loads word list and launches GUI |
| `WordleGame` | Game logic: random word selection, guess processing, feedback generation |
| `WordleGUI` | Full Swing interface with grid, keypad, and input handling |
| `KeyPad` | On-screen QWERTY keyboard panel |
| `KeyPadClient` | Interface that allows `KeyPad` to communicate with the GUI |
| `Squares` | Panel component for the letter grid |
