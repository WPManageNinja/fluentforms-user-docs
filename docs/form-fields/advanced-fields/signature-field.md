---
description: "The Signature field in Fluent Forms lets users sign a form with a finger, a stylus, or a mouse. Learn how to add and customize it."
---

# Signature Field

The **Signature** field lets users sign your form with a finger, a stylus, a touchpad, or a mouse. Use it for agreements, consent forms, and approvals. Fluent Forms saves each signature as an image with the form entry.

This guide shows you how to add and customize the **Signature** field in Fluent Forms.

> [!Note]
> The **Signature** field requires the **Fluent Forms Signature Add-on**, a separate plugin. You can get it from the [Signature Add-on page](https://wpmanageninja.com/products/signature-add-on-for-wp-fluentform/). Install and activate it in **Plugins → Add Plugin → Upload Plugin**. The field then appears in the form editor.

## Adding the Signature Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit to open the form editor.

> [!Note]
> If you have no forms yet, read [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

In the editor, click the **Plus Icon** and open the **Advanced Fields** module. You can also find **Advanced Fields** in the right sidebar under the **Input Fields** tab.

Click the **Signature** field, or drag and drop it into your editor.

## Customizing the Signature Field

Hover over the field and click the **Pencil Icon**. The **Customize** tab opens on the right with the field options and the **Advanced Options**.

### Signature Field Options

**A. Element Label:** The field title users see on the form. The default is **Signature**.

**B. Label Placement:** Set where the label appears. **Default** uses your **Global** label placement settings.

**C. Sign Instruction:** The short text under the signature pad. The default is **Sign Here**.

**D. Admin Field Label:** A label shown only to admins when they view form submissions.

**E. Required:** Turn on **Required** to make users sign before they submit the form.

### Advanced Options

**A. Name Attribute:** The name attribute of the input field. You do not need to change it.

**B. Pad Background Color:** The background color of the signature pad. The default is white.

**C. Border Color:** The color of the dashed border around the pad.

**D. Pen Color:** The color of the line that users draw. Choose a color that is easy to see on the pad background.

**E. Pen Size:** The thickness of the line. The default is **2**.

**F. Pad Height:** The height of the pad in pixels. The default is **200**. The width always follows the width of the form.

**G. Help Message:** Add text that helps users fill in the field.

**H. Container Class:** Add custom CSS classes to the field's wrapper.

**I. Element Class:** Add custom CSS classes to the field.

**J. Conditional Logic:** Create rules that show or hide the field based on submission values. To learn more, read [Conditional Logic documentation](/set-up-forms-with-conditional-logic).

Click **Save** to keep your changes.

## Signing the Form

Users draw their signature on the pad. With the icons below the pad, they can clear the signature, undo the last stroke, or redo it.

Click the **Preview** (eye) icon at the top right of the editor to try the field yourself.

![Form with the Signature field](/images/form-fields/advanced-fields/signature-field/signature-field-preview.webp)

After a user submits the form, open **Entries** to see the signature with the other answers. To learn more, read [Managing Entries](/managing-entries).
