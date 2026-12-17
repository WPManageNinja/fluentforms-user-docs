---
description: "Protect your Fluent Forms from spam bots with Honeypot Security and Google reCAPTCHA, plus form rules that block logged-out and empty submissions."
---

# Spam Protection With Honeypot and Google reCAPTCHA

**Fluent Forms** offers **Honeypot Security** and **reCAPTCHA** to protect your form entries from spambots and keep your contact lists spam-free. This guide shows you how to set up **Spam Protection** with **Honeypot** **Security** and **reCAPTCHA**.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/w7xV1Mnt-EI" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Spam Protection using Honeypot

A honeypot is a decoy that traps bots. Enable this setting to apply honeypot security to all your forms.

A honeypot adds a hidden field to your form. Genuine users cannot see this field, but simple bots fill it out. The honeypot then identifies these bots and blocks their submissions.

Click the **Global Settings** (gear) icon at the top right, expand **Security & Privacy** in the left sidebar, and click **Built-in protections**.

Turn on the **Honeypot Security** toggle to protect your forms from spambots.

Click **Save** at the top right.

![Enable Honeypot From General Tab Global Settings Spam Protection With Honeypot](/images/security-spam/spam-protection-with-honeypot-and-google-recaptcha/1.-Enable-Honeypot-from-General-tab-of-global-Settings-scaled.webp)

> [!Note]
> **Honeypot** blocks bots but not manual spam. Use **reCAPTCHA** or **hCaptcha** for human-submitted spam. See [How to Integrate reCAPTCHA](/integrate-recaptcha) and [How to Integrate hCaptcha](/integrate-hcaptcha).

## Spam Protection using reCAPTCHA

**reCAPTCHA** is Google's **CAPTCHA** system. It uses machine learning to distinguish humans from bots and helps block spam submissions on your forms.

Click the **Global Settings** (gear) icon at the top right, expand **Security & Privacy**, and select **CAPTCHA services**.

Turn on the **Auto Load CAPTCHA** toggle at the top of the page. Then select **Google reCAPTCHA** under **CAPTCHA Type**. Fluent Forms then loads the selected CAPTCHA on all forms automatically. You can choose **Google reCAPTCHA**, **hCaptcha**, or **Turnstile**.

The **Auto Load CAPTCHA** toggle stays disabled until at least one of these services is set up and switched on. In **CAPTCHA Type**, you can only pick a service that is set up and switched on.

Click **Save** at the top right.

![Auto Load Captcha Toggle From General Tab Global Settings](/images/security-spam/spam-protection-with-honeypot-and-google-recaptcha/2.-Auto-load-CAPTCHA-toggle-from-General-tab-of-global-Settings-scaled.webp)

> [!Note]
> To enable this option, integrate **Google reCAPTCHA** with Fluent Forms first.

> [!Tip]
> If **Auto Load CAPTCHA** is on but the selected CAPTCHA service is not set up or is switched off, no CAPTCHA is added to your forms. The **CAPTCHA services** page shows a warning, and Fluent Forms shows an admin notice with a direct link to add the missing keys.

To integrate it, click the **Global Settings** (gear) icon at the top right, expand **Security & Privacy** in the left sidebar, click **CAPTCHA services**, and turn on the switch on the **Google reCAPTCHA** card.

Select the **reCAPTCHA Version**, enter the **Site Key** and **Secret Key**, and click **Save**.

> [!Note]
> To collect the **Site Key** and **Secret Key** for reCAPTCHA, see [How to Integrate reCAPTCHA with Fluent Forms](/integrate-recaptcha).

![reCAPTCHA Settings Fluent Forms](/images/security-spam/spam-protection-with-honeypot-and-google-recaptcha/3.-reCAPTCHA-Settings-scaled.webp)

## Other Built-in Protections

The **Built-in protections** page has more toggles:

- **Token Based Spam Protection:** Adds a token check to form submissions.
- **No-Conflict Mode:** Prevents conflicts caused by scripts from other plugins.
- **Akismet:** See [Integrate Akismet](/integrate-akismet).
- **CleanTalk:** **Enable CleanTalk Integration** requires the Anti-Spam by CleanTalk plugin. You can also connect CleanTalk without the plugin. Go to **Security & Privacy** > **CAPTCHA services**, turn on the switch on the **CleanTalk** card, and enter your **Access Key**. Choose what happens to spam under **Spam Validation**, then click **Save**. See [CleanTalk Spam Protection](/cleantalk-spam-protection).

## Spam protection in a specific Form

You can add an extra layer of spam protection inside any single form.

Go to **Forms** in the top navbar. Click the form you want to protect to open its **Editor**.

![Editor Fluent Forms](/images/security-spam/spam-protection-with-honeypot-and-google-recaptcha/4.-desired-Form-Editor-scaled.webp)

Click **Configuration** in the form's top bar, open **Scheduling & Restrictions** in the left menu, and turn on the [Require user to be logged in](/user-login-requirement) and **Deny empty submission** toggles.

- **Require user to be logged in:** Stops users who are not logged in from submitting the form.

- **Deny empty submission:** Stops the form from accepting empty submissions. Set the message users see in **Message Shown Against on Empty Submission**.

The same page also has **Restrict Form Submission**. Use it to block submissions by IP address, country, or keywords.

Click **Save**.

![Settings And Integration Tab Spam Protection With Honeypot](/images/security-spam/spam-protection-with-honeypot-and-google-recaptcha/5.-Settings-and-Integration-tab-in-a-form-scaled.webp)
