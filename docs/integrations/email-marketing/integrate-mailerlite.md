---
description: "Connect MailerLite with Fluent Forms to add form submissions to your MailerLite groups, map subscriber fields, and grow your email list automatically."
---

# Integrate MailerLite

Fluent Forms integrates [MailerLite](http://mailerlite.com), an email marketing tool that helps you grow your MailerLite subscriber list through the users of Fluent Forms.

This article guides you through integrating **MailerLite** with **Fluent Forms** on your WordPress site.

> [!Note]
> **MailerLite** requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Enable MailerLite Integration

First, go to **Integrations** in the **Fluent Forms Navbar**, search for **MailerLite** in the search bar, and open the **MailerLite** integration module.

Now, turn on the **Toggle** to enable **MailerLite**, then click the **Manage** button next to it.

![Enabled Mailerlite Fluent Forms](/images/integrations/email-marketing/integrate-mailerlite/1.-Enabled-MailerLite-scaled.webp)

Once you enable **MailerLite**, Fluent Forms opens the **MailerLite Settings** page. It asks for the **MailerLite API Key** of your **MailerLite Account**.

![Mailerlite Settings Fluent Forms](/images/integrations/email-marketing/integrate-mailerlite/2.-MailerLite-Settings-scaled.webp)

### Get the MailerLite API Key

First, log in to your [MailerLite Account](https://accounts.mailerlite.com/?lang=en), and don't forget to complete the profile setup so the API settings appear.

Now, click **Integrations** in the left sidebar and click the **Use** button of **API** under the **MailerLite API** section.

![Integrations Use Button](/images/integrations/email-marketing/integrate-mailerlite/3.-Integrations-Use-button-scaled.webp)

Click the **Generate new token** button.

![Generate Token Button](/images/integrations/email-marketing/integrate-mailerlite/4.-Generate-New-Token-button.webp)

Give your token a name, choose the IP restrictions you want, agree to the **Terms of Use**, and click the **Create token** button.

![Create Token Fluent Forms](/images/integrations/email-marketing/integrate-mailerlite/5.-Create-Token.webp)

Now, copy the API token by clicking the **Copy** button, or save it with the **Download** button. MailerLite shows the token only once, so store it safely.

![Copy API Token](/images/integrations/email-marketing/integrate-mailerlite/6.-Copy-API-Token.webp)

## Connect MailerLite with Fluent Forms

Then, return to the **MailerLite Settings** page. To open it, go to **Integrations** in the **Fluent Forms Navbar** and click **Manage** next to the module.

Paste the **API Key** you copied from **MailerLite** into the **MailerLite API Key** field and click the **Save** button to make it functional.

![Paste API Key](/images/integrations/email-marketing/integrate-mailerlite/7.-Paste-API-Key-1-scaled.webp)

You can see that your **MailerLite API integration is up and running**, and your MailerLite is connected to Fluent Forms successfully! Also, you can verify or disconnect it anytime by clicking the **Verify connection again** or **Disconnect MailerLite** button.

![Verifydisconnect Button Fluent Forms](/images/integrations/email-marketing/integrate-mailerlite/8.-VerifyDisconnect-button-scaled.webp)

## Integrate MailerLite with Forms

First, go to **Forms** in the **Fluent Forms Navbar**, select the form where you want to integrate **MailerLite**, and click **Configuration** in the form's top bar.

> [!Note]
> If you do not have a form yet, see [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Open Settings Integrate MailerLite](/images/integrations/email-marketing/integrate-mailerlite/Open-Desired-Form-Settings-6-scaled.webp)

Once you are on the **Configuration** page, go to **Integrations & Add-ons** → **Integrations**, click the **Add New Integration** button, and select the **MailerLite Integration** feed from the drawer.

![Add Integration Button Integrate MailerLite](/images/integrations/email-marketing/integrate-mailerlite/9.-Add-New-Integration-button-2-scaled.webp)

Here, you find a required field to set a **Name** for your integration feed according to your preference.

Also, you must select the **Group List** of **MailerLite** from the dropdown where you want to send the submitted form data.

![Group List Fluent Forms](/images/integrations/email-marketing/integrate-mailerlite/10.-Group-List-scaled.webp)

Once you select the list, the feed settings open with these options:

1. **Enable This feed:** Keep this toggle on to ensure this integration feed remains enabled, so all its actions work properly.
2. **Name:** From here, you can change the name anytime if needed.
3. **Group List:** From here, you can change the MailerLite list anytime if needed.
4. **Map Fields:** Use the fields under this option to properly link your MailerLite fields with the form fields. You can easily select the value for the form fields based on the MailerLite fields using the **Shortcode Icon**.
5. **Conditional Logics:** Check **Enable conditional logic** to run the MailerLite integration only when your submission values match the conditions you set. To learn more, read the [Conditional Logic guide](/set-up-forms-with-conditional-logic).
6. **Resubscribe:** If you check **Reactivate subscriber if value is checked**, a subscriber who previously unsubscribed from the MailerLite email list is reactivated (resubscribed) to the list.

![Feed Settings](/images/integrations/email-marketing/integrate-mailerlite/10.-Feed-Settings-scaled.webp)

Once the setup is done, click the **Save** button and your MailerLite is integrated into this specific form!

![Save Feed Button Integrate MailerLite](/images/integrations/email-marketing/integrate-mailerlite/11.-Save-Feed-button-2-scaled.webp)

After a successful integration, you see that your **MailerLite Integration Feed** is added to the list.

You can modify your feed anytime by clicking the **Edit** icon, duplicate it with the **Copy** icon, and delete it with the **Trash** icon. Also, you can disable or enable this feed anytime by turning the **Toggle** off or on.

![Added Mailerlite Integration Feed](/images/integrations/email-marketing/integrate-mailerlite/12.-Added-MailerLite-Integration-Feed-scaled.webp)

## Preview of Integrated MailerLite

Here, you can see a preview of the added MailerLite contacts through the form entries.

For example, you can see the new form submissions under the **Entries** tab of this particular form.

![Entries Tab Fluent Forms](/images/integrations/email-marketing/integrate-mailerlite/13.-Entries-tab-scaled.webp)

Now, go to **Subscribers** in the left sidebar of MailerLite, open the **Groups** tab, and click the **View group** button of the group you integrated with Fluent Forms.

![View Mailerlite Group](/images/integrations/email-marketing/integrate-mailerlite/14.-View-desired-MailerLite-Group-scaled.webp)

You can see that the users who submitted the form in Fluent Forms are automatically added to the selected **MailerLite Group**.

![Subscriber Email Fluent Forms](/images/integrations/email-marketing/integrate-mailerlite/15.-Subscriber-Email.webp)

Now, you can see the **Subscriber details** and **Activity** of a user by clicking the email address under the **Subscriber** column.

![Preview Added Contact Integrate MailerLite](/images/integrations/email-marketing/integrate-mailerlite/16.-Preview-of-added-contact.webp)

This way, you can easily integrate **MailerLite** with **Fluent Forms**!
