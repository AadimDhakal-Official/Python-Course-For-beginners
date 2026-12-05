# Python Practice Problems: Basics to OOP

70 real-life problems across 6 levels. Each one has:

- **Task**: what to build
- **Example**: sample input and output so you know what "correct" looks like
- **Concepts**: what you will practice
- **Think about**: edge cases and questions to push your thinking
- **Challenge**: an optional extension

> **How to use this file:** Go in order. Write a 3 to 5 line plan in plain English before you code. When it works, try to break it with bad input, then clean it up.

## Contents

1. [Level 1: Variables, Input, Math, Strings](https://claude.ai/chat/dcb0890c-1596-4c59-b701-c55abfbf3751#level-1-variables-input-math-strings) (Q1 to Q10)
2. [Level 2: Conditions and Loops](https://claude.ai/chat/dcb0890c-1596-4c59-b701-c55abfbf3751#level-2-conditions-and-loops) (Q11 to Q20)
3. [Level 3: Lists, Tuples, Sets, Dictionaries](https://claude.ai/chat/dcb0890c-1596-4c59-b701-c55abfbf3751#level-3-lists-tuples-sets-dictionaries) (Q21 to Q30)
4. [Level 4: Functions and Recursion](https://claude.ai/chat/dcb0890c-1596-4c59-b701-c55abfbf3751#level-4-functions-and-recursion) (Q31 to Q40)
5. [Level 5: Files, Errors, Modules](https://claude.ai/chat/dcb0890c-1596-4c59-b701-c55abfbf3751#level-5-files-errors-modules) (Q41 to Q50)
6. [Level 6: Object-Oriented Programming](https://claude.ai/chat/dcb0890c-1596-4c59-b701-c55abfbf3751#level-6-object-oriented-programming) (Q51 to Q70)
7. [Progress Tracker](https://claude.ai/chat/dcb0890c-1596-4c59-b701-c55abfbf3751#progress-tracker)

---

# Level 1: Variables, Input, Math, Strings

### Q1. Tip and Split Calculator

**Task:** Ask for a bill amount, a tip percentage, and the number of people. Print how much each person pays.

**Example:**

```
Bill: 2500
Tip %: 10
People: 4
Each person pays: 687.50
```

**Concepts:** `input()`, type conversion (`float`, `int`), arithmetic, `round()`, f-strings.  
**Think about:** What if people is 0? What if the user types "abc"? (You will handle errors properly in Level 5, but at least think about it now.)  
**Challenge:** Let the user choose to split unevenly (e.g. one person pays double).

---

### Q2. Unit Converter

**Task:** Build a converter for temperature (C/F/K), distance (km/miles), and weight (kg/lb). The user types things like `100 C to F`.

**Example:**

```
Enter: 100 C to F
Result: 212.0 F
```

**Concepts:** string `.split()`, `.upper()`, `if/elif`, formulas.  
**Think about:** How do you parse one line into three pieces? What if the user types lowercase?  
**Challenge:** Add more units without adding a new `if` for every pair. Hint: convert everything to one base unit first.

---

### Q3. EMI / Loan Calculator

**Task:** Given principal `P`, yearly interest rate `r`, and number of months `n`, calculate the monthly EMI.

Formula: `EMI = P * R * (1+R)^n / ((1+R)^n - 1)` where `R = r / 12 / 100`.

**Example:**

```
Principal: 500000
Rate: 12
Months: 24
EMI: 23537.35
Total paid: 564896.40
Total interest: 64896.40
```

**Concepts:** operator precedence, `**`, formatting numbers with `:,.2f`.  
**Think about:** Why do banks use this formula and not simple interest? What happens when the rate is 0?  
**Challenge:** Print the first 3 months showing how much of each payment is interest and how much is principal.

---

### Q4. Username Generator

**Task:** From a full name and birth year, create a username: first name + `.` + last name + last 2 digits of the year, all lowercase.

**Example:**

```
Name: Ram Bahadur Thapa
Birth year: 1998
Username: ram.thapa98
```

**Concepts:** `.split()`, indexing (`[0]`, `[-1]`), slicing (`[-2:]`), `.lower()`, `.strip()`.  
**Think about:** What if the name has only one word? What if the user adds extra spaces?  
**Challenge:** Generate 3 variants (`ram.thapa98`, `rthapa98`, `ram_t98`).

---

### Q5. Password Strength Checker

**Task:** Check a password for: length of at least 8, an uppercase letter, a lowercase letter, a digit, and a symbol. Print "Weak" (0 to 2 rules met), "Medium" (3 to 4), or "Strong" (all 5), and list what is missing.

**Example:**

```
Password: hello123
Strength: Medium
Missing: uppercase letter, symbol
```

**Concepts:** `.isupper()`, `.islower()`, `.isdigit()`, loops over strings, counters.  
**Think about:** How do you check "contains at least one" without a long chain of conditions? (Look at `any()`.)  
**Challenge:** Reject common passwords like `password123` from a small list.

---

### Q6. Smart Palindrome Checker

**Task:** Check whether a sentence is a palindrome while ignoring spaces, punctuation, and capitalization.

**Example:**

```
"A man, a plan, a canal: Panama"  -> Palindrome
"Hello, World"                    -> Not a palindrome
```

**Concepts:** string cleaning, `.isalnum()`, slicing with `[::-1]`.  
**Think about:** Does an empty string count? What about a single character?  
**Challenge:** Write it again using two pointers (start and end moving inward) without reversing the string.

---

### Q7. Seconds to Readable Time

**Task:** Convert total seconds into days, hours, minutes, and seconds. Skip units that are zero.

**Example:**

```
98765    -> 1 day, 3 hours, 26 minutes, 5 seconds
3600     -> 1 hour
61       -> 1 minute, 1 second
```

**Concepts:** `//` and `%`, building a list of strings, `", ".join()`.  
**Think about:** Singular vs plural ("1 hour" vs "2 hours"). What does the output look like for 0 seconds?  
**Challenge:** Add weeks and years.

---

### Q8. Caesar Cipher

**Task:** Encrypt and decrypt a message by shifting letters by a key. Keep spaces, digits, and punctuation unchanged, and preserve capital letters.

**Example:**

```
Message: Hello, World!   Shift: 3
Encrypted: Khoor, Zruog!
```

**Concepts:** `ord()`, `chr()`, modulo `% 26`, `isalpha()`.  
**Think about:** What happens when `z` shifts by 3? What about negative shifts (decryption)?  
**Challenge:** Crack a message you did not encrypt by trying all 26 shifts and picking the most "English-looking" one.

---

### Q9. Text Statistics

**Task:** For a paragraph, report: character count, word count, sentence count, longest word, and the most common letter.

**Example:**

```
Words: 24
Sentences: 2
Longest word: "programming"
Most common letter: 'e' (7 times)
```

**Concepts:** `.split()`, `.count()`, `max()` with `key=`, loops.  
**Think about:** Does punctuation attach to words ("end." vs "end")? How will you count sentences?  
**Challenge:** Calculate the average word length and estimated reading time (200 words per minute).

---

### Q10. Mini Project: ATM Receipt Formatter

**Task:** Take a customer name, account balance, and withdrawal amount. If the balance is enough, print a neat receipt with date, time, amount, and new balance. Otherwise print an error.

**Example:**

```
========================
      MY BANK ATM
========================
Name     : Sita Sharma
Withdrawn: Rs. 5,000.00
Balance  : Rs. 15,000.00
Date     : 2026-12-05 14:30
========================
```

**Concepts:** f-string alignment (`:<10`, `:>10`), `datetime`, `if/else`.  
**Challenge:** Withdrawals must be multiples of 100.

---

# Level 2: Conditions and Loops

### Q11. Leap Year and Date Validator

**Task:** Write code that validates a date given as `DD/MM/YYYY`. Do not use the `datetime` module.

**Example:**

```
29/02/2100 -> Invalid (2100 is not a leap year)
29/02/2024 -> Valid
31/04/2025 -> Invalid
```

**Concepts:** nested conditions, leap year rules (divisible by 4, except by 100, unless by 400), lists of month lengths.  
**Think about:** Month 13? Day 0? Negative year?  
**Challenge:** Calculate how many days are between two valid dates.

---

### Q12. Electricity Bill with Slabs

**Task:** Calculate a bill where the price per unit changes with usage.

|Units|Rate per unit|
|---|---|
|First 20|Rs. 4|
|Next 30|Rs. 6.5|
|Next 50|Rs. 8|
|Above 100|Rs. 10|

**Example:** 120 units = (20x4) + (30x6.5) + (50x8) + (20x10) = Rs. 875  
**Concepts:** `min()`, `max()`, step-by-step subtraction, or a loop over slabs.  
**Think about:** Avoid writing four separate copy-pasted blocks. Can you store slabs in a list and loop?  
**Challenge:** Add a minimum monthly charge and 13% tax.

---

### Q13. Number Guessing Game

**Task:** The computer picks a number from 1 to 100. The player has 7 attempts and gets "too high" or "too low" hints. Show a score at the end based on attempts used.

**Concepts:** `random.randint()`, `while` loop, `break`, counters.  
**Think about:** What is the best strategy to always win within 7 guesses? (This is binary search.)  
**Challenge:** Reverse it: you think of a number and the computer guesses.

---

### Q14. Configurable FizzBuzz

**Task:** For numbers 1 to N, print the word for each rule that applies, or the number if none apply.

**Example:** rules `{3: "Fizz", 5: "Buzz", 7: "Bazz"}`

```
15  -> FizzBuzz
21  -> FizzBazz
105 -> FizzBuzzBazz
```

**Concepts:** dictionaries, looping over `.items()`, building strings.  
**Think about:** Why is hard-coding `if i % 15 == 0` a bad design?  
**Challenge:** Load the rules from user input.

---

### Q15. Prime Numbers in a Range

**Task:** Print all primes between A and B.

**Example:** A=10, B=30 -> `11 13 17 19 23 29`  
**Concepts:** nested loops, `break`, `for...else`, square root optimization.  
**Think about:** Why do you only need to test divisors up to `sqrt(n)`? Is 1 prime?  
**Challenge:** Implement the Sieve of Eratosthenes and compare the speed for range 1 to 1,000,000.

---

### Q16. Armstrong Numbers and Digital Root

**Task:** (a) Check if a number is an Armstrong number (153 = 1^3 + 5^3 + 3^3). (b) Find the digital root (keep summing digits until one digit remains: 9875 -> 29 -> 11 -> 2).

**Concepts:** `while n > 0`, `% 10`, `// 10`, `len(str(n))`.  
**Think about:** Can you do this without converting to a string? Is there a math shortcut for digital root?  
**Challenge:** Print all Armstrong numbers up to 100,000.

---

### Q17. Pattern Printing

**Task:** Print these three patterns for a given size N.

```
Diamond (N=3)   Hollow square (N=4)   Pascal's triangle (N=4)
  *               ****                      1
 ***              *  *                     1 1
*****             *  *                    1 2 1
 ***              ****                   1 3 3 1
  *
```

**Concepts:** nested loops, string multiplication (`" " * n`), centering.  
**Think about:** Find the relationship between row number, spaces, and stars before writing code.  
**Challenge:** Print a number pyramid and a spiral.

---

### Q18. Multiplication Table Quiz

**Task:** Ask 10 random multiplication questions (tables 2 to 12). Track correct answers and time taken, then show which tables the user got wrong most.

**Concepts:** `random`, `time`, dictionaries for tracking mistakes.  
**Think about:** How do you make sure the same question does not repeat?  
**Challenge:** Make it adaptive: ask more questions from tables the user struggles with.

---

### Q19. Collatz Sequence

**Task:** Start with n. If even, divide by 2. If odd, do 3n+1. Repeat until you reach 1. Count the steps. Find which starting number under 1000 gives the longest chain.

**Example:** 6 -> 3 -> 10 -> 5 -> 16 -> 8 -> 4 -> 2 -> 1 (8 steps)  
**Concepts:** `while` loop, tracking a maximum, a classic unsolved math problem.  
**Think about:** Can you remember (cache) lengths of numbers you already computed to speed up?  
**Challenge:** Do it for numbers under 1,000,000.

---

### Q20. Mini Project: ATM Simulator

**Task:** Build a menu-driven ATM:

1. PIN entry (3 tries, then the card is locked)
2. Menu: Check balance, Deposit, Withdraw, Exit
3. Withdrawal limit of Rs. 20,000 per transaction, and no overdraft
4. Loop until the user chooses Exit

**Concepts:** `while True`, menu loops, `break`/`continue`, flag variables.  
**Think about:** Where should you store the PIN and balance? How do you avoid one giant block of code?  
**Challenge:** Add a mini statement showing the last 5 transactions.

---

# Level 3: Lists, Tuples, Sets, Dictionaries

### Q21. Grade Book

**Task:** Store student names and marks in a dictionary. Show the class average, the top scorer, and students who failed (marks below 40).

**Example:**

```python
marks = {"Asha": 78, "Bikash": 35, "Chandra": 92, "Dipa": 40}
```

**Concepts:** dictionary iteration, `sum()`, `max(d, key=d.get)`, list comprehensions.  
**Think about:** What if two students tie for top? What if the dictionary is empty?  
**Challenge:** Assign letter grades (A/B/C/F) and print a count for each.

---

### Q22. Shopping Cart

**Task:** Build a cart supporting add, remove, update quantity, and total. Apply "10% off above Rs. 5000".

**Example:**

```python
cart = {"Rice": {"price": 1800, "qty": 2}, "Oil": {"price": 450, "qty": 3}}
```

**Concepts:** nested dictionaries, `.get()`, `del`, `.pop()`.  
**Think about:** What if the user removes an item that does not exist? What if quantity becomes 0?  
**Challenge:** Print the cart as an aligned table.

---

### Q23. Find Duplicates

**Task:** Given a list of emails, print each duplicated email and how many times it appears.

**Example:** `["a@x.com", "b@x.com", "a@x.com", "a@x.com"]` -> `a@x.com: 3`  
**Concepts:** counting with dictionaries, `collections.Counter`, sets.  
**Think about:** Should `A@x.com` and `a@x.com` count as the same? (Real emails are case-insensitive.)  
**Challenge:** Return the list with duplicates removed while keeping the original order.

---

### Q24. Anagram Groups

**Task:** Group words that are anagrams of each other.

**Example:** `["listen", "silent", "enlist", "google", "gogole"]` -> `[["listen","silent","enlist"], ["google","gogole"]]`  
**Concepts:** `sorted()`, tuples or strings as dictionary keys, `defaultdict`.  
**Think about:** What makes two anagrams "look the same" after a transformation? That shared form is your key.  
**Challenge:** Print only the largest group.

---

### Q25. Word Frequency Counter

**Task:** Read a paragraph, ignore common words (the, is, a, and, of...) and punctuation, and show the top 5 words.

**Concepts:** `.lower()`, `.strip(".,!?")`, dictionaries, `sorted(..., key=lambda ...)`.  
**Think about:** How big should your "stop words" list be? Should it be a list or a set? Why does it matter for speed?  
**Challenge:** Show a text bar chart: `python | ########`.

---

### Q26. Two-Sum with a Budget

**Task:** Given a list of item prices and a budget, find two items whose prices add up exactly to the budget. Return their positions.

**Example:** prices `[200, 150, 400, 80, 320]`, budget `480` -> items at positions 2 and 3 (400 + 80 = 480, counting from 0).  
**Concepts:** nested loops first, then the dictionary trick: for each price, check if `budget - price` was already seen.  
**Think about:** Compare the two solutions. How does the time grow as the list gets bigger?  
**Challenge:** Find all pairs, then find three items that add up to the budget.

---

### Q27. Matrix Operations

**Task:** Using lists of lists, write functions for matrix addition, transpose, and multiplication.

**Example:**

```
[[1,2],[3,4]] x [[5,6],[7,8]] = [[19,22],[43,50]]
```

**Concepts:** nested loops, list comprehensions, indexes `[i][j]`.  
**Think about:** When is multiplication impossible? Check the dimensions and give a clear error.  
**Challenge:** Rotate a matrix 90 degrees (like rotating an image).

---

### Q28. Inventory Low-Stock Alert

**Task:** Given `{item: quantity}`, list items below a threshold, sorted from lowest stock to highest.

**Example:** threshold 10, `{"pen": 4, "book": 25, "ink": 0}` -> `ink (0), pen (4)`  
**Concepts:** dictionary filtering, `sorted()` with a key, tuples.  
**Think about:** Should out-of-stock items be marked differently?  
**Challenge:** Each item has its own threshold, stored in the data.

---

### Q29. Attendance with Sets

**Task:** Given sets of present students for 5 days, find: (a) students present every day, (b) students present at least once, (c) students never present, (d) students present exactly one day.

**Concepts:** set operations: `&` (intersection), `|` (union), `-` (difference), `^`.  
**Think about:** What is the "full class" set that you compare against?  
**Challenge:** Find who was present on Monday but missing on Friday.

---

### Q30. Mini Project: Contact Book

**Task:** Build a contact book with: add, search by partial name, update, delete, and list all (sorted). Prevent duplicate phone numbers.

**Concepts:** dictionaries of dictionaries, `in` for substring matching, menu loop.  
**Think about:** What is the best key: name or phone? What happens with two people of the same name?  
**Challenge:** Support multiple phone numbers per person.

---

# Level 4: Functions and Recursion

### Q31. Reusable Validators

**Task:** Write `is_valid_email(s)`, `is_valid_phone(s)` (10 digits, starts with 97 or 98), and `is_strong_password(s)`. Each returns a tuple `(True/False, "reason")`.

**Example:** `is_valid_email("ram@@x.com")` -> `(False, "Contains more than one @")`  
**Concepts:** function design, returning multiple values, string methods.  
**Think about:** Return the reason as well as the result. Why is that more useful than just True/False?  
**Challenge:** Try the `re` module for email and phone validation.

---

### Q32. Default and Keyword Arguments

**Task:** Write `calculate_price(base, tax=13, discount=0, shipping=0)`. Call it in at least 4 different ways: positional, keyword, skipping some defaults, mixing both.

**Concepts:** default parameters, keyword arguments, `*args`, `**kwargs`.  
**Think about:** Why should a default value never be a mutable list like `def f(x=[])`? Try it and see what happens.  
**Challenge:** Write `print_report(*items, **options)` that accepts any number of items and options like `sep` and `title`.

---

### Q33. Flatten a Nested List

**Task:** Flatten any depth of nesting using recursion.

**Example:** `[1, [2, [3, 4]], 5]` -> `[1, 2, 3, 4, 5]`  
**Concepts:** recursion, `isinstance(x, list)`, base case vs recursive case.  
**Think about:** What is the base case? What happens with an empty list `[]` inside?  
**Challenge:** Write it using a generator with `yield`.

---

### Q34. Fibonacci Three Ways

**Task:** Write Fibonacci using (a) a loop, (b) plain recursion, (c) recursion with memoization (a dictionary cache or `functools.lru_cache`). Time all three for n=35.

**Concepts:** recursion cost, caching, `time.perf_counter()`.  
**Think about:** Why is plain recursion so slow? Draw the call tree for `fib(5)` and count repeated calls.  
**Challenge:** Compute `fib(1000)`. Which version works?

---

### Q35. Binary Search from Scratch

**Task:** Implement binary search on a sorted list. Count the steps taken and compare with linear search on a list of 1,000,000 numbers.

**Concepts:** `while low <= high`, midpoint, loop invariants.  
**Think about:** Why must the list be sorted? What about the classic off-by-one bugs?  
**Challenge:** Return the position where a missing item would be inserted.

---

### Q36. Roman Numerals

**Task:** Convert integers to Roman numerals and back.

**Example:** `1994` -> `MCMXCIV`, `"XLII"` -> `42`  
**Concepts:** ordered list of value-symbol pairs, greedy algorithm, subtractive notation (IV, IX, XL...).  
**Think about:** What is the valid range? How do you reject invalid input like `IIII` or `VX`?  
**Challenge:** Validate Roman numeral strings.

---

### Q37. Timing Decorator

**Task:** Write a decorator `@timer` that prints how long a function took. Apply it to your Fibonacci functions.

**Example:**

```
fib_loop(35) took 0.0001s
fib_recursive(35) took 2.3s
```

**Concepts:** functions as values, closures, `*args, **kwargs`, `functools.wraps`.  
**Think about:** Why does the wrapper need to accept any arguments?  
**Challenge:** Write `@retry(times=3)` that re-runs a function if it raises an error.

---

### Q38. Tower of Hanoi

**Task:** Print the sequence of moves to solve Tower of Hanoi for N discs.

**Example (N=2):**

```
Move disc 1 from A to B
Move disc 2 from A to C
Move disc 1 from B to C
```

**Concepts:** recursion. The solution is about 5 lines once you see it: move N-1 discs out of the way, move the biggest, move N-1 back on top.  
**Think about:** How many moves for N discs? (Hint: 2^N - 1.) How long would 64 discs take?  
**Challenge:** Count the moves without printing them.

---

### Q39. Lambda, Map, Filter, Sorted

**Task:** Given a list of product dictionaries, return the names of products priced under 500 with rating above 4, sorted by price ascending.

**Example:**

```python
products = [{"name": "Pen", "price": 20, "rating": 4.5}, ...]
```

**Concepts:** `lambda`, `filter`, `map`, `sorted(key=...)`, and the same with list comprehensions.  
**Think about:** Which version is more readable, comprehension or map/filter?  
**Challenge:** Group the results by category.

---

### Q40. Mini Project: Expense Analyzer

**Task:** Given a list of `(date, category, amount)` records, write separate functions for: total per category, the day with highest spending, monthly totals, and the top 3 expenses.

**Concepts:** function decomposition (one job per function), tuples, dictionaries, sorting.  
**Think about:** Keep the data in one place and pass it to functions. Avoid global variables.  
**Challenge:** Predict next month's spending using the average of previous months.

---

# Level 5: Files, Errors, Modules

### Q41. Safe Input Function

**Task:** Write `get_int(prompt, low, high)` that keeps asking until the user enters a valid integer within the range.

**Concepts:** `try/except ValueError`, `while True`, reusable function.  
**Think about:** Handle Ctrl+C (`KeyboardInterrupt`) too. Use this function in all later problems.  
**Challenge:** Generalize it: `get_input(prompt, type, validator)`.

---

### Q42. Log File Analyzer

**Task:** Read a log file with lines like `2026-12-01 10:15:33 ERROR Database timeout`. Report: counts per level (INFO/WARNING/ERROR), errors per day, and the most frequent error message.

**Concepts:** `with open(...)`, line parsing, `Counter`, `defaultdict`.  
**Think about:** What about malformed lines? A good program skips them and reports how many were skipped.  
**Challenge:** Print the time window with the most errors.

---

### Q43. CSV Report Generator

**Task:** Read `sales.csv` (`date,product,quantity,price`) and write `summary.csv` with total revenue per product, sorted high to low.

**Concepts:** `csv.DictReader`, `csv.writer`, aggregation.  
**Think about:** Prices in a CSV are strings. What about blank or bad rows?  
**Challenge:** Add a "percentage of total" column.

---

### Q44. JSON Config Manager

**Task:** Save app settings (theme, language, volume) to `config.json`, load them at startup, and fall back to defaults if the file is missing or corrupted.

**Concepts:** `json.load`, `json.dump(indent=4)`, `FileNotFoundError`, `json.JSONDecodeError`.  
**Think about:** If a new version adds a new setting, how does an old config file still work? (Merge with defaults.)  
**Challenge:** Validate values (volume must be 0 to 100).

---

### Q45. Duplicate File Finder

**Task:** Scan a folder (and its subfolders) and report files with identical content, even if the names differ.

**Concepts:** `os.walk` or `pathlib`, `hashlib.md5`, reading files in chunks, grouping by hash.  
**Think about:** Why compare hashes instead of comparing file names or sizes? Why read in chunks for big files?  
**Challenge:** Check the size first, and only hash files with matching sizes. Why is that faster?

---

### Q46. Bulk File Renamer

**Task:** Rename all `.jpg` files in a folder to `trip_001.jpg`, `trip_002.jpg`, and so on. Include a **preview mode** that only prints what would happen.

**Concepts:** `os.listdir`, `os.rename`, `str.zfill()`, dry-run design.  
**Think about:** What if the target name already exists? You do not want to overwrite files.  
**Challenge:** Add an undo feature using a saved log of old names.

---

### Q47. Custom Exceptions

**Task:** Create `InsufficientFundsError` and `InvalidAmountError`. Write a `withdraw(balance, amount)` function that raises them, and a caller that handles each with a different message.

**Concepts:** `class MyError(Exception)`, `raise`, multiple `except` blocks, `finally`.  
**Think about:** Why create custom exceptions instead of using `ValueError` for everything?  
**Challenge:** Store extra data in the exception (e.g. how much money is missing).

---

### Q48. To-Do App with Persistence

**Task:** Build a to-do app where tasks survive after the program closes. Each task has a title, priority (high/medium/low), due date, and done status. Support add, complete, delete, and list (filtered and sorted).

**Concepts:** JSON file storage, `datetime`, sorting by multiple keys.  
**Think about:** How do you assign unique IDs even after deleting tasks?  
**Challenge:** Highlight overdue tasks and show "due today".

---

### Q49. Quiz Engine

**Task:** Load questions from `questions.json`, shuffle them, score the answers, and save the top 5 high scores to a file.

**Concepts:** JSON, `random.shuffle`, file read/write, sorting.  
**Think about:** How should the file format look so non-programmers can add questions?  
**Challenge:** Add categories and difficulty levels, and let the user choose.

---

### Q50. Mini Project: Personal Finance Tracker

**Task:** Track income and expenses saved in a file. Show a monthly summary by category and warn when a category passes its budget.

**Example:**

```
December 2026
Income:   Rs. 60,000
Spent:    Rs. 41,500
Saved:    Rs. 18,500
WARNING: Food is over budget (Rs. 14,200 / Rs. 12,000)
```

**Concepts:** everything from Levels 1 to 5 together.  
**Challenge:** Export the report to CSV.

---

# Level 6: Object-Oriented Programming

## Part A: Classes and Objects

### Q51. BankAccount Class

**Task:** Create a `BankAccount` with `deposit()`, `withdraw()`, `get_balance()`, and a transaction history. Prevent overdrafts and negative deposits.

**Example:**

```python
acc = BankAccount("Sita", 1000)
acc.deposit(500)
acc.withdraw(2000)   # raises an error
print(acc.history)
```

**Concepts:** `__init__`, `self`, instance attributes, methods, encapsulation (`_balance`).  
**Think about:** Why shouldn't outside code do `acc.balance = 1000000` directly?  
**Challenge:** Add a `transfer(other_account, amount)` method.

---

### Q52. Student Class

**Task:** A `Student` has a name, roll number, and marks (a dictionary of subject to score). Add methods for average, grade, and `__str__`. Store many students in a list and sort them by average.

**Concepts:** `__str__`, `__repr__`, `sorted(key=...)`, a list of objects.  
**Think about:** What is the difference between `__str__` and `__repr__`?  
**Challenge:** Give each student a rank within the class.

---

### Q53. Library System

**Task:** Create `Book` (title, author, ISBN, available) and `Member` (name, borrowed books). A member can borrow at most 3 books for 14 days, and returning late costs Rs. 5 per day.

**Concepts:** objects interacting, lists of objects, `datetime`, business rules.  
**Think about:** Who should hold the borrow logic: `Book`, `Member`, or a separate `Library` class?  
**Challenge:** Add a waiting list for books that are already borrowed.

---

### Q54. Fraction Class (Dunder Methods)

**Task:** Implement `Fraction(num, den)` with `__add__`, `__sub__`, `__mul__`, `__truediv__`, `__eq__`, and `__str__`. Always reduce to lowest terms.

**Example:**

```python
print(Fraction(1, 2) + Fraction(1, 3))   # 5/6
print(Fraction(2, 4) == Fraction(1, 2))  # True
```

**Concepts:** operator overloading, `math.gcd`, validation (zero denominator).  
**Think about:** What if the user does `Fraction(1,2) + 3`? Can you support it?  
**Challenge:** Add `__lt__` and use `sorted()` on a list of fractions.

---

### Q55. Money Class

**Task:** Build `Money(amount, currency)` where `Money(100, "NPR") + Money(50, "NPR")` works, comparisons work, and adding different currencies raises an error.

**Concepts:** `__add__`, `__lt__`, `__gt__`, `__eq__`, `__repr__`, custom exceptions.  
**Think about:** Why is using floats for money dangerous? (Try `0.1 + 0.2`.) Consider storing paisa/cents as integers.  
**Challenge:** Add currency conversion with a rates dictionary.

---

## Part B: Inheritance and Polymorphism

### Q56. Employee Payroll

**Task:** A base `Employee` class with subclasses `FullTime` (monthly salary), `PartTime` (hourly rate x hours), and `Intern` (fixed stipend). Each has `calculate_pay()`. Write a loop that prints the payroll for a mixed list.

**Concepts:** inheritance, `super().__init__()`, method overriding, polymorphism.  
**Think about:** What does the payroll loop look like? It should not contain `if type == ...`.  
**Challenge:** Add a `Manager` subclass with a bonus.

---

### Q57. Shape Area Calculator

**Task:** Make an abstract `Shape` with `area()` and `perimeter()`. Implement `Circle`, `Rectangle`, and `Triangle`. Make sure a `Shape` cannot be created directly.

**Concepts:** `abc.ABC`, `@abstractmethod`, why abstract classes exist.  
**Think about:** What happens if a subclass forgets to implement `area()`?  
**Challenge:** Sort a list of mixed shapes by area.

---

### Q58. Vehicle Rental

**Task:** `Vehicle` base with `Car`, `Bike`, and `Truck`. Each has its own daily rate and rules (the truck requires a license, a bike has a 3-day maximum). Calculate the rental cost and reject invalid rentals.

**Concepts:** inheritance, overriding, raising exceptions from methods.  
**Think about:** What belongs in the base class and what belongs only in subclasses?  
**Challenge:** Add a weekly discount (7 days or more costs 15% less).

---

### Q59. Notification System

**Task:** Create `EmailNotification`, `SMSNotification`, and `PushNotification`, all with `send(message)`. Write `notify_all(channels, message)` that works with any mix.

**Concepts:** polymorphism, duck typing.  
**Think about:** In Python you don't need inheritance for this to work. Why? Where would a base class still help?  
**Challenge:** Add a `PriorityNotification` that tries SMS first and falls back to email.

---

### Q60. Turn-Based Game Characters

**Task:** A `Character` base class with `Warrior` (high HP), `Mage` (strong spells, uses mana), and `Archer` (critical hits). Two characters fight turn by turn until one reaches 0 HP.

**Concepts:** inheritance, overriding `attack()`, `random`, game loop.  
**Think about:** How do you stop HP going below 0? How do you print a readable battle log?  
**Challenge:** Add special abilities with cooldowns.

---

## Part C: Composition, Encapsulation, and Design

### Q61. Playlist Manager

**Task:** `Song` (title, artist, duration) and `Playlist` (a collection of songs). Support add, remove, shuffle, total duration (formatted `mm:ss`), and `next()`/`previous()`.

**Concepts:** composition ("has-a"), `__len__`, `__iter__`, `random.shuffle`.  
**Think about:** Inheritance models "is-a" and composition models "has-a". Why is `Playlist(list)` usually a worse design than a playlist holding a list?  
**Challenge:** Add repeat modes (off, one, all).

---

### Q62. Hotel Booking System

**Task:** `Room` (number, type, price), `Guest`, and `Booking` (room, guest, check-in, check-out). Prevent double booking for overlapping dates and calculate the total bill.

**Concepts:** multiple classes, date range overlap logic, `datetime.date`.  
**Think about:** Two bookings overlap when `start1 < end2 and start2 < end1`. Why? Draw it on a timeline.  
**Challenge:** Search for available rooms of a given type between two dates.

---

### Q63. Shopping Cart (OOP Edition)

**Task:** `Product`, `CartItem`, `Cart`, and `Order`. Support coupon codes, stock checks, and a printed receipt. Reduce stock when an order is placed.

**Concepts:** class design, responsibilities, relationships between objects.  
**Think about:** What happens if two carts hold the last item?  
**Challenge:** Make different `Coupon` types (percentage, fixed amount, free shipping) with a shared interface.

---

### Q64. Class Variables, Class Methods, Static Methods

**Task:** In `Student`: add a class variable `school_name`, a counter of total students created, a `@classmethod from_string("Asha-12-85")` that builds a student, and a `@staticmethod is_valid_marks(m)`.

**Concepts:** class vs instance attributes, `@classmethod`, `@staticmethod`.  
**Think about:** When does changing a class variable through an instance create a surprise? Test `s1.school_name = "X"`.  
**Challenge:** Let `from_string` handle bad input gracefully.

---

### Q65. Property Decorators

**Task:** Make a `Temperature` class where setting `celsius` automatically updates `fahrenheit` and `kelvin`, and the other way round. Reject values below absolute zero.

**Concepts:** `@property`, `@x.setter`, validation inside setters.  
**Think about:** Should you store all three values, or store one and compute the others?  
**Challenge:** Add `__eq__` and `__lt__` for comparing temperatures.

---

## Part D: Capstone Projects

These combine everything. Take your time and plan the classes on paper first.

### Q66. ATM + Bank System

**Task:** Build `Customer`, `Account` (subclasses `SavingsAccount` with an interest rule and `CurrentAccount` with an overdraft limit), `ATM`, and a `Transaction` log saved to a file.

**Requirements:**

- PIN check with a lockout after 3 failures
- Deposit, withdraw, transfer, and mini statement
- All transactions saved to JSON and reloaded at startup
- Custom exceptions for every failure type

**Challenge:** Daily withdrawal limits and monthly interest calculation.

---

### Q67. Student Management System

**Task:** Manage students and courses: add, edit, and remove students, enroll them in courses, enter marks, and compute GPA. Generate a report card and save all data in JSON.

**Requirements:**

- `Student`, `Course`, `Enrollment`, and `School` classes
- Search by name or ID
- Report cards printed neatly
- Data persists between runs

**Challenge:** Class rankings and a list of students at risk of failing.

---

### Q68. Inventory and Billing System

**Task:** A shop system with products, categories, stock, and suppliers. Process sales, generate invoices with unique numbers, and warn on low stock.

**Requirements:**

- `Product`, `Supplier`, `Inventory`, `Invoice`, `InvoiceLine`
- Block sales when stock is insufficient
- Daily sales report
- Save and load all data

**Challenge:** Auto-generate a restock list grouped by supplier.

---

### Q69. Text-Based Adventure Game

**Task:** Build a small adventure with `Player`, `Room`, `Item`, and `Enemy` classes. Rooms connect to each other (north, south, east, west), items go in an inventory, and combat uses OOP.

**Requirements:**

- Commands such as `go north`, `take sword`, `use key`, `attack`
- At least 6 rooms, 4 items, and 2 enemies
- A win condition and a lose condition
- Save and load the game

**Challenge:** Add locked doors that need specific items.

---

### Q70. Parking Lot System

**Task:** Model a parking lot with `Vehicle` types (bike, car, truck), `ParkingSlot` sizes, and `Ticket` (entry time, exit time, fee). Reject entry when the lot is full and calculate the fee on exit.

**Requirements:**

- A bike can park in any slot, a car in medium or large, a truck only in large
- Fees by hour with a daily maximum
- A live status display of free and occupied slots
- Logs saved to a file

**Challenge:** Add monthly pass holders who park free.

---

# Progress Tracker

Copy this into your notes and tick things off.

|Level|Questions|Done|Date|
|---|---|---|---|
|1. Basics|Q1 to Q10|[ ]||
|2. Conditions and Loops|Q11 to Q20|[ ]||
|3. Data Structures|Q21 to Q30|[ ]||
|4. Functions and Recursion|Q31 to Q40|[ ]||
|5. Files and Errors|Q41 to Q50|[ ]||
|6. OOP|Q51 to Q70|[ ]||

## Habits That Make You Better

1. **Plan first.** Write the steps in plain English before any code.
2. **Break your own code.** Try empty input, negative numbers, huge values, and wrong types.
3. **Print to debug.** When stuck, print the values of your variables at each step.
4. **Refactor after it works.** Remove repetition, rename unclear variables, split big functions.
5. **Stuck for 30+ minutes?** Explain the problem out loud, take a short break, then try a simpler version first.
6. **Revisit old solutions.** After finishing Level 4, rewrite one Level 2 problem with functions. You will see how far you have come.