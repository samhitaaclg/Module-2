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
<img width="674" height="570" alt="image" src="https://github.com/user-attachments/assets/b747839a-15ab-4516-a0c6-2fcd2fa2c1ca" />

## Output
<img width="880" height="127" alt="image" src="https://github.com/user-attachments/assets/af60c670-1ad7-4d8a-9812-cf0f6740783c" />

## Result
Hence the program and output is obtained
