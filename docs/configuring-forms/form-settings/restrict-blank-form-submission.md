---
description: "Fluent Forms allows you to prevent users from submitting blank forms, reduce spam, and ensure only meaningful entries are recorded."
---

# Restrict Blank Form Submission

Fluent Forms lets you stop users from submitting blank forms. This reduces [spam](/spam-protection-with-honeypot-and-google-recaptcha) and keeps only meaningful entries.

This guide shows you how to block blank form submissions.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/o8qrL2KKsyE" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Access Form Settings

Go to **Forms** in the top navbar and click the title of the form you want to protect from blank submissions.

![Select form](/images/configuring-forms/form-settings/restrict-blank-form-submission/form-settings-blank-form-01-scaled.webp)

Open the **Configuration** tab in the top bar and select **Scheduling & Restrictions** in the left rail. This panel also holds the [form restrictions](/form-restrictions-feature) entry-limit options.

![Scheduling and restrictions](/images/configuring-forms/form-settings/restrict-blank-form-submission/Scheduling-Restrictions-02-scaled.webp)

## Enable Empty Submission Blocking

Turn on the **Deny empty submission** toggle.

> [!Note]
> This option only works on forms that have no required fields. If a form has a required field, the required-field validation already stops blank submissions.

In **Message Shown Against on Empty Submission**, enter the message visitors see when they submit a blank form. The default is "Sorry, you cannot submit an empty form. Let's hear what you wanna say."

**For example:** "Please fill in at least one field before you submit." This message tells users why their submission was blocked.

Click **Save**.

![Deny empty submission](/images/configuring-forms/form-settings/restrict-blank-form-submission/customize-the-message-03-scaled.webp)

The screenshot below shows the preview of a blocked blank submission.

![Blank submission preview](/images/configuring-forms/form-settings/restrict-blank-form-submission/Preview-blank-restrict-form-04.webp)

Next, see [User Login Requirement](/user-login-requirement) to allow only logged-in users, or [Form Restrictions](/form-restrictions-feature) to limit the number of entries.
