---
description: "The Image Upload input field in Fluent Forms lets users submit images in different formats directly through a form."
---

# Image Upload Input Field

The **Image Upload** input field in Fluent Forms lets users submit images in different formats through your form. Use it for applications, registrations, profile photos, and other image submissions.

> [!Note]
> The **Image Upload** field requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Adding Image Upload Field

Go to **Forms** in the Fluent Forms navbar. Click the title of the form you want to edit to open the form editor.

> [!Note]
> If you have no forms yet, see [How to Create a Form with Fluent Forms](/create-a-form) or [Create a Form using Templates](/using-and-customizing-pre-built-quick-forms).

![Edit form to add Image Upload field](/images/form-fields/general-fields/image-upload-input-field/Edit-Form-01-3-scaled.webp)

In the editor, click the **Plus Icon** and open **General Fields**. You can also find **General Fields** in the right sidebar under **Input Fields**.

Click **Image Upload**, or drag it into the editor.

![Add Image Upload field to the form](/images/form-fields/general-fields/image-upload-input-field/new-7-scaled.webp)

## Customizing the Image Upload Field

Hover over the field and click the **Pencil Icon** to open **Customize** on the right. It has these tabs:

- Image Upload Options
- Advanced Options

![Image Upload field customization options](/images/form-fields/general-fields/image-upload-input-field/customize-the-image-upload-3-scaled.webp)

### Image Upload Options

**A. Element Label:** The field title users see on the form.

**B. Button Text:** The label on the upload button. The default is **Choose File**.

**C. Upload Button Interface:** Choose a standard **Button** (default) or an interactive **Dropzone**.

**D. File Location Type:** Choose **As Per Global Settings** or **Custom**. With **Custom**, a **Save Uploads in** option appears. Choose **Fluent Forms Default** or the WordPress **Media Library**.

**E. Label Placement:** Set label position to **Default**, **Top**, **Right**, **Bottom**, **Left**, or **Hide Label** (**Default** uses your global label placement).

**F. Admin Field Label:** A label shown only to admins when viewing submissions.

**G. Required:** Require at least one image before submission. When it is on, a **Global Error Message** toggle appears. Leave it on to show the site-wide message (**This field is required** by default), or turn it off and enter a **Custom Error Message** for this field only. Learn more in [Error Message Customization](/error-message-customization).

**H. Max File Size:** Set a size limit in **KB** or **MB**. The default is **1 MB**. The default error message is **Validation fails for maximum file size**. Turn off **Global Error Message** to enter your own.

**I. Max Files Count:** Set how many images a user can upload. The default is **1**. The default error message is **Validation fails for maximum file count**.

**J. Allowed Images:** Allow **JPG**, **PNG**, and/or **GIF**. The default error message for other formats is **Allowed image types does not match**.

![Image Upload field options](/images/form-fields/general-fields/image-upload-input-field/image-upload-option-1-scaled.webp)

### Image Crop

**Image Crop** lets users crop images before submitting. Only the cropped image is uploaded and validated on the server. Turn on **Enable crop** to show the crop settings. This option is off by default, so existing forms stay unchanged.

#### Select a Crop Type

**Crop Type** controls how the image can be cropped:

- **Crop Ratio (Aspect Ratio):** Choose a predefined ratio from the **Crop ratio** dropdown:
  - **Free (Default):** Crop freely without fixed proportions
  - **1:1:** Square crop for profile or avatar images
  - **4:3:** Standard landscape ratio
  - **16:9:** Widescreen landscape format
  - **3:4:** Portrait-oriented ratio
- **Width and Height:** Define exact dimensions. Enter **Width (px)** and **Height (px)** so users crop to a fixed pixel size.

![Image Crop settings](/images/form-fields/general-fields/image-upload-input-field/image-upload-option-2-scaled.webp)

### Advanced Options

**A. Container Class:** Add custom CSS classes to the field wrapper.

**B. Element Class:** Add custom CSS classes to the input field.

**C. Help Message:** Short guidance text shown below the field.

**D. Name Attribute:** The HTML name attribute. You usually do not need to change this.

**E. Conditional Logic:** Show or hide the field based on other field values. See [Set up Forms with Conditional Logic in Fluent Forms](/set-up-forms-with-conditional-logic).

![Image Upload advanced options](/images/form-fields/general-fields/image-upload-input-field/Advanced-Options-05-5-scaled.webp)

## Embed the Form into Frontend

Click **Save** to keep your changes. Click the **Preview** (eye) icon at the top right to see the form preview.

To show the form on a page or post, click the **Embed in a page** (`</>`) icon in the top bar. Under **Use a Shortcode**, click **Copy**, then paste the shortcode into that page or post.

![Save and embed the form](/images/form-fields/general-fields/image-upload-input-field/Save-Form-06-6-scaled.webp)

## Preview of Added Image Upload Field

Here is a preview of the form with the **Image Upload** field.

![Image Upload field frontend preview](/images/form-fields/general-fields/image-upload-input-field/Preview-07-2.webp)
