Dukkan Retail: Finance Data Warehouse

The project builds a finance data warehouse for Dukkan Retail, a store chain in the Middle East. The company sells through 29 physical stores in Jordan, the UAE, Saudi Arabia, Kuwait, Qatar and Egypt, plus one online store. Its daily operations are recorded in a SQL Server database: about 150,000 orders, 300,000 order lines, 150,000 customer payments, supplier invoices and payments, general ledger entries and budgets for 2024–2025.

Today the finance team's questions need long queries across many tables, and different people get different numbers. The project gives them one consistent place to analyse sales, cash, suppliers and profit.

What was built

A galaxy schema (fact constellation) in a new dw schema. It has five fact tables:
Sales (one row per order line)
Customer payments
Supplier invoices (an accumulating snapshot at 31 Jan 2026)
General ledger
Budgets

They share six conformed dimensions: date, customer, store, product, supplier and account. The date dimension plays three roles for invoices (invoice date, due date, last payment date). Every dimension has integer surrogate keys and a -1 "Unknown" member.

Rebuildable T-SQL scripts that create the tables with primary and foreign keys, load the dimensions, then load the facts. Running them twice gives the same result.
Data quality rules applied during the load:
Country spellings are standardised (UAE, U.A.E. and KSA).
Emails are trimmed and lower-cased.
Walk-in customers map to the Unknown member.
Missing subcategories show as "Unassigned".
Cancelled orders are left out of the sales fact.
Unpaid invoices are kept with an unknown payment date.
An automated test script with 56 PASS/FAIL checks: row counts, orphan keys, totals against the source, duplicates, the data quality rules and the official checkpoints. All of them pass.
12 analysis queries using window functions (LAG, RANK, ROW_NUMBER, SUM OVER). They cover monthly sales trends, top products and stores, loyalty tiers, returns and cancellations, payment methods, comparing sales with cash received, supplier aging, store P&L, budget against actual, and checking the ledger against the sales data.

Key findings

Net sales grew 18.4% in 2025 to $33.6M, and November–December bring in about a third of the year's revenue.
The online store is by far the most profitable. Outlet stores barely break even.
Riyadh Central is 17.5% over its expense budget, by about the same percentage in every account, which points to a budget set too low.
Three manual journal entries explain every month where the ledger and the sales data disagree, and they should be reviewed.

Tools: SQL Server (T-SQL), dimensional modelling (Kimball), Graphviz for the ER diagram, and DuckDB/Python to check the results.
