## Nantu A/B Test Tag Documentation

### QA Only Feature

The QA Only feature is a useful tool for preventing unintended test launches for live site visitors. By selecting this checkbox, only individuals using the "nantu_mode=off" query parameter will be able to access the test.

![QA Only](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag01_q_a_only.webp)

### Experiment Name

Enter a descriptive name for your experiment into the relevant field. This name is restricted to a maximum of 20 characters, in order to avoid compatibility issues with the character limits enforced within GA4 custom dimensions.

![Experiment Name](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag02_experiment_name.webp)

### Test Index

To avoid data overlap with other active tests, each experiment requires a unique test index. 

![Test Index](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag03_test_index.webp)

### Test Window Selection

The Test Window feature allows you to target new users by using GA's timestamp cookie. If the test should be applicable to all users, leave this unchecked. However, to target only new visitors, check the box and select the relevant first-visit date range.

![Test Window](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag04_test_window.webp)

### Start Date

This option becomes available when the Test Window is activated. It allows only users whose first site visit was on or after the selected date to participate in the test.

![Start Date](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag05_start_date.webp)

### End Date

This determines that only visitors whose first site visit occurred on or before the selected date are eligible to participate in the test.

![End Date](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag06_end_date.webp)

### Domain Selection

Determine the test's operable domain or subdomain. Nantu Tests utilise localStorage API to track user variation selections, therefore they are confined to a single domain.

![Domain](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag07_domain.webp)

### Variations Table

Here, the different test variations can be established - both the name of each individual variant and its dedicated user traffic.

![Variations Table](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag08_variations_table.webp)

### Variation ID

For the variation ID, select from the available options: control, variation1, variation2, or variation3, etc. You can create up to 99 variations.

![Variation ID](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag09_variation_i_d.webp)

### Variation Name

Enter a suitable name for the variation. To comply with GA4 custom dimension specifications, this name is restricted to 12 characters maximum.

![Variation Name](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag10_variation_name.webp)

### Variation Weight

Adjust the selection likelihood for each variation. If all variants have equal weighting, there is an equal chance of selection for each. If a variant weight is double that of another, it will have twice the chance of being assigned.

![Variation Weight](https://raw.githubusercontent.com/wiki/nantuapp/nantu-gtm-template/images/abtest_tag/nantu_a_b_test_tag11_variation_weight.webp)
