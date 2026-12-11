---
description: "The rating input field in Fluent Forms allows users to provide feedback quickly, making it a great fit for surveys and polls."
---

# Ratings Input Field

The **rating** input field in Fluent Forms lets users give feedback quickly. It fits [surveys and polls](/surveys-and-polls) well. By default, the field includes five rating levels: **Nice, Good, Very Good, Awesome, and Amazing**. You can customize these options and add more.

This guide shows you how to add and customize the **Ratings** field in Fluent Forms.

> [!Note]
> The **Ratings** field requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Adding Ratings Input Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit to open the form editor.

> [!Note]
> If you have no forms yet, see [How to Create a Form with Fluent Forms](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Edit form to add Ratings field](/images/form-fields/advanced-fields/ratings-input-field/edit-form-01-10-scaled.webp)

In the editor, click the **Plus Icon** and open **Advanced Fields**. You can also find **Advanced Fields** in the right sidebar under **Input Fields**.

Click the **Ratings** field, or drag it into the editor.

![Add Ratings field to the form](/images/form-fields/advanced-fields/ratings-input-field/new-15-scaled.webp)

## Customizing the Ratings Input Field

Hover over the field and click the **Pencil Icon** to open **Customize**. It has these options:

- Ratings Input field options
- Advanced Options

![Ratings field customization panel](/images/form-fields/advanced-fields/ratings-input-field/input-customization-03-15-scaled.webp)

### Ratings Input Field Options

**A. Element Label:** The field title users see on the form.

**B. Label Placement:** Set label position to **Default**, **Top**, **Right**, **Bottom**, **Left**, or **Hide Label**.

**C. Admin Field Label:** A label shown only to admins when viewing submissions.

**D. Options:** Customize rating levels:

- Set a default rating
- Rename rating levels
- Drag to reorder options
- Add options with **Plus (+)**
- Remove options with **Minus (−)**
- Enable **Show Value** for backend values
- Click **Clear Selection** to remove the default rating
- Use **Bulk Edit** for batch changes

**E. Show Text:** Choose whether to display rating option labels.

**F. Required:** Require a rating before submission.

![Ratings field basic options](/images/form-fields/advanced-fields/ratings-input-field/Basic-options-04-13-scaled.webp)

### Icon Source

Change icon style per field. Existing forms keep the default setup if you leave these settings unchanged.

In **Icon Source**, choose:

**1. Preset Icons (Default):** Built-in shapes from the **Preset Icon** dropdown:

- **Star** (default)
- **Heart**
- **Thumb**
- **Smile**
- **Bolt**

![Ratings preset icon options](/images/form-fields/advanced-fields/ratings-input-field/icon-source-1-scaled.webp)

**2. Custom SVG:** Paste full SVG markup into **Custom SVG Icon**. Use `currentColor` for fill and stroke so the icon inherits your color settings. Keep icons simple single-path SVGs without gradients for best cross-browser results. Markup outside the SVG tag is stripped on save.

### Colors

Two color pickers control icon appearance:

- **Inactive Color:** Color of unselected icons
- **Active Color:** Color of the selected icon

Hover feedback is derived from the inactive color.

![Ratings custom SVG and color settings](/images/form-fields/advanced-fields/ratings-input-field/custom-svg-2-scaled.webp)

### Advanced Options

**A. Help Message:** Guidance text shown below the field.

**B. Name Attribute:** The HTML name attribute. You usually do not need to change this.

**C. Conditional Logic:** Show or hide the field based on other values. See [Set up Forms with Conditional Logic in Fluent Forms](/set-up-forms-with-conditional-logic).

![Ratings advanced options](/images/form-fields/advanced-fields/ratings-input-field/Advanced-options-05-11-scaled.webp)

## Embed the Form into the Front

Click **Save** to apply your changes.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar and click **Copy** under **Use a Shortcode**. Paste the shortcode into that page or post. Click the **Preview** (eye) icon to preview the form.

![Save and embed the form](/images/form-fields/advanced-fields/ratings-input-field/Save-Form-06-15-scaled.webp)

### Preview of Added Ratings Input Field

Here is a preview of the form with the **Ratings** field.

![Ratings field frontend preview](/images/form-fields/advanced-fields/ratings-input-field/rating-preview.webp)
