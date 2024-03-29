## Nantu A/B Test tag

### QA Only

It is pretty useful to prevent launching test for live visitors by accident
This checkbox makes sure that visitors can see this test only if the use the "nantu_mode=off" query variable

![QA Only](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag01_q_a_only.webp)

### Experiment Name

This field contains a descriptive name for the test. I has a limit of 20 characters to prevent issues with GA4 custom dimensions character limit

![Experiment Name](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag02_experiment_name.webp)

### Test Index

Each test needs a unique index number to prevent mixing up data with other running tests

![Test Index](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag03_test_index.webp)

### Test Window

This field helps to target the test for new Users only by using the timestamp of GA cookie. If you want to enable it for all visitors you can leave it unchecked. 
To target new visitors check the checkbox and select the dates when the users visited the page for the first time.

![Test Window](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag04_test_window.webp)

### Start Date

This field is available only when test window is enabled. Only the visitors whose first visit was this date or a later will be admitted to the test

![Start Date](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag05_start_date.webp)

### End Date

Only the visitors whose first visit was this date or before will be admitted to the test

![End Date](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag06_end_date.webp)

### Domain

The domain or subdomain where the test will run, Nantu Tests use localStorage API to remember the selected variation for the user. For that reason it can only run on one domain

![Domain](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag07_domain.webp)

### Variations Table

We can setup the different variants of test along with the name of the each variation and how much traffic it will receive

![Variations Table](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag08_variations_table.webp)

### Variation ID

The id of the variation, only the values control, variation1, variation2, variation3 are accepted

![Variation ID](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag09_variation_i_d.webp)

### Variation Name

This contains a descriptive name for each variation, it has a limit of 12 characters to not exceed the GA4 custom dimension character limit

![Variation Name](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag10_variation_name.webp)

### Variation Weight

This number setups how likely is to show a variation to a user, if all variations have the same weight they have the same probability to be assigned to a user. If a weight is 2 times higher than other it is 2 times more likely to be assigned

![Variation Weight](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag11_variation_weight.webp)

