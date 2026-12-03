# Tier 4: Conceptual Challenge, Data Translator

**Problem:** A computer does not store the *meaning* of information the way a human reads it. Every piece of information needs a representation.

**Goal:** Connect real-world information to the concept of computer data.

---

## The Customer Information

```
Customer name:   Victor
Age:             30
Account balance: 150000.50
Account active:  Yes
```

---

## Step 1: Identify the Data

| Information | Kind of information | Typical data type |
|---|---|---|
| `Victor` | Text | String |
| `30` | Whole number | Integer |
| `150000.50` | Number with a fractional part | Decimal / float |
| `Yes` | True/false state | Boolean |

---

## Step 2: Why Each Piece Needs a Representation

The computer must tell different kinds of information apart, because each kind is **processed differently**.

| Information | What it represents | What you can do with it |
|---|---|---|
| `Victor` | A label (a name) | Display it, search it, compare spelling. You cannot add it to another name. |
| `30` | A count (years) | Compare it (age ≥ 18), add it, subtract it |
| `150000.50` | A quantity (money) | Add deposits, subtract withdrawals, calculate interest |
| `Yes` | Whether a condition is true | Decide what the system is allowed to do (for example, block withdrawals if not active) |

`Victor` and `30` are different kinds of information. If the computer treated them the same way, it could try to do arithmetic on a name, or spell-check an age.

Likewise, `150000.50` is a **quantity**, while `Yes` says whether a **condition is true**.

---

## Step 3: Go One Level Deeper

```
Real-world information
↓
Data representation
↓
Numerical/digital representation
↓
Binary data
↓
Stored by the computer
```

Not every piece is stored in the same format. Each has its own representation.

### Text: "Victor"

Each character is assigned a number by a character encoding (for example ASCII or Unicode), and that number is stored in binary.

| Character | Code (decimal) | Binary |
|---|---|---|
| V | 86 | 01010110 |
| i | 105 | 01101001 |
| c | 99 | 01100011 |
| t | 116 | 01110100 |
| o | 111 | 01101111 |
| r | 114 | 01110010 |

### Whole number: 30

Stored as an integer in binary.

```
30 (decimal) = 00011110 (binary)
```

### Decimal number: 150000.50

Stored in a numeric format that can hold a fractional part. Systems often use a floating-point format or a fixed-precision decimal type.

Many financial systems avoid rounding problems by storing money as a whole number of the smallest unit. For example, 150000.50 could be stored as the integer `15000050` (in kobo or cents) and converted back for display.

### True/false: Yes

Only two states are possible, so one bit is enough in principle.

```
Yes (active)     → 1  (true)
No  (not active) → 0  (false)
```

---

## 🔍 Reasoning Challenge: A Wrongly Interpreted Balance

Imagine the stored data for `150000.50` is interpreted as a completely different value.

### What could happen to the customer's account?

| If the balance is read as... | Possible consequences |
|---|---|
| Much **lower** (for example 1,500.00) | Valid withdrawals declined; customer thinks money is missing |
| Much **higher** | Customer withdraws money they do not have; the bank loses money |
| **Negative** | Account wrongly flagged as overdrawn; fees or blocks applied |
| **Garbage** (random digits) | Wrong statements, wrong interest, failed audits, loss of trust |

Knock-on effects can include incorrect interest and fees, mismatched records between systems, and legal or regulatory trouble.

### Why this matters

The same bits can mean different things depending on how they are read. The bits for a number could be misread as text, or as a different number format. The computer cannot "notice" the mistake, because it has no understanding of what a balance is.

> The computer can only process information correctly when the stored representation is interpreted correctly.

---

## Objective

**Data is information represented in a form that a computer can store, process, and communicate.**

| Real-world fact | Representation | Stored as |
|---|---|---|
| Customer's name is Victor | Text (characters) | Character codes in binary |
| Customer is 30 | Integer | Binary number |
| Balance is 150000.50 | Decimal number | Numeric format in binary |
| Account is active | Boolean | 1 or 0 |
