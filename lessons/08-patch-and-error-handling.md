# 8 · Patch and error handling

**Power Apps · Advanced** · [Course map](../README.md)

Patch writes specific fields. Defaults creates a new base record. A LookUp selects an existing one. IfError gives the user a recovery path.

## Guided lab

1. Open the [formula sheet](../FORMULAS.md) and add the practice button on a separate screen.
2. Run once against a disposable row. Inspect the result and ID.
3. Try the negative cost variant and confirm the success message never appears on failure.

## Check your work

Expect one new record on success and no invalid row. If the call fails, check column types and required fields before retrying.

## Interview practice

When is SubmitForm simpler?

<details><summary>Compare your answer</summary>

Standard edit forms already handle cards, validation, error display and submission events.

</details>

---

[Previous lesson](07-delegation-and-search.md) · [Next lesson](09-responsive-and-accessible-design.md)
