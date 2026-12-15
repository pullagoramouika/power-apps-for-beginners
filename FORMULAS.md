# Practice button · Power Fx

[Return to lesson 8](lessons/08-patch-and-error-handling.md)

Use a disposable practice list with the workshop schema. Disable any connected test flows first. Set a button’s OnSelect to

```powerfx
IfError(
    Set(varSaved, Patch(
        TrainingRequests,
        Defaults(TrainingRequests),
        {Title: "Lab course", CourseDate: DateAdd(Today(), 7, TimeUnit.Days), Cost: 500}
    )),
    Notify(FirstError.Message, NotificationType.Error),
    Notify("Saved request " & Text(varSaved.ID), NotificationType.Success)
)
```

Replace 500 with -1 to test the list minimum. Restore it afterwards. Every successful click inserts a new item. For an update, first verify that a selected ID exists, then use the retrieved record instead of Defaults and include only the fields being changed. Never display a previous varSaved value as evidence of a failed attempt.

[Course map](README.md)
