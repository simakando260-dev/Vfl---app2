# OPU — Over 2.5 VFL Predictor Update

This is a static, GitHub Pages-deployable build of the supplied FEN v26 predictor with four newly mined, **active hard-veto** BetPawa trap signals.

## Deploy to GitHub Pages

1. Create a GitHub repository.
2. Extract this ZIP so `index.html` is at the repository root.
3. Commit and push the files to the repository's default branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**, choose the default branch and `/ (root)`, then save.
6. Open the Pages URL after the deployment completes.

No Wrangler, build step, package manager, or server-side compilation is required. The app's live feed connection still depends on the Realnaps API/CORS or your configured proxy, exactly as before.

## OPU signal behavior

- Four named signals are active as hard vetoes.
- A match is blocked if any one of the four rules matches.
- They run on BetPawa only because the supplied learning warehouse contains BetPawa data only.
- Each rule reads the two teams' settled history strictly before the fixture kick-off.
- There is no shadow mode, experimental toggle, or user-facing disable switch for these four signals.
- Triggered IDs and explanations appear in the fixture evaluation/audit.

See `OPU_TRAP_SIGNALS.json` for exact definitions and `OPU_TRAP_SIGNAL_HITS.csv` for the match-level historical audit.

## Important validation note

On the 84 posted BetPawa picks in the supplied warehouse (31 losses, 53 winners), the four-rule union matched all 31 losses and also matched 12 winners. This is retrospective batch coverage, not a guarantee of future results. The ordered 60/20/20 figures are included as diagnostics only: because the rules were mined using this same batch, those splits are not untouched out-of-sample proof.

The rules are not validated for SportyBet and are intentionally not applied there.
