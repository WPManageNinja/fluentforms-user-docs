---
description: "Connect iContact with Fluent Forms to automatically add form submissions to your iContact lists using a Custom API integration."
---

# Integrate iContact

Fluent Forms integrates [iContact](http://icontact.com), an email marketing platform that helps you collect customer information and automatically adds it to your iContact list through Fluent Forms submissions.

This article guides you through integrating **iContact** with **Fluent Forms** on your WordPress site.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/VR54k_Atnig" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

> [!Note]
> **iContact** requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Enable iContact Integration

First, go to **Integrations** in the **Fluent Forms Navbar**, search for **iContact** in the search bar, and find the **iContact** integration module.

Now, turn on the **Toggle** to enable **iContact**. Then, click the **Manage** button next to it.

![Enabled Icontact Fluent Forms](/images/integrations/email-marketing/integrate-icontact/1.-Enabled-iContact--scaled.webp)

Once you enable **iContact**, Fluent Forms opens the **iContact API Settings** page. It asks for the necessary information (**iContact Application Key, Account Email Address, API Password, Account ID,** and **Client Folder ID**) of your **iContact Account**.

> [!Note]
> If you do not have an iContact account, [create one here](https://www.icontact.com/).

![Icontact API Settings](/images/integrations/email-marketing/integrate-icontact/2.-iContact-API-Settings-scaled.webp)

### Get the iContact Credentials

First, log in to your [iContact Account](https://www.icontact.com/login/), click your **account name** in the top right corner, and click **Settings and Billing**.

![Settings Billing Option Integrate iContact](/images/integrations/email-marketing/integrate-icontact/3.-Settings-Billing-option-scaled.webp)

Click **iContact Integrations** from the **Settings and Billing** list.

![Icontact Integrations Option](/images/integrations/email-marketing/integrate-icontact/4.-iContact-Integrations-option.webp)

Click the **Create** button of **Custom API Integrations**.

![Custom API Integration Create Button](/images/integrations/email-marketing/integrate-icontact/5.-Custom-API-Integration-Create-button-scaled.webp)

Now, give your API a **Name** and **Description** under the **API Information** section, and click the **Save Changes** button to save the information.

Then, you get the required information for the integration. Simply copy all of it as the arrows show: **Application ID (AppId), Username / Email Address,** and **Password** under **Getting Connected**, and **Account ID** and **Client Folder ID** under **Account Information**.

> [!Warning]
> iContact shows the **Password** only once. Once you leave the page, it is no longer visible, so store it safely.

![Copy All Necessary Information](/images/integrations/email-marketing/integrate-icontact/6.-Copy-all-necessary-information.webp)

## Connect iContact with Fluent Forms

Then, return to the **iContact API Settings** page. To open it, go to **Integrations** in the **Fluent Forms Navbar** and click **Manage** next to the module.

Paste all the required information you copied from **iContact** into the respective fields (**Application ID** into **Application Key**, **Username / Email Address** into **Account Email Address**, **Password** into **API Password**, and then the **Account ID** and **Client Folder ID** fields).

Finally, click the **Save** button to make your **iContact Integration** module functional.

![Paste All Copied Information](/images/integrations/email-marketing/integrate-icontact/7.-Paste-all-copied-information-scaled.webp)

Here, you can see that your **iContact API integration is up and running**, and your iContact is connected to Fluent Forms successfully.

You can verify or disconnect it anytime by clicking the **Verify connection again** or **Disconnect iContact** button if needed.

![Verify Or Disconnect Button](/images/integrations/email-marketing/integrate-icontact/8.-Verify-or-Disconnect-button-scaled.webp)

## Integrate iContact into Fluent Forms

First, go to **Forms** in the **Fluent Forms Navbar**, select the form where you want to integrate **iContact**, and click **Configuration** in the form's top bar.

> [!Note]
> If you do not have a form yet, see [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Open Settings Integrate iContact](/images/integrations/email-marketing/integrate-icontact/Open-Desired-Form-Settings-2-scaled.webp)

Once you are on the **Configuration** page, go to **Integrations & Add-ons** → **Integrations**, click the **Add New Integration** button, and select the **iContact Integration** feed from the drawer.

![Add Integration Button Integrate iContact](/images/integrations/email-marketing/integrate-icontact/9.-Add-New-Integration-button-1-scaled.webp)

Here, you find a required field to set a **Name** for your integration feed according to your preference. Also, you must select the **iContact List** from the dropdown where you want to send the submitted form data.

![Icontct List](/images/integrations/email-marketing/integrate-icontact/10.-iContct-List-1-scaled.webp)

Once you select the list, the feed settings open with these options:

1. **Name:** From here, you can change the name anytime if needed.
2. **iContact List:** From here, you can change the iContact list anytime if needed.
3. **Map Fields:** Use the fields under this option to properly link your iContact fields with the form fields. You can easily select the value for the form fields based on the iContact fields using the **Shortcode Icon**.
4. **Conditional Logics:** This option allows the iContact integration to function conditionally based on your submission values and the conditional logic you set. To learn more, read the [Conditional Logic guide](/set-up-forms-with-conditional-logic).
5. **Enable This Feed:** Check this option to keep this integration feed enabled, so all the actions of this feed work properly.

Once the setup is done, finally, click the **Save** button. Your iContact is now integrated into this specific form!

![Save Feed Button Integrate iContact](/images/integrations/email-marketing/integrate-icontact/11.-Save-Feed-button-1-scaled.webp)

After a successful integration, you see that your **iContact Integration Feed** is added to the list.

You can modify your feed anytime by clicking the **Edit** icon, duplicate it with the **Copy** icon, and delete it with the **Trash** icon. Also, you can disable or enable this feed anytime by turning the **Toggle** off or on.

![Added Icontact Integration Feed](/images/integrations/email-marketing/integrate-icontact/12.-Added-iContact-Integration-Feed-1-scaled.webp)

### Preview of Integrated iContact

Here, you can see a preview of the added iContact contacts through the form entries.

From the **Entries** section of this particular form, you can see four form submissions.

![Entries Fluent Forms](/images/integrations/email-marketing/integrate-icontact/13.-New-form-Entries-1-scaled.webp)

Now, go to **Contacts** in the left sidebar of iContact, open the **Lists** tab, and use the **Three-Dot Icon** to click **View Subscriber** for the list you integrated with Fluent Forms.

![View Subscriber Icontact](/images/integrations/email-marketing/integrate-icontact/14.-View-Subscriber-in-iContact-scaled.webp)

And, you can see that the users who submitted forms in **Fluent Forms** are automatically added to the selected **iContact Contact List**.

![Preview Newly Added Contacts Integrate iContact](/images/integrations/email-marketing/integrate-icontact/15.-Preview-of-newly-added-contacts-scaled.webp)

This way, you can easily integrate **iContact** with **Fluent Forms**!
