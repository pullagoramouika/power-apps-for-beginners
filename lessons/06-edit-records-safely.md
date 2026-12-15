# 6 · Edit records safely

**Power Apps · Intermediate** · [Course map](../README.md)

NewForm creates a row. EditForm changes the record supplied through Item. An ID is more stable than a gallery position.

## Guided lab

1. Set RequestForm.Item to `LookUp(TrainingRequests, ID = varRequestId)`.
2. Inside the gallery add an edit button with `Set(varRequestId, ThisItem.ID); EditForm(RequestForm); Navigate(RequestScreen)`.
3. Edit a draft course name and save. Then test the original New request button.

## Check your work

Edit preserves the ID and count. New increases the count by one. Use disposable rows only. Decide how edits after approval trigger re-review before release.

## Interview practice

What causes accidental duplicates?

<details><summary>Compare your answer</summary>

Leaving a form in New mode inserts another record even when the interface looks like an edit.

</details>

---

[Previous lesson](05-state-and-variables.md) · [Next lesson](07-delegation-and-search.md)
