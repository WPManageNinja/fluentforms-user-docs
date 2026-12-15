---
description: "Long or multi-step forms can be overwhelming, and many users leave them incomplete. Fluent Forms solves this problem with its Partial Entries (Abandoned)…"
---

# Partial Entries for Step Forms

> [!Note]
> **Partial Entries** is a **Pro** feature. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

Long or [multi-step forms](/creating-a-multi-step-form) can overwhelm users, and many leave them incomplete. The **Partial Entries (Abandoned)** feature lets users save their progress step by step, so no data is lost if they leave midway.

This guide shows you how to enable the feature so users can pick up where they left off.

## Enable Partial Entries

Open the form editor and add the **Form Step** field from the **Advanced Fields** section.

Turn on **Enable Per step data save (Save and Continue)** to save data after each step. This pairs with the [Save Progress Button](/save-progress-button) when you want users to resume later. Partial entries also appear for forms that use the Save Progress button.

> [!Note]
> Fluent Forms saves partial entries when the user clicks **Next**, not on form submission.

**Example:** A user fills in three steps of a five-step form and leaves. You get the data from those three steps as a partial entry.

### Enable Resume Step from Last Session

Turn on **Resume Step from last form session** so users can continue from their last session.

**Example:** A user fills in three steps of a five-step form, then leaves or refreshes the page. They resume at the step where they stopped, which is the third step.

![Partial Steps Fluent Forms](/images/managing-submissions/entries/partial-entries-for-step-forms/Partial-Steps-scaled.webp)

### View Partial Entries

When a form saves partial entries, a **More** menu appears in the form's top bar. Open your form, click **More**, and select **Partial Entries** under **This Form**.

![Open Partial Entries From the More Menu](/images/managing-submissions/entries/partial-entries-for-step-forms/partial-entries-more-menu.webp)

The **Partial Entries** screen lists every unfinished submission for the form. It shows these columns:

- **ID:** The partial entry number. Click it to open the entry.
- **Step Completed:** The last step the user finished.
- **Form fields:** The values the user entered, such as **Name** and **Email**.
- **Submitted at:** When Fluent Forms saved the entry.

![Partial Entries Screen](/images/managing-submissions/entries/partial-entries-for-step-forms/partial-entries-screen.webp)

Use the icons above the table to work with the list:

- **Search:** Click the **Search** icon and type to find an entry.
- **Columns:** Click the **Columns** icon to choose which columns to show.
- **Compact View:** Click the last icon to switch between the **Compact View** and the **Default View**.
- **Export:** Click **Export** at the top right, then choose **Export as CSV**, **Export as Excel (xlsx)**, or **Export as ODS**.

### Open or Delete a Partial Entry

Click the **three-dot** menu at the end of a row to choose **View entry** or **Delete Permanently**. To delete several entries, tick their checkboxes, click **Delete Permanently** in the bar that appears, and confirm. Click **Clear** to unselect them. Deleted partial entries cannot be restored.

The entry page has two panels. A **trash** icon in **Partial Submission Info** deletes the entry:

- **Form Entry Data:** The values the user entered. Turn on **Show empty fields** to also see fields the user left blank.
- **Partial Submission Info:** The **Submission ID**, **Step Completed**, **User IP**, **Source URL**, **Browser**, **Device**, and **Submitted On** date.

Use the **arrow** buttons at the top to move to the previous or next partial entry.

![Partial Entry Details](/images/managing-submissions/entries/partial-entries-for-step-forms/partial-entry-detail.webp)

Once the form is set up, users can leave midway and continue later without losing their data.
