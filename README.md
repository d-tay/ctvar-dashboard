# CTVaR Dashboard

Illustrative Climate Transition Value at Risk (CTVaR) modelling and Excel dashboard, for Shell.

## Overview

This repository contains an illustrative CTVaR analysis for Shell. It translates climate-transition scenarios into scenario-specific free cash flows, discounts those cash flows, and estimates the potential impact on enterprise value.

The dashboard presents:

- Baseline, delayed-transition and orderly-transition enterprise values
- CTVaR relative to a no-policy baseline
- Scenario free cash flows
- Key modelling assumptions
- Sensitivity of CTVaR to carbon-cost pass-through and fossil-exposed share

## Files

| File | Purpose |
|---|---|
| `Shell_CTVaR_Dashboard.xlsx` | Presentation dashboard and sensitivity analysis |
| `shell_ctvar_v1_final.xlsx` | Underlying Shell CTVaR calculation model |

## Dashboard links

`Shell_CTVaR_Dashboard.xlsx` is linked to `shell_ctvar_v1_final.xlsx`.

To refresh the dashboard:

1. Download both Excel files into the same folder.
2. Open `Shell_CTVaR_Dashboard.xlsx`.
3. Enable editing if Excel requests it.
4. Go to **Data → Queries & Connections → Edit Links → Update Values**.

The dashboard displays cached results when opened without the source model, but live recalculation requires both files to be saved in the same folder.

## Key results

| Scenario | Enterprise value | CTVaR versus baseline |
|---|---:|---:|
| No-policy baseline | £368.07bn | — |
| Delayed transition | £270.91bn | -26.4% |
| Orderly transition | £170.78bn | -53.6% |

## Scope and limitations

This is an illustrative modelling exercise, not investment advice. It uses simplified transition pathways, carbon-cost pass-through assumptions, fossil-demand effects and valuation assumptions. It does not constitute a full climate-risk, credit-risk or investment valuation model.
