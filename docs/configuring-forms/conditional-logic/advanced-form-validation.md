---
description: "Use Advanced Form Validation in Fluent Forms Pro to accept or reject submissions based on your own rules and show a custom error message."
---

# Advanced Form Validation

**Advanced Form Validation** (Pro) lets you set rules that decide whether Fluent Forms accepts or rejects a submission. Use it to control data quality and stop unwanted or spam entries.

This guide shows you how to turn on advanced validation and set up your rules.

> [!Note]
> **Advanced Form Validation** requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Enable Advanced Form Validation

Go to **Forms** in the top navbar and click the title of your form to open its **Editor**.

Click **Configuration** in the top bar, expand **Security & Validation** in the left menu, and select **Advanced Validation**. Turn on the **Enable Advanced Form Validation** toggle.

![Enable Advanced Form Validation toggle](/images/configuring-forms/conditional-logic/advanced-form-validation/enable-advanced-form-validation-01.webp)

## Set the Conditions

Under **Conditional logic**, choose how Fluent Forms matches your conditions:

- **All:** Every condition must match.
- **Any:** At least one condition must match.
- **Group:** Create groups of conditions. All conditions inside one group must match, and only one group needs to match.

Then set up each condition:

- **Field:** Select the form field to check.
- **Operator:** Select how to compare the value, such as **equal**, **contains**, **starts with**, or **greater than**. Advanced operators check the length of the data or match a regex pattern.
- **Value:** Enter the value to compare with. Click the **{ }** icon to use the value of another field.

Click the **+** icon to add another condition, or the trash icon to remove one.

## Choose the Validation Type

**Validation Type** decides what happens when the conditions match:

- **Fail the submission:** Rejects the submission when the conditions match.
- **Let the form submit:** Accepts the submission only when the conditions match. All other submissions are rejected.

The line below these options sums up the result of your selection.

## Add an Error Message

In **Error Message**, enter the text users see when their submission is rejected. If you leave it empty, users see "Form validation has been failed".

Click **Save** at the top right.

![Conditions, Validation Type, and Error Message settings](/images/configuring-forms/conditional-logic/advanced-form-validation/configure-validation-rules-02.webp)

**For example:** To block links in a **Summary** field, set the condition to **Summary** **contains** `http` and select **Fail the submission**. Anyone who adds a link sees your error message, and the form is not submitted.

> [!Tip]
> Submit a test entry that matches your conditions and one that does not. This confirms that your rules work as you expect.

Next, see [Unique Field Validation](/unique-field-validation) to stop duplicate values, or [Error Message Customization](/error-message-customization) to change the messages of single fields.
