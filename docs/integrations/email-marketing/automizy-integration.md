---
description: "Automizy is a powerful email marketing service that allows you to collect, automate, and reach visitors to your site through its robust email templates…"
---

# Automizy Integration

**Automizy** is an email marketing service that lets you collect, automate, and reach visitors to your site with email templates and campaign tools. **Fluent Forms** connects your forms to any Automizy email list. This guide shows you how to connect your **Automizy** account to **[Fluent Forms Pro](/upgrade-to-pro-add-on)** and add an Automizy feed to a form.

## Enable Automizy Integration

Go to **Integrations** in the **Fluent Forms Navbar**, search for **Automizy**, and turn on the **Automizy** toggle. Then click **Manage** next to it.

![Integrations E2 B9 Test E2 Wordpress](/images/integrations/email-marketing/automizy-integration/Integrations-_E2_80_B9-Fluent-Forms-Test-_E2_80_94-WordPress-2.png)

Once you enable **Automizy**, Fluent Forms opens the **Automizy API Settings** page. It asks for the **Automizy API Token**.

![Integrations E2 B9 Test E2 Wordpress](/images/integrations/email-marketing/automizy-integration/Integrations-_E2_80_B9-Fluent-Forms-Test-_E2_80_94-WordPress-1-1.png)

### Get Your Automizy API Token

1. Log in to your [Automizy account](https://app.automizy.com/signin).
2. Go to **Settings** and click **API Token**.
3. Copy the **New API Token** that Automizy generates.

![Automizy API Fluent Forms](/images/integrations/email-marketing/automizy-integration/Automizy-api.png)

## Connect Automizy with Fluent Forms

1. Return to the **Automizy API Settings** page. To open it, go to **Integrations** in the top bar and click **Manage** next to the module.
2. Paste the **API Token** you copied from Automizy into the **Automizy API Token** field.
3. Click **Save** in the top right corner.

![Auto Fluent Forms](/images/integrations/email-marketing/automizy-integration/auto.png)

## Integrate Automizy Feed in Forms

1. Go to **Forms** in the **Fluent Forms Navbar**.
2. Select the form you want to connect to **Automizy** and open the **Configuration** tab.
3. Go to **Configuration** → **Integrations & Add-ons** → **Integrations**.
4. Click **Add New Integration** and select **Automizy Integration** from the **Add an integration** drawer.

![Integrations Fluent Forms](/images/integrations/email-marketing/automizy-integration/Form-Integrations-Fluent-Forms-1.png)

Then fill in the feed settings:

- **Feed Name:** Enter a name for the feed.
- **Automizy Mailing Lists:** Select the list that receives the contacts.
- **Primary Fields:** Map **Email Address**, **First Name**, and **Last Name** to your form fields.
- **Custom Fields:** Map extra Automizy fields to your form fields.
- **Tags:** Add tags as a comma-separated list. Check **Enable Dynamic Tag Input** to add tags based on your submission values.
- **Conditional Logics:** Turn on conditional logic if you need it. See [Fluent Forms Conditional Logic](/set-up-forms-with-conditional-logic).
- **Enable This feed:** Keep this toggle on at the top of the feed, then click **Save** in the top right corner.

![Automizy Feed Fluent Forms](/images/integrations/email-marketing/automizy-integration/Automizy-feed.png)
