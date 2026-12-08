# Smart E-Commerce & Service Order Fulfillment System (Zapier Automation)

End-to-end automated order intake, line-item inventory logging, status sync, and batch digest reporting system built with **Zapier Interfaces, Zapier Tables, Filter, Formatter, Looping, Digest by Zapier, Google Sheets, and Gmail**.

---

## The Problem
Small e-commerce and service businesses waste hours manually verifying incoming orders, splitting multi-item orders into inventory sheets, updating order statuses, and sending repetitive confirmation emails—leading to human errors and inbox clutter.

## The Automated Solution
1. **Client Intake & Central Database:** Created a custom frontend order form (`QuickOrder Portal`) connected directly to a structured `Orders Master DB` in Zapier Tables.
2. **Smart Validation & Line-Item Splitting (Zap A):** Configured `Filter by Zapier` to block invalid/zero-value submissions, then used `Formatter` + `Looping by Zapier` to split comma-separated multi-product orders into individual rows in Google Sheets (`Order_Items_Log`).
3. **Auto-Status Sync & Instant Confirmation:** Automatically updates the master record status to `Confirmed` and sends a personalized order receipt to the customer via Gmail.
4. **Management Batch Reporting (Zap B):** Implemented `Digest by Zapier` (Threshold-based) to consolidate every 3 incoming orders into a single, clean executive summary email—eliminating notification fatigue.

## Key Results & Business Impact
- **100% elimination** of manual order logging and status updates.
- **66% reduction** in admin notification emails through automated batch digests.
- **Zero-error** multi-item inventory tracking.

---

## System Screenshots

### 1. Central Database (`Orders Master DB`)
![Orders Master DB](1._Orders_Master_DB.png)

### 2. Zap A — Order Validation, Looping & Confirmation Workflow
![Zap A Workflow](2._Zap_A_Flow.png)

### 3. Zap B — Management Batch Digest Workflow
![Zap B Workflow](3._Zap_B_Flow.png)

### 4. Split Line-Item Inventory Log (`Google Sheets`)
![Google Sheets Log](4._Order_Items_Log_Google_Sheet.png)

### 5. Automated Admin Batch Summary Email
![Batch Summary Email](5._Batch_Order_Summary_Email.png)
