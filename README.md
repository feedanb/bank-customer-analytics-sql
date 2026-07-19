# Bank Customer Analytics & Fraud Detection (SQL)

This project contains production-ready SQL analytics designed to evaluate customer demographics, execute portfolio segmentation, and implement advanced financial fraud detection patterns using **PostgreSQL**.

## Architecture & Database Design
* **Relational Schema:** Implemented three core entities (`customers`, `accounts`, `transactions`) utilizing strict relational constraints (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `CHECK`).
* **Data Integrity:** Used cascading deletes (`ON DELETE CASCADE`) to maintain transactional integrity across relationships.

## Analytical Capabilities Implemented
* **Geographical Insights:** Multi-table `JOIN` operations combined with `GROUP BY` aggregations to map global fund distribution and calculate key customer health metrics.
* **Dynamic Customer Segmentation:** Used complex conditional logic (`CASE WHEN`) to dynamically categorize account equity levels into targeted performance tiers (`VIP`, `Premium`, `Standard`).
* **Fraud Mitigation Engine:** Developed a time-series velocity matching pattern using window functions (`LAG()`) within a Common Table Expression (CTE). This isolates sequential high-value withdrawals executed within 5-minute clusters to flag structural security risks.

## Tech Stack & Tools Used
* **DBMS:** PostgreSQL
* **IDE:** JetBrains DataGrip
