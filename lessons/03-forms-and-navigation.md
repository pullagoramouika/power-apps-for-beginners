# 3 · Forms and navigation

**Power Apps · Foundations** · [Course map](../README.md)

SubmitForm validates the form and starts a save. OnSuccess and OnFailure separate successful navigation from error handling.

## Guided lab

1. Finish workshop steps 2 and 3.
2. Run the [practice tests](../PRACTICE.md). Include an invalid cost.
3. Check the saved ID in SharePoint and compare it with RequestForm.LastSubmit.ID after a successful submission.

## Check your work

A rejected save leaves the form visible. If the screen disappears, remove unconditional navigation from the Save button.

## Interview practice

When is LastSubmit reliable?

<details><summary>Compare your answer</summary>

Read it in OnSuccess after the server confirms the save. Before that it may describe a previous record.

</details>

---

[Previous lesson](02-records-and-galleries.md) · [Next lesson](04-power-fx-and-validation.md)
