# RealLoanCalculator

A transparent, Kenya-focused loan calculator that reveals the true cost of borrowing — including the fees your bank hopes you won't notice.

**Live Demo:** https://realloancalculator.vercel.app/

---

## Overview

RealLoanCalculator is a client-side web application that models loan repayments using the standard reducing-balance amortization method — the same method used by Kenyan commercial banks such as KCB, Co-operative Bank, Equity Bank, and NBK. Unlike most online calculators, it goes beyond the monthly installment figure to expose the statutory and bank-imposed upfront costs that materially affect the real cost of credit.

- Built entirely with vanilla HTML, CSS, and JavaScript
- No frameworks, no build step, no server-side dependencies
- All calculations run locally in your browser

---

## Why It Exists

Most loan calculators show you a single number: the monthly installment. That number is incomplete.

In Kenya, a borrower typically also pays:

- **Processing / appraisal fees** — commonly 2%–3% of the loan amount
- **Excise duty on bank fees** — a statutory 20% on the processing fee
- **Credit life insurance** — typically 0.5%–1% of the loan balance per year

On a KES 2,000,000 facility, these charges can easily exceed **KES 70,000** before a single shilling is disbursed. RealLoanCalculator makes these costs visible, calculable, and comparable.

---

## Features

### Core Calculation Engine

- Reducing-balance amortization using the standard annuity formula:  
  `M = P × [ r(1+r)^n ] / [ (1+r)^n − 1 ]`
- Month-by-month simulation loop with proper handling of final-payment capping and floating-point residue
- Support for zero-interest loans and extra monthly principal payments

### Kenyan Bank Configuration

- Built-in presets for **KCB, Co-operative Bank, Equity Bank, NBK**, and a **Custom / SACCO** profile
- Each preset carries default interest rate, maximum term, appraisal fee percentage, and credit-life insurance percentage

### Upfront Fee Modelling

- Automatic computation of appraisal fee, excise duty (20%), and credit life insurance
- Two financing modes:
  - **Deduct from payout** — fees reduce the cash you receive
  - **Capitalize into loan** — fees are added to the financed principal
- Clear display of financed principal vs. net cash disbursed

### Acceleration & Savings Analysis

- Extra monthly principal input
- One-time lump-sum payment at a chosen month
- Side-by-side comparison of baseline scenario vs. accelerated scenario
- Computed interest saved and months saved with a highlight banner when savings exist

### Visualization

- KPI summary cards with monthly installment, payoff time, principal/interest breakdown, and total repayment
- Proportional bar showing principal vs. interest composition
- Dynamic HTML5 Canvas chart rendering side-by-side annual principal and interest bars, with high-DPI scaling and adaptive k/M axis labels
- Yearly amortization table with principal, interest, total outflow, and ending balance per year

### UX & Responsiveness

- Paired number inputs and range sliders kept in sync
- Live recalculation on every interaction
- Responsive layout for mobile and desktop
- Currency formatting in the `en-KE` locale

---

## How It Works (High Level)

1. **Input sanitization** — all numeric fields are clamped to valid non-negative bounds
2. **Fee computation** — appraisal, excise, and insurance fees are derived from the requested principal and the selected bank preset
3. **Financed principal determination** — depends on the chosen fee mode
4. **Baseline simulation** — the amortization engine runs with no extra payments to establish the lender's standard cost and duration
5. **Accelerated simulation** — the engine runs again with the user's extra monthly and lump-sum inputs
6. **Savings computation** — interest saved and months saved are derived from the difference between the two runs
7. **UI rendering** — KPI cards, savings banner, canvas chart, and amortization table are all refreshed

---

## Tech Stack

- **Markup:** HTML5
- **Styling:** CSS3 (custom properties, flexbox, grid)
- **Logic:** Vanilla JavaScript (ES6+)
- **Charts:** HTML5 Canvas API (no external libraries)
- **Deployment:** Vercel

No build tools, no package manager, no third-party runtime dependencies.

---

## Getting Started

### Use the hosted version

- Visit https://realloancalculator.vercel.app/
- No installation required

### Run locally

```bash
git clone https://github.com/IsaacMwauraMuturi/RealLoanCalculator.git
cd RealLoanCalculator
