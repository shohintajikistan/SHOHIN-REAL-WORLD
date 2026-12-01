# COLOR MASTER — quality, security and load-test plan

## Scope and safety
All security testing must be limited to systems and environments owned by the project. Load tests must target a dedicated staging environment with an agreed request ceiling; never direct stress traffic at production or third-party services.

## Checks for every gameplay milestone
- [ ] Launch on a narrow Android viewport and desktop browser.
- [ ] Verify selecting, deselecting, valid pour, invalid pour, full flask and empty flask behavior.
- [ ] Verify undo restores the exact previous state and move count.
- [ ] Verify restart resets the current puzzle.
- [ ] Verify victory only occurs when every non-empty flask contains four layers of one color.
- [ ] Verify level and coins persist after reload; malformed or unavailable local storage does not crash the game.
- [ ] Verify touch targets, keyboard focus, readable contrast and reduced-motion behavior.
- [ ] Check console errors, memory growth and frame smoothness during repeated pours.

## Security review
- [ ] Treat localStorage as untrusted and validate schema/version/ranges on load.
- [ ] Do not store passwords, access tokens or personal data in localStorage.
- [ ] Keep secrets and privileged logic out of the client bundle.
- [ ] Validate all future API input on the server; enforce authentication and authorization.
- [ ] Rate-limit reward, score and leaderboard endpoints; make reward claims idempotent.
- [ ] Add dependency and static-analysis checks when a backend/build toolchain is introduced.
- [ ] Test tampered save files and impossible level/coin values.

## Load testing gates (future backend only)
- [ ] Define API routes, workload mix, latency/error SLOs and staging capacity first.
- [ ] Start with 100 virtual users, then 1,000, 10,000 and progressively higher steps.
- [ ] Observe p50/p95/p99 latency, error rate, CPU, memory, database connections and queue depth.
- [ ] Run soak tests and recovery tests; verify graceful throttling under overload.
- [ ] Claim support for 100,000 concurrent users only after a repeatable staging test at that scale with documented results.

## Current verification status
The first HTML build has been committed. No browser automation, Android-device test, security penetration test or backend load test has been executed yet. Those require a runnable test environment and, for load tests, deployed staging services.
