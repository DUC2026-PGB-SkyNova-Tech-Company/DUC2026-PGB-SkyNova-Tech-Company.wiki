# User Stories
*Based on INVEST Criteria: Independent, Negotiable, Valuable, Estimable, Small, Testable*

## 1. As a user, I want to navigate the bot easily via menus, so I can access all features without confusion
- ✅ Independent: Works as standalone interface
- ✅ Negotiable: Menu items & order can be adjusted
- ✅ Valuable: Core usability requirement
- ✅ Estimable: Clear scope & effort
- ✅ Small: Only navigation logic
- ✅ Testable: Click all buttons → confirm correct page loads

## 2. As a user, I want to make payments (Type A/B/C) and get a QR code, so I can complete transactions digitally
- ✅ Independent: Separate from other features
- ✅ Negotiable: Payment rules & QR format adjustable
- ✅ Valuable: Main business feature
- ✅ Estimable: Known effort for payment processing + generation
- ✅ Small: Focused only on payment → QR flow
- ✅ Testable: Complete payment → verify QR received & scannable

## 3. As the system, I must handle invalid input gracefully, so the bot never crashes or locks up
- ✅ Independent: Error handling layer
- ✅ Negotiable: Error messages & recovery steps adjustable
- ✅ Valuable: Ensures stability & trust
- ✅ Estimable: Standard validation logic
- ✅ Small: Only rollback & error display
- ✅ Testable: Enter wrong data → confirm safe recovery

## 4. As an admin, I want all actions saved correctly in database, so records are accurate and traceable
- ✅ Independent: Data layer logic
- ✅ Negotiable: Fields & structure adjustable
- ✅ Valuable: Audit & history purpose
- ✅ Estimable: Clear database schema
- ✅ Small: Only insert & verify operations
- ✅ Testable: Perform action → check database → confirm match