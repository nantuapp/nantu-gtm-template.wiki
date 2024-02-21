# Nantu AB Test Create Guide

## Create Test Folder

1. Go to Google Tag Manager

![Go to Google Tag Manager](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_folder01_go_to_google_tag_manager.webp)

2. Select Folders from the left menu

![Click on Folders](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_folder02_click_on_folders.webp)

3. Create a New Folder by Clicking the New Folder Button

![Click on New Folder](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_folder03_click_on_new_folder.webp)

4. Enter "Nantu AB Test " followed by a unique number

![Enter Folder Name](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_folder04_enter_folder_name.webp)

5. Create the folder by clicking the Create Button

![Click on Create](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_folder05_click_on_create.webp)

## Create Nantu Target Variable

1. Open Dropdown of the Test Folder to create a new variable

![Add New Variable](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable01_add_new_variable.webp)

2. Use a Name that starts with the prefix "Nantu AB Test" followed by the test index and the suffix " - Run Test"

![Name The Variable](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable02_name_the_variable.webp)

3. Click the icon to edit the variable configuration

![Configure the Variable](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable03_configure_the_variable.webp)

4. Select "Nantu Target Selector" from the Variable Type list

![Select Nantu Target Selector](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable04_select_nantu_target_selector.webp)

5. Enable the Device Types you want to target by clicking the checkboxes

![Enable Device Types](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable05_enable_device_types.webp)

6. If you want to run the test on some specific URLs it is easier to set them here since you don't need to use regular expressions. To do so, click the "Run on specific urls" checkbox

![Run on Specific URLs](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable06_run_on_specific_u_r_ls.webp)

7. Add a New URL by clicking "Add Row" button

![Add URL Row](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable07_add_u_r_l_row.webp)

8. Select the conditions for each URL

![Enter URL condition](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable08_enter_u_r_l_condition.webp)

9. Add the new condition

![Save URL Condition](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable09_save_u_r_l_condition.webp)

10. Save Variable

![Save Variable](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_nantu_target_variable10_save_variable.webp)

## Create Test Trigger

1. Open Dropdown of the Test Folder to create a new trigger

![Add New Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_trigger01_add_new_trigger.webp)

2. Enter the trigger name with the prefix "Nantu AB Test" followed by the index number and a descriptive name

![Name Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_trigger02_name_trigger.webp)

3. Edit the Trigger Configuration

![Edit configuration](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_trigger03_edit_configuration.webp)

4. Select "DOM Ready" from the trigger types list

![DOM Ready Event](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_trigger04_d_o_m_ready_event.webp)

5. Add additional conditions by selecting "Some DOM Ready Events"

![Some DOM Ready Events](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_trigger05_some_d_o_m_ready_events.webp)

6. Add the condition "Correct Environment equals yes"

![Correct Environment](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_trigger06_correct_environment.webp)

7. Add another condition that uses the variable previously created, it should equal yes

![Add Test Variable Condition](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_trigger07_add_test_variable_condition.webp)

8. Save The test trigger

![Save Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_trigger08_save_trigger.webp)


## Create Test Tag

1. Open Dropdown of the Test Folder to create a new tag

![Add New Tag](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag01_add_new_tag.webp)

2. Enter a name that starts with the prefix "Nantu AB Test" the test index and followed by a descriptive name

![Enter Name](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag02_enter_name.webp)

3. Edit the tag configuration

![Edit Tag Configuration](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag03_edit_tag_configuration.webp)

4. Select "Nantu A/B Test" from the tag type list

![Select Nantu AB Test](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag04_select_nantu_a_b_test.webp)

5. Enter a Descriptive name for the Experiment Name

![Enter Experiment Name](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag05_enter_experiment_name.webp)

6. Each Test needs an unique Index number. Enter it in the "Test Index" field

![Enter Test Index](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag06_enter_test_index.webp)

7. Enable the test window by clicking the checkbox and entering the dates of the first visit for the users you want to admit. It checks Google Analytics cookie to find the user's first date

![Enable Test Window](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag07_enable_test_window.webp)

8. Enter the domain where the test should run

![Enter Domain](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag08_enter_domain.webp)

9. Click "Add New Variation" button to enter a new variation

![Add New Variation](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag09_add_new_variation.webp)

10. Add a control variation with the ID control, Name control and Weight of 50

![Add Control](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag10_add_control.webp)

11. Add the first variation with the ID variation1, Name "Variation 1" and Weight of 50

![Add First Variation](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag11_add_first_variation.webp)

12. Edit Tag Trigger

![Edit Tag Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag12_edit_tag_trigger.webp)

13. Select the test trigger we created before

![Select Test Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag13_select_test_trigger.webp)

14. Add an exception

![Add Exception](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag14_add_exception.webp)

15. Select "Nantu Mode OFF" from the list of triggers

![Add Nantu Mode OFF Exception](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag15_add_nantu_mode_o_f_f_exception.webp)

16. Save the test tag

![Save Test Tag](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_test_tag16_save_test_tag.webp)



## Create Variations Trigger

1. Open Dropdown of the Test Folder to create a new trigger

![Add New Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger01_add_new_trigger.webp)

2. Enter the name of the trigger using the prefix nantu_ followed by the test index and the suffix execute. Example: nantu_1_execute

![Name Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger02_name_trigger.webp)

3. Edit the trigger configuration

![Edit Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger03_edit_trigger.webp)

4. Select Custom Event from the Trigger Type List

![Select Custom Event](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger04_select_custom_event.webp)

5. The event name should match the Tag name but it starts with a ^

![Enter Event Name](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger05_enter_event_name.webp)

6. Enable regex matching by clicking Use regex matching checkbox

![Enable Regex](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger06_enable_regex.webp)

7. Select some custom events

![Select Some Custom Events](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger07_select_some_custom_events.webp)

8. Add the condition "Correct environment equals yes"

![Environment Condition](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger08_environment_condition.webp)

9. Click Save button to save the trigger

![Save Condition](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variations_trigger09_save_condition.webp)


## Create Variation Tag

1. Open the dropdown menu of the Test Folder to add a New Tag

![Click on Add New Tag](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag01_click_on_add_new_tag.webp)

2. Enter Nantu Test followed by a number and Variations Code, then Add the Tag Configuration by clicking the pen icon

![Edit Tag Configuration](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag02_edit_tag_configuration.webp)

3. Select Custom HTML Tag

![Click on Custom HTML Tag](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag03_click_on_custom_h_t_m_l_tag.webp)

4. Visit the URL https://github.com/nantuapp/nantu-gtm-tag-development/blob/main/src/test_template/test.html in a new tab and Click the Raw Button

![Click on Raw](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag04_click_on_raw.webp)

5. Use a text editor to search all occurrences of nantu_x and replace them with nantu_1, then  copy all text

![Search and Replace](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag05_search_and_replace.webp)

6. Paste the test HTML Code inside the HTML Field

![Paste Code](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag06_paste_code.webp)

7. Enter the code that modifies only if nantu_1_selected_variation is "variation1". The code should be inside the comments showing where to add it

![Enter change code](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag07_enter_change_code.webp)

8. Enter the CSS code inside the <style> tags

![Enter CSS](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag08_enter_c_s_s.webp)

9. Select Triggering

![Select Trigger](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag09_select_trigger.webp)

10. Select nantu_1_execute trigger from the list

![Click variation execute](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag10_click_variation_execute.webp)

11. Save the Tag

![Click on Save](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/create_variation_tag11_click_on_save.webp)




## Preview Test

1. Click the preview button

![Click on Preview](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/preview_test01_click_on_preview.webp)

2. Enter the page URL and add the query variable nantu_mode=qa to display the QA tab

![Enter test URL](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/preview_test02_enter_test_u_r_l.webp)

3. Click Connect button. It will open the test page on a new window

![Click on Connect](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/preview_test03_click_on_connect.webp)

4. In this case it is displaying the first variation **V1** , to see a different variation Click the button "Edit Variations"

![Click on Edit Variations](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/preview_test04_click_on_edit_variations.webp)

5. Buttons to display each variations will appear, Click **C** to preview the control

![Click on C](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/preview_test05_click_on_c.webp)

6. When previewing Control the letter next to the test number is **C** in the QA Tab

![Preview Control](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/create_test/preview_test06_preview_control.webp)



