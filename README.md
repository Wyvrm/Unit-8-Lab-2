# Reflection – AI Number Program Lab

## Student Name:
Ryan

## GitHub Repository Link:
[https://github.com/Wyvrm/unit8_lab2](https://github.com/Wyvrm/Unit-8-Lab-2/tree/master)

## Iteration 1

What the AI code does:
- The AI generated a findResult method that loops through the array and adds every value together, returning the total sum. It does not look for a largest value.

Tests passed/failed:
- Failing: the tests that expect the largest value. For {3, 7, 2, 9, 4} the test expected 9 but the method returned 25 (the sum).
- Passing: tests that do not depend on the largest value, such as a single-element array, where the sum equals the only element.

What surprised you:
- The AI produced compiling, working code that followed the prompt exactly, but the prompt itself did not describe the correct behavior, so correct-looking code still failed the tests. The prompt mattered as much as the code.

Commit message:
- Iteration 1: AI-generated implementation

---

## Iteration 2

What changed:
- The prompt was changed to "Write a Java method that returns the largest integer in an array." The method now starts with the first element as the current maximum and loops through the rest of the array, replacing the maximum whenever a larger value is found.

What improved:
- Almost every test passed. Arrays with positive numbers, negative numbers, and a single element all returned the correct largest value.

What still failed and why:
- The empty-array test still failed because the method assumed there was at least one element (it started at values[0]). The test expects Integer.MIN_VALUE for an empty array, but the method threw an ArrayIndexOutOfBoundsException instead.

Commit message:
- Iteration 2

---

## Iteration 3

Final behavior:
- findResult returns the largest integer in the array. If the array is empty (or null), it returns Integer.MIN_VALUE instead of throwing an exception.

What was fixed:
- Added an early check at the top of the method: if values is null or values.length == 0, return Integer.MIN_VALUE. After that check the loop is safe because the array is guaranteed to have at least one element.

What you learned:
- Edge cases like empty arrays are where most bugs hide, and the tests are what make those edge cases visible. A method can pass most tests and still be wrong for one input. Iterating on the prompt (sum → largest → largest with empty case) produced a much better result than trying to write one perfect version at once.

Commit message:
- Iteration 3

---

## Final Reflection

- How did AI responses change across prompts?
  - The first prompt only asked for a method named findResult, so the AI had to guess the behavior and chose to return the sum. When the prompt was made specific ("returns the largest integer"), the code matched the tests much better. The last prompt added the empty-array requirement, and the AI only then added the guard. The quality of the AI output depended heavily on how specific and complete the prompt was.

- How did testing affect your changes?
  - The tests told me exactly what the method was supposed to do and where it was wrong. I did not have to guess the expected values; the failure messages showed expected vs actual, which pointed straight to the missing empty-array case and confirmed that "largest" was the real requirement, not "sum."

- What did version control help you understand?
  - Git made each iteration a separate, checkable step. I could see what changed from iteration 1 to 3 and could go back to an earlier version if a change broke something. Small commits with clear messages made the debugging history readable and showed how the code evolved from a wrong guess to a fully passing method.
