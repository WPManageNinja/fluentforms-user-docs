---
description: "Connect SendFox with Fluent Forms to add form submissions to your SendFox mailing lists automatically and build your email list with every entry."
---

# Integrate SendFox

Integrating **SendFox** with **Fluent Forms** allows you to build your SendFox email list through the users of Fluent Forms.

This article guides you through integrating **SendFox** with **Fluent Forms** on your WordPress site.

> [!Note]
> **SendFox** requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Enable SendFox Integration

First, go to **Integrations** in the **Fluent Forms Navbar**, search for **SendFox** in the search bar, and find the **SendFox** integration module.

Now, turn on the **Toggle** to enable **SendFox**. Then, click the **Manage** button next to it.

![Enable Sendfox Integrate SendFox](/images/integrations/email-marketing/integrate-sendfox/1.-Enable-Sendfox-scaled.webp)

Once you enable **SendFox**, Fluent Forms opens the **SendFox API Settings** page. It asks for the **SendFox API Key** of your **SendFox Account**.

![Sendfox API Settings Page](/images/integrations/email-marketing/integrate-sendfox/2.-SendFox-API-Settings-page-scaled.webp)

### Get the SendFox API Key

First, log in to your [SendFox Account](https://sendfox.com/login), click the **menu icon** in the top right corner, and choose the **Settings** option.

![Sendfox Settings Page](/images/integrations/email-marketing/integrate-sendfox/3.-SendFox-Settings-page-scaled.webp)

Now, click **API tokens** from the left menu and click **Create New Token**.

![Create Token Fluent Forms](/images/integrations/email-marketing/integrate-sendfox/4.-Create-New-Token-scaled.webp)

Then, provide a **Name** for your API token and click the **Create** button.

![Provide Name Popup](/images/integrations/email-marketing/integrate-sendfox/5.-Provide-the-Name-popup-scaled.webp)

Finally, a popup appears with your API key. Click the **Copy** button to copy it, and then click **Done**.

> [!Warning]
> SendFox shows the API key only once. Once you close the popup, it is no longer visible, so store it safely.

![Copy API Key](/images/integrations/email-marketing/integrate-sendfox/6.-Copy-API-Key-1-scaled.webp)

## Connect SendFox with Fluent Forms

Then, return to the **SendFox API Settings** page. To open it, go to **Integrations** in the **Fluent Forms Navbar** and click **Manage** next to the module.

Paste the **API Key** you copied from **SendFox** into the **SendFox API Key** field. Finally, click the **Save** button to make your **SendFox Integration** module functional.

![Paste API Key](/images/integrations/email-marketing/integrate-sendfox/7.-Paste-API-Key-scaled-3.webp)

Here, you can see that your **SendFox API integration is up and running**, and your SendFox is connected to Fluent Forms successfully.

You can verify or disconnect it anytime by clicking the **Verify connection again** or **Disconnect SendFox** button if needed.

![Verify Or Disconnect Button](/images/integrations/email-marketing/integrate-sendfox/8.-Verify-or-Disconnect-button-scaled-2.webp)

## Integrate SendFox into Fluent Forms

First, go to **Forms** in the **Fluent Forms Navbar**, select the form where you want to integrate **SendFox**, and click **Configuration** in the form's top bar.

> [!Note]
> If you do not have a form yet, see [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Open Settings Integrate SendFox](/images/integrations/email-marketing/integrate-sendfox/9.-Open-desired-form-settings-2-scaled.webp)

Once you are on the **Configuration** page, go to **Integrations & Add-ons** → **Integrations**, click the **Add New Integration** button, and select the **SendFox Integration** feed from the drawer.

![Add Integration Dropdown Integrate SendFox](/images/integrations/email-marketing/integrate-sendfox/10.-Add-new-integration-dropdown--scaled.webp)

Here, you find a required field to set a **Name** for your integration feed according to your preference. Also, you must select the **SendFox Mailing List** from the dropdown where you want to send the submitted form data.

![Select Sendfox Mailing List Integrate SendFox](/images/integrations/email-marketing/integrate-sendfox/11.-Select-sendfox-mailing-list-scaled.webp)

Once you select the list, the feed settings open with these options:

1. **Enable This feed:** Keep this toggle on to ensure this integration feed remains enabled, so all the actions of this feed work properly.
2. **Name:** From here, you can change the name anytime if needed.
3. **SendFox Mailing Lists:** Using the **Arrow Icon**, you can select the SendFox mailing list where you want to add your contacts. You can also change this anytime if needed.
4. **Map Fields:** Use the fields under this option to properly link your SendFox fields with the form fields. Select a form field for **Email Address**, which is required. You can easily select the values for **First Name** and **Last Name** using the **Shortcode Icon**.
5. **Conditional Logic:** Check **Enable conditional logic** to run the SendFox integration only when your submission values match the conditions you set. To learn more, read the [Conditional Logic guide](/set-up-forms-with-conditional-logic).

Once the setup is done, finally, click the **Save** button. Your SendFox is now integrated into this specific form!

![Save Feed Button Integrate SendFox](/images/integrations/email-marketing/integrate-sendfox/12.-Save-Feed-button-scaled-2.webp)

After a successful integration, you see that your **SendFox Integration Feed** is added to the list.

You can modify your feed anytime by clicking the **Edit** icon, duplicate it with the **Copy** icon, and delete it with the **Trash** icon. Also, you can disable or enable this feed anytime by turning the **Toggle** off or on.

![Added Sendfox Integration Feed](/images/integrations/email-marketing/integrate-sendfox/13.-Added-SendFox-Integration-Feed-scaled.webp)

### Preview of Integrated SendFox

Here, you can see a preview of the added SendFox contacts through the form entries.

From the **Entries** section of this particular form, you can see the new form submissions.

![Entries Fluent Forms](/images/integrations/email-marketing/integrate-sendfox/14.-Form-Entries-scaled.webp)

Now, go to your SendFox account and open **Contacts** from the top navbar.

Finally, you can see that the users who submitted forms in **Fluent Forms** are automatically added to your contacts and the selected **SendFox** list, shown in the **Lists** column.

![Audience Tab Sendfox](/images/integrations/email-marketing/integrate-sendfox/15.-Audience-tab-of-SendFox-scaled.webp)

This way, you can easily integrate **SendFox** with **Fluent Forms**!
