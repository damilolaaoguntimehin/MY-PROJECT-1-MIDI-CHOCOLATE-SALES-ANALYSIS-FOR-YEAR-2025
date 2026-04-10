Introduction: 

Project Objective and Scope:
As I transition into data analysis, I am excited to share my first project where I built a dashboard in Excel for a chocolate store to transform their raw transaction data into actionable insights using key metrics and charts. This hands-on project helped me apply skills in data cleaning, pivot tables, and dashboard design to tell a story with the data. It explains the data journey, key insights, and concrete recommendations retailers, product managers, marketing teams, operations staff and brand managers can use.

Data Story and Structure:

This section provides a detailed description of how I analyzed the data and its journey through my analysis process. The dataset used in this analysis is obtained directly from Kaggle, a popular platform for data science and machine learning datasets and is assumed to have been collected through automated processes or provided by the original data owner.

The dataset contains approximately 500 rows, with each row representing a transaction. The columns includes: — Date, Brand, Product Type, Country, Sales Channel, Payment Method, Price (in USD), Units Sold, Revenue (in USD) and runs from January to December 2025.

Using standard Excel functions to clean the data: I removed duplicates, dropped null values, standardized formats and deleted blank rows.

Early Observations — Pre Analysis Highlights:

Before diving into charts, trends, and conclusions, I took a step back to understand what this dataset is really telling us — and just as importantly, what it can reliably tell us.

The dataset captures chocolate sales transactions across different markets, products, and customer interactions. Each row represents a single transaction, and together they form a structured view of how chocolate products move through the business — from purchase to revenue generation.

To make sense of it, I first categorized the data into two broad categories:

The Dependent variables — the outcomes ultimately cared about: price($), units sold, and revenue($). These are the measures of performance, the “what happened” in the business.

The Independent variables —these factors potentially influence the dependent variables and was used to derive insights. They include date, brand, product type, country, sales channel, and payment method. In simple terms, these are the levers that shape performance and help answer the “why”.

This structure allowed me to move beyond the raw data and start asking meaningful business questions.

Which brands are driving the most revenue, and is that due to pricing, volume, or both?
What product types dominate sales, and are certain categories more concentrated in terms of units sold?
How do sales vary across countries and channels?
What does customer behavior look like when it comes to payment methods?
Are there visible seasonal patterns influencing chocolate sales?
These questions are not just exploratory — they are foundational. They help frame the analysis in a way that connects directly to business performance and decision-making.

Deep Dive - In-Analysis Findings and Hypotheses:

Using Pivot Tables to summarize the sales trend, revenue by country, product, brand, units sold and the transaction by amount , I added slicers and a quick filter by country and product type for a deeper dive. The Key Insights from the analysis revealed:

— Total Revenue for 2025 hit $716,695.57, with France leading all countries at $89,956.88 followed closely by Canada ($80,937.24) and India($77,033.35)
— The transaction by amount chart showed most purchases were small, $0–$1,000, so the high volume customers weren’t driving the business.

— The sales trend line dropped hard in April ($36,590.68) and peaked in June ($74,794.70), likely due to a seasonal event or promotion.

— The best-selling product type was Chocolate Box both in revenue (21.12%), and in units (10,291 units) implying it is both popular and profitable.

— Toblerone’s lead in brand performance ($118,291.29) points to strong brand equity or superior distribution in top countries.

Hypotheses to validate:

What drove the big sales in June? Promotions, holidays, or something else?
Are inventory shortage hurting April/July sales?
Is France’s success due to local pricing or better distribution?
Is the USA underperforming due to distribution or pricing issues?
For the mid-range transactions — can we boost average order value methods to shift buyers to higher brackets?


Post Analysis Insights and Recommendations

— Revenue by Country:

France’s lead is clear — prioritize it for targeted growth investments and investigate successful practices in France that can be applied in the US market.

— Revenue by Product Type: 

Chocolate Box tops revenue and units share; Pairing other products such as white and dark chocolate bundles with Chocolate Box will boost sales

— Sales Trend Line: 

Fluctuating sales with a summer surge—Implement promotional strategies and ensure inventory for Chocolate Box and Toblerone is ready by May to capture the June rush.

Develop targeted campaigns for April and similar low-performing months based on insights from peak months. Consider promotions, customer loyalty programs, and feedback collection to boost sales during off-peak times.

— Transaction Amount Area Chart:

Majority revenue is in 1,000–2,000 range — Boost average sales by suggesting more treats per product

Enhance promotional efforts for higher-priced items to elevate their visibility and attractiveness in the marketplace.

— Units Tree map: Heavy products concentration — Focus on fast moving products to avoid loosing sales

— Revenue by Brand: Toblerone, Mars, and Lindt top the list —

Explore joint marketing initiatives or partnerships that could benefit the brands.

Regularly evaluate brand performance against market dynamics to adapt strategies accordingly.

Conclusion:

This report wraps up my first end-to-end Excel dashboard project analyzing MIDI chocolate sales in 2025. It summarizes what the data shows about revenue, product and brand performance, seasonality, and geography; documents the data-cleaning and dashboarding steps I took as a beginner to translate raw data into findings and practical recommendations for inventory, promotions, pricing, and further analysis.

The goal is to give stakeholders a sharp, actionable performance snapshot and a plan to boost decisions with better data and automation.

<img width="1864" height="825" alt="Midi Chocolate sales dashboard" src="https://github.com/user-attachments/assets/0e6b6635-0a80-42c5-826a-187eafe31895" />
<img width="1864" height="825" alt="Midi Chocolate sales dashboard" src="https://github.com/user-attachments/assets/dd37b461-a715-4b41-94ea-a600537e17b5" />

