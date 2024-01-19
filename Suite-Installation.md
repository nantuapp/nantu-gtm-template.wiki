# Nantu AB Test Suite Installation Guide

Nantu AB Test Full Suite include the following components:

- AB Testing Tag Template: Split the traffic between variations
- GA4 Tracking Helper Tag: Set GA4 dimensions for measuring results
- Trigger Creation Helper: Helps to run the AB Test on specific pages, also setup on which devices the test will run
- QA Helper Tab: Displays a tab to the right of the page to preview variations easily
- QA Container: Setup a second GTM container to preview tests easily
- Clarity Helper: Adds Microsoft Clarity to provide heatmaps and recordings of user interactions

The following steps will help to install it on your site:

## Download Steps

Before you begin the installation process, you need to download the Nantu AB Test Full Suite site to import it on your GTM container

### Step 1: Access Nantu GitHub Repository

1. Open your web browser and navigate to the [Nantu Full Suite export](https://github.com/nantuapp/nantu-gtm-tag-development/blob/main/GTM_import/NantuTestSuiteFull.json).

![Download Step 1](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/suite_install/download01.webp)

### Step 2: Download the container export

1. On the Nantu GitHub repository page, click the Download raw file button.

![Download Step 2](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/suite_install/download02.webp)

2. Click on the \"Code\" tab to proceed.

Now that you have successfully downloaded the file, you are ready to proceed with the import steps.

## Import Steps

Follow these simple steps to successfully import the Nantu AB Test Full Suite:

### Step 1: Access Google Tag Manager

1. Open your web browser and navigate to [Google Tag Manager](https://tagmanager.google.com/).

![Install Step 1](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/suite_install/import01_visit_page.webp)

### Step 2: Create New Workspace

1. Once you're logged in to Google Tag Manager, you'll find yourself in the GTM workspace.
2. In the left-hand menu, click on \"Default Workspace.\"

![Install Step 2](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/suite_install/import02_click_workspace.webp)

3. Within the \"Workspace\" section, click on the \"+\" button located on the upper right corner of the screen.

![Install Step 3](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/suite_install/import03_new_workspace.webp)

4. Name the Workspace \"Nantu Installation\"

![Install Step 4](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/suite_install/import04_name_workspace.webp)

5. Save the Workspace

![Install Step 5](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/suite_install/import05_save_workspace.webp)

### Step 3: Import the Nantu AB Test Suite Container

1. Click on the \"Admin\" Button

![Install Step 6](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/manual_installation/import06_go_to_admin.webp)

2. From the list, select \"Import Container\"

![Install Step 7](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/manual_installation/import07_import_container.webp)

3. Click the \"Merge\" radio button

![Install Step 8](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/manual_installation/import08_merge.webp)

4. Select \"Existing\" Workspace

![Install Step 9](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/manual_installation/import09_existing_workspace.webp)

5. Click \"Choose container file\"

![Install Step 10](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/manual_installation/import10_choose_container.webp)

6. Select \"Nantu Installation\" Workspace

![Install Step 11](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/manual_installation/import11_select_nantu_installation.webp)

7. Check the details and make sure **no Tags, Triggers, Variables or Templates will be deleted**, then click \"Confirm\"

![Install Step 12](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/manual_installation/import12_confirm.webp)

