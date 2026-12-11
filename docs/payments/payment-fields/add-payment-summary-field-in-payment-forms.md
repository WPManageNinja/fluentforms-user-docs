---
description: "The Payment Summary field allows users to view a summary of their total payments based on the selected items or products and you can use it in any form that has a payment item."
---

# Add Payment Summary Field in Payment Forms

The **Payment Summary** field shows users a summary of their total payment based on the items or products they select. You can use it in any form that has a payment item.

This article shows you how to add the **Payment Summary** field to your form in Fluent Forms.

## Add Payment Summary Field

Go to **Forms** in the Fluent Forms navbar and click the title of your payment form to open the form editor.

This guide uses an existing form to show the whole process.

![Open Payment Summary Field in](/images/payments/payment-fields/add-payment-summary-field-in-payment-forms/1.-Open-desired-form-3-scaled.webp)

On the **Editor** page, go to **Input Fields** in the right sidebar, open the **Payment Fields** module, and add the **Payment Summary** field.

> [!Note]
> The **Payment Fields** section appears only when the global **Payment Module** is on. See [How to Create a Payment Form With Fluent Form](/create-a-payment-form).

![Add Payment Summary Field](/images/payments/payment-fields/add-payment-summary-field-in-payment-forms/2.-Add-Payment-Summary-field-scaled.webp)

The **Payment Summary** field now appears in the form. To edit it, hover over the field and click the **Pencil Icon**.

The **Customize** tab opens on the right side with these options:

**1. Payment Summary**

**2. Advanced Options**

![Input Customization Tab](/images/payments/payment-fields/add-payment-summary-field-in-payment-forms/3.-Input-Customization-tab-scaled.webp)

### 1. Payment Summary

This tab has the following settings:

- **Empty Payment Selected Text:** Set the text to show when no payment item is selected yet. The text editor has an **Add Shortcodes** button to insert dynamic values.
- **Show close button for closing Payment Summary:** Check this box to add a close button, so users can hide the summary on the form.

![Payment Summary Customization](/images/payments/payment-fields/add-payment-summary-field-in-payment-forms/4.-Payment-Summary-customization--scaled.webp)

### 2. Advanced Options

The **Advanced Options** tab has these settings:

- **Conditional Logic:** Shows or hides the Payment Summary field based on submission values and your conditional logic rules. To learn more, see [Set Up Forms with Conditional Logic](/set-up-forms-with-conditional-logic).
- **Container Class:** Adds your custom CSS classes to the field's wrapper.

![Advanced Summary Options](/images/payments/payment-fields/add-payment-summary-field-in-payment-forms/5.-Advanced-Summary-options-scaled.webp)

After you customize the field, add the [Payment Method](/add-payment-method-field-in-payment-forms) field to collect payments. To collect recurring payments, add the [Subscription](/add-subscription-field-in-payment-forms) field.

> [!Note]
> Payment fields work only after you configure your gateway. See [Configure Payment Settings with Fluent Forms](/configure-payment-settings).

![Add Payment Method Field](/images/payments/payment-fields/add-payment-summary-field-in-payment-forms/6.-Add-Payment-Method-field-scaled.webp)

## Embed the Form into Frontend

Click **Save** to save your changes. To see a preview, click the **Preview** (eye) icon in the top bar of the form editor.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar. Under **Use a Shortcode**, click **Copy**, then paste the shortcode into that page or post.

![Save Button Payment Summary Field in](/images/payments/payment-fields/add-payment-summary-field-in-payment-forms/7.-Save-Form-button-scaled.webp)

### Preview of Payment Summary Field

The preview below shows the **Payment Summary** field in the payment form.

![Preview Payment Summary Field in](/images/payments/payment-fields/add-payment-summary-field-in-payment-forms/8.-Form-Preview-.webp)
