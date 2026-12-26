# build-temp agent notes

- **Always pass a full 40-character commit SHA as `source_ref` to `workflow_dispatch`.** Never pass an abbreviated/short SHA: `actions/checkout` fails at `Check out requested source ref` (`Prepare all required actions` then no checkout), wasting a run. Get it with `git rev-parse HEAD` first.
- **Trigger each branch/PR's build/CI separately as soon as that branch is ready.** Do not batch several branches into one run or make one branch's build wait for another; independent branches run their own builds in parallel.
- **Use the generic `targeted-tests-with-ref.yml` workflow for ad-hoc tests** (`source_ref`, `runner`, `tests` lines of `package|extra cargo args|test filter`). Do not add one-off per-test workflow files.
- **Only two workflows remain in this repo:** `targeted-tests-with-ref.yml` (manual test names) and `rust-full-and-e2e-with-ref.yml` (full PR-style test run). Do not add other workflow files.
