# Power Apps practice

[Back to the workshop](./README.md)

## Test your app

| Action | Expected result |
|---|---|
| Leave CourseDate blank and press Save | Required field error, no new item |
| Enter a negative cost | Invalid value, no saved row |
| Enter a valid request and cancel | Return to the gallery without creating an item |
| Save a valid request | One new Pending row appears at the top |

## Add a pending-only view

Add a classic toggle called **PendingOnly** above the gallery. Replace the gallery’s Items formula with

```powerfx
If(
    PendingOnly.Value,
    Filter(TrainingRequests, Status.Value = "Pending"),
    TrainingRequests
)
```

With the original sample data, expect two rows when on and four when off. This exercise drops the original sort. Try wrapping each branch in SortByColumns to restore it.

If Status shows a record error, confirm that it is a single-choice column. If a new column is missing, refresh the SharePoint connection in the Data pane. If you see a delegation warning, test with a small practice list and investigate before using larger data sets.
