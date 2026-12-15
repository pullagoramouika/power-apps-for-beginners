# 2 · Records and galleries

**Power Apps · Foundations** · [Course map](../README.md)

A table contains records. ThisItem represents the current gallery row. Choice columns expose a record whose Value contains the label.

## Guided lab

1. Complete workshop step 1.
2. Add a label inside the gallery with Text set to `Text(ThisItem.Cost, "#,##0")`.
3. Add a label outside with Text set to `RequestsGallery.Selected.Title`. Select two different rows.

## Check your work

Each cost belongs to its row. Only the outside label follows selection. If every row changes together, check for Selected inside the template.

## Interview practice

Why does Status.Value work?

<details><summary>Compare your answer</summary>

A single SharePoint choice exposes a structured value. The label expects its text field.

</details>

---

[Previous lesson](01-choose-the-right-app.md) · [Next lesson](03-forms-and-navigation.md)
