# Tier 3: Practical Exercise, Input → Processing → Output

**Problem:** Build the logic for a simple calculator that receives two numbers, performs an operation on them, and produces a result.

**Goal:** Reinforce the model `INPUT → PROCESS → OUTPUT`. No programming syntax yet, only logic.

---

## The Values

```python
number_1 = 20
number_2 = 5
```

---

## The Three Parts of the Process

| Part | Question | Answer |
|---|---|---|
| **Input** | What information does the program receive? | `20` and `5` |
| **Processing** | What operation does the program perform? | `20 + 5` |
| **Output** | What result should the program produce? | `25` |

```
INPUT
↓
20 and 5
↓
PROCESSING
↓
20 + 5
↓
OUTPUT
↓
25
```

---

## Design for Each Operation

### Addition

- **Input:** 20, 5
- **Processing:** addition
- **Output:** 25

### Subtraction

- **Input:** 20, 5
- **Processing:** 20 − 5
- **Output:** 15

### Multiplication

- **Input:** 20, 5
- **Processing:** 20 × 5
- **Output:** 100

### Division

- **Input:** 20, 5
- **Processing:** 20 ÷ 5
- **Output:** 4

### Summary Table

| Operation | Input | Processing | Expected Output |
|---|---|---|---|
| Addition | 20, 5 | 20 + 5 | 25 |
| Subtraction | 20, 5 | 20 − 5 | 15 |
| Multiplication | 20, 5 | 20 × 5 | 100 |
| Division | 20, 5 | 20 ÷ 5 | 4 |

---

## Calculator Logic (Pseudocode)

```
START

1. Receive number_1
2. Receive number_2
3. Receive the operation (add, subtract, multiply, divide)

4. IF operation is add:
       result = number_1 + number_2
   ELSE IF operation is subtract:
       result = number_1 - number_2
   ELSE IF operation is multiply:
       result = number_1 * number_2
   ELSE IF operation is divide:
       IF number_2 = 0:
           Show "Cannot divide by zero. Please enter a non-zero number."
           END
       ELSE:
           result = number_1 / number_2
   ELSE:
       Show "Unknown operation"
       END

5. Show result

END
```

---

## 🔍 Reasoning Challenge: Division by Zero

```python
number_1 = 20
number_2 = 0
```

### What happens when the program attempts 20 ÷ 0?

Division by zero is **mathematically undefined**. No number multiplied by 0 gives 20, so there is no valid answer. If the program tries it anyway, depending on the language it may crash, raise an error, or return a misleading value.

### What should a well-designed program do when an input makes the operation impossible?

1. **Check the input before processing.** Test whether `number_2` is 0 *before* dividing.
2. **Do not attempt the impossible operation.**
3. **Tell the user clearly what went wrong**, for example: "Cannot divide by zero. Please enter a non-zero number."
4. **Let the user try again** instead of ending with a crash.

### General principle

> Validate inputs before processing them. When an operation is impossible, report it clearly instead of failing silently or producing a wrong answer.

---

## Objective

```
INPUT → PROCESS → OUTPUT
```

| Stage | In the calculator |
|---|---|
| **Input** | Two numbers and a chosen operation |
| **Process** | Check the input is valid, then apply the operation |
| **Output** | The result, or a clear error message if the operation is impossible |

A program receives information, performs instructions on that information, and produces a result. Good design also decides what to do when the information makes the instructions impossible to carry out.
