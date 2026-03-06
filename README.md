# A/B Test Analysis | python + Tableau
## Step 1. Evaluating Statistical Significance:

For this project, I analyzed an [A/B test dataset](https://drive.google.com/file/d/18Saud53UNkA4wRYjHjrKnSgjWL84wplI/view?usp=sharing) from an e-commerce website (the SQL code used for data extraction is included at the end of the notebook).

**Key Metrics analyzed:**

`add_payment_info / session`

`add_shipping_info / session`

`begin_checkout / session`

`new_accounts / session`


To evaluate statistical significance, I performed a *Z-test* for proportions using the *statsmodels.api* library.

The results were exported to a [CSV file](https://drive.google.com/file/d/1hjge6CrZEildDTW0QfWzBZqJddxmgS-o/view?usp=sharing) with the following structure:

`test_number`, `numerator_event`, `denominator_event`, `conversion_rate_a/b`, `denominator/numinator_count_a/b`, `metric_change_%`, `z_stat`, `p_value`, `significant`, `dimension`, and `dimension_value`.


## Step 2: Building the Tableau Dashboard

The [Tableau dashboard](https://public.tableau.com/views/ABtest_17707318835510/ABtest?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) allows:

1. Visually verify whether data are distributed uniformly between the control and test groups.

2. Monitor all key metrics with the ability to filter by `test number`, `device type`, `channel`, `continent`, and `date`.

3. Compare metric performance between groups and view the percentage lift.

4. Identify which changes are statistically significant based on the Z-test results (P-values) calculated in the previous step.
