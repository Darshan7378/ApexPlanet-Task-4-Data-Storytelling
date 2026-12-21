# Hypothesis Testing Summary

## Research Question
Is there a statistically significant difference in total customer spending between male and female customers?

## Hypotheses

- **Null Hypothesis (H₀):** There is no statistically significant difference in average total spending between male and female customers.
- **Alternative Hypothesis (H₁):** There is a statistically significant difference in average total spending between male and female customers.

## Methodology

- Test: Welch's Independent Samples t-test
- Significance level: 0.05
- Confidence level: 95%
- Unit of analysis: Total spending per customer
- Customers with inconsistent gender labels were excluded.

## Results

| Metric | Result |
|---|---:|
| Male customers | 468 |
| Female customers | 445 |
| Male mean spending | ₹143,641.79 |
| Female mean spending | ₹138,779.51 |
| Mean difference | ₹4,862.28 |
| t-statistic | 0.6209 |
| p-value | 0.5348 |
| 95% confidence interval | −₹10,505.79 to ₹20,230.35 |

## Interpretation

Since the p-value (0.5348) is greater than the significance level (0.05), we fail to reject the null hypothesis.

The 95% confidence interval includes zero, which also indicates that the observed difference is not statistically significant.

This does not prove that male and female customers spend exactly the same amount. It means the dataset does not provide sufficient evidence of a difference.

## Business Conclusion

Based on this analysis, gender alone should not be used as the basis for customer segmentation or marketing decisions. Further analysis using product preferences, purchase frequency, customer lifetime value, and other variables may provide more actionable insights.

**Limitation:** This is observational sales data. Revenue is not profit, and the analysis does not establish causation.
