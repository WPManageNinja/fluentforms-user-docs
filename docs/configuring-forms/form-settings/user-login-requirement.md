---
description: "The User Login Requirement feature lets you restrict a form so only logged-in WordPress users can view and submit it."
---

# User Login Requirement

The **User Login Requirement** feature lets you restrict a form so only logged-in WordPress users can view and submit it. Visitors who are not signed in do not see the form. They see a custom message in its place.

This guide shows you how to enable and customize the login requirement in Fluent Forms.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/ISKIlYzQ__U" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Select your form

Go to **Forms** in the top navbar and click the title of the form you want to protect.

![Select form](/images/configuring-forms/form-settings/user-login-requirement/user-login-form-01-scaled.webp)

## Enable login requirement

Open the **Configuration** tab and go to **Scheduling & Restrictions**. Turn on **Require user to be logged in**. The same panel also controls [form restrictions](/form-restrictions-feature) and scheduling.

![Login requirement toggle](/images/configuring-forms/form-settings/user-login-requirement/user-login-reqiurement-02-scaled.webp)

## Customize logged-out message

Enter the message in **Require Login Message**. Visitors who are not logged in see this message instead of the form. The message is plain text. Fluent Forms removes any HTML tags when you save, so you cannot add a clickable login link here. The default is "You must be logged in to submit the form."

**For example:** "You must be logged in to submit this form. Please log in or register to continue."

This text prompts users to sign in or create an account before they submit the form. To let visitors register from a form, see [How to Create a WordPress User Registration Form](/create-a-wordpress-user-registration-form).

Click **Save**.

Next, see [Form Restrictions](/form-restrictions-feature) to limit how many entries each user can submit.
