*Last updated: March 2026*

# Financial Calculations & Brand Terminology

This document establishes the mathematical formulas behind HMS Tracker's calculated metrics and provides the complete vocabulary matrix for user interface copywriting.

---

## 1. Derived Calculations (Computed On-The-Fly)

All dynamic metrics are computed at runtime by `js/utils.js`. Calculated numbers are never stored in the encrypted persistence layer to prevent data redundancy and stale synchronization errors.

### Net Worth (Your Capital Today)
Calculated by summing all positive assets and subtracting outstanding debts:

$$\text{Net Worth} = \sum \text{Cash Accounts} + \sum \text{Physical Assets (Current)} + \sum \text{Investments (PKR)} - \sum \text{Liabilities}$$

- **Cash Accounts:** Liquid bank accounts, mobile wallets, cash in hand.
- **Physical Items:** Laptops, cameras, vehicles, equipment (evaluated at current estimated resale value, not original purchase price).
- **Investments:** Stocks, crypto holdings, index funds (converted to PKR using live/cached exchange rates).
- **Liabilities:** Unpaid credit cards, private loans, outstanding payables.
- **Implementation:** `calcNetWorth(assets)` in `js/utils.js`.

### Capital Velocity (Momentum Metric)
Measures the daily rate of net worth expansion or contraction over a rolling 30-day window:

$$\text{Capital Velocity} = \frac{\text{Latest Snapshot Net Worth} - \text{Net Worth 30 Days Ago}}{30}$$

- Rendered as `▲ +Rs 1,200/day` (green/gold) or `▼ -Rs 450/day` (red).
- When fewer than 30 days of history exist, the formula divides by the actual number of elapsed snapshot days.
- **Implementation:** `calcVelocity(snapshots)` in `js/utils.js`.

### Profit & Loss Percentage (P&L %)
Tracks capital appreciation or depreciation on physical equipment and investment holdings:

$$\text{P\&L \%} = \frac{\text{Current Value} - \text{Purchase Price}}{\text{Purchase Price}} \times 100$$

- Rendered on individual asset line items with color-coded positive/negative badges.

### Goal Pace Requirement
Calculates the required monthly savings rate to achieve a target by its designated deadline:

$$\text{Required Monthly Pace} = \frac{\text{Target Amount} - \text{Current Saved}}{\max(1, \text{Months Remaining})}$$

- Displayed on active goal cards (e.g. `Pace: Rs 15,000/mo`).
- If the current date exceeds the target deadline, the card switches to an `Overdue` state.

### Auto-Sweep Allocation
Automatically diverts a predefined percentage of incoming capital into a specific goal whenever income exceeds a set minimum:

$$\text{Sweep Amount} = \begin{cases} (\text{Transaction Amount}) \times \frac{\text{AutoSweep \%}}{100} & \text{if Transaction Amount} \ge \text{Threshold} \\ 0 & \text{otherwise} \end{cases}$$

---

## 2. Brand Terminology & Vocabulary Matrix

HMS Tracker strictly avoids passive personal-finance terminology. The language reflects deliberate, entrepreneurial stewardship of capital:

| Traditional Finance Term | HMS Tracker Brand Copy | Strategic Rationale |
|---|---|---|
| **Net Worth / Total Balance** | **Your Capital Today** | Reframes passive balance into active, deployable resources. |
| **Daily Growth / Rate of Change** | **Capital Velocity** | Emphasizes physical momentum (`Rs/day`) over percentage abstraction. |
| **Expense / Spending** | **Deploy Capital** | Replaces consumption mentality with deliberate capital deployment. |
| **Income / Revenue** | **Receive Capital** | Treats incoming funds as raw fuel awaiting disciplined allocation. |
| **Savings Goal / Target** | **Capital Target** | Aligns savings with strategic acquisition and project execution. |
| **Emergency Fund** | **Liquidity Reserve** | Treats cash reserves as tactical operational defense. |
| **Investments** | **Capital Deployment (Yield)** | Distinguishes yield-generating vehicles from operating cash. |
| **Debt / Owed Money** | **Liabilities & Obligations** | Enforces clear accounting accountability. |

---

## 3. UI Copy Inventory by Screen

This inventory governs user-visible strings across the application:

### 🔐 PIN Lock & Boot Screen
- **Header (Unlock):** `Welcome back`
- **Subtitle (Unlock):** `Enter your PIN to unlock`
- **Header (First Run):** `Create your PIN`
- **Subtitle (First Run):** `Set a 4-digit PIN to protect your data`
- **Validation Error:** `PINs do not match — try again`
- **Cooldown Alert:** `Try again in 30s` (after 3 failed attempts)

### 📊 Dashboard Screen
- **Hero Metric Label:** `YOUR CAPITAL TODAY` (uppercase, letter-spaced)
- **Velocity Pill:** `▲ +Rs X/day` or `▼ -Rs X/day`
- **Trend Curve Accessibility:** `30-day capital trend`
- **Primary Cards:** `Received` (month-to-date inflows) and `Deployed` (month-to-date outflows)
- **Goals Header:** `Active Targets`
- **Reflection Card Label:** `DAILY REFLECTION` (draws from `prompts.json`)

### 💼 Portfolio Screen
- **Primary Tabs:** `Assets` | `Targets`
- **Category Sub-tabs:** `Cash` | `Physical` | `Investments` | `Liabilities`
- **Primary CTA:** `+ Add Asset`

### ⚡ Quick Log Modal (FAB)
- **Modal Header:** `Quick Log`
- **Tab 1 (Expense):** `Deploy Capital`
- **Tab 2 (Income):** `Receive Capital`
- **Tab 3 (Correction):** `Adjust`
- **Quick Increments:** `+100` · `+500` · `+1,000` · `+5,000`
- **Core Categories:** `Myself` · `Food & Chai` · `Education` · `Unexpected`

---

**Related:** [[Product-Vision]] · [[Architecture]] · [[Design-System]] · [[Security]]
