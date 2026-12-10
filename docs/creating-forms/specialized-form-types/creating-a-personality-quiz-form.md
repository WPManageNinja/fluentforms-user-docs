---
description: "Creating a personality quiz with Fluent Forms is simple and intuitive. The Quiz Module allows you to provide text-based answers and categorize users based…"
---

# Creating a Personality Quiz Form

The Quiz Module lets you create a personality quiz with text-based answers and sort users into categories based on their responses.

This guide shows you how to enable the module, build the questions, and set up the personality types.

> [!Note]
> **The Quiz module** requires **Fluent Forms Pro**. See [Upgrade to Fluent Forms Pro Add-on](/upgrade-to-pro-add-on).

## Enabling the Quiz Module

Click **Integrations** in the Fluent Forms top bar and search for the **[Quiz Module](/quiz-module)**. Turn on the **Toggle** to enable it.

![Enable quiz module](/images/creating-forms/specialized-form-types/creating-a-personality-quiz-form/enable-quiz-module-01-scaled-2.webp)

## Create Your Quiz Questions

Use the [Radio Field](/radio-field) to write your quiz questions. Give each question several answer options. Then customize each question and its options in the **Customize** tab. Check **Show Values** so you can set a value for each answer.

![Quiz question field](/images/creating-forms/specialized-form-types/creating-a-personality-quiz-form/question-02-scaled.webp)

### Add a Quiz Score Field

Add the **Quiz Score** field to calculate results. Search for it in the **Input Fields** tab, or find it under **Advanced Fields**.

![Quiz score field](/images/creating-forms/specialized-form-types/creating-a-personality-quiz-form/quiz-score-field-03-scaled.webp)

## Configure Personality Quiz Settings

Open the **Customize** tab of the quiz score field and set **Select Score Type** to **Personality Quiz**.

![Quiz answer options](/images/creating-forms/specialized-form-types/creating-a-personality-quiz-form/unnamed-1-3.webp)

### Define Personality Types and Answer Values

After you set the Personality Quiz mode:

- In the **Quiz Score** field, add your types under **Personality Types**. The first column is the label and the second column is the value. Use the plus and minus icons to add or remove types, or click **Bulk Edit**.
- In each **Radio Field** question, set each answer's value to the value of the personality type it stands for.

Fluent Forms adds up the answers for each personality type. The type with the highest score becomes the result.

![Personality quiz type](/images/creating-forms/specialized-form-types/creating-a-personality-quiz-form/personality-quiz-type-04-scaled.webp)

### Configure Quiz Settings

Click **Configuration** in the top bar of your form, then select **Quiz Settings** from the left menu.

1. Turn on **Enable Quiz Module**.
2. Keep **Show Result on confirmation page** checked to add the result to the confirmation message. You can also check **Randomize Questions** or **Randomize Options**.
3. Under **Quiz Questions**, turn on the toggle for each question you want to count.
4. Click **Save**.

![Quiz settings](/images/creating-forms/specialized-form-types/creating-a-personality-quiz-form/quiz-setting-enable-05-scaled.webp)

### Preview of the Personality Quiz Form

Publish the form on a page or post. Users see the series of questions. After they submit, the form shows the personality result that matches their answers.

![Personality quiz preview](/images/creating-forms/specialized-form-types/creating-a-personality-quiz-form/preview-06-3.webp)
