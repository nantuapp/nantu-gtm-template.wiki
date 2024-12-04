# Nantu A/B Test Quick Start Guide

Nantu A/B Test GTM Template is a free and open-source solution for A/B testing that prioritizes modularity, precise user targeting, and advanced variation management. It utilizes Google Tag Manager, making it a cost-effective, fast, and reliable tool. If you want to learn more about its features, please visit [this page](https://github.com/nantuapp/nantu-gtm-template). 

Follow these step-by-step instructions to set up and launch your first A/B test using Nantu GTM Template.

## Installation

1. Open Google Tag Manager in your browser

![Go to Google Tag Manager](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/install_nantu01_go_to_google_tag_manager.webp)

2. Click on Templates Link in the sidebar

![Click on Templates](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/install_nantu02_click_on_templates.webp)

3. Click Search Gallery Button below the Preview button

![Click on Search Gallery](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/install_nantu03_click_on_search_gallery.webp)

4. Search The Gallery for the Nantu Template

![Click on Search Icon](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/install_nantu04_click_on_search_icon.webp)

5. Enter Nantu in the Search Field

![Type Nantu](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/install_nantu05_type_nantu.webp)

6. Select Nantu Template from the list of results

![Click on Nantu A/B Test](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/install_nantu06_click_on_nantu_a_b_test.webp)

7. Add it to your workspace

![Click on Add to workspace](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/install_nantu07_click_on_add_to_workspace.webp)

8. Review the Permissions and confirm

![Click on Add on the popup](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/install_nantu08_click_on_add_on_the_popup.webp)


If you want to install it manually, please follow the installation instructions [here](https://github.com/nantuapp/nantu-gtm-template/wiki/Manual-Installation).

## Step 1: Setup Nantu Tag

1. Go to **Google Tag Manager**.

![Getting Started Step 1](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started01.webp)

2. Click on **Add a new tag**.

![Getting Started Step 2](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started02.webp)

3. Name the Tag "**Nantu AB Test 1**".

![Getting Started Step 4](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started04.webp)

4. Edit the Tag Configuration.

![Getting Started Step 5](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started05.webp)

5. Select "**Nantu A/B Test**" from the list in the **Custom** section.

![Getting Started Step 6](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started06.webp)

6. Enter "**My First Test**" in the "Experiment Name" field.

![Getting Started Step 7](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started07.webp)

7. Enter "**1**" in the "Test Index" field.

![Getting Started Step 8](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started08.webp)

8. Type your domain name in the "Domain" field.

![Getting Started Step 9](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started09.webp)

9. Click "**Add New Variation**" button.

![Getting Started Step 10](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started10.webp)

10. Enter "**control**" in the ID field, "**Control**" in the Name field, and "**50**" in the Weight field. Finish by clicking the "**Add**" button.

![Getting Started Step 11](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started11.webp)

11. Add another Variation.

![Getting Started Step 13](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started13.webp)

12. Enter "**variation1**" in the ID field, "**Variation 1**" in the Name field, and "**50**" in the Weight field. Add the new variation.

![Getting Started Step 15](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started15.webp)

13. Click on **Triggering**.

![Getting Started Step 17](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started17.webp)

14. Select "**All Pages**" from the trigger list.

![Getting Started Step 18](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started18.webp)

15. Save the trigger.

![Getting Started Step 19](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/started19.webp)

## Step 2: Setup Variation Tag

1. Add a new Tag.

![Variation Step 2](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation02.webp)

2. Name it "**AB Test Variation 1**".

![Variation Step 3](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation03.webp)

3. Edit Tag Configuration.

![Variation Step 6](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation06.webp)

4. Select "**Custom HTML**" from the tag types list.

![Variation Step 7](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation07.webp)

5. Enter the following code in the HTML field. It will change the color of all paragraphs.

````
<style>
p {
    color: #909 !important;
}
</style>
````

![Variation Step 10](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation10.webp)


6. Edit the Triggering.

![Variation Step 11](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation11.webp)

7. Name the trigger "**nantu_1_execute_variation1**".

![Variation Step 17](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation17.webp)

8. Edit the Trigger Configuration.

![Variation Step 20](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation20.webp)

9. Select "**Custom Event**" from the list.

![Variation Step 21](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation21.webp)

10. Enter "**nantu_1_execute_variation1**" in the event name.

![Variation Step 23](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation23.webp)

11. Save the Trigger.

![Variation Step 24](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation24.webp)

12. Click the **Preview** button.

![Variation Step 25](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation25.webp)

13. Enter the URL of your site and add the query variable "**nantu_mode=qa&nantu_variations=1:v1**".

![Preview Step 01](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/preview01.webp)

14. Click Connect button

![Preview Step 02](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/preview02.webp)

15. See the changes applied to your site.

![Preview Step 03](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/preview_site.png)

## Step 3: Setup Tracking

Ensure you collect the data of each variation in your Analytics software. If you use Google Analytics, you can follow the provided guide.

## Step 4: Publish the Changes

1. Edit the tag "**AB Test 1**".

![Variation Step 28](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/variation28.webp)

2. Uncheck the "**QA Only**" option.

![Unclick QA](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/unclick_qa_only.webp)

3. Save the tag.

4. Click the **Submit** Button.

![Publish Step 02](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/publish02.webp)

5. Enter "**Launch Nantu Test 1**" in the "Version Name" and click **Publish**.

![Publish Step 05](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/publish05.webp)

![Publish Step 06](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/publish06.webp)

![Publish Step 07](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/getting_started/publish07.webp)

Congratulations! Your first A/B test is now live, and you can start collecting data. Remember to analyze the results and make data-driven decisions based on the outcomes of your test.
