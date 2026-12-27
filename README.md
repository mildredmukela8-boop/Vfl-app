# FEN VFL Predictor v26.2 — Cloudflare Pages

. Static Cloudflare Pages bundle. `index.html` is at the ZIP root.

## Deploy
Upload this ZIP directly to a Cloudflare Pages project using Direct Upload. No build command or output-directory setting is required. This archive excludes `wrangler.toml`, Wrangler files, and Worker directories.

## Live prediction engine
- Independent historical-form engine; odds are supplementary display/grading data only and are not prediction inputs.
- BetPawa and SportyBet provider histories remain separate. Only settled results strictly before kickoff are used.
- Minimum historical evidence remains 10 prior matches per team.
- Existing DATA, FORM, MATCHUP, Under-risk, and mandatory seven-check Signal Monitor gates are retained.
- Effective minimum independent estimate raised from 74.5% to 80.0% (the configured 77.5% base plus the mandatory 2.5 percentage-point monitor margin).
- **Activated Under 2.5 veto:** if either team has at least two consecutive recent matches finishing Under 2.5, the fixture is blocked from an Over 2.5 pick.
- Existing 15 API-key slots, warehouse, result grading, audit export, and app workflow are retained.

## Replay used for this update
The v26.1 engine was replayed chronologically over the supplied 6,940 settled rows with adequate score data. Fixtures sharing the same kickoff were evaluated before any result from that kickoff entered history. Only FEN-approved picks were included in the pick audit; NO BET fixtures were not counted as selections.

- Baseline v26.1: 174 picks, 99 Over 2.5 wins, 75 losses (56.9%).
- Development period (first 70%): 127 picks, 74 wins (58.3%).
- Forward holdout (final 30%): 47 picks, 25 wins (53.2%).
- Raising the effective estimate threshold to 80.0% retained 40 picks: 24 wins (60.0%).
- In the 80.0% cohort, the activated two-match Under-streak veto removed one additional loss and no winners: 39 picks, 24 wins (61.5%); the final 30% holdout became 15 picks, 10 wins (66.7%).

These results are a small historical replay, not a guarantee of future performance. The new rule and threshold are now active in the production decision path; subsequent live results should be used for correction.

## Validation
- Inline JavaScript syntax and ZIP integrity checks are required before deployment.
- No Wrangler configuration or Worker directory is included.
- Not live-tested against the Realnaps API or a Cloudflare account deployment.
- Estimates remain provisional and are not calibrated probabilities. No hit-rate guarantee is made.


## v26.3 learned loss prevention
The learned rule pack includes 313 provider-specific individual patterns and 120 Stage-5 contrastive signatures. The control defaults to ACTIVE and can be changed to SHADOW in the app's rule settings. All features are calculated from same-provider results strictly before kickoff. The Stage-5 signatures were exploratory and historically showed false positives; active mode can therefore reduce qualifying picks. No hit-rate guarantee is made.
