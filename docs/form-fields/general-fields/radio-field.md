---
description: "The Radio Field in Fluent Forms allows users to select a single option from a predefined list."
---

# Radio Field

The **Radio Field** in **Fluent Forms** lets users select a **single option** from a predefined list. Use it for **multiple-choice questions, surveys, and single-option selections**.

This article shows you how to add the **Radio Field** to your form.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/fdMzDnwAa2w" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Adding Radio Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit to open the form editor.

![Editor Fluent Forms](/images/form-fields/general-fields/radio-field/Editor-Form-01-scaled.webp)

In the editor, click the **Plus Icon** and open the **General Fields** module. You can also find **General Fields** in the right sidebar under the **Input Fields** tab.

Click the **Radio Field**, or drag and drop it into your editor.

![Radio Field step](/images/form-fields/general-fields/radio-field/new-10-scaled.webp)

## Customizing the Radio Field

Hover over the field and click the **Pencil Icon**. The **Customize** tab opens on the right side with these options:

- Radio Field Options

- Advanced Options

![Customize](/images/form-fields/general-fields/radio-field/Input-customization-03-8-scaled.webp)

### Radio Field Options

These options in the **Customize** tab configure the **Radio Field.**

**A. Element Label:** The field title users see when they fill out the **Radio** field. Enter text that explains the purpose of the field.

**B. Label Placement:** Set where the label appears. The options are **Default**, **Top**, **Right**, **Bottom**, **Left**, and **Hide Label**. **Default** uses your global label placement settings.

**C. Admin Field Label:** The admin field label is a title shown only to admins. Use it to show a different label when admins view form submissions.

**D. Options:** Define the radio options:

- **Create Options:** Type each option's label in its row. Click **Add Option** to add a row, and click the trash icon to remove one.

- **Set Default Option:** Click the circle in a row to make that option the default selection. Click **Clear Selection** to remove the default.

- **Rearrange Options:** Drag the handle on the left of a row to reorder the options.

**E. Show Values, Calc Values & Photo:** Check **Show Values** to give each option a separate value. The value is what Fluent Forms saves, while users see the label. Check **Calc Values** to give each option a number to use in [numeric calculations](/numeric-calculation). Check **Photo** (Pro) to add an image to each option. See [Image Button Layout](#image-button-layout) below.

**F. Bulk Edit / Predefined Data Sets:** Edit all options at once as text, or choose a predefined data set (for example, countries or states) instead of adding each option manually. This button is hidden while **Calc Values** or **Photo** is checked.

**G. Layout:** Choose a layout for the options. Available layouts are **Default**, **Inline Layout**, **Button Type Styles**, **2-Column Layout**, **3-Column Layout**, **4-Column Layout**, and **5-Column Layout**.

**H. Shuffle the available options:** Check this to show the radio options in a random order to each user.

**I. Required:** Turn on **Required** to make users select an option before they submit. When it is on, a **Global Error Message** toggle appears. Leave it on to show the site-wide message (**This field is required** by default), or turn it off and enter a **Custom Error Message** for this field only. Learn more in [Error Message Customization](/error-message-customization).

**J. Enable "Other" Option (Pro):** Check this to add an **Other** choice where users type their own answer. You can then set the **Other Option Label** (default **Other**), the **Other Option Placeholder** (default **Please specify...**), and the **Other Option Required Message**. The message shows when a user selects **Other** and leaves the text box empty.

![Basic Options](/images/form-fields/general-fields/radio-field/Basic-options-04-8-scaled.webp)

### Advanced Options

Advanced settings let you adapt the field to specific use cases.

**A. Dynamic Default Value:** Set a fixed value, or use shortcodes to pre-fill the field dynamically. To learn more, read [Dynamic Default Value in Fluent Forms](/dynamic-default-value).

**B. Container Class:** Add custom CSS classes to the field’s wrapper.

**C. Help Message:** Add text that appears as a help message for the user.

**D. Name Attribute:** The input field’s name attribute is the HTML equivalent of the same name. You do not need to change it.

**E. Conditional Logic:** Create rules that show or hide the field based on submission values. To learn more, read [Set up Forms with Conditional Logic in Fluent Forms](/set-up-forms-with-conditional-logic). 

![Advanced Options](/images/form-fields/general-fields/radio-field/Advanced-option-05-1-1024x439.webp)

## Embedding the Form on Your Website

Click **Save** to keep your changes. Click the **Preview** (eye) icon at the top right to see the form preview.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar. Under **Use a Shortcode**, click **Copy**, then paste the shortcode into that page or post.

![Save Radio Field](/images/form-fields/general-fields/radio-field/Save-Form-06-9-scaled.webp)

### Preview of Radio Field

Here is the form with the **Radio** field added.

![Preview Radio Field](/images/form-fields/general-fields/radio-field/preview-07-4.webp)

### Image Button Layout

1. Check **Photo** (Pro) above the radio field’s options.
2. Add an image to each option with the image box that appears in each option row.

![Photo](/images/form-fields/general-fields/radio-field/Photo-08-1-scaled.webp)

3. Select **Button Type Styles** from the **Layout** dropdown.

![Button Layout Radio Field](/images/form-fields/general-fields/radio-field/button-layout-09-scaled.webp)

The radio field now shows clickable image options. The selected option is highlighted.

![Button Style Preview Radio Field](/images/form-fields/general-fields/radio-field/button-style-preview-10.webp)
