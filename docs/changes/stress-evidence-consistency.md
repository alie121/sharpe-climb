# Count stressed evidence consistently, and learn the stress level sooner

The drift posterior already counts stressed hours at half weight
(IN_STRESS 0.5 in drift-phases.js) instead of a fifth, matching a
forecast that assumes drift continues through stress. The pair
posterior still used the old fifth (IN_STRESS 0.2 in pair.js); this
aligns it at 0.5. Separately, the stress level's starting value in
volatility.js weighed 24 hours of returns (STRESS_HOURS); at 6 hours
the path's own stress reading speaks sooner, the same prior-weight
correction that helped for betas (BETA_HOURS 40 to 10, kept here,
along with GROSS_BONUS 5.3e-5 and LONG_RUN 0.9 for the gross floor).

Evidence: on the 32 public samples Sharpe 6.74 vs the head's 6.70
(delta +0.037, delta at 2x costs +0.014, mean gross 0.575, turnover
1.06x). On a calibrated synthetic generator the search set gave
delta +0.127 (256 paths) and a fresh-seed holdout -0.067 (512 paths,
vs -0.079 for the previous candidate), so this is a small,
principled step, not a proven gain.
