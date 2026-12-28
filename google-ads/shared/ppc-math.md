# Decision economics

Use the same currency, attribution basis, cohort and payback window throughout.
Divide totals, never unweighted row ratios. Mark zero denominators undefined.

- CTR = clicks / impressions. CPC = spend / clicks. CVR = outcomes / eligible interactions.
- CPA = spend / qualified outcomes. ROAS = attributable revenue / spend.
  MER = total business revenue / total marketing spend.
- Extract coverage = observed eligible spend / full eligible spend. Separately
  report matched unique IDs over eligible IDs, extra duplicate rows over raw
  rows, timestamp validity and unresolved share.
- For S spend, Q confirmed and U unresolved eligible outcomes, CPA ranges
  from S/(Q+U) to S/Q. State an unbounded upper end if Q is zero. Hold if
  plausible outcomes reverse the decision. Project immature counts only with
  a supported completion fraction, dividing observed outcomes by that fraction.
- For CPA target T, spend above target is max(0, S − T×Q). Headroom is
  max(0, T×Q − S). At constant spend the additional outcomes needed are
  max(0, ceil(S/T) − Q). Recompute both spend and outcomes after exclusions.
- Break-even customer CPA equals verified contribution before ads in the
  relevant window. Multiply by verified lead-to-customer rate for lead CPA.
  Break-even revenue ROAS = 1 / positive contribution margin fraction.
  Use contribution LTV divided by fully loaded CAC only with comparable cohorts.
- For spend changes compare incremental spend and incremental contribution
  versus a credible control. State how much lift would cover the cost.
  Report attributed results separately.
- Eligible impressions ≈ impressions / impression share as a fraction. Lost
  share cannot establish profitable demand. Forecast spend from complete-day
  pace and remaining days, adjusting for caps and schedule. Show scenarios
  for changing marginal cost. Never authorize scaling from assumed margins.
