---
description: "Sometimes, you can display confirmation messages based on user input. Fluent Forms allows you to set up Conditional Confirmation Messages so that users…"
---

# Conditional Confirmation Message

Conditional confirmations show different confirmation messages based on what visitors enter (Pro). Set up **Conditional Confirmation Messages** so visitors get feedback that matches their answers. If you are new to confirmations, start with the [form submission confirmation message](/setup-form-submission-confirmation-message) setup.

This guide shows you how to set up a conditional confirmation message.

> [!Note]
> This feature is available in **Fluent Forms Pro**.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/IfU4TZzZhD8" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Access the Form Settings

Go to **Forms** in the top navbar. Click the title of the form where you want the conditional confirmation message to open its **Editor**.

In the form editor, click **Configuration** in the top bar. Open **Conditional Confirmation** under **Responses** in the left rail. The **Conditional Confirmations** page lists the confirmations you add. Each one has a toggle to turn it on or off, plus edit and delete icons.

![Confirmation Settings](/images/notifications-confirmations/confirmations/conditional-confirmation-message/Confirmation-Settings-01-scaled.webp)

## Add a New Confirmation Message

Click **Add Confirmation** in the top right corner. The **Add Confirmation** page opens.

![Add Confirmation Conditional Confirmation Message](/images/notifications-confirmations/confirmations/conditional-confirmation-message/Add-confirmation-02-scaled.webp)

Enter the details:

 **Confirmation Name:** Enter a name that describes the purpose of the confirmation.

 **Confirmation Type:** Choose where the confirmation message appears. There are three confirmation types:

   - **Same Page:** Displays the confirmation message on the same page as the form.
   - **To a Page:** Redirects the user to a specific page after form submission. Choose the page in **Select Page**.
   - **To a Custom URL:** Redirects the user to a custom URL after form submission. Enter it in **Custom URL**.

 **Message to Show:** Enter the custom message to display when the condition is met. You can also add a shortcode or an image to the message.

![Confirmation Message](/images/notifications-confirmations/confirmations/conditional-confirmation-message/confirmation-message-03-scaled.webp)

 For the **To a Page** and **To a Custom URL** types, you also see these fields:

   - **Pass Field Data Via Query String:** Check this box to add field values to the redirect URL. Enter the parameters in the **Redirect Query String** box that appears.
   - **Redirection Message:** Enter the text visitors see before the redirect.

![Pass String Query](/images/notifications-confirmations/confirmations/conditional-confirmation-message/pass-string-query-04.webp)

For example, select **To a Custom URL**, enter `https://example.com/thank-you` as the **Custom URL**, check **Pass Field Data Via Query String**, and enter `email={inputs.email}&phone={inputs.phone}` as the **Redirect Query String**.

This redirects the user to `https://example.com/thank-you?email=...&phone=...` and passes the values of the email and phone fields as query parameters. You can use these parameters on the thank-you page to show personalized information or run other actions.

**After Form Submission:** Choose what happens after the form is submitted. The options are **Hide Form** and **Reset Form**.

>[!Note]
> This option appears only when you select **Same Page** as the Confirmation Type.

### Enable Conditional Logic

Under **Conditional Logic**, check **Enable conditional logic** ([learn more about conditional logic](/set-up-forms-with-conditional-logic)). The sentence **Run this confirmation if All of the following match** appears. In the dropdown, select **All** if every condition must be met, **Any** if one condition is enough, or **Group** to build sets of conditions joined with OR.

Select the form field the condition depends on. For example, choose a rating or numeric input field.

Define the logic that must be met for the confirmation message to appear. The operators are:

- **equal** / **not equal:** Exact match or mismatch.

- **greater than** / **less than** / **greater than or equal** / **less than or equal:** Numerical comparison.

- **contains** / **do not contains:** The value includes, or does not include, a specific word or phrase.

- **starts with** / **ends with:** The value starts or ends with certain characters.

- **Regex Match:** The value matches a regular expression.

- **Equal to Data Length** / **Less than to Data length** / **Greater than to Data Length:** Compares the number of characters in the value.

Enter the value that triggers the message. For example, to show a message when the user's score is less than 3, set the logic to "less than 3."

To add more conditions, click the **plus (+)** icon on the right side of the condition row. To remove one, click its **trash** icon. Use the **{ }** icon in the value box to insert a smartcode.

Click **Save**.

![Confirmation Logic](/images/notifications-confirmations/confirmations/conditional-confirmation-message/confirmation-logic-05-scaled.webp)

Visitors now see the message that matches their input.
