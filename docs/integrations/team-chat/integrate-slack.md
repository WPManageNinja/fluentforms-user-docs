---
description: "Fluent Forms allows you to integrate with Slack to send preferred information as instant notifications to your Slack channel when a form is submitted."
---

# Integrate Slack

**Fluent Forms** connects to [Slack](http://slack.com) and sends instant notifications to your Slack channel when a form is submitted. You choose the information each notification includes. This guide shows you how to set up **Slack** in **Fluent Forms** on your **WordPress site**.

> [!Note]
> **Slack** is included in the free **Fluent Forms** plugin. The **Select Fields** option needs **Fluent Forms Pro**.

## Enable Slack Integration

Go to **Integrations** in the **Fluent Forms Navbar**, search for **Slack**, and turn on the **Toggle** to enable the **Slack** module.

![Enabled Slack Module](/images/integrations/team-chat/integrate-slack/1.-enabled-Slack-module-scaled.webp)

## Integrate Slack with Forms

Go to **Forms** in the **Fluent Forms Navbar**, select the form you want to connect to **Slack**, and open the **Configuration** tab.

> [!Note]
> If you do not have a form yet, see [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Open Settings Integrate Slack](/images/integrations/team-chat/integrate-slack/2.-Open-desired-Form-Settings-1-scaled.webp)

On the form's **Configuration** page, go to **Integrations & Add-ons** → **Integrations**, click **Add New Integration**, and select **Slack** from the drawer.

![Add New Slack Integration](/images/integrations/team-chat/integrate-slack/add-new-slack-integration.webp)

The feed settings open with these options:

- **Feed Name:** Enter a name for your Slack feed.
- **Slack Title:** Enter the text that appears as the notification title in your Slack channel.
- **Webhook URL:** Enter the **Webhook URL** of the Slack channel that receives the notification. To get it, follow the steps in [Get the Webhook URL from Slack](#getting-webhook-url-from-slack).
- **Select Fields (Pro):** Check the input fields whose information you want to send to the Slack channel. Check **Check all** to select every field at once.
- **Slack Footer message:** Enter the text that appears as the footer of the notification.

![Slack Feed Settings](/images/integrations/team-chat/integrate-slack/slack-feed-settings.webp)

### Getting Webhook URL from Slack

You need to create an app in Slack to get the Webhook URL.

1. Go to the [Slack API page](https://api.slack.com/apps?new_app=1) and click **Create an App** or Select **Starter app** and click **Continue**.

![From Scratch Fluent Forms](/images/integrations/team-chat/integrate-slack/5.-From-Scratch.webp)

2. Enter an **App name** you can find later, choose your **Workspace** from the dropdown list, and click **Review App**.

![App Name Create App Button](/images/integrations/team-chat/integrate-slack/6.-App-Name-Create-app-button.webp)

3. On the **Review your Starter app** screen, click **Create and Install**.

![Review Starter App](/images/integrations/team-chat/integrate-slack/review-starter-app.webp)

4. Choose your **Workspace** and click **Allow** to let the app access Slack.

![Allow App Access](/images/integrations/team-chat/integrate-slack/allow-app-access.webp)

5. Open the **Incoming Webhooks** page and turn on the **Toggle** button.
6. Scroll down to **Webhook URLs for Your Workspace** and click **Add New Webhook**.

![Incoming Webhooks Fluent Forms](/images/integrations/team-chat/integrate-slack/7.-Incoming-Webhooks-scaled.webp)

7. Select the Slack **Channel** that receives the notifications and click **Allow**.

![Select Channel Allow Button Integrate Slack](/images/integrations/team-chat/integrate-slack/8.-Select-desired-channel-Allow-button.webp)

Slack redirects you to the **Incoming Webhooks** page, where your **Webhook URL** appears. Click **Copy** to copy it.

![Copy Webhook URL](/images/integrations/team-chat/integrate-slack/9.-Copy-Webhook-URL-1.webp)

Return to the **Slack** feed in the form's **Configuration** → **Integrations & Add-ons** → **Integrations** page. Paste the **Webhook URL** you copied into the **Webhook URL** field, and fill in the other options, such as **Slack Title** and **Select Fields**. Then click **Save**. Slack is now connected to this form.

![Save Feed Button Integrate Slack](/images/integrations/team-chat/integrate-slack/3.-Save-Feed-button-scaled.webp)

The feed now appears in the list. Click the **Edit** icon to modify it, the **Duplicate** icon to copy it, or the **Trash** icon to delete it. Turn the **Toggle** off to disable the feed, and on to enable it again.

![Slack Feed List](/images/integrations/team-chat/integrate-slack/slack-feed-list.webp)

### Preview of Integrated Slack

You can see the form submissions that trigger Slack notifications in the **Entries** tab of the form. In this example, the form has three new **Form Submissions**.

![Entries Tab](/images/integrations/team-chat/integrate-slack/10.-Entries-tab-1-scaled.webp)

Open the **Slack Channel** you connected to see the notification messages for those entries.

![Preview Added Notifications Integrate Slack](/images/integrations/team-chat/integrate-slack/11.-Preview-of-added-notifications-1.webp)
