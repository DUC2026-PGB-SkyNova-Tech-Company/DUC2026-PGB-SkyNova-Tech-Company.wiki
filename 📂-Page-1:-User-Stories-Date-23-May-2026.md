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


-- Manager
1. User Stories (INVEST)
- As a manager, I want the system to automatically record employee check-in and check-out times, so that I can track attendance, working hours, and ensure punctuality without manual logging.
Independent: Attendance module works separately from other functions
Negotiable: Support for mobile/desktop/biometric check-in can be adjusted
Valuable: Eliminates manual entry errors; saves time; creates reliable attendance history
Estimable: Clear logic for time capture, storage, and reporting
Small: Focused only on arrival/departure tracking
Testable: Times match actual clock-in/clock-out; reports are accurate
- As a manager, I want all daily expenses submitted or incurred to be automatically captured and stored, so that I have a complete, accurate record of spending and can review costs easily.
Independent: Expense tracking can be developed and updated separately
Negotiable: Expense categories, approval rules, and data fields are adjustable
Valuable: Prevents missing records; simplifies auditing; supports cost control
Estimable: Scope includes data entry, validation, storage, and summary
Small: Limited to expense recording and storage
Testable: Every expense is saved; values and details are correct
- As a manager, I want inventory changes and related weekly expenses to be logged automatically, so that I always know stock levels and total inventory-related costs without manual entry.
Independent: Inventory and weekly cost tracking functions independently
Negotiable: Definition of weekly expenses, inventory categories, and update frequency can be modified
Valuable: Maintains real-time inventory visibility; ensures accurate cost calculation; supports procurement decisions
Estimable: Clear logic for tracking stock movements and aggregating weekly costs
Small: Targets only inventory data and weekly expense aggregation
Testable: Stock levels update correctly; weekly totals match daily records
- As a manager, I want all recorded data to be organized and retrievable by day, week, or employee, so that I can generate reports and analyze operations quickly.
Independent: Reporting and organization layer is separate
Negotiable: Report formats, filters, and grouping options are flexible
Valuable: Enables fast review, comparison, and decision-making
Estimable: Standard reporting structures and database queries are defined
Small: Focused only on data retrieval and display
Testable: Data is grouped and filtered correctly; reports are consistent

2. System Functions & Scope
🕒 Attendance Management
Automatic check-in: timestamp, user ID, location/device
Automatic check-out: timestamp, auto-logout if forgotten
Calculate daily/weekly working hours
Flag late arrival, early departure, or missing records
Store history by employee and date
🧾 Expense Tracking
Daily Expenses: auto-record amount, category, employee, description, date
Support: direct entry, import from receipts, integration with payment tools
Validate data before saving; prevent duplicate entries
Link expenses to department, project, or purpose
Save full history with audit trail
📦 Inventory & Weekly Expenses
Track: stock in, stock out, adjustments, current quantity, unit cost
Auto-calculate daily inventory value changes
Weekly Expenses: auto-sum all inventory-related costs (purchases, adjustments, losses) + other recurring weekly expenses
Generate weekly total and breakdown by category
Alert for low stock or unusual cost changes
📑 Record & Reporting
All data saved automatically to database; no manual save required
View/export records by: date range, employee, category, type
Reports: Attendance Summary, Daily Expense Report, Inventory Status, Weekly Cost Statement
All records immutable once saved; edits logged with reason and user
