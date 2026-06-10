# neosigma-harness-canary

Disposable repo for the neosigma `e2e-harness-pr-capture` CI canary.

The canary opens a draft PR against this repo every ~6 hours to verify the
harness coding-agent loop end-to-end (branch + commit + push + draft PR +
PostToolUse PR-capture hook). Branches and draft PRs accumulate by design —
prune periodically if it gets noisy.

See `.github/workflows/e2e-harness-pr-capture.yml` in the neosigma repo.
