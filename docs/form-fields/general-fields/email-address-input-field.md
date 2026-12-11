---
description: "The Email Address Input Field is essential to any form. Fluent Forms allows you to produce an input field to take user addresses."
---

# Email Address Input Field

The **Email Address** field collects user email addresses. In [Fluent Forms](https://wordpress.org/plugins/fluentform/), you can add, customize, and validate this field.

This guide shows you how to configure the **Email Address** field.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/tHl7BE5sEAw" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Adding the Email Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit, or click **Add Form** at the top right to create a new one.

![Adding Fluent Forms](/images/form-fields/general-fields/email-address-input-field/adding-the-form-01-scaled.webp)

In the editor, click the **Plus Icon** and open the **General Fields** module. You can also find **General Fields** in the right sidebar under the **Input Fields** tab.

Click the **Email** field, or drag and drop it into your editor.

![Email Address Input Field step](/images/form-fields/general-fields/email-address-input-field/new-4-scaled.webp)

## Customizing the Email Address Input Field

Hover over the field and click the **Pencil Icon**. The **Customize** tab opens on the right side with these options:

- Email Field Options

- Advanced Options

![Customize](/images/form-fields/general-fields/email-address-input-field/input-customization-03-2-scaled.webp)

### Email Field Options

These options in the **Customize** tab configure the **Email Address** field.

**A. Element Label:** The field title users see when they fill out the **Email** field. Enter text that explains the purpose of the field.

**B. Label Placement:** Set where the label appears. The options are **Default**, **Top**, **Right**, **Bottom**, **Left**, and **Hide Label**. **Default** uses your global label placement settings.

**C. Admin Field Label:** The admin field label is a title shown only to admins. Use it to show a different label when admins view form submissions.

**D. Placeholder:** Set the text shown while the field is empty, so users know what to enter. This is the HTML input placeholder attribute.

**E. Required:** Turn this on to stop users from submitting the form with this field empty. When it is on, a **Global Error Message** toggle appears. Leave it on to show the site-wide message (**This field is required** by default), or turn it off and enter a **Custom Error Message** for this field only. Learn more in [Error Message Customization](/error-message-customization).

**F. Validate Email:** This toggle is on by default, so users see an error when they enter an invalid email address. The default message is **This field must contain a valid email**. Turn off its **Global Error Message** toggle to write your own message. Turn **Validate Email** off to skip this check. For real-time verification of deliverable addresses, see [Email Validation with Clearout](/email-validation-with-clearout).

![Basic Options](/images/form-fields/general-fields/email-address-input-field/Basic-Options-04-3-scaled.webp)

### Advanced Options

Advanced settings let you adapt the field to specific use cases.

**A. Autocomplete:** Choose a value that tells the browser what the field collects, so it can offer saved details. Options are **Automatic**, **off**, **None**, or a specific value. To learn more, read [Autocomplete for Form Fields](/autocomplete-for-form-fields).

**B. Default Value:** Set a fixed value, or use shortcodes to pre-fill the field dynamically. To learn more, read [Dynamic Default Value](/dynamic-default-value).

**C. Container Class:** Add custom CSS classes to the field’s wrapper.

**D. Element Class:** Add custom CSS classes to the input field.

**E. Help Message:** Add text that appears as a help message for the user.

**F. Validate as Unique:** Require the email address to be unique among all submissions of this form. When you check it, a **Validation Message for Duplicate** box appears (default: **Email address need to be unique.**). Users see this message if they enter an email that was already submitted. Learn more in [Unique Field Validation](/unique-field-validation).

**G. Prefix Label:** Add text that shows in the input field as a prefix.

**H. Suffix Label:** Add text that shows in the input field as a suffix.

**I. Name Attribute:** The input field’s name attribute is the HTML equivalent of the same name. You do not need to change it.

**J. Conditional Logic:** Create rules that show or hide the field based on submission values. To learn more, read [Set up Forms with Conditional Logic in Fluent Forms](/set-up-forms-with-conditional-logic). 

![Advanced Option](/images/form-fields/general-fields/email-address-input-field/Advanced-option-05-scaled.webp)

## Embed the Form into Frontend

Click **Save** to keep your changes. Click the **Preview** (eye) icon at the top right to see the form preview.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar. Under **Use a Shortcode**, click **Copy**, then paste the shortcode into that page or post.

![Save Email Address Input Field](/images/form-fields/general-fields/email-address-input-field/Save-Form-06-4-scaled.webp)

### Preview of Added Email Address Field

Here is the form with the **Email Address** field added.

![Preview Email Address Input Field](/images/form-fields/general-fields/email-address-input-field/Preview-08.webp)
