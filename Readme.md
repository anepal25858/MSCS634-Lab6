
# Purpose of the Lab Work

The purpose of this lab was to apply market basket analysis techniques using the Online Retail dataset. The goal was to preprocess real-world transactional data, transform it into a usable basket format, and then generate frequent itemsets and association rules using Apriori and FP-Growth. Through this process, the lab aimed to help understand how retailers identify co-purchased products, discover hidden purchase patterns, and support data-driven decision-making such as product bundling and cross-selling strategies.



# Key Insights From the Analysis and Association Rules

The analysis generated several frequent itemsets and strong association rules. Items such as giftware, home décor products, and seasonal items appeared together frequently, showing clear customer buying patterns. Many rules displayed high confidence and lift values, indicating strong relationships between certain product combinations. These insights suggest opportunities for product bundling, targeted promotions, and improved inventory planning. Additionally, FP-Growth was able to extract deeper patterns faster, reinforcing its suitability for larger retail datasets.



# Challenges Faced and Decisions Made During the Lab

Several practical challenges were encountered, including file-loading issues due to encoding errors, missing dependencies such as openpyxl, and the need to clean the dataset before analysis. Decisions had to be made regarding which invoices to remove, how to handle missing customer IDs, and selecting appropriate minimum support thresholds. Lower support values increased computation time for Apriori, so a balanced threshold was chosen to ensure meaningful results without excessive processing. These challenges ultimately strengthened understanding of data preprocessing, algorithm selection, and practical considerations when working with real-world retail data.



