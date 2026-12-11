---
description: "The Multiple Choice Field in Fluent Forms allows users to select one or multiple answers from a predefined list of options."
---

# Multiple Choice Field

The **Multiple Choice Field** in [Fluent Forms](https://wordpress.org/plugins/fluentform/) lets users select one or multiple answers from a predefined list of options. Use it for surveys, quizzes, product selection, and other cases where multiple answers may be valid.

This article shows you how to add the **multiple-choice** field to your form.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/G4Y9KxIsjQk" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Adding Multiple Choice Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit to open the form editor.

![Edit Multiple Choice Field](/images/form-fields/general-fields/multiple-choice-field/edit-form-01-4-scaled.webp)

In the editor, click the **Plus Icon** and open the **General Fields** module. You can also find **General Fields** in the right sidebar under the **Input Fields** tab.

Click the **Multiple Choice** field, or drag and drop it into your editor.

![Multiple Choice Field step](/images/form-fields/general-fields/multiple-choice-field/new-8-scaled.webp)

## Customizing the Multiple Choice Field

Hover over the field and click the **Pencil Icon**. The **Customize** tab opens on the right side with these options:

- Multiple Choice Options

- Advanced Options

![Customize](/images/form-fields/general-fields/multiple-choice-field/input-customization-03-6-scaled.webp)

### Multiple Choice Options

These options in the **Customize** tab configure the **Multiple Choice** field.

**A. Element Label:** The field title users see when they fill out the **Multiple Choice** field. Enter text that explains the purpose of the field.

**B. Label Placement:** Set where the label appears. The options are **Default**, **Top**, **Right**, **Bottom**, **Left**, and **Hide Label**. **Default** uses your global label placement settings.

**C. Admin Field Label:** The admin field label is a title shown only to admins. Use it to show a different label when admins view form submissions.

**D. Placeholder:** Set the text shown while the field is empty, so users know what to enter. This is the HTML input placeholder attribute.

**E. Options:** Create multiple choices for users to select from.

- **Enable Option Grouping:** Turn this on to organize your choices into labeled sections. Each group has a **Group Name**, its own **Options** with an **Add Option** button, and a **Delete group** link. Click **Add Another Group** below the last group to add one. **Bulk Edit / Predefined Data Sets** is hidden while grouping is on.

![Enable Option Grouping](/images/form-fields/general-fields/multiple-choice-field/enable-option-grouping.webp)

- **Add, Remove, or Edit Options:** Type each option's label in its row. Click **Add Option** to add a row, and click the trash icon to remove one.

- **Set Default Options:** Tick the box in a row to select that option by default. Click **Clear Selection** to remove the defaults.

- **Rearrange Options:** Drag the handle on the left of a row to reorder the options.

**F. Show Values / Calc Values:** Check **Show Values** to give each option a separate value that Fluent Forms saves, while users see the label. Check **Calc Values** to assign numeric values so you can perform [numeric calculations](/numeric-calculation).

![Basic Options](/images/form-fields/general-fields/multiple-choice-field/Basic-options-04-6-scaled.webp)

**G. Bulk Edit / Predefined Data Sets:** Opens the **Edit your options** window. Type one option per line as **LABEL:VALUE**, or click a predefined data set (for example, **Countries** or **U.S. States**), then click **Yes, Confirm!**.

![Bulk Edit Predefined Data Sets](/images/form-fields/general-fields/multiple-choice-field/bulk-edit-predefined-data-sets.webp)

**H. Shuffle the available options:** Check this so every user sees the options in a random order.

**I. Required:** Turn on **Required** to make users select an option before they submit. When it is on, a **Global Error Message** toggle appears. Leave it on to show the site-wide message (**This field is required** by default), or turn it off and enter a **Custom Error Message** for this field only. Learn more in [Error Message Customization](/error-message-customization).

**J. Max Selection:** Set the maximum number of options a user can select. Leave it blank for no limit. When you enter a number, a **Global Error Message** toggle appears for this rule (default **You have selected more options than allowed**).

**K. Min Selection:** Set the minimum number of options a user must select before submitting the form. Leave it blank for no minimum. When you enter a number, a **Global Error Message** toggle appears for this rule (default **Please select at least the minimum number of options**).

![Max and Min Selection](/images/form-fields/general-fields/multiple-choice-field/max-and-minimum.webp)

### Advanced Options

Advanced settings let you adapt the field to specific use cases.

**A. Autocomplete:** Choose a value that tells the browser what the field collects, so it can offer saved details. To learn more, read [Autocomplete for Form Fields](/autocomplete-for-form-fields).

**B. Dynamic Default Value:** Set a fixed value, or use shortcodes to pre-fill the field dynamically. To learn more, read [Dynamic Default Value in Fluent Forms](/dynamic-default-value).

**C. Container Class:** Add custom CSS classes to the field’s wrapper.

**D. Element Class:** Add custom CSS classes to the input field.

**E. Help Message:** Add text that appears as a help message for the user.

**F. Name Attribute:** The input field’s name attribute is the HTML equivalent of the same name. You do not need to change it.

**G. Conditional Logic:** Create rules that show or hide the field based on submission values. To learn more, read [Set up Forms with Conditional Logic in Fluent Forms](/set-up-forms-with-conditional-logic). 

![Advanced Options](/images/form-fields/general-fields/multiple-choice-field/Advance-doptions-05-scaled.webp)

## Embedding the Form into Frontend

Click **Save** to keep your changes. Click the **Preview** (eye) icon at the top right to see the form preview.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar. Under **Use a Shortcode**, click **Copy**, then paste the shortcode into that page or post.

![Save Multiple Choice Field](/images/form-fields/general-fields/multiple-choice-field/save-form-06-7-scaled.webp)

### Preview of Added Multiple Choice Field

Here is the form with the **Multiple Choice** field added.

> [!Tip]
> View entry data as charts and reports. See [Visual Representation of Form Entries in Fluent Forms](/visual-representation-of-form-entries).

![Preview Multiple Choice Field](/images/form-fields/general-fields/multiple-choice-field/Preview-07-3.webp)
