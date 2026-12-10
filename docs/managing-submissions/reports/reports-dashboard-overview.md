---
description: "The Reports dashboard gives you a visual overview of your form submission data and performance."
---

# Reports Dashboard Overview

The **Reports** dashboard gives you a visual overview of your form submission data and performance. Use these analytics to understand trends, track engagement, and monitor your forms at a glance.

## Accessing the Report Dashboard

In your WordPress dashboard, go to **Fluent Forms** > **Reports** in the top menu bar. The **Overview** tab opens first. This tab is your main summary page.

## Filtering Your Report Data

Global filters at the top of the **Reports** page refine the data in all charts.

- **All Forms:** View data for all of your forms, or select a specific one.
- **Date Range:** Select a predefined time period (for example, Last 6 months) or set a custom date range. By default, the reports show the last 30 days, based on your site's timezone.
- **Download report:** Click **Download report** to save the current report as a PDF. This button appears when the [Fluent Forms PDF Generator](/pdf-module) add-on is active.

### Overview

The cards at the top of the dashboard summarize essential activity.

- **Total Submissions:** The total number of entries received within the selected date range.
- **Spam Submissions:** The count of form entries flagged as spam.
- **Unread Submissions:** The number of new entries you have not yet viewed.
- **Created Forms:** The total number of forms you have created.

![Reports Dashboard Overview step](/images/managing-submissions/reports/reports-dashboard-overview/01-scaled-3.webp)

### Understand Charts and Graphs

The dashboard has several charts to help you interpret your form data.

**Overview Chart:** Shows submission trends over time. Use the **bar** and **line** icons to switch the chart style. Toggle the view between **Submissions** data (including Unread, Read, Spam, and Trashed) and **Payments** data. The **Payments** option appears only when the **Payment Module** is enabled.

**Completion Rates (Partial Entry Forms) (Pro):** Tracks partial entry submissions and shows the percentage of users who started and completed a form.

![Fluent Forms](/images/managing-submissions/reports/reports-dashboard-overview/2-1-scaled-2.webp)

**Submissions By Country (Pro):** Shows the geographic origin of your form submissions on a world map, so you can see where your audience is located.

**Top Performing Forms:** Ranks your forms by performance. Use the **Submissions**, **Views**, and **Payments** tabs to switch the ranking.

![Reports Dashboard Overview step](/images/managing-submissions/reports/reports-dashboard-overview/3-1-scaled.webp)

> [!Note]
> To collect **Views** data, keep **Disable Form Analytics** turned off. Find it in **Global Settings** > **Data & Privacy**. When this setting is on, Fluent Forms stops recording form views.

![1536x273](/images/managing-submissions/reports/reports-dashboard-overview/image-1-1536x273-1.webp)

**Submission Timeline Patterns (Pro):** A heatmap that shows when your audience is most active. Each row is a day of the week, and each column is an hour of the day. Darker blocks mean more submissions, as the **Low** to **High** legend shows.

**API Logs:** Monitors the status of your third-party integrations. Filter the view by status:

- **Success:** API calls that completed.
- **Pending:** Calls still waiting to be processed.
- **Failed:** API calls that returned an error, so you can identify and troubleshoot integration problems.

![Reports Dashboard Overview step](/images/managing-submissions/reports/reports-dashboard-overview/3-2-scaled.webp)

For revenue data, see [Payment Reports](/payment-reports).
