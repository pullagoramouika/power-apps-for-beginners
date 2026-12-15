# 7 · Delegation and search

**Power Apps · Advanced** · [Course map](../README.md)

Delegation lets the server filter the whole table. A local operation may process only the first 500 rows by default, configurable up to 2,000. Small tests can hide missing results.

## Guided lab

1. Add a classic input named SearchBox. Set gallery Items to `Filter(TrainingRequests, StartsWith(Title, SearchBox.Text))`.
2. In a copy set the data row limit to 1. Search for a distinctive title outside the first record.
3. Compare with `Filter(TrainingRequests, Lower(Title) = Lower(SearchBox.Text))`. Inspect delegation warnings and restore the original limit.

## Check your work

The prefix query should find a remote match on a plain SharePoint text column. A missing match in the second query is a correctness defect. Check the connector and formula before raising limits.

## Interview practice

Does increasing the limit solve delegation?

<details><summary>Compare your answer</summary>

It moves the cutoff. Use server-supported predicates and test beyond the first page.

</details>

---

[Previous lesson](06-edit-records-safely.md) · [Next lesson](08-patch-and-error-handling.md)
