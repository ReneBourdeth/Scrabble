# Scrabble

A C program that scores one word per player (2 to 4 players) and prints the winner or any ties.

## How it works

Each letter has a point value, and the score of a word is the sum of its letters. Upper and lower case count the same, and other characters are ignored.

![Letter values](https://user-images.githubusercontent.com/100564040/176275920-0a0af11a-f056-4f46-97d2-89947af384c7.png)

## Build and run

Needs the [CS50 library](https://github.com/cs50/libcs50).

```
clang scrabble.c -o scrabble -lcs50
./scrabble
```

## Credits

Based on the [Scrabble lab](https://cs50.harvard.edu/x/2022/labs/2/) from Harvard's CS50x 2022.
