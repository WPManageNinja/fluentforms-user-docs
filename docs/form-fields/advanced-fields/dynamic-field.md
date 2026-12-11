---
description: "With Fluent Forms Dynamic Fields, you can create fields that automatically pull in content like posts, users, taxonomy terms, or form data, giving users…"
---

# Dynamic Field

**Dynamic Fields** pull in content automatically, such as posts, users, [taxonomy terms](/add-categories-taxonomy-field-in-post-forms), or form data. They give users options tailored to your site.

This guide shows you how to set up and customize Dynamic Fields.

> [!Note]
> The **Dynamic** field requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

**Fluent Forms: Boost Form Efficiency with Dynamic Fields**

<div class="youtube-embed">
  <iframe src="https://www.youtube.com/embed/cx3N5y1ddOQ" title="YouTube video player" frameborder="0" allow="accelerated-sensors; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## Adding a Dynamic Input Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit to open the form editor.

> [!Note]
> If you have no forms yet, read [Create a Form from Scratch](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Edit Dynamic Field in Fluent](/images/form-fields/advanced-fields/dynamic-field/edit-form-01-18-scaled.webp)

In the editor, click the **Plus Icon** and open the **Advanced Fields** module. You can also find **Advanced Fields** in the right sidebar under the **Input Fields** tab.

Click the **Dynamic Field**, or drag and drop it into your editor.

![Adding Dynamic Fluent Forms](/images/form-fields/advanced-fields/dynamic-field/Adding-dynamic--scaled.webp)

## Customizing the Dynamic Field

After you add the **Dynamic Input** field, hover over it and click the **Pencil Icon**. The **Customize** tab opens on the right with these options:

- Dynamic Field Options

- Advanced Options

![Dynamic Field Customization](/images/form-fields/advanced-fields/dynamic-field/dynamic-field-customization-scaled.webp)

### Dynamic Field Options

These options in the **Customize** tab configure the **Dynamic Input** field.

**A.** **Element Label:** The field title users see when they fill out the **Dynamic** field. Enter text that explains the field's purpose.

**B. Admin Field Label:** The admin field label is a title shown only to admins. Use it to show a different label when admins view form submissions.

**C. Label Placement:** Set where the label appears. The options are **Default**, **Top**, **Right**, **Bottom**, **Left**, and **Hide Label**. **Default** uses your global label placement settings.

**D. Required:** Turn on **Required** to make users select or enter a value before they submit.

**E. Field Type:** Choose from five types to determine how users interact with the dynamic data: **Radio, Checkbox, Select (dropdown), Multi-Select,** and **Text Autocomplete**.

- **Radio/Checkbox:** Users can respond using standard radio buttons or checkboxes.

- **Select/Multi-Select:** Users can choose one or multiple options from a dropdown menu.

- **Text Autocomplete:** Users type into the field and the form suggests matching results from the source data. With this type, you can also set:

  - **Placeholder:** The hint text shown in the field.
  - **Minimum Characters:** The number of characters a user types before suggestions appear. The default is 2.
  - **Max Suggestions:** The most suggestions the field shows. The default is 10.

![Dynamic Field Options](/images/form-fields/advanced-fields/dynamic-field/dynamic-field-options-scaled.webp)

### Types of Dynamic Fields

Fluent Forms offers five types of dynamic data. Under **Populate Dynamically**, choose the data to show from the **Source** dropdown: **Post**, **Taxonomy Term**, **User**, **Fluent Forms Submission**, or **Dynamic CSV**.

After you select a source, use **Filters** to narrow the data. For **Post** and **Taxonomy Term**, the filters appear right below **Source**. For **User** and **Fluent Forms Submission**, open the **Advance** tab to add filter conditions. Conditions inside one group must all match (**AND**). To combine conditions with **OR** logic, create separate groups with the **Add Filter Group** button.

**1. Post:** Filter your posts so the form shows only specific posts. Users can then select from those posts.

By default, the filters show published posts of the **Posts** post type. Change the **Post Type** value to show **Pages**, **Products**, or another post type. Click the **Plus Icon** under a condition to add another condition, or click **Add Filter Group** to add a new group.

![Unnamed Fluent Forms](/images/form-fields/advanced-fields/dynamic-field/unnamed.gif)

**2. Taxonomy Term:** Show terms from a taxonomy, such as categories or tags. Click **Add Filter Group** to add a filter, then choose the taxonomy (for example, **category**).

Click the **Plus Icon** to add a condition. Click the **Minus Icon** to delete a condition. Click the **Edit Icon** on the right side of a value to type a custom value.

![Texonomy Fluent Forms](/images/form-fields/advanced-fields/dynamic-field/Texonomy-scaled.webp)

**3. User:** Show WordPress users. On the **Basic** tab, pick a **User Role**, such as **All**, **Administrator**, **Editor**, or **Subscriber**. Use the **Advance** tab for more filters.

![User Fluent Forms](/images/form-fields/advanced-fields/dynamic-field/user-07-scaled.webp)

**4. Fluent Forms Submission:** Show data from the entries of another form.

On the **Basic** tab, choose the **Form** and the **Form Field** whose data you want to display. Use the **Advance** tab to refine the data shown.

![Submission Fluent Forms](/images/form-fields/advanced-fields/dynamic-field/Form-Submission-08-scaled.webp)

**5. Dynamic CSV:** Use data from a **Google Sheet** or a **CSV** file in this field.

**CSV Setup:** Enter the file link in the **Url** box and choose the **CSV Delimiter** (comma by default). For Google Sheets, publish the sheet as a CSV and use the published link. Go to **File → Share → Publish to Web**. Make sure the sheet is publicly accessible.

![Dynamic CSV](/images/form-fields/advanced-fields/dynamic-field/dynamic-CSV-09-scaled.webp)

**Only Show Unique Result:** If two options have the same value, the **Dynamic** field shows only one of them.

**Result Limits:** Limit the number of results shown. The default is 500. For example, if you have 50 posts, you can show only 30.

**Get Result:** Click this button to preview how many valid options your settings return.

**Template Mapping:** Define placeholders that Fluent Forms replaces with values from your data source. This builds the options from your database records. This setting appears after **Get Result** returns results.

Choose **Label** and **Values** from the dropdown options. Click the **Edit Icon** on the right to edit the label and value.

**Ordering:** Choose the field to sort the results by (for example, **Post ID**) and the direction, **Ascending** or **Descending**. This option is not available for **Dynamic CSV**.

**Dynamic Retrieval:** When you check this option, Fluent Forms fetches results based on filters when it renders the form. If unchecked, the current valid value stays unchanged.

**Enable Searchable Smart Options:** Makes the options searchable. It works only with the **Select** and **Multi-Select** field types.

**Shuffle the available options:** Shuffles the options. It is not available for **Text Autocomplete**.

![Result Limit](/images/form-fields/advanced-fields/dynamic-field/Result-limit-10-scaled.webp)

### Advanced Options

Advanced settings let you adapt the field to specific use cases.

**A. Dynamic Default Value:** Set a fixed value, or use shortcodes to pre-fill the field dynamically. To learn more, read the [Dynamic Default Value documentation](/dynamic-default-value).

Click the **Three-Dot** option on the right to add the default value.

**B. Help Message:** Add text that appears as a help message for the user.

**C. Container Class:** Add custom CSS classes to the field’s wrapper.

**D. Element Class:** Add custom CSS classes to the input field.

**E. Name Attribute:** The input field’s name attribute is the HTML equivalent of the same name. You do not need to change it.

**F. Conditional Logic:** Create rules that show or hide the field based on submission values. To learn more, read the [Conditional Logic documentation](/set-up-forms-with-conditional-logic).

![Advanced Options](/images/form-fields/advanced-fields/dynamic-field/Advanced-options-11-scaled.webp)

## Embed the Form into Frontend

Click **Save** to keep your changes. Click the **Preview** (eye) icon at the top right to see the form preview.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar. Under **Use a Shortcode**, click **Copy**, then paste the shortcode into that page or post.

![Save Dynamic Field in Fluent](/images/form-fields/advanced-fields/dynamic-field/Save-Form-12-scaled.webp)

### Preview of Added Dynamic Field

Here is the form with the **Dynamic** field added.

![Preview Dynamic Field in Fluent](/images/form-fields/advanced-fields/dynamic-field/Preview-13-1.webp)
