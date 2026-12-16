# Discounted Cash Flow (DCF) Model in Python

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriella-atwell/dcf_model/blob/main/dcf_model.ipynb)

A simple 5-year **unlevered DCF valuation** built in a single Jupyter notebook ([`dcf_model.ipynb`](dcf_model.ipynb)) using only **pandas, numpy and matplotlib**. Every code cell comes after a plain-English explanation of the finance behind it, and every line of code is commented.

> ⚠️ The company in the model, **"ExampleCo"**, is made up. All inputs are **illustrative** and do not describe any real business.

---

## What is a DCF?

A **discounted cash flow (DCF)** valuation says a business is worth the **present value of the cash it will generate in the future**.

Two ideas drive it:

1. **Cash, not accounting profit, creates value.** We forecast the cash the business actually produces after paying tax and reinvesting in itself.
2. **The time value of money.** $1 received in the future is worth less than $1 today, because today's dollar could be invested and future cash is uncertain. So we *discount* future cash flows at a rate that reflects investors' required return.

A DCF is an **intrinsic** valuation: it values the company on its own fundamentals. This contrasts with **relative** valuation methods (trading comparables, precedent transactions), which value it against similar companies.

---

## The method (what the notebook does)

All money values are in **$ millions**.

### 1. Inputs
All assumptions sit in one cell at the top, so the model is easy to change and audit.

### 2. Project unlevered free cash flow (5 years)

| Line | Formula |
|---|---|
| Revenue | Prior-year revenue × (1 + growth rate) |
| EBIT | Revenue × EBIT margin |
| NOPAT | EBIT × (1 − tax rate) |
| D&A | Revenue × D&A % |
| Capex | Revenue × capex % |
| Change in NWC | Revenue × NWC % |
| **Unlevered FCF** | **NOPAT + D&A − Capex − Change in NWC** |

*Unlevered* means before interest payments: the cash is available to **all** capital providers (lenders and shareholders).

### 3. Discount each year's cash flow

$$\text{Discount factor}_t = \frac{1}{(1+\text{WACC})^t}, \qquad \text{PV}_t = \text{FCF}_t \times \text{Discount factor}_t$$

**WACC** (weighted average cost of capital) is the blended required return of debt and equity holders. It is the right discount rate because unlevered FCF belongs to both groups. The model uses the end-of-year convention.

### 4. Terminal value (Gordon growth method)
The company keeps operating after year 5, so we value all later cash flows as a perpetuity growing at a constant rate *g*:

$$\text{TV}_5 = \frac{\text{FCF}_5 \times (1+g)}{\text{WACC} - g}, \qquad \text{PV of TV} = \frac{\text{TV}_5}{(1+\text{WACC})^5}$$

The notebook checks that **WACC > g** and stops with a clear error if not, because otherwise the formula is meaningless.

### 5. Valuation (EV → equity bridge)

| Step | Formula |
|---|---|
| Enterprise value (EV) | Σ PV of FCF (years 1–5) + PV of TV |
| Equity value | EV − net debt |
| Value per share | Equity value ÷ shares outstanding |

### 6. Sensitivity table
Value per share is recalculated for a grid of **WACC (7%–11%)** and **terminal growth (1.5%–3.5%)**.

### 7. Charts
- Unlevered free cash flow by year
- Enterprise value split between the 5 forecast years and the terminal value

---

## Key assumptions (illustrative ExampleCo inputs)

| Assumption | Value | Comment |
|---|---|---|
| Current revenue (year 0) | $500m | Starting point |
| Revenue growth, years 1–5 | 10%, 9%, 8%, 7%, 6% | Slowing as the business matures |
| EBIT margin | 20% | Operating profitability |
| Tax rate | 25% | Applied to EBIT |
| D&A | 4% of revenue | Non-cash, added back |
| Capex | 5% of revenue | Above D&A, so the asset base keeps growing |
| Change in NWC | 2% of revenue | Cash tied up as the company grows |
| WACC | 9% | Discount rate |
| Terminal growth | 2.5% | Close to long-run nominal GDP / inflation |
| Net debt | $200m | Debt minus cash |
| Shares outstanding | 100m | |

**Illustrative result:** EV ≈ $1,200m, equity value ≈ $1,000m, value per share ≈ **$10.00**, with about **75% of EV coming from the terminal value**.

---

## Limitations of a DCF

1. **Very sensitive to WACC and terminal growth.** In this model, moving WACC from 9% to 8% raises value per share from about $10.00 to $12.23 (+22%). Moving it to 10% cuts it to $8.37 (−16%). The full grid runs from **$6.40 to $19.72** per share. Both inputs are estimates (WACC depends on beta, the equity risk premium and the capital structure), so the DCF gives a **range**, not a precise answer.
2. **The terminal value dominates.** Roughly three-quarters of ExampleCo's EV comes from cash flows *after* year 5, which is the part of the forecast we know least about.
3. **Garbage in, garbage out.** Growth, margin and reinvestment assumptions are judgement calls. Small changes compound over the forecast.
4. **Constant-percentage simplifications.** Real D&A, capex and working capital don't move in lockstep with revenue. Working capital in particular is usually driven by the *change* in revenue, not its level.
5. **The Gordon growth formula assumes a steady state.** It assumes the business has reached a stable growth rate and margin by year 5, which may not be true for fast-growing or cyclical companies.
6. **Other simplifications in this model:** end-of-year discounting (no mid-year convention), a single constant WACC, and no adjustments for minority interests, leases, pensions or dilution from options.

In practice, bankers cross-check a DCF against **trading comparables** and **precedent transactions**, and often against an **exit-multiple** terminal value (e.g. TV = year 5 EBITDA × an EV/EBITDA multiple).

---

## Using a real company's numbers

The model works for any company: replace the values in the Inputs cell. Typical sources:

| Input | Where to find it |
|---|---|
| Revenue, EBIT, tax rate | Income statement in the annual report (10-K for US companies on SEC EDGAR, annual report / Companies House for UK companies) |
| D&A, capex | Cash flow statement |
| Change in NWC | Cash flow statement ("changes in working capital"), or the balance sheet |
| Net debt | Balance sheet: borrowings (short- and long-term) minus cash and equivalents |
| Shares outstanding | Front cover of the 10-K, or diluted share count in the income statement |
| Revenue growth, margins | Company guidance, analyst consensus, or your own view based on history |
| WACC | Build with CAPM: cost of equity = risk-free rate + beta × equity risk premium, blended with the after-tax cost of debt |

Take historical ratios (e.g. capex ÷ revenue averaged over the last 3 years) as a starting point for the percentage assumptions.

---

## How to run

- **In Colab:** click the badge at the top, then *Runtime → Run all*. No installation is needed.
- **Locally:** `pip install pandas numpy matplotlib jupyter`, then `jupyter notebook dcf_model.ipynb`.

To test your own scenario, edit the numbers in the **Inputs** cell and re-run all cells.
