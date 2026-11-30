---
description: "Connect Kit (Former ConvertKit) with Fluent Forms to add form submissions to your Kit forms and subscriber list, tag contacts automatically, and grow your audience."
---

# Integrate Kit (Former ConvertKit)

Fluent Forms integrates with [Kit (Former ConvertKit)](https://kit.com), an email marketing tool that helps you collect customer information and automatically adds it to your Kit subscriber list through the users of Fluent Forms.

This article guides you through integrating **Kit (Former ConvertKit)** with **Fluent Forms** on your WordPress site.

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/1K5tYyIE9aQ" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

> [!Note]
> **Kit (Former ConvertKit)** requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Enable ConvertKit Integration

First, go to **Integrations** in the **Fluent Forms Navbar**, search for **ConvertKit** in the search bar, and find the **ConvertKit** integration module.

Now, turn on the **Toggle** to enable **ConvertKit**. Then, click the **Manage** button next to it.

![Enabled Convertkit Fluent Forms](/images/integrations/email-marketing/integrate-kit-former-convertkit/1.-Enabled-ConvertKit-scaled.webp)

Once you enable **ConvertKit**, Fluent Forms opens the **ConvertKit Settings** page. It asks for the **ConvertKit API Key** and **ConvertKit API Secret** of your **ConvertKit Account**.

![Convertkit API Key And Secret Key](/images/integrations/email-marketing/integrate-kit-former-convertkit/2.-ConvertKit-API-Key-and-Secret-Key-scaled.webp)

### Get the ConvertKit API Key and API Secret

First, log in to your [ConvertKit Account](https://app.kit.com/users/login) and click **Settings** at the bottom of the left sidebar.

![Convertkit Settings Fluent Forms](/images/integrations/email-marketing/integrate-kit-former-convertkit/3.-ConvertKit-Settings-scaled.webp)

Now, open **API keys** and select the **V3 (deprecated)** tab. Here, you get your desired **API Key** and **API Secret**. Simply copy them by clicking the **Copy** buttons.

![Copy API Keys](/images/integrations/email-marketing/integrate-kit-former-convertkit/4.-Copy-API-Keys.webp)

## Connect ConvertKit with Fluent Forms

Then, return to the **ConvertKit Settings** page. To open it, go to **Integrations** in the top bar and click **Manage** next to the module.

Paste the **API Key** and **API Secret** you copied from **ConvertKit** into the **ConvertKit API Key** and **ConvertKit API Secret** fields respectively.

Finally, click the **Save** button to make your **ConvertKit Integration** module functional.

![Paste API Keys](/images/integrations/email-marketing/integrate-kit-former-convertkit/5.-Paste-the-API-Keys-scaled.webp)

Here, you can see that your ConvertKit is connected to Fluent Forms successfully.

You can verify or disconnect it anytime by clicking the **Verify connection again** or **Disconnect ConvertKit** button if needed.

![Verifydisconnect Button Fluent Forms](/images/integrations/email-marketing/integrate-kit-former-convertkit/6.-VerifyDisconnect-button--scaled.webp)

## Integrate ConvertKit into Fluent Forms

First, go to **Forms** in the **Fluent Forms Navbar**, select the form where you want to integrate **ConvertKit**, and click **Configuration** in the form's top bar.

> [!Note]
> If you do not have a form yet, see [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Open Settings Integrate Kit (Former ConvertKit)](/images/integrations/email-marketing/integrate-kit-former-convertkit/Open-Desired-Form-Settings-3-scaled.webp)

Once you are on the **Configuration** page, go to **Integrations & Add-ons** → **Integrations**, click the **Add New Integration** button, and select the **ConvertKit Integration** feed from the drawer.

![Add Integration Button Integrate Kit (Former ConvertKit)](/images/integrations/email-marketing/integrate-kit-former-convertkit/7.-Add-New-Integration-button-scaled.webp)

Here, you find a required field to set a **Name** for your integration feed according to your preference. Also, you must select the **ConvertKit Form** from the dropdown where you want to send the submitted form data.

![Convertkit Dropdown Fluent Forms](/images/integrations/email-marketing/integrate-kit-former-convertkit/8.-ConvertKit-Form-dropdown-scaled.webp)

Once you select the form, the feed settings open with these options:

1. **Enable This feed:** Keep this toggle on to ensure this integration feed remains enabled, so all the actions of this feed work properly.
2. **Name:** From here, you can change the name anytime if needed.
3. **ConvertKit Form:** From here, you can change the ConvertKit form anytime if needed.
4. **Map Fields:** Use the fields under this option to properly link your ConvertKit fields with the form fields. Select a form field for **Email Address**, which is required. You can easily select the value for **First Name** using the **Shortcode Icon**.
5. **Contact Tags:** With this option, you can add tags to your ConvertKit contacts by selecting them from the **Select Tags** dropdown. Also, check **Enable Dynamic Tag Selection** to let ConvertKit add customized tags for specific contacts based on your submission values and the conditions you set.
6. **Conditional Logics:** Check **Enable conditional logic** to run the ConvertKit integration only when your submission values match the conditions you set. To learn more, read the [Conditional Logic guide](/set-up-forms-with-conditional-logic).

Once the setup is done, finally, click the **Save** button. Your ConvertKit is now integrated into this specific form!

![Save Feed Button Integrate Kit (Former ConvertKit)](/images/integrations/email-marketing/integrate-kit-former-convertkit/9.-Save-Feed-button-scaled.webp)

After a successful integration, you see that your **ConvertKit Integration Feed** is added to the list.

You can modify your feed anytime by clicking the **Edit** icon, duplicate it with the **Copy** icon, and delete it with the **Trash** icon.

Also, you can disable or enable this feed anytime by turning the **Toggle** off or on.

![Added Converkit Integration Feed](/images/integrations/email-marketing/integrate-kit-former-convertkit/10.-Added-ConverKit-Integration-feed-scaled.webp)

This way, you can easily integrate **ConvertKit** with **Fluent Forms**!
