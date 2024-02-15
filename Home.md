```
Author: MuhammedErkam
Branch: homework3
Commit: 7de978aecf859ad56029ac8908defc7eac96c661
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ❌ |

# Encountered errors

<details><summary><b>Homework 3 | Guessing game | Guess 1 out of 1 numbers</b></summary>


**`Status code`** 13

**`Input`**
```
echo 1 1 1 | ./guessing_game
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -3,5 +3,4 @@

 Please provide the smallest number:
 Please provide the largest number:
 I've generated a number. Try to guess it!
-Please provide the next guess:
-You've done it! You guessed the number 1 in 1 guesses!
+Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number:
Please provide the largest number:
I've generated a number. Try to guess it!
Please provide the next guess:
You've done it! You guessed the number 1 in 1 guesses!

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
