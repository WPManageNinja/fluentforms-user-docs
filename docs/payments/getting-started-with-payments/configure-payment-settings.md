---
description: "Fluent Forms allows you to configure payment settings both globally and individually for all Payment Forms created with Fluent Forms (e.g., business name…"
---

# Configure Payment Settings

**Fluent Forms** lets you configure payment settings both globally and for each form. Settings include business name and logo, currency, payment history, and receipt page.

This article shows you how to set up the **Payment Settings** for all Payment Forms globally, then for a single form.

## Configuring Payment Settings Globally

Click the **Settings** (gear) icon in the **Fluent Forms Navbar**, open **Payment Settings** from the left sidebar, and click **Configuration**. You can also click **Payment Settings** at the top right of the **Payments** page. Three tabs appear:

**1. General**

**2. Currency**

**3. Pages & Subscription Management**

### 1. General

This tab has the options below. The **General Setting** applies globally to all forms.

**A. Payment Module**: This toggle sits above the tabs and is on by default. It gives all forms access to the Payment Module (all payment-related input fields). If you turn it off, the **Payment Module** is disabled for all forms. Keep it on to accept payments through Fluent Forms.

**B. Business Name**: Your business name. Fluent Forms uses it when customers are redirected to checkout.

**C. Logo**: Add your business logo with the **Upload** button (PNG or JPEG, minimum 400x400px).

**D. Business Full Address**: Your full business address, with city, state, and country.

**E. Enable Debug Log**: Turn this on only for testing. Fluent Forms then logs IPN and payment errors.

Click **Save** to save the configuration.

![General Tab Under Payment Settings](/images/payments/getting-started-with-payments/configure-payment-settings/1.-General-tab-under-Payment-Settings-scaled.webp)

### 2. Currency

This tab has the options below. The **Currency** setting applies globally to all forms.

**A. Default Currency**: Select the default currency for your payment forms from the dropdown list. You can also set the currency for a specific form in the form's payment settings.

**B. Currency Sign Position**: Select one of four options: **Left ($99.99)**, **Right (99.99$)**, **Left with space ($ 99.99)**, or **Right with space (99.99 $)**.

**C. Currency Separators**: Choose **Comma as Thousand and Dot as Decimal (EG: 12,000.00)** or **Dot as Thousand and Comma as Decimal (EG: 12.000,00)** from the dropdown list.

**D. Hide decimal points for rounded numbers**: Check this box to hide decimal points when the currency figure is rounded.

Click **Save** to save the configuration.

![Currency Settings Tab](/images/payments/getting-started-with-payments/configure-payment-settings/2.-Currency-settings-tab-scaled.webp)

### 3. Pages & Subscription Management

This tab lets you show your **Payment History** and **Payment** **Receipt** on pages you choose. You can also enable **Subscription** **Management** for **Stripe** only.

This setting applies globally to all forms. Click **Save** to save the configuration.

![Page And Subscription Management Tab](/images/payments/getting-started-with-payments/configure-payment-settings/3.-Page-and-Subscription-Management-tab-1-scaled.webp)

#### A. Payment Management Page

Select an existing page where logged-in users can see their **Payment History** (**single payments** and **subscriptions**).

Add the shortcode **[fluentform_payments]** to the selected page. It shows the payment history of the logged-in user.

The shortcode also accepts these optional attributes:

- **payment_statuses**: Show only payments with the listed statuses, separated by commas. For example, [fluentform_payments payment_statuses="paid"].
- **subscription_statuses**: Show only subscriptions with the listed statuses, separated by commas. For example, [fluentform_payments subscription_statuses="active,trialling"].

Logged-out visitors see nothing. To show them a message, wrap it in the shortcode, for example [fluentform_payments]Please log in to see your payments.[/fluentform_payments].

Click **Save**, then preview the WordPress page to see the result.

If a customer paid as a guest with the same email address as their account, the page shows an **Add my past orders** button. Clicking it emails a secure link to that address. When the customer opens the link while signed in, Fluent Forms adds those guest orders to their account. Fluent Forms links guest orders only after this email confirmation. If the customer clicks the button again within a minute, the page asks them to check their inbox first.

![Payment History Shortcode](/images/payments/getting-started-with-payments/configure-payment-settings/4.-Payment-History-shortcode-scaled.webp)

The preview below shows the **Payment History Page**. It has these sections:

- **Subscriptions:** Logged-in users see the payment history of each subscription on their payment forms. Click the View Payments button in the left corner to see payment details. Users can cancel their subscriptions at any time with the Cancel button.

- **Payments:** Logged-in users see the payment history of each single payment on their payment forms. Click the View link to see the individual Payment Receipt.

![Preview Payment History Configure Payment Settings](/images/payments/getting-started-with-payments/configure-payment-settings/5.-Preview-of-Payment-History.webp)

#### B. Payment Receipt Page

Select an existing page where users can view their payment receipts and manage single and subscription payments.

Add the shortcode **[fluentform_payment_view]** to the selected page.

Click **Save**, then preview the WordPress page to see the result.

![Payment Receipt Shortcode](/images/payments/getting-started-with-payments/configure-payment-settings/6.-Payment-Receipt-shortcode-scaled.webp)

The preview below shows a single **Payment Receipt** on the **Payment Receipt** page.

![Specific Payment Receipt](/images/payments/getting-started-with-payments/configure-payment-settings/7.-Form-of-a-specific-Pyment-Receipt.webp)

> [!Tip]
> To check a payment in the admin, click **Payments** in the **Fluent Forms Navbar**. The **Transactions** list opens. Click a transaction **ID** to open its entry with the payment details.

![Payment History View Button](/images/payments/getting-started-with-payments/configure-payment-settings/8.-Payment-History-View-button.webp)

#### C. Subscription Management

Check **Subscription Management** to let your users manage their own subscriptions, such as canceling an active subscription. Subscription management works only with the Stripe payment method.

Click **Save** to save the configuration.

![Subscription Management Option](/images/payments/getting-started-with-payments/configure-payment-settings/9.-Subscription-Management-option.webp)

## Configuring Payment Settings in a Specific Form

Click **Forms** in the **Fluent Forms Navbar**, then click the **Configuration** (gear) icon of your **Payment Form**.

![Open Settings Configure Payment Settings](/images/payments/getting-started-with-payments/configure-payment-settings/Open-Form-Settings-3-scaled.webp)

Click **Payment Settings** in the left sidebar. These options appear:

**A. Currency:** Select the default currency for this form from the dropdown list.

**B. Transaction Type:** Select **Products / Services** or **Donations**.

**C. Customer Email:** Select the email field from your form's email inputs in the dropdown. This field is optional but recommended.

**D. Customer Name**: Select the name field from your form inputs. This field is optional but recommended. If the user is logged in, Fluent Forms picks this data from the logged-in user. Click the **{ }** icon to get the shortcode list for dynamic data.

**E. Customer Address**: Select the customer address field from your form's address inputs in the dropdown. It is required for payments in India.

Click **Save** to save your changes.

![Specific Payment Settings](/images/payments/getting-started-with-payments/configure-payment-settings/4.-Form-specific-Payment-Settings-scaled.webp)

### Form-specific Payment Method Settings

Below the general options, the page shows a settings section for each gateway that has form-level options and is selected in this form's **Payment Method** field. Three gateways have these options:

1. **Stripe:** To learn more, see [How to Integrate Stripe with Fluent Forms](/integrate-stripe).

2. **PayPal:** To learn more, see [How to Integrate PayPal with Fluent Forms](/integrate-paypal).

3. **Paddle:** To learn more, see [How to Integrate Paddle with Fluent Forms](/integrate-paddle).

Click **Save** to save your changes.

![Specific Payment Method Settings](/images/payments/getting-started-with-payments/configure-payment-settings/5.-Form-specific-payment-method-settings-scaled.webp)

> [!Note]
> Form-specific payment options appear only when the gateway is enabled under **Settings → Payment Settings → Payment Methods** and the form has a **Payment Method** field. If the form has no **Payment Method** field yet, the page shows a notice instead.

**To enable payment methods globally, follow these steps:**

Click the **Settings** (gear) icon in the **Fluent Forms Navbar**, open **Payment Settings** from the left sidebar, and click **Payment Methods**. All the available payment platforms appear.

Turn on the toggle next to each payment platform you want. A toggle turns on only after you save that gateway's credentials under **Manage**; otherwise an error lists the missing keys. This activates the payment methods in the **Payment** **Fields** module for every form.

- Use the search box to find a gateway quickly.
- Each gateway row shows an **Enabled** or disabled badge. Click **Manage** to open its settings.
- When you turn off **Stripe**, Fluent Forms asks you to confirm, because disabling it removes its saved API keys and disconnects the account.
- The last row is the **Offline Payment** method (Pro). It lets you record payments taken elsewhere or rehearse the checkout. Its settings page is titled **test**, and forms show it as **Offline Payment** by default.

### Coupons

The **Coupons** tab under **Payment Settings** lists your coupons. Create and manage them as described in [Add Coupon Field in Payment Forms](/add-coupon-field-in-payment-forms) (Pro).

![Enable Payment Methods Globally For All Configure Payment Settings](/images/payments/getting-started-with-payments/configure-payment-settings/7.-Enable-desired-payment-methods-globally-for-all-forms-scaled.webp)
