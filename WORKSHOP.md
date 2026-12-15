# Power Apps for beginners

**Training request workshop · 2 of 3**

[1. SharePoint Online](https://github.com/pullagoramouika/sharepoint-online-for-beginners) → **2. Power Apps** → [3. Power Automate](https://github.com/pullagoramouika/power-automate-for-beginners)

## Build a training request app

A **canvas app** lets you arrange controls on a screen. A gallery displays many records. A form edits one record. Power Fx formulas tell the controls how to respond.

Use a work or school account with Power Apps maker access and permission to edit the [practice list](https://github.com/pullagoramouika/sharepoint-online-for-beginners). Use a personal practice environment with fictional data. The formulas below use English-locale separators.

### 1 · Show requests

In [Power Apps](https://make.powerapps.com), create a blank canvas app. Rename the first screen **BrowseScreen**. Choose **Add data → SharePoint**, connect to your practice site and select **TrainingRequests**.

Insert a vertical gallery called **RequestsGallery**. Set its **Items** property to

```powerfx
SortByColumns(TrainingRequests, "ID", SortOrder.Descending)
```

Set the title label’s **Text** to `ThisItem.Title` and the subtitle’s **Text** to `ThisItem.Status.Value`. Each row has its own ThisItem. Status is a choice, so Value gives the readable label.

### 2 · Collect a new request

Add a blank screen named **RequestScreen**. Insert an **Edit form** named **RequestForm**. Set DataSource to `TrainingRequests` and DefaultMode to `FormMode.New`. Add only Title, CourseDate and Cost. Let SharePoint supply the default status.

Add buttons and select each property in the formula bar.

| Control | Property | Formula |
|---|---|---|
| New request on BrowseScreen | OnSelect | `NewForm(RequestForm); Navigate(RequestScreen)` |
| Save on RequestScreen | OnSelect | `SubmitForm(RequestForm)` |
| Cancel on RequestScreen | OnSelect | `ResetForm(RequestForm); Back()` |
| RequestForm | OnSuccess | `Refresh(TrainingRequests); Navigate(BrowseScreen)` |
| RequestForm | OnFailure | `Notify(RequestForm.Error, NotificationType.Error)` |
| Refresh on BrowseScreen | OnSelect | `Refresh(TrainingRequests)` |

Navigation belongs in OnSuccess because saving can fail. Keeping the form open lets the employee correct the problem.

### 3 · Test before publishing

Preview the app. Submit a course with a future date and cost of 500. Check that one new item appears in SharePoint with Status Pending. Save the app privately. A hidden field or filtered gallery does not restrict access to the underlying list.

[Try the practice challenges](./PRACTICE.md) · [Power Fx reference](https://learn.microsoft.com/en-us/power-platform/power-fx/formula-reference-canvas-apps)

---

[More from Mounika Pullagora](https://github.com/pullagoramouika)
