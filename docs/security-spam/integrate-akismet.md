---
description: "Integrate Akismet with Fluent Forms to check form submissions for spam, protect your entries from spambots, and keep your contact lists clean."
---

# Integrate Akismet

Fluent Forms integrates with **Akismet** to protect your form entries from spambots and keep your contact lists spam-free. For more anti-spam options, use [Honeypot and reCAPTCHA spam protection](/spam-protection-with-honeypot-and-google-recaptcha). This guide shows you how to integrate **Akismet** with **Fluent Forms**.

## Installing & Activating Akismet

> [!Note]
> Before you start, install and activate the **Akismet** plugin on your WordPress site and connect it with your Akismet API key. The **Enable Akismet Integration** toggle shows even without the plugin, but Fluent Forms only checks submissions when Akismet is active and has an API key.

In the **WordPress Admin Panel**, go to **Plugins** in the left menu and click **Add New Plugin**. Search for **Akismet** with the **Search Plugins** box on the right.

Click **Install Now** to install the plugin.

![Install Akismat Fluent Forms](/images/security-spam/integrate-akismet/1.-Install-Akismat-scaled.webp)

Click **Activate** to activate the plugin.

![Active Akismet Fluent Forms](/images/security-spam/integrate-akismet/2.-Active-Akismet-scaled.webp)

## Integrating Akismet with Fluent Forms

Click the **Global Settings** (gear) icon at the top right, expand **Security & Privacy** in the left menu, and click **Built-in protections**.

- **Enable Akismet Integration:** Turn on the **Enable Akismet Integration** toggle to verify your form submissions with Akismet.

- **Spam Validation:** After you turn on the toggle, select what happens when a submission is marked as spam. Choose **Mark as Spam**, **Make the Form Submission as Failed**, or **Mark as Spam and Skip Processing**.

Click **Save** at the top right.

![Global Settings Miscellaneous Enable Akismet](/images/security-spam/integrate-akismet/3.-Global-Settings-Miscellaneous-Enable-Akismet-scaled.webp)
