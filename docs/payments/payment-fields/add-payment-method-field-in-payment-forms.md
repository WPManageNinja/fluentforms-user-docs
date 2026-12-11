---
description: "The Payment Method field allows you to create forms to accept Payments through different payment platforms."
---

# Add Payment Method Field in Payment Forms

The **Payment Method** field lets you create forms that accept **Payments** through different payment platforms. This article shows you how to add the **Payment Method** field to a form in Fluent Forms.

## Add Payment Method Field

Go to **Forms** in the Fluent Forms navbar and click the title of your **payment form** to open the form editor.

This guide uses an existing form to show the whole process.

![Open Payment Method Field in](/images/payments/payment-fields/add-payment-method-field-in-payment-forms/1.-Open-desired-form-scaled.webp)

On the **Editor** page, go to **Input Fields** in the right sidebar, open the **Payment Fields** module, and add the **Payment Method** field.

> [!Note]
> The **Payment Fields** section appears only when the global **Payment Module** is on. See [How to Create a Payment Form With Fluent Form](/create-a-payment-form).

![Add Payment Method](/images/payments/payment-fields/add-payment-method-field-in-payment-forms/2.-Add-Payment-Method-scaled.webp)

The **Payment Method** field now appears in the form. To edit it, hover over the field and click the **Pencil Icon**.

The **Customize** tab opens on the right side with these options:

**1. Payment Method**

**2. Advanced Options**

![Input Customization Fluent Forms](/images/payments/payment-fields/add-payment-method-field-in-payment-forms/3.-Input-Customization-scaled.webp)

### 1. Payment Method

This tab has several settings for the field. If you select only one payment method, Fluent Forms hides the field on the form and processes the payment with that method. The **Payment Method** tab has these options:

**A. Element Label**: The field title users see when they fill out the **Payment Method** field. Enter any text that helps users understand the field.

**B. Admin Field Label**: A field title shown only to admin users. Use it to show a different label when admins view the form submission.

**C. Label Placement**: Sets where the label appears. The options are **Top**, **Right**, **Bottom**, **Left**, **Hide** **Label**, and **Default.** **Default** uses your global label placement settings.

   - **Payment Methods:** Lists all the available payment platforms. Check the platforms you want to use to collect payments. Expand a platform to change its **Method Label**, the text users see for that option. If the form has a [Subscription](/add-subscription-field-in-payment-forms) field, a red warning appears under any platform that does not support subscriptions, such as Mollie.

> [!Note]
> Selected payment methods do not work until you complete payment configuration. See [Configure Payment Settings with Fluent Forms](/configure-payment-settings), then follow the guide for your gateway in the [Payments overview](/payments-overview).

**D. Default Value:** Enter a value to pre-populate the field. [View all the smart codes](/form-editor-smart-codes).

**E. Required**: Turn on the **Required** toggle to make the field mandatory for a successful form submission. Leave it off to keep the field optional.

![Payment Method Customization Option](/images/payments/payment-fields/add-payment-method-field-in-payment-forms/4.-Payment-Method-customization-option-scaled.webp)

### 2. Advanced Options

The **Advanced Options** tab has these settings:

**A. Name Attribute**: The HTML name attribute of the input field. You do not need to change it.

**B. Help Message**: Text shown to the user as a help message.

**C. Container Class**: Adds your custom CSS classes to the field's wrapper.

**D. Conditional Logic**: Shows or hides the Payment Method field based on submission values and your conditional logic rules. To learn more, see [Set Up Forms with Conditional Logic](/set-up-forms-with-conditional-logic).

![Advanced Options Fluent Forms](/images/payments/payment-fields/add-payment-method-field-in-payment-forms/5.-Advanced-Options-scaled.webp)

## Embed the Form into Frontend

Click **Save** to save your changes. To see a preview, click the **Preview** (eye) icon in the top bar of the form editor.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar. Under **Use a Shortcode**, click **Copy**, then paste the shortcode into that page or post.

![Save Payment Method Field in](/images/payments/payment-fields/add-payment-method-field-in-payment-forms/6.-Save-Form-scaled.webp)

### Preview of Payment Method Field

The preview below shows the **Payment Method** field in the payment form.

![Preview Payment Method Field in](/images/payments/payment-fields/add-payment-method-field-in-payment-forms/7.-Form-Preview.webp)
