---
description: "Connect MooSend with Fluent Forms to add form submissions to your MooSend mailing lists automatically and grow your subscriber list with every entry."
---

# Integrate MooSend

Integrating **MooSend** with **Fluent Forms** allows you to collect customer information and automatically add it to your MooSend subscriber list.

This article guides you through integrating **MooSend** with **Fluent Forms** on your WordPress site.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/_t1Cvo3EUtE" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

> [!Note]
> **MooSend** requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Enable MooSend Integration

First, go to **Integrations** in the **Fluent Forms Navbar**, search for **MooSend** in the search bar, and find the **MooSend** integration module.

Now, turn on the **Toggle** to enable **MooSend**. Then, click the **Manage** button next to it.

![Enabled Moosend Fluent Forms](/images/integrations/email-marketing/integrate-moosend/1.-Enabled-Moosend-scaled.webp)

Once you enable **MooSend**, Fluent Forms opens the **MooSend API Settings** page. It asks for the **MooSend API Key** of your **MooSend Account**.

![Moosend API Settings](/images/integrations/email-marketing/integrate-moosend/2.-MooSend-API-Settings-scaled.webp)

### Get the MooSend API Key

First, log in to your [MooSend Account](https://app.moosend.com/) and open the **More** dropdown from the top navbar.

Now, click **Settings** from the dropdown list.

![Settings Video Integrate MooSend](/images/integrations/email-marketing/integrate-moosend/3.-Settings-video-scaled.webp)

Then, click **API key** in the left sidebar, and you get your desired **API Key**.

Simply copy the **API Key** by clicking the **Copy** button. Or, to generate a new API Key, click the **Generate new API Key** button.

![Copy API Key](/images/integrations/email-marketing/integrate-moosend/4.-Copy-API-Key.webp)

## Connect MooSend with Fluent Forms

Then, return to the **MooSend API Settings** page. To open it, go to **Integrations** in the **Fluent Forms Navbar** and click **Manage** next to the module.

Paste the **API Key** you copied from **MooSend** into the **MooSend API Key** field. Finally, click the **Save** button to make your **MooSend Integration** module functional.

![Paste API Key](/images/integrations/email-marketing/integrate-moosend/5.-Paste-ApI-Key-scaled.webp)

Here, you can see that your **MooSend API integration is up and running**, and your MooSend is connected to Fluent Forms successfully.

You can verify or disconnect it anytime by clicking the **Verify connection again** or **Disconnect MooSend** button if needed.

![Verify Or Disconnect Button](/images/integrations/email-marketing/integrate-moosend/6.-Verify-or-Disconnect-button-scaled.webp)

## Integrate MooSend into Fluent Forms

First, go to **Forms** in the **Fluent Forms Navbar**, select the form where you want to integrate **MooSend**, and click **Configuration** in the form's top bar.

> [!Note]
> If you do not have a form yet, see [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Open Settings Integrate MooSend](/images/integrations/email-marketing/integrate-moosend/Open-Desired-Form-Settings-1-scaled.webp)

Once you are on the **Configuration** page, go to **Integrations & Add-ons** → **Integrations**, click the **Add New Integration** button, and select the **MooSend Integration** feed from the drawer.

![Add Integration Button Integrate MooSend](/images/integrations/email-marketing/integrate-moosend/7.-Add-new-Integration-button-scaled.webp)

Here, you find a required field to set a **Name** for your integration feed according to your preference.

Also, you must select a list from the **MooSend Mailing Lists** dropdown where you want to send the submitted form data.

![Moosend Mailing List](/images/integrations/email-marketing/integrate-moosend/8.-MooSend-Mailing-List-scaled.webp)

Once you select the mailing list, the feed settings open with these options:

1. **Enable This feed:** Keep this toggle on to ensure this integration feed remains enabled, so all the actions of this feed work properly.
2. **Name:** From here, you can change the name anytime if needed.
3. **MooSend Mailing Lists:** From here, you can change the MooSend mailing list anytime if needed.
4. **Map Fields:** Use the fields under this option to properly link your MooSend fields with the form fields. Select a form field for **Email Address**, which is required. You can easily select the value for **Name** using the **Shortcode Icon**.
5. **Double Opt-in:** Check **Enable Double Opt-in** if you want to validate the user information (specifically the user email) before adding the contact.
6. **Conditional Logics:** Check **Enable conditional logic** to run the MooSend integration only when your submission values match the conditions you set. To learn more, read the [Conditional Logic guide](/set-up-forms-with-conditional-logic).

Once the setup is done, finally, click the **Save** button. Your MooSend is now integrated into this specific form!

![Save Feed Button Integrate MooSend](/images/integrations/email-marketing/integrate-moosend/9.-Save-Feed-button-scaled-2.webp)

After a successful integration, you see that your **MooSend Integration Feed** is added to the list.

You can modify your feed anytime by clicking the **Edit** icon, duplicate it with the **Copy** icon, and delete it with the **Trash** icon. Also, you can disable or enable this feed anytime by turning the **Toggle** off or on.

![Added Moosend Integration Feed](/images/integrations/email-marketing/integrate-moosend/10.-Added-MooSend-Integration-Feed-scaled.webp)

### Preview of Integrated MooSend

Here, you can see a preview of the added MooSend contacts through the form entries.

From the **Entries** section of this particular form, you can see the new form submissions.

![Entries Newly Added Subscribers](/images/integrations/email-marketing/integrate-moosend/11.-Entries-of-newly-added-Subscribers-scaled.webp)

Now, go to your MooSend account, open **Audience** from the top navbar, and click **Email lists**. Then, open your list and click **View all members**.

And, you can see that the users who submitted forms in **Fluent Forms** are automatically added to the selected **MooSend Mailing List**.

![Preview Added Audiences Integrate MooSend](/images/integrations/email-marketing/integrate-moosend/12.-Preview-of-added-audiences-scaled.webp)

This way, you can easily integrate **MooSend** with **Fluent Forms**!
