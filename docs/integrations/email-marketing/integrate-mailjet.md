---
description: "Connect Mailjet with Fluent Forms to add form submissions to your Mailjet contacts automatically, automate email marketing, and manage subscribers effortlessly."
---

# Integrate Mailjet

Integrating **Mailjet** with **Fluent Forms** helps you automate email marketing, manage subscribers, and streamline email campaigns effortlessly.

This article guides you through integrating **Mailjet** with **Fluent Forms** on your WordPress site.

> [!Note]
> **Mailjet** requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Enable Mailjet Integration

First, go to **Integrations** in the **Fluent Forms Navbar**, search for **Mailjet** in the search bar, and find the **Mailjet** integration module.

Now, turn on the **Toggle** to enable **Mailjet**. Then, click the **Manage** button next to it.

![Enable Mailjet Integrate Mailjet](/images/integrations/email-marketing/integrate-mailjet/1.-Enable-Mailjet--scaled.webp)

Once you enable **Mailjet**, Fluent Forms opens the **Mailjet Settings** page. It asks for the **API Key** and the **Secret Key** of your **Mailjet Account**.

> [!Tip]
> Click the **Here** link at the top of **Mailjet Settings** to open the page where you get your API credentials.

![Mailjet Settings Fluent Forms](/images/integrations/email-marketing/integrate-mailjet/2.-Mailjet-Settings-scaled.webp)

### Get the Mailjet API and Secret Key

To learn how to get the **API Key** and **Secret Key** from **Mailjet**, follow the step-by-step process below.

> [!Note]
> If you do not have a Mailjet account, [create one here](https://www.mailjet.com/).

First, log in to your [Mailjet Account](https://app.mailjet.com/signin?redirect=aHR0cHM6Ly9hcHAubWFpbGpldC5jb20vfDI0fDgyMzU3ZDFmMWE4Y2NjMjc4ZWRhMzI0MDUzZTNlMjY0), click your **profile** in the top right corner, open the dropdown list with the **Arrow Icon**, and click **Account settings**.

![Account Settings Fluent Forms](/images/integrations/email-marketing/integrate-mailjet/3.-Account-Settings-scaled.webp)

Now, find the **REST API** section and click **API Key Management (Primary and subaccount)**.

![Rest API Key API Key Management](/images/integrations/email-marketing/integrate-mailjet/4.-Rest-API-Key-API-Key-Management-scaled.webp)

Once you are on the **API Key Management** page, you find your **API Key** under **Primary API Key**.

Now, to get the **Secret Key**, click the **Generate Secret Key** button on the right side.

![Generate Secret Key Button](/images/integrations/email-marketing/integrate-mailjet/5.-Generate-Secret-Key-button-scaled.webp)

Then, copy the **API Key** and **Secret Key** by clicking the **Copy Icon** next to each, and click the **Done** button.

> [!Warning]
> Mailjet shows the **Secret Key** only once. Once you close this window, it is no longer visible, so store it safely. You can reset it later if needed.

![Copy API And Secret Key](/images/integrations/email-marketing/integrate-mailjet/6.-Copy-API-and-Secret-Key.webp)

## Connect Mailjet with Fluent Forms

Then, return to the **Mailjet Settings** page. To open it, go to **Integrations** in the **Fluent Forms Navbar** and click **Manage** next to the module.

Paste the **API Key** and **Secret Key** you copied from **Mailjet** into the **Mailjet API Key** and **Mailjet Secret Key** fields respectively.

Finally, click the **Save** button to make your **Mailjet Integration** module functional.

![Paste API Keys](/images/integrations/email-marketing/integrate-mailjet/7.-Paste-API-Keys-scaled.webp)

Here, you can see that your **Mailjet API integration is up and running**, and your Mailjet is connected to Fluent Forms successfully.

You can verify or disconnect it anytime by clicking the **Verify connection again** or **Disconnect Mailjet** button if needed.

![Verify Or Disconnect Mailjet](/images/integrations/email-marketing/integrate-mailjet/8.-verify-or-Disconnect-Mailjet-scaled.webp)

## Integrate Mailjet into Fluent Forms

First, go to **Forms** in the **Fluent Forms Navbar**, select the form where you want to integrate **Mailjet**, and click **Configuration** in the form's top bar.

> [!Note]
> If you do not have a form yet, see [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Open Settings Integrate Mailjet](/images/integrations/email-marketing/integrate-mailjet/9.-Open-desired-form-Settings-1-scaled.webp)

Once you are on the **Configuration** page, go to **Integrations & Add-ons** → **Integrations**, click the **Add New Integration** button, and select the **Mailjet Integration** feed from the drawer.

![Add Integration Dropdown Integrate Mailjet](/images/integrations/email-marketing/integrate-mailjet/10.-Add-new-integration-dropdown-1-scaled.webp)

Here, you find a required field to set a **Feed Name** for your integration feed according to your preference. Also, you must select a **Mailjet Service** from the dropdown to which you want to send the submitted form data.

![Mailjet Services Dropdown](/images/integrations/email-marketing/integrate-mailjet/10.-Mailjet-Services-dropdown-scaled.webp)

Once you select the service, the feed settings open with these options:

1. **Enable This feed:** Keep this toggle on to ensure this integration feed remains enabled, so all the actions of this feed work properly.
2. **Feed Name:** From here, you can change the name anytime if needed.
3. **Mailjet Services:** From here, you can change the Mailjet service anytime if needed. Mailjet offers three services: **Contact**, **Template**, and **Send Email**. The steps here cover **Contact**.
4. **Exclude the contact:** Select **Yes** or **No** to choose whether the contact is added to the exclusion list or not.
5. **Contact Email:** Use this field to map the Mailjet contact's email field with the form's email field. You can easily select the value using the **Shortcode Icon**.
6. **Contact Name:** Use this field to map the Mailjet contact's name field with the form's name field. You can easily select the value using the **Shortcode Icon**.
7. **Conditional Logics:** Check **Enable conditional logic** to run the Mailjet integration only when your submission values match the conditions you set. To learn more, read the [Conditional Logic guide](/set-up-forms-with-conditional-logic).

Once the setup is done, finally, click the **Save** button. Your Mailjet is now integrated into this specific form!

![Save Feed Integrate Mailjet](/images/integrations/email-marketing/integrate-mailjet/11.-Save-Feed--scaled.webp)

After a successful integration, you see that your **Mailjet Integration Feed** is added to the list.

You can modify your feed anytime by clicking the **Edit** icon, duplicate it with the **Copy** icon, and delete it with the **Trash** icon. Also, you can disable or enable this feed anytime by turning the **Toggle** off or on.

![Added Mailjet Integration Feed](/images/integrations/email-marketing/integrate-mailjet/12.-Added-Mailjet-Integration-Feed--scaled.webp)

### Preview of Integrated Mailjet

Here, you can see a preview of the added Mailjet contacts through the form entries.

From the **Entries** tab of this particular form, you can see four new form submissions.

![Entries Fluent Forms](/images/integrations/email-marketing/integrate-mailjet/13.-Form-Entries-1-scaled.webp)

Now, go to your Mailjet account, open **Contacts** in the left sidebar, and click the **All Contacts** tab.

And, you can see that the users who submitted forms in **Fluent Forms** are automatically added to your **Mailjet Contacts**.

![Mailjet Contact Preview](/images/integrations/email-marketing/integrate-mailjet/14.-Mailjet-Contact-Preview-scaled.webp)

This way, you can easily integrate **Mailjet** with **Fluent Forms**!
