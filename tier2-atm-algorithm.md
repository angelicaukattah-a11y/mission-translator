# Tier 2: Field Exercise, Algorithm Thinking

**Problem:** "Withdraw money from an ATM."

**Goal:** Turn the problem into an algorithm: a systematic, ordered sequence of steps that also handles things going wrong. No code yet.

---

## Overall Goal

```
Withdraw money
```

Broken into smaller, ordered steps below.

---

## Main Flow

| # | Step | Why it is necessary |
|---|---|---|
| 1 | Customer inserts card | Identifies which account the session belongs to |
| 2 | Read the card | The ATM must get the account data from the chip or strip |
| 3 | Verify the card is valid (not expired, not blocked) | Stops unusable or stolen cards early |
| 4 | Ask for PIN | Proves the person is the legitimate owner |
| 5 | Validate PIN | Protects the account from unauthorized access |
| 6 | Show menu, customer selects "Withdraw" | Confirms what the customer wants to do |
| 7 | Ask for amount and validate it | Rejects invalid requests (zero, negative, not a multiple of available notes) |
| 8 | Check account balance | Prevents withdrawing money that isn't there |
| 9 | Check the ATM's own cash supply | The machine must physically be able to pay out the amount |
| 10 | Deduct amount and record the transaction | Keeps the bank's records correct |
| 11 | Dispense cash | Delivers the money |
| 12 | Return card, offer receipt | Gives the card back and gives proof of the transaction |
| 13 | End session | Clears sensitive data and resets for the next customer |

---

## Algorithm With Decisions (Pseudocode)

```
START

1.  Customer inserts card
2.  Read card
    IF card cannot be read:
        Show "Card cannot be read"
        Eject card
        END

3.  Verify card
    IF card is expired or blocked:
        Show message
        Eject (or retain) card
        END

4.  attempts = 0
5.  REPEAT:
        Ask for PIN
        IF PIN is correct:
            GO TO step 6
        ELSE:
            attempts = attempts + 1
            Show "Incorrect PIN"
    UNTIL attempts = 3

    IF attempts = 3:
        Lock card
        Retain card
        Show "Card locked. Contact your bank."
        END

6.  Customer selects "Withdraw"
7.  Ask for amount
    IF amount is invalid (zero, negative, not a valid note multiple):
        Show "Invalid amount"
        Ask again or cancel

8.  Check account balance
    IF amount > balance:
        Show "Insufficient funds"
        Offer: enter a lower amount, or cancel

9.  Check ATM cash
    IF ATM cannot pay this amount:
        Show "Cannot dispense this amount"
        Offer: enter a different amount, or cancel

10. Deduct amount from account and record transaction
11. Dispense cash
    IF dispensing fails:
        Reverse the deduction
        Log the failure
        Show "Transaction failed. You have not been charged."

12. Return card
13. Offer receipt
14. End session

END
```

---

## Think About Failure

| What goes wrong | What the algorithm does | Why |
|---|---|---|
| Card cannot be read | Show message, eject card, end session | Without card data, no account can be identified |
| PIN is incorrect | Allow limited retries (3). After the third failure, lock and retain the card | Stops attackers from guessing PINs |
| Amount > available balance | Reject, show "Insufficient funds", let customer retry or cancel | Prevents overdrawing the account |
| ATM does not have enough cash | Reject, show message, let customer pick a smaller amount | The machine can't give what it doesn't hold |
| Transaction cannot be completed | Reverse any deduction, log the failure, return the card | The customer must never lose money for cash they did not receive |

Other failures worth considering:

- Customer walks away: time out, retain the cash or card, end the session
- Power or network loss mid-transaction: log it so the bank can reconcile later
- Customer cancels at any point: return the card and end

---

## Key Distinction

- A **problem** describes *what* we want to accomplish: "Withdraw money from an ATM."
- An **algorithm** describes a *systematic sequence of steps* for accomplishing it.

---

## Problem → Algorithm → Program

```
Problem → Algorithm → Program
```

| Stage | Meaning | ATM example |
|---|---|---|
| **Problem** | The goal | Withdraw money from an ATM |
| **Algorithm** | The solution procedure | The ordered steps and decisions above |
| **Program** | Instructions a computer can execute | The algorithm written in a language like Python or Java |

---

## Takeaway

Notice the algorithm is not just the happy path (insert, PIN, amount, cash). Most of its length handles failure. A good algorithm answers "what if this goes wrong?" at every step, because a computer will only do what the steps tell it.
