-- Staff 
1. User Stories (INVEST)
- As an employee, I want to view daily income, expense, and inventory figures, so that I can track daily operations and verify my work data easily.
Independent: Can be built and deployed separately
Negotiable: Display layout and data fields can be adjusted
Valuable: Saves time on manual checking; improves data visibility
Estimable: Scope and development effort clearly defined
Small: Fits within one sprint
Testable: Values match source records; display works correctly
- As a supervisor, I want to see aggregated and detailed daily data, so that I can review performance, spot issues, and guide the team promptly.
Independent: No dependency on other modules
Negotiable: Aggregation levels and filters are flexible
Valuable: Enables oversight and fast decision-making
Estimable: Clear requirements for data scope and access
Small: Focused only on viewing and filtering
Testable: Aggregations accurate; access permissions work
- As a user, I want data updated in real time, so that I always see the latest status without waiting for manual updates.
Independent: Update mechanism works standalone
Negotiable: Refresh frequency and trigger rules adjustable
Valuable: Ensures data is always current and reliable
Estimable: Technical implementation clear
Small: Limited to data sync and display
Testable: Changes reflect immediately in the view

2. Feature Scope & Functions
📊 Daily Income View
Total daily income
Breakdown: by category, source, transaction type
Comparison: vs previous day / same day last week
List of transactions with key details
🧾 Daily Expense View
Total daily expenses
Breakdown: by category, department, purpose
Approved vs pending expenses
Expense trend overview
📦 Daily Inventory View
Current stock levels per item/location
Daily inflow / outflow / adjustment quantities
Low-stock alerts
Inventory value summary
⚙️ Common Functions
Date selector: pick any day or range
Filter: by category, department, item, user
Export: PDF / Excel for records
Permission control: employees see only relevant data; supervisors see full data

