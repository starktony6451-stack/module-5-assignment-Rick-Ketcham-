# module-5-assignment-Rick-Ketcham-
Module 5 - Exercise 1/
│
├── Module 5 - Exercise 1 Plan - Rick Ketcham
├── Module 5 - Exercise 1 Flowcharting - Rick Ketcham
└── README.md
   +---------------------------+
   |           START           |
   +-------------+-------------+
                 |
                 v
   +---------------------------+
   | score = 0                |
   | questionNumber = 1       |
   +-------------+-------------+
                 |
                 v
   +---------------------------+
   | displayIntro()           |
   | (rules, how to answer)   |
   +-------------+-------------+
                 |
                 v
        +---------------------------+
        | questionNumber <= 5 ?     |
        +-------------+-------------+
                      |YES
                      |
                      v
        +---------------------------+
        | isCorrect = askQuestion() |
        +-------------+-------------+
                      |
                      v
        +---------------------------+
        | updateScore(isCorrect)    |
        +-------------+-------------+
                      |
                      v
   +---------------------------+
   | questionNumber =          |
   |     questionNumber + 1    |
   +-------------+-------------+
                 |
                 +------------------+
                 |                  |
                 |   loop back      |
                 +------------------+
                 |
                 NO
                 v
   +---------------------------+
   | displayFinalScore(score) |
   +-------------+-------------+
                 |
                 v
   +---------------------------+
   |            END            |
   +---------------------------+
