---
description: "Connect CleanTalk with Fluent Forms using an Access Key or the CleanTalk plugin to check form submissions for spam and keep your entries clean."
---

# CleanTalk Spam Protection

Fluent Forms integrates with **CleanTalk**, an anti-spam service that checks your form submissions and helps block spambots.

This guide shows you two ways to connect CleanTalk:

- **Access Key:** Add your CleanTalk Access Key to Fluent Forms. This is the recommended method, and it does not need the CleanTalk plugin.
- **CleanTalk plugin:** Use the **Anti-Spam by CleanTalk** plugin if it is already active on your site.

You only need one method. If you set up both, Fluent Forms uses the Access Key.

## Connect with an Access Key

### Get Your Access Key

Log in to your [CleanTalk](https://cleantalk.org/register?product=anti-spam) account, or create one if you are new. Copy the **Access Key** from your CleanTalk dashboard.

### Add the Key to Fluent Forms

Click the **Global Settings** (gear) icon at the top right, expand **Security & Privacy** in the left sidebar, and click **CAPTCHA services**.

Turn on the switch on the **CleanTalk** card and set these options:

- **Access Key:** Paste the key from your CleanTalk account.
- **Spam Validation:** Choose [what happens to spam submissions](#choose-what-happens-to-spam).

Click **Save** at the top right. Fluent Forms checks the key with CleanTalk and saves it only if it is valid.

![CleanTalk Access Key and Spam Validation settings](/images/security-spam/cleantalk-spam-protection/cleantalk-access-key-settings-01.webp)

## Connect with the CleanTalk Plugin

### Install and Activate the Plugin

In the **WordPress Admin Panel**, go to **Plugins** in the left menu and click **Add New Plugin**. Search for **CleanTalk**, click **Install Now**, and then click **Activate**.

Add your Access Key in the CleanTalk plugin settings.

### Enable the Integration

Click the **Global Settings** (gear) icon at the top right, expand **Security & Privacy** in the left sidebar, and click **Built-in protections**.

Turn on the **Enable CleanTalk Integration** toggle, choose a **Spam Validation** option, and click **Save**.

![Enable CleanTalk Integration toggle in Built-in protections](/images/security-spam/cleantalk-spam-protection/enable-cleantalk-integration-02.webp)

> [!Note]
> The **Enable CleanTalk Integration** toggle stays disabled until the CleanTalk plugin is active and has a valid Access Key.

## Choose What Happens to Spam

Both methods have the same **Spam Validation** options:

- **Mark as Spam:** Saves the entry with the **Spam** status. Fluent Forms still processes the submission.
- **Make the Form Submission as Failed:** Rejects the submission and shows an error message. No entry is saved.
- **Mark as Spam and Skip Processing:** Saves the entry with the **Spam** status and skips all further actions, such as integrations.

For more ways to protect your forms, see [Spam Protection With Honeypot and Google reCAPTCHA](/spam-protection-with-honeypot-and-google-recaptcha) and [Integrate Akismet](/integrate-akismet).
