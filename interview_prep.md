# Junior Data Analyst – Interview Preparation

**Candidate:** Lenox Okoth  
**Target Role:** Junior Data Analyst

## Part 1: Technical Interview Questions

### 1. What is the difference between INNER JOIN and LEFT JOIN in SQL?

An INNER JOIN returns only records that have matching values in both tables.

A LEFT JOIN returns all records from the left table, including records without a match in the right table. Where there is no match, the right-side columns contain NULL.

I would use an INNER JOIN when I only need matching records and a LEFT JOIN when I need to retain all records from the main table, such as identifying customers who have not made purchases.

### 2. How do you handle missing values in a dataset using Pandas?

First, I inspect the dataset using `isnull().sum()` to identify missing values.

I then investigate why the values are missing and decide how to handle them. Depending on the situation, I may:
- Remove rows with missing values using `dropna()`.
- Fill missing numerical values using the mean or median with `fillna()`.
- Fill missing categorical values using the mode or a suitable category.
- Retain missing values when they carry useful information.

I avoid filling missing values blindly because that can introduce bias or affect the accuracy of the analysis.

### 3. What is the difference between mean and median?

The mean is the average obtained by adding all values and dividing by the number of observations.

The median is the middle value after arranging the observations in ascending order.

The mean is useful when data is relatively balanced, while the median is often more reliable when the dataset contains extreme values or outliers.

For example, when analysing customer spending, a few very large purchases can increase the mean. The median may better represent a typical customer's spending.

### 4. What is GROUP BY in SQL, and why is it useful?

`GROUP BY` groups records that share a common value so that aggregate functions can summarise them.

For example:

```sql
SELECT
    product_name,
    SUM(quantity * unit_price) AS total_sales
FROM sales
GROUP BY product_name;
```

This helps businesses compare product performance, identify popular products and understand sales patterns.

### 5. What is a p-value in hypothesis testing?

A p-value measures how compatible the observed data is with the null hypothesis, assuming that the null hypothesis is true.

A small p-value, commonly below 0.05 when that significance level has been selected, provides evidence against the null hypothesis.

However, a p-value does not tell us the probability that the null hypothesis is true, nor does it measure the practical importance of a result.

I would interpret it alongside the study design, effect size and business context.

## Part 2: Behavioural Interview Questions – STAR Method

### 1. Tell me about a time you faced a technical challenge.

**Situation:** During my PLP Data Analytics assignments, I worked on datasets that required cleaning, organising and analysing before useful insights could be produced.

**Task:** My responsibility was to prepare the data, perform the analysis and communicate meaningful findings.

**Action:** I used Python and Pandas to inspect and clean the data, applied analytical techniques and organised my work into notebooks. I also used SQL in my fintech growth analytics project to explore business questions.

**Result:** I gained practical experience handling data problems, improved my analytical thinking and became more confident applying programming skills to real-world scenarios.

### 2. Tell me about a time you demonstrated teamwork or collaboration.

**Situation:** Through my learning and software development journey, I have worked with other learners and participated in collaborative learning activities.

**Task:** I needed to communicate ideas, contribute to shared learning and make progress towards common goals.

**Action:** I shared knowledge, discussed technical challenges and remained open to feedback. I also continued developing my own projects while learning from others.

**Result:** I strengthened my communication and collaboration skills and learned the importance of sharing knowledge, accepting feedback and working towards common objectives.

## Part 3: Questions I Can Ask the Interviewer

1. What tools and technologies does your data analytics team use?
2. What would success look like for someone in this junior analyst position during their first three months?
3. What opportunities are available for professional development and mentorship?

## Final Interview Reminder

- Explain your answers in your own words.
- Use your PLP projects as practical examples.
- Do not exaggerate your experience.
- Explain not only what you did, but why you did it.
- When you do not know an answer, explain how you would investigate it.
- Keep your answers clear, confident and relevant.

**My professional goal:** To grow into a skilled Data Analyst who uses data to support informed business decisions and solve practical problems.
