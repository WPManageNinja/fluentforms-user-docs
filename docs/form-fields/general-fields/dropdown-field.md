---
description: "The Dropdown Field is a list-based input where users select one option from predefined choices."
---

# Dropdown Field

The **Dropdown Field** is a list-based input where users select one option from predefined choices. Use it for countries, categories, product types, and other structured selections.

This guide shows you how to add and customize the **Dropdown** field in Fluent Forms.

## Adding Dropdown Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit to open the form editor.

> [!Note]
> If you have no forms yet, see [How to Create a Form with Fluent Forms](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Edit form to add Dropdown field](/images/form-fields/general-fields/dropdown-field/edit-form-01-1-scaled.webp)

In the editor, click the **Plus Icon** and open **General Fields**. You can also find **General Fields** in the right sidebar under **Input Fields**.

Click the **Dropdown** field, or drag it into the editor.

![Add Dropdown field to the form](/images/form-fields/general-fields/dropdown-field/new-3-scaled.webp)

## Customizing the Dropdown Field

Hover over the field and click the **Pencil Icon** to open **Customize**. It has these options:

- Dropdown Field Options
- Advanced Options

![Dropdown field customization panel](/images/form-fields/general-fields/dropdown-field/Input-Customization-03-1-scaled.webp)

### Dropdown Field Options

**A. Element Label:** The field title users see on the form.

**B. Label Placement:** Set label position to **Default**, **Top**, **Right**, **Bottom**, **Left**, or **Hide Label**.

**C. Admin Field Label:** A label shown only to admins when viewing submissions.

**D. Placeholder:** Hint text shown when no option is selected. The default is **- Select -**.

**E. Options:** Manage the dropdown choices:

- Type each choice's label in its row. Click **Add Option** to add a row, and click the trash icon to remove one.
- Drag the handle on the left of a row to reorder the options.
- Click the circle in a row to make that option the default selection. Click **Clear Selection** to remove the default.
- Turn on **Enable Option Grouping** to sort the options into labeled groups. See [Option Grouping](#option-grouping) below.

**F. Show Values & Calc Values:** Check **Show Values** to give each option a separate value. The value is what Fluent Forms saves, while users see the label. Check **Calc Values** to give each option a number to use in [numeric calculations](/numeric-calculation).

**G. Bulk Edit / Predefined Data Sets:** Edit all options at once as text, or import predefined datasets (for example, countries or states) instead of adding each option manually.

**H. Shuffle the available options:** Randomize the option order for each visitor.

**I. Enable Searchable Smart Options:** Add a search box for long dropdown lists.

**J. Required:** Require a selection before submission. When it is on, a **Global Error Message** toggle appears. Leave it on to show the site-wide message (**This field is required** by default), or turn it off and enter a **Custom Error Message** for this field only. Learn more in [Error Message Customization](/error-message-customization).

![Dropdown field options settings](/images/form-fields/general-fields/dropdown-field/input-customization-1-scaled.webp)

### Option Grouping

**Option Grouping** organizes related choices under bold heading labels. The frontend renders them as native HTML optgroup blocks.

Under **Options**, turn on **Enable Option Grouping**. The flat options list becomes a grouped layout with **Group 1** and **Group 2**. Each group header shows how many options it holds. **Bulk Edit / Predefined Data Sets** is hidden while grouping is on.

#### Configure Groups and Options

- **Group Name:** Enter the non-selectable heading text (for example, *Group 1*, *Group 2*).
- **Options:** Edit the choices inside the group. Click **Add Option** to add a choice, and click the trash icon to remove one.
- **Delete group:** Remove the group and all the choices inside it.
- **Add Another Group:** Add a new group below the last one.
- **Reorder:** Drag the handle on a group header to reorder the groups. Click the arrow on a header to collapse or expand the group.

> [!Note]
> Turning **Enable Option Grouping** off flattens your structure. Grouped choices merge into a single list and group header labels are dropped.

![Dropdown option grouping settings](/images/form-fields/general-fields/dropdown-field/input-customization-2-scaled.webp)

### Advanced Options

**A. Autocomplete:** Choose a value that tells the browser what the field collects, so it can offer saved details. Options are **Automatic**, **off**, **None**, or a specific value. To learn more, read [Autocomplete for Form Fields](/autocomplete-for-form-fields).

**B. Dynamic Default Value:** Pre-fill the field using shortcodes. See [Dynamic Default Value in Fluent Forms](/dynamic-default-value).

**C. Container Class:** Custom CSS classes for the field wrapper.

**D. Element Class:** Custom CSS classes for the input field.

**E. Help Message:** Guidance text shown below the field.

**F. Name Attribute:** The HTML name attribute. You usually do not need to change this.

**G. Conditional Logic:** Show or hide the field based on other values. See [Set up Forms with Conditional Logic in Fluent Forms](/set-up-forms-with-conditional-logic).

![Dropdown advanced options](/images/form-fields/general-fields/dropdown-field/Advanced-options-05-3-scaled.webp)

## Embed the Form into Frontend

Click **Save**, then **Preview** to preview your changes.

Copy the form **Shortcode** and paste it into a page or post.

![Save and embed the form](/images/form-fields/general-fields/dropdown-field/Save-Form-06-3-scaled.webp)

## Preview of Added Dropdown Field

Here is a preview of the form with the **Dropdown** field.

![Dropdown field frontend preview](/images/form-fields/general-fields/dropdown-field/Preview-07-1.webp)
