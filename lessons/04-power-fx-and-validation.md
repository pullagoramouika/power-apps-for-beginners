# 4 · Power Fx and validation

**Power Apps · Intermediate** · [Course map](../README.md)

Declarative properties recalculate when inputs change. Behaviour formulas run after an event such as a button press.

## Guided lab

1. Add a classic text input called BudgetInput on a practice screen.
2. Set a label’s Text to `If(IsNumeric(BudgetInput.Text), If(Value(BudgetInput.Text) >= 0, "Valid", "Negative"), "Enter a number")`.
3. Set the workshop Save button’s DisplayMode to `If(RequestForm.Valid, DisplayMode.Edit, DisplayMode.Disabled)`.

## Check your work

Try blank, abc, -1, 0 and 500. Keep the SharePoint minimum too. The practice label alone cannot protect stored data.

## Interview practice

Why validate twice?

<details><summary>Compare your answer</summary>

Client checks help users correct mistakes. Source validation also covers other writers.

</details>

---

[Previous lesson](03-forms-and-navigation.md) · [Next lesson](05-state-and-variables.md)
