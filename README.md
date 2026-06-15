# Quiz Game

A Python CLI quiz app built with OOP across multiple modules. Asks true/false 
questions, tracks your score, and gives instant feedback after each answer.

## Features
- 12 true/false questions loaded from a separate data module
- Instant feedback after every answer
- Running score displayed after each question
- Final score summary at the end

## Tech Stack
- Python 3.13

## How to Run
1. Clone the repo
```bash
   git clone git@github.com:aish-builds/project-05-quiz-game.git
```
2. Navigate into the folder
```bash
   cd project-05-quiz-game
```
3. Run the program
```bash
   python main.py
```

## Project Structure

─ main.py            # Entry point — builds question bank and runs the quiz
─ question_model.py  # Question class — models a single question
─ quiz_brain.py      # QuizBrain class — handles quiz logic and scoring
─ data.py            # Question data — list of questions and answers

## What I Learned
- Splitting a project across multiple files and importing between them
- How classes from different modules interact with each other
- Using a class purely as a data model (Question) vs a class that handles logic (QuizBrain)
- Case-insensitive input comparison with .lower()
- Controlling a while loop using a method return value

## Author
Aishwarya Kumaran — [GitHub](https://github.com/aish-builds)
