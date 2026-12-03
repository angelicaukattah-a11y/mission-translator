# Tier 1: The Literal Assistant

**Original instruction:** "Make me breakfast."

**Goal:** Rewrite the instruction so a completely literal machine can execute it with no guessing.

---

## Step 0: Answer the Questions First

| Question | Decision |
|---|---|
| What food? | 2 fried eggs and 2 slices of toasted bread |
| Where is the food? | Eggs in the refrigerator (egg tray), bread in the bread bag on the kitchen counter |
| How much? | 2 eggs, 2 slices, for 1 person |
| What equipment? | Frying pan (20 cm, non-stick), stove, spatula, toaster, 1 plate |
| What first? | Gather ingredients and equipment, then start the part that takes longest |
| How prepared? | Eggs fried with yolks intact; bread toasted to medium brown |
| Where does it go? | On the plate, on the dining table, in front of the chair |
| When is it finished? | Plate is on the table and all appliances are off |

---

## Precise Instructions

### Preparation

1. Go to the kitchen.
2. Open the refrigerator and take out 2 eggs. Place them on the counter next to the stove.
3. Take 1 teaspoon of butter from the butter dish and place it on a small saucer on the counter.
4. Take 1 plate from the cupboard above the sink and place it on the counter.
5. Take 2 slices of bread from the bread bag.

### Toast

6. Put 1 slice in each slot of the toaster.
7. Set the toaster dial to level 3.
8. Push the lever down. The toaster will pop the bread up when finished.

### Eggs

9. Place the frying pan on the front-left burner.
10. Turn the burner knob to medium heat.
11. Wait 1 minute for the pan to heat.
12. Put the butter in the pan. Wait until no solid butter remains.
13. Crack the first egg on the edge of the pan and open it over the pan without breaking the yolk. Repeat with the second egg.
14. Let the eggs cook for 3 minutes.
15. Check: are the whites fully white with no clear or runny liquid?
    - If **yes**, go to step 16.
    - If **no**, cook for 30 more seconds and check again.

### Finishing

16. Turn the burner knob to off.
17. When the toaster has popped up, place both slices on the plate.
18. Use the spatula to slide the eggs onto the plate next to the toast.
19. Carry the plate to the dining table and put it in front of the chair.
20. Confirm that the burner is off, the toaster is not heating, and the plate is on the table. Then stop.

### Exception Handling

- If there are fewer than 2 eggs, use the number available and report that fewer were made.
- If an egg yolk breaks, continue cooking and place it on the plate anyway.
- If any food burns (black or smoking), turn off the burner and report the problem instead of serving it.

---

## Reasoning Challenge: Hidden Assumptions in "Make Me Breakfast"

1. **What counts as breakfast.** Eggs? Cereal? Rice? The machine can't pick for you.
2. **Quantity.** One egg or twelve?
3. **Location of ingredients.** "Get the eggs" means nothing if it doesn't know where they are.
4. **Equipment.** Pan, pot, microwave? Which one, and which burner?
5. **Method.** Fried, boiled, scrambled?
6. **Settings.** Heat level and cooking time.
7. **Order.** Toast and eggs can run in parallel, but only if the order is stated.
8. **Done-ness.** "Cooked" needs a testable condition, such as "no clear liquid in the whites."
9. **Serving.** Which plate, which table, which seat.
10. **End condition.** When the task stops, and that everything is turned off.
11. **Failure.** What to do if something is missing or goes wrong.

---

## The Lesson

"Make me breakfast" feels complete to a person because we silently fill in all eleven of those gaps from experience. A computer has no experience to draw on. Anything not written in the instructions or provided as data simply doesn't exist for it.

That is why programs need:

- explicit **inputs** (what food, how much)
- ordered **steps** (what happens first, next)
- **conditions** ("if no clear liquid, then...")
- defined **end points** (when to stop)
