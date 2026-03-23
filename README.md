# Screen Time, Sleep & Stress Analysis

## 📊 Exploratory Data Analysis (EDA) Conclusion

This project explored a “Screen Time, Sleep, and Stress” dataset to understand how digital behavior and lifestyle factors influence stress and productivity. The analysis covered relationships between variables such as social media usage, sleep duration, phone usage, caffeine intake, and occupation.

Initial correlation analysis using Pearson correlation revealed very weak linear relationships between most variables. This indicated that simple linear assumptions were insufficient to explain the patterns in the data. To address this, further analysis was conducted using alternative approaches such as Spearman correlation, grouped analysis (binning), and trend-based visualizations.

Through bivariate analysis, several behavioral patterns were observed. Social media usage and phone usage demonstrated slight increases in stress at higher usage levels, suggesting possible threshold effects rather than consistent linear trends.

Due to the large dataset size, traditional scatter plots were often congested. To overcome this, techniques such as hexbin plots, transparency adjustments, and sampling were used to better visualize data density and uncover underlying patterns.

Further analysis using binning and grouped averages helped reveal non-linear relationships that were not captured by correlation matrices. These included potential threshold behaviors, where stress levels changed more noticeably beyond certain levels of screen time or sleep duration.

Overall, the dataset does not exhibit strong linear relationships between variables, suggesting that human behavioral factors such as stress are influenced by complex, non-linear interactions and possibly additional unobserved variables. This highlights the importance of using multiple analytical approaches during EDA rather than relying solely on correlation metrics.

This analysis provides a solid foundation for future steps such as feature engineering and predictive modeling, where non-linear transformations and engineered features may help improve model performance.
