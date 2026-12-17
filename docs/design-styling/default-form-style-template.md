---
description: "Set a Default Style Template in Fluent Forms to apply the same custom CSS and Form Styler design to every new form you create."
---

# Default Form Style Template

The **Default Style Template** applies one design to every new form you create. Set your brand's look once in **Global Settings**, and you do not have to style each form from the start. You can still change the design of any single form later.

This guide shows you how to set up the template and apply it to new and imported forms.

## Enable the Default Style Template

Click the **Global Settings** (gear) icon at the top right, expand **General** in the left sidebar, and click **Default Style Template**. Turn on the **Default Style Template** toggle.

## Copy Styles from an Existing Form

If one of your forms already has the design you want, use it as the starting point.

Select the form from the **Copy Styles from Existing Form** dropdown and click **Copy Styles**. Fluent Forms copies the form's custom CSS and selected style theme. With **Fluent Forms Pro**, it also copies the [Form Styler](/official-form-styler) settings.

![Copy Styles from Existing Form dropdown](/images/design-styling/default-form-style-template/copy-styles-from-existing-form-01.webp)

> [!Note]
> Custom JavaScript is not part of the template. Add it to each form from [Custom CSS & JS](/stylingcustom-css).

## Customize the Template

Adjust the copied styles, or set up the template from scratch:

- **Custom CSS:** Add CSS rules for your new forms. Use `FF_ID` in place of a form ID, as in `.fluent_form_FF_ID`. Fluent Forms replaces it with the ID of each new form.
- **Form Styler Theme:** Select **Default** or **Inherit Theme Style**.
- **Include Form Styler Settings (Pro):** Check this option to add the Form Styler settings to the template.
- **Form Styler Styles (Json) (Pro):** Edit the Form Styler settings as JSON. This box appears when **Include Form Styler Settings** is checked.

Click **Save** at the top right.

![Default Style Template settings](/images/design-styling/default-form-style-template/customize-default-style-template-02.webp)

> [!Note]
> If the copied CSS contains a fixed form ID, such as `.fluent_form_40`, replace the number with `FF_ID`. Otherwise, the CSS does not style your new forms.

## Apply the Template to New Forms

After you save the template, Fluent Forms applies it to each new form automatically. Click **Add Form** on the **Forms** page, create your form, and open the preview to check the design.

The template does not change your existing forms.

## Apply the Template to Imported Forms

When you import forms, check **Apply default form style to imported forms** to give them the same design. This option appears only when the template is turned on. See [How to Import and Export Fluent Forms](/import-and-export-fluent-forms).

## Clear the Template

To remove the saved styles, click **Clear Default Style Template**, confirm with **Clear**, and click **Save**. New forms then use the standard Fluent Forms design. Forms that already use the template keep their styles.
