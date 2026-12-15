---
description: "The Unique Field Validation feature in Fluent Forms ensures that specific fields accept unique data, preventing duplicate submissions."
---

# Unique Field Validation

The **Unique Field Validation** feature in Fluent Forms ensures that specific fields accept unique data, which prevents duplicate submissions. It checks each value against previous submissions of the same form only. Use it to limit a form to one submission per email address or other unique identifier.

This guide shows you how to set unique field validation for email and text fields, and how to make a phone field unique with a short code snippet.

## Access Validate as Unique

Go to **Forms** in the top navbar and click the title of your form to open its **Editor**.

>[!Note]
>If you do not have any existing forms, read [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms) documentation to create a new one.

Click the field, open the **Customize** tab, and expand **Advanced Options**. Scroll down and enable **Validate as Unique**. This option is available for the [Email Address](/email-address-input-field) and [Simple Text](/adding-a-simple-text-input-field) fields.

![Validate as Unique option in Advanced Options](/images/configuring-forms/conditional-logic/unique-field-validation/unique-validation-form-scaled.webp)

## Customizing the Validation Message

When **Validate as Unique** is on, a **Validation Message for Duplicate** field appears. Enter the message visitors see when they submit duplicate data. For other messages, see [Error Message Customization](/error-message-customization).

Click **Save**.

## Make a Phone Field Unique

The [Phone/Mobile field](/phonemobile-input-field) (Pro) does not have the **Validate as Unique** option. To block duplicate phone numbers, add the code below to your child theme's **functions.php** file or a code snippets plugin.

```php
add_filter('fluentform/validate_input_item_phone', function ($error, $field, $formData, $fields, $form) {
    $formId = 13; // Replace with your form ID
    $fieldName = 'phone'; // Replace with the Name Attribute of your field

    if ($error || (int) $form->id !== $formId || $field['name'] !== $fieldName || empty($formData[$fieldName])) {
        return $error;
    }

    $exists = wpFluent()->table('fluentform_entry_details')
        ->where('form_id', $formId)
        ->where('field_name', $fieldName)
        ->where('field_value', $formData[$fieldName])
        ->first();

    return $exists ? ['This phone number has already been used.'] : $error;
}, 10, 5);
```

Change these values to match your form:

- **`$formId`:** Enter the ID of your form.
- **`$fieldName`:** Enter the **Name Attribute** of your phone field. You can find it under **Advanced Options** in the **Customize** tab.
- **Error message:** Replace `This phone number has already been used.` with your own text.

> [!Tip]
> Submit the form twice with the same phone number. The second submission shows your error message and is not saved.

To accept or reject submissions based on other rules, see [Advanced Form Validation](/advanced-form-validation).
