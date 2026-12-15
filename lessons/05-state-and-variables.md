# 5 · State and variables

**Power Apps · Intermediate** · [Course map](../README.md)

A context variable belongs to a screen. A global variable spans screens. A collection is a local table that can go stale.

## Guided lab

1. On BrowseScreen add a button with `UpdateContext({showDetails: !showDetails})`. Bind a panel’s Visible to showDetails.
2. Inside the gallery set a button to `Set(varRequestId, ThisItem.ID)`. Display the ID on another screen.
3. Use `ClearCollect(colSteps, {Step: "Draft"}, {Step: "Submit"})` for a small local checklist.

## Check your work

The panel toggles without changing the list. Selecting another record replaces the global ID. Restarting the app clears unsaved state.

## Interview practice

Why avoid a global copy of every row?

<details><summary>Compare your answer</summary>

It can be incomplete, stale and expensive. Store only the state the interaction needs.

</details>

---

[Previous lesson](04-power-fx-and-validation.md) · [Next lesson](06-edit-records-safely.md)
