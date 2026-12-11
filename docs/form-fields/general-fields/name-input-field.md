---
description: "Name Input Field is a Fluent Form field used to collect a person's full name (first name, middle name, last name) without creating separate fields."
---

# Name Input Field

The **Name** field collects a person's full name (first, middle, and last name) without separate fields. By default, it includes First and Last Name fields. You can add a **Middle** Name.

This article shows you how to configure the **Name Input Field**.

## Adding the Name Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit, or click **Add Form** at the top right to create a new one.

![Add Name Input Field](/images/form-fields/general-fields/name-input-field/add-new-form-scaled.webp)

In the editor, click the **Plus Icon** and open the **General Fields** module. You can also find **General Fields** in the right sidebar under the **Input Fields** tab.

Click **Name Fields**, or drag and drop it into your editor.

![Name Input Field step](/images/form-fields/general-fields/name-input-field/new-scaled.webp)

## Customizing the Name Input Field

Hover over the field and click the **Pencil Icon**. The **Customize** tab opens on the right side with these options:

- Name Fields Options

- Advanced Options

![Customize](/images/form-fields/general-fields/name-input-field/Input-customization-02-scaled.webp)

### Name Fields Options

These options in the **Customize** tab configure the **Name** field.

**A. Admin Field Label:** The admin field label is a title shown only to admins. Use it to show a different label when admins view form submissions.

**B. Name Fields:** The Name field has three parts: **First Name**, **Middle Name**, and **Last Name**. Check a part to show it on the form. **First Name** and **Last Name** are checked by default. Click the arrow on the right of a part to open its settings.

- **First Name:** Adds a first name input to your form. It has these options:

- **Label:** Set the label for the First Name input.

- **Label Placement:** Set where the label of this input appears. The options are **Default**, **Top**, **Right**, **Bottom**, **Left**, and **Hidden**. New inputs use **Top**. **Default** uses your global label placement settings.

- **Default:** Set a fixed value, or use shortcodes to pre-fill the field dynamically. To learn more, read [Dynamic Default Value in Fluent Forms](/dynamic-default-value).

- **Placeholder:** Set the text shown while the field is empty, so users know what to enter. This is the HTML input placeholder attribute.

- **Help Message:** Add text that appears as a help message for the user.

- **Required:** Turn this on to stop users from submitting the form with this input empty.

The options for **Middle Name** and **Last Name** are the same as for **First Name**.

**C. Label Placement:** Set where the labels of the whole Name field appear. The options are **Default**, **Top**, **Right**, **Bottom**, **Left**, and **Hide Label**.

![Basic Option](/images/form-fields/general-fields/name-input-field/Basic-option-04-scaled.webp)

### Advanced Options

Advanced settings let you adapt the field to specific use cases.

**A. Container Class:** Add custom CSS classes to the field’s wrapper.

**B. Name Attribute:** The input field’s name attribute is the HTML equivalent of the same name. You do not need to change it.

**C. Conditional Logic:** Create rules that show or hide the field based on submission values. To learn more, read [Set up Forms with Conditional Logic in Fluent Forms](/set-up-forms-with-conditional-logic).

**D. Autocomplete:** Choose how browsers autofill the whole Name field. The options are **Automatic**, **off**, and **None**. **Automatic** gives each input its matching value, such as first name and last name. **off** turns off autofill for the field. **None** adds no attribute. To learn more, read [Autocomplete for Form Fields](/autocomplete-for-form-fields).

![Advanced Options](/images/form-fields/general-fields/name-input-field/Advanced-Options-05-scaled.webp)

## Embed the Form into the Front

Click **Save** to keep your changes. Click the **Preview** (eye) icon at the top right to see the form preview.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar. Under **Use a Shortcode**, click **Copy**, then paste the shortcode into that page or post.

![Save Name Input Field](/images/form-fields/general-fields/name-input-field/Save-Form-06-scaled.webp)

### Preview of Added Name Field

Here is the form with the **Name** field added.

![Preview Name Input Field](/images/form-fields/general-fields/name-input-field/Preview-Form-07.webp)
