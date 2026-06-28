# Task 1: Business Problem Statement

## Business Problem

The company launched a new onboarding and activation campaign to improve user conversion and early engagement. Users were divided into two groups: a **Control Group** (existing onboarding experience) and a **Treatment Group** (new onboarding campaign). The objective is to determine whether the new campaign should be rolled out to all users.

### Decision to Be Made

Decide whether the treatment onboarding campaign should replace the existing onboarding experience for all users.

### Who the Decision Impacts

* New users
* Product Team
* Marketing Team
* Business Leadership

### Metric That Should Improve

The primary success metric is **user conversion and early engagement**. The treatment group should perform better than the control group.

### Risks That Must Be Monitored

* Increased churn rate
* Lower retention
* Decreased subscription conversion
* Poor user experience
* Higher support requests

### Evidence Required

Before making a recommendation, the experiment should demonstrate:

* A statistically significant improvement in the primary metric.
* No negative impact on guardrail metrics.
* Adequate sample size.
* Reliable and consistent experiment results.



# Task 2: Define the North Star Metric

## North Star Metric

**User Activation Rate**

### Why this is the Main Success Metric

User Activation Rate is the North Star metric because the primary objective of the onboarding campaign is to help new users successfully complete the onboarding process and become active users. A higher activation rate indicates that the new onboarding experience is more effective at engaging users early in their journey.

### Why Other Metrics are Supporting Metrics

Other metrics such as conversion rate, retention rate, churn rate, session duration, and support requests provide additional insights into user behavior and campaign performance. However, these metrics measure secondary outcomes and are used to validate that improvements in activation do not negatively impact the overall user experience.

### Connection to Business Growth

Improving the User Activation Rate increases the number of users who successfully adopt the product. Activated users are more likely to become paying customers, remain engaged over time, and generate recurring subscription revenue, directly contributing to business growth.

### Risk of Optimizing this Metric Blindly

Focusing only on User Activation Rate could encourage users to complete onboarding without gaining real value from the product. This may temporarily increase activation numbers while reducing long-term retention, customer satisfaction, and subscription renewals. Therefore, guardrail metrics such as retention, churn, and user satisfaction should also be monitored before making a rollout decision.




# Task 4: Clean and Prepare Experiment Data

## Data Quality Checks Performed

### 1. Missing Values

* Checked all columns for missing values.
* No missing values were retained.
* Missing values, if found, were handled using appropriate methods (imputation or removal based on business relevance).

### 2. Group Counts

* Verified the number of users in the **Control** and **Treatment** groups.
* Confirmed that group assignment was valid and suitable for A/B analysis.

### 3. Duplicate User IDs

* Checked for duplicate `user_id` values.
* Duplicate user records, if found, were removed to ensure each user appeared only once in the experiment.

### 4. Invalid Binary Values

* Verified that binary columns (e.g., Converted, Activated, Retained) contained only valid values (`0` or `1`).
* Invalid values were flagged and corrected or removed before analysis.

### 5. Revenue Outliers

* Reviewed the revenue distribution using descriptive statistics and outlier detection.
* Extreme revenue values were flagged for investigation but were not removed unless confirmed as data errors.

### 6. Segment Distribution Across Groups

* Compared the distribution of customer segments between the Control and Treatment groups.
* Confirmed that the experiment groups were reasonably balanced to avoid selection bias.

## Data Preparation Summary

* Missing values checked and handled.
* Duplicate users removed.
* Binary fields validated.
* Revenue outliers reviewed.
* Control and Treatment group counts verified.
* Segment distribution validated.
* Dataset prepared for experiment analysis and statistical testing.
