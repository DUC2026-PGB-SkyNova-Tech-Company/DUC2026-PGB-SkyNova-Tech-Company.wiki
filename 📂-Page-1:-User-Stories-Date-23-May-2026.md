📖 Wiki: SkyNovaTech Management Matrix
This page outlines the specific management capabilities, permissions, and features assigned to SkyNovaTech Managers (A, B, C) and the Business Owner within the @SkyNovaTech_Bot ecosystem.
       [ Business Owner ]  --> Full Ownership & Financials
               |
       [ SkyNovaTech A ]   --> Executive / Global Administrator
               |
       [ SkyNovaTech B ]   --> Regional / Operations Manager
               |
       [ SkyNovaTech C ]   --> Frontline / Support Manager
🛠 Management Tier Feature Breakdown
1. Business Owner (The Administrator / Platform Creator)
The Business Owner has absolute authority over the entire SkyNovaTech ecosystem. The bot provides high-level financial oversight, strategic controls, and platform-wide configuration options.
Financial Analytics: Access real-time revenue reports, subscription metrics, and transaction summaries.
Super-Admin Management: Power to appoint, promote, or demote SkyNovaTech A managers.
Platform Configuration: Modify global system settings, update business terms, or issue platform-wide maintenance updates.
2. SkyNovaTech A (Executive / Global Manager)
Acting as the executive operations layer directly under the owner. They manage the overall system health, security, and high-level staff coordination.
System Metrics Monitoring: View overall server performance, active bot sessions, and user growth data.
Manager B & C Oversight: Create, suspend, or audit profiles and logs for Tier B and Tier C managers.
Database & Security Control: Execute secure backups, approve major data changes, and handle high-level escalations.
3. SkyNovaTech B (Operations / Regional Manager)
Responsible for executing day-to-day operations, project milestones, and processing standard commercial transactions.
Operational Control: Monitor specific active workflows, project modules, or regional user pools.
Staff Performance & Task Assignment: Assign support tickets or database tasks to Tier C managers.
Data Auditing: Review standard operational logs, user reports, and verify transaction validity before escalation.
4. SkyNovaTech C (Frontline / Support Manager)
The frontline tier interacting directly with users, processing baseline system entries, and maintaining basic data health.
User Management & Support: Direct interaction with customers, resolving basic support queries, and modifying basic user status flags.
Data Entry & Updates: Perform standard database entries (e.g., updating stock, checking specific user profiles).
Escalation Triggering: Flag unresolved critical errors or complex customer demands up to SkyNovaTech B.
📝 Wiki Page: User Stories (Management Edition)
📅 Sprint & Project Tracking Ledger
Date: May 23, 2026
Staff 1 (System Architect): [Narith Chhoeurt]
Staff 2 (Lead Developer): [Sovinann Sos]
Staff 3 (Product Owner): [Mix Moeng]
🎯 Management User Stories
User Story 1: Platform Profitability & Control
As a Business Owner,
I want to query the bot for daily and monthly financial summaries,
So that I can track business growth and overhead costs without logging into raw database systems.
User Story 2: Executive Delegation & System Safety
As a SkyNovaTech A Manager,
I want to restrict critical structural commands so only Tier A and the Owner can execute them,
So that lower-level managers do not accidentally run bulk data queries or delete essential system records.
User Story 3: Task Workflow Optimization
As a SkyNovaTech B Manager,
I want to use the bot interface to quickly assign unresolved data issues to Tier C team members,
So that tasks are distributed smoothly and operational bottlenecks are cleared fast.
User Story 4: Efficient Frontline Support
As a SkyNovaTech C Manager,
I want to look up a customer’s registration status or clear an active session directly from a single bot command,
So that I can fix client issues instantly while communicating with them in real-time.
🚀 Project Feature Summary
The management layout of the SkyNovaTech platform relies on Role-Based Access Control (RBAC) middleware.


🚀 Summary of Project Features
The SkyNova Tech Company Bot is a centralized utility bot engineered to bridge team interaction and automation. Its primary pillars include:
High Scalability: Code is written with split commands (modularization) instead of one giant file.
State Management: Equipped to handle multi-step user conversations (wizards/scenes) for complex forms or support tickets.
Secure Permissions: Built-in middleware to verify if a user's ID belongs to a designated Staff Member before executing sensitive administrative commands.