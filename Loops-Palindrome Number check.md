## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
<img width="637" height="430" alt="image" src="https://github.com/user-attachments/assets/1beb96f5-815b-46e0-9685-2cf25b51065d" />

## Output
<img width="618" height="253" alt="image" src="https://github.com/user-attachments/assets/5ec8d773-0755-4d6a-b584-e313b6b81987" />

## Result
Thus, the Python program to check whether a given number is a palindrome using a while loop was successfully written and executed, producing the expected output.
