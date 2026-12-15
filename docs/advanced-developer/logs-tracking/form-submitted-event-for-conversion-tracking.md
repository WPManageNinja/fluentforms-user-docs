---
description: "Use the fluentform_form_submitted browser event to count real form submissions as conversions in Google Tag Manager, Meta Pixel, or your own tracking script."
---

# Form Submitted Event for Conversion Tracking

**Fluent Forms** fires a browser event named `fluentform_form_submitted` after a form submits successfully. Your tracking tools can listen for it and count each real submission as a conversion. This guide shows you what the event sends and how to listen for it.

> [!Note]
> This guide is for developers and for people who set up tracking with custom scripts. If you only need Google Analytics, see [Event Tracking with Google Analytics (GA4) via Google Tag Manager](/event-tracking-with-google-analytics-ga4-via-google-tag-manager).

## How the Event Works

When a visitor submits a form and the submission succeeds, Fluent Forms dispatches a `fluentform_form_submitted` event on the form element. The event bubbles up the page, so you can listen for it on the `document`.

The event fires before Fluent Forms shows the confirmation message or redirects the visitor. Your tracking code runs even when the form redirects to another page.

Fluent Forms does not fire the event when it saves a submission as spam. This way, spam entries never count as leads in your conversion reports.

### Event Details

The event carries these values in `event.detail`:

| Value | What it holds |
| --- | --- |
| `formId` | The ID of the submitted form, as a number. For example, `58`. |
| `instanceId` | The ID of the form instance on the page, as text. For example, `ff_form_instance_58_1`. It matters when the same form appears more than once. |
| `entryId` | The ID of the saved entry, as a number. It is `null` when no entry ID is available. |
| `response` | The full response Fluent Forms received after the submission. It includes `success` and a `data` object with the `insert_id` and the confirmation `result`. |

### How It Differs from `fluentform_submission_success`

Fluent Forms also fires the older `fluentform_submission_success` event. The [GA4 tracking guide](/event-tracking-with-google-analytics-ga4-via-google-tag-manager) uses it. The two events differ in these ways:

- `fluentform_form_submitted` is skipped for spam. `fluentform_submission_success` is not.
- `fluentform_form_submitted` gives you plain values: `formId`, `instanceId`, and `entryId`. `fluentform_submission_success` gives you the form element, its configuration, and the response.

Use `fluentform_form_submitted` when you count conversions.

## Listen for the Event

Add a listener to your site with a code snippet plugin or your theme. This example pushes each submission to the Google Tag Manager data layer:

```
document.addEventListener('fluentform_form_submitted', function (event) {
    window.dataLayer = window.dataLayer || [];
    window.dataLayer.push({
        event: 'form_submitted',
        formId: event.detail.formId,
        entryId: event.detail.entryId
    });
});
```

In Google Tag Manager, create a **Custom Event** trigger named `form_submitted` and attach your conversion tag to it. You can filter by `formId` to track a single form.

> [!Tip]
> Use the `entryId` value to avoid counting the same submission twice in your reports.

## Things to Know

- **Payment forms:** When a form sends the visitor to an external payment page, such as Stripe Checkout, the event fires as the visitor leaves for that page. It does not confirm that the payment succeeded. To track revenue, check the payment status of the entry.
- **Conversational forms:** A [Conversational Form](/create-a-conversational-form) does not fire this event or `fluentform_submission_success`. Test your tracking on a standard form.
- **Skip the event for your own rules:** Developers can return `true` from the `fluentform/skip_submission_success_event` filter to stop the event for a submission. The filter receives the current skip value, the response data, and the form.

```
add_filter('fluentform/skip_submission_success_event', function ($skip, $returnData, $form) {
    // Skip the event for form ID 12.
    if ((int) $form->id === 12) {
        return true;
    }
    return $skip;
}, 10, 3);
```
