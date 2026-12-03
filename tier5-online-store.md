# Tier 5: Architecture Challenge, Explain the Whole System

**Scenario:** A customer orders a product from an online store.

**Goal:** Explain what happens from beginning to end using the mental models from this section.

---

## The Chain

```
Customer input
↓
Application/program
↓
Instructions
↓
Data processing
↓
Stored data
↓
Result/output
```

---

## The Stages in the Scenario

### 1. Customer Input

The customer provides information, and all of it is **data entering the system**.

| Data | Example |
|---|---|
| Product | Wireless headphones |
| Quantity | 2 |
| Delivery information | Name, address, phone number |
| Payment information | Payment method and details |

### 2. Application / Program

The online store application (website or mobile app) **receives** the input. The program contains the instructions that tell the computer what to do with it.

### 3. Instructions

The program tells the computer to:

1. Identify the selected product
2. Check that enough stock is available
3. Calculate the order total
4. Process the payment
5. Create the order record
6. Reduce the stock count
7. Prepare the confirmation message

### 4. Data Processing

The computer processes the supplied data according to those instructions.

```
Product price: 50,000
Quantity:      2
------------------------
Order total:   100,000
```

The program takes input data and performs operations on it to **produce new information** (the total).

### 5. Stored Data

The system must **remember** the order, so it saves it as digital data.

| Stored item | Example |
|---|---|
| Customer | Victor |
| Product | Wireless headphones |
| Quantity | 2 |
| Order amount | 100,000 |
| Order status | Confirmed |
| Delivery details | Address and phone number |
| Payment status | Paid |
| Date and time | When the order was placed |

### 6. Result / Output

The system sends information back to the customer.

```
Order confirmed. Total: 100,000.
```

---

## Final Challenge: The Chain in My Own Words

```
Customer
↓
Application (website/app receives the order)
↓
Instructions (check stock, calculate total, process payment)
↓
Data processing (price × quantity = total; update stock)
↓
Stored data (order saved in the database)
↓
Result (order confirmation)
```

---

## Answers to the Questions

### What is the computer doing?

The computer is the machine that **carries out** the program. It executes instructions one after another, does the arithmetic, and reads and writes data in memory and storage. It does not know what a "customer" or an "order" is. It manipulates numbers and symbols.

### What is the program doing?

The program is the **set of instructions** that gives the computer its purpose. It receives the order, validates it, calculates the total, saves the order, and builds the confirmation message.

### What data is involved?

- **Input data:** product, quantity, delivery details, payment details
- **Existing data:** product prices, stock levels, customer account
- **Produced data:** order total, order number, order status, confirmation message

### What instructions are being executed?

```
1. Find the selected product
2. IF stock < quantity:
       Show "Not enough stock"
       STOP
3. total = price × quantity
4. Process payment
   IF payment fails:
       Show "Payment failed"
       STOP
5. Create the order record
6. stock = stock − quantity
7. Show confirmation
```

### What is the output?

`Order confirmed. Total: 100,000.` It may also include an order number, an email receipt, and a delivery estimate.

### What information might need to be stored for the system to remember the order?

Customer, product, quantity, order amount, order status, delivery details, payment status, order number, and the date and time. Without storing these, the system could not ship the order, answer questions about it, or handle a refund.

---

## Relationships Between the Concepts

```
Input (data) → Program → Instructions → Processing → Stored data → Output
```

- The **customer input** is data, and it only becomes useful because the **program** knows what to do with it.
- The **program** is made of **instructions**, and the computer executes them one by one.
- The instructions perform **processing** on the data (price × quantity) and create new data (the total).
- The new data is **stored** so the system can remember it later.
- Finally, some of that data is turned into **output** the customer can understand.

---

## Capstone Mental Model

```
REAL-WORLD PROBLEM
↓
DATA
↓
PROGRAM
↓
INSTRUCTIONS
↓
PROCESSING
↓
STORED DATA
↓
OUTPUT
```

A computer does not magically "know" how to solve a real-world problem. Someone must:

1. Identify the problem
2. Determine the data involved
3. Design a sequence of instructions
4. Express those instructions in a program
5. Allow the computer to process the data
6. Store information when necessary
7. Produce a useful result

That is the **digital translator mindset**: taking something a human wants to accomplish and progressively translating it into precise instructions and digital data that a computer can work with.

---

## Final Reflection

> "A computer does not understand the real world directly. It works with representations of information and follows instructions for processing those representations."

**In my own words:** A computer has no idea what breakfast, money, a customer, or a shop is. All it has is numbers and symbols that *stand for* those things, plus instructions telling it how to change them. People do the understanding. The computer only follows the steps. That is why our job is to translate real-world goals into precise data and precise instructions.

### Applied to each example

| Example | How the statement applies |
|---|---|
| **Breakfast (Tier 1)** | The machine cannot "understand" breakfast. Every detail (which food, how much, where it is, when it's done) had to be spelled out as explicit instructions and data. |
| **ATM (Tier 2)** | The machine does not know what money is. A balance is a stored number, and the algorithm decides how that number changes, including what to do when things fail. |
| **Calculator (Tier 3)** | The computer does not know that dividing by zero is meaningless. We must write a check, because it only follows instructions. |
| **Customer data (Tier 4)** | "Victor," 30, 150000.50, and "Yes" are only useful because we chose the right representation for each. If a balance is read in the wrong format, the computer cannot notice the error. |
| **Online store (Tier 5)** | A real purchase becomes input data, a program, instructions, processing, stored records, and output. Every step works on representations of the order, not on the order itself. |

### Summary

```
Real world
   ↓  (humans translate)
Representations (data) + Instructions (program)
   ↓  (computer executes)
Processed representations
   ↓  (humans interpret)
Real-world meaning
```

The computer sits in the middle. People supply the meaning at both ends.
