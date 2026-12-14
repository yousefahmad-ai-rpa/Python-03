# 42 Amman Discovery Piscine — Python Module 3

Four command-line exercises on Python loops. They cover counting to a limit, generating multiplication tables, and reading input until the user enters a stop word.

## Exercises

| Exercise | Script | Behavior |
| --- | --- | --- |
| 00 — Up to 25 | [`to25.py`](module3/ex00/to25.py) | Counts from the entered integer through 25. Prints `Error` for a number above 25. |
| 01 — Multiplication Table | [`multiplication_table.py`](module3/ex01/multiplication_table.py) | Multiplies the entered integer by each number from 0 through 9. |
| 02 — I Got That | [`i_got_that.py`](module3/ex02/i_got_that.py) | Keeps asking for input until the exact text `STOP` is entered. |
| 03 — Advanced Multiplication | [`advanced_mult.py`](module3/ex03/advanced_mult.py) | Prints tables 0 through 10 using exactly two `while` loops. |

## Run the exercises

Use Python 3 and Bash. Place the `discovery_piscine` folder in your home directory, then run the commands below. Run `chmod` if your copy of the scripts needs executable permissions.

```bash
cd ~/discovery_piscine/module3
chmod +x ex00/to25.py ex01/multiplication_table.py ex02/i_got_that.py ex03/advanced_mult.py
```

### Exercise 00 — Up to 25

```bash
./ex00/to25.py
```

Example terminal session with input `20`.

```text
Enter a number less than 25
20
Inside the loop, my variable is 20
Inside the loop, my variable is 21
Inside the loop, my variable is 22
Inside the loop, my variable is 23
Inside the loop, my variable is 24
Inside the loop, my variable is 25
```

Input `25` produces one result line. Input `45` produces `Error` after the prompt.

### Exercise 01 — Multiplication Table

```bash
./ex01/multiplication_table.py
```

Example terminal session with input `8`.

```text
Enter a number
8
0 x 8 = 0
1 x 8 = 8
2 x 8 = 16
3 x 8 = 24
4 x 8 = 32
5 x 8 = 40
6 x 8 = 48
7 x 8 = 56
8 x 8 = 64
9 x 8 = 72
```

### Exercise 02 — I Got That

```bash
./ex02/i_got_that.py
```

The comparison is case-sensitive. The following session ends immediately after `STOP`.

```text
What you gotta say? : Hello
I got that! Anything else? : I like ponies
I got that! Anything else? : stop...
I got that! Anything else? : STOP
```

### Exercise 03 — Advanced Multiplication

```bash
./ex03/advanced_mult.py
```

The script prints 11 rows. Each row contains the products for multipliers 0 through 10. The outer loop chooses the table and the inner loop prints its products.

```text
Table of 0: 0 0 0 0 0 0 0 0 0 0 0
Table of 1: 0 1 2 3 4 5 6 7 8 9 10
Table of 2: 0 2 4 6 8 10 12 14 16 18 20
Table of 3: 0 3 6 9 12 15 18 21 24 27 30
Table of 4: 0 4 8 12 16 20 24 28 32 36 40
Table of 5: 0 5 10 15 20 25 30 35 40 45 50
Table of 6: 0 6 12 18 24 30 36 42 48 54 60
Table of 7: 0 7 14 21 28 35 42 49 56 63 70
Table of 8: 0 8 16 24 32 40 48 56 64 72 80
Table of 9: 0 9 18 27 36 45 54 63 72 81 90
Table of 10: 0 10 20 30 40 50 60 70 80 90 100
```

## Submission

Place each exercise script in its assigned folder under `~/discovery_piscine/module3`. Keep this README at the root of the GitHub repository with `module3` alongside it. The submission folder contains the four required scripts.
