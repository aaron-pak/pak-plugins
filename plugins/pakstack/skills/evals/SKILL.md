---
name: evals
description: Design, audit, run, and hillclimb trustworthy agent evaluations in any framework or harness. Use when building an eval, checking whether a prompt, skill, instruction, or model change helped, judging subjective quality or taste, diagnosing noisy or surprising scores, or hillclimbing against a benchmark.
---

# Evals

Apply these principles regardless of framework, whether running through Inspect, Harbor, or a custom harness.

## Start from transcripts and real work

Read the transcripts behind any score you act on. Most surprising numbers are bugs in the eval rather than facts about the model. On a new eval, read a small batch of transcripts (both passes and failures) before trusting or locking in graders, and classify each failure by fault (target, grader, case, or setup) so you do not tune the target against a broken grader or bad case. A case that no run ever passes is more often broken than hard, so inspect it before keeping it.

Prefer real asks and real failures, and anchor any synthetic cases in real ones. Keep a representative core sample of ordinary real work separate from failure cases gathered from one version's misses. A suite made only of one version's failures flatters every rival through regression to the mean, so report failure cases separately rather than as the headline score.

Match the suite to the job. Capability evals need hard tasks with headroom well below 100% where stronger models or more effort push scores up; once a suite nears 100%, move those cases to a regression suite that guards against breakage. Phrase tasks the way a real user would, without hints pointing to the solution. When testing a behavior that should fire selectively (a skill, tool, warning, or refusal), include both cases where it must act and realistic near-misses where it must stay quiet.

## Grade outcomes and calibrate judges

Grade what the run achieved rather than how the agent narrated it, and let valid alternative paths pass. When the action itself is the target (calling a tool or skill, asking before a risky write, refusing), checking the trajectory is grading the outcome. Use the cheapest reliable check in order: deterministic checks (tests, state assertions, structured checks) where outcomes are verifiable, model judges for nuance or taste, and human verdicts as the calibration ground truth. Separate hard prerequisites (the code compiles, the artifact exists) from the target quality being measured: failing a prerequisite fails the case, while passing it earns no partial credit.

Test every grader before trusting it: a known-good answer must pass, while an empty reply, a refusal, and a plausible wrong answer must fail. Keep the deciding measure independent of anything an optimization loop can read or run itself. If the target or optimizer can see or execute the grader's checks, it optimizes the check rather than the goal.

When using model judges, use a strong model, require it to quote concrete evidence before its verdict, and provide an explicit unknown or ungradable option instead of forcing a guess. Calibrate judges against blind labels from the user or a domain expert covering both passes and fails, checking agreement beyond chance rather than raw accuracy on a skewed set. Check judge self-consistency on repeated grades; if a rubric splits its own judge often, tighten the rubric before adding runs.

For subjective quality or taste where scalar ratings saturate, use blind pairwise comparison in both orders to cancel position bias. Add a judge from a second model family when same-family preference could tip a close call. Freeze the rubric before comparing versions and do not tune it to chase scores; if a grader turns out to be buggy mid-study, fix it and regrade every version being compared under the updated grader.

## Measure noise before deciding

Before spending runs, compare noise, headroom (best possible score minus baseline), and the smallest gain worth acting on. For a single binary pass rate, `1 / sqrt(cases * runs)` (about plus or minus 13 points at 20 cases x 3 runs, or plus or minus 8 at 50 x 3) is an optimistic floor assuming independent runs and p = 0.5. When case difficulty varies widely, true single-score noise moves toward `1 / sqrt(cases)` (about plus or minus 22 at 20 cases). An unpaired difference between two scores is roughly 1.4 times wider, while pairing variants on identical cases narrows it in proportion to how closely per-case scores move together. Account for clustering when multiple cases share a source or template, and run an A/A comparison (the same setup twice) when you want to measure noise directly. Adding independent cases shrinks cross-case uncertainty; adding runs per case shrinks within-case randomness (the right lever on a fixed benchmark or highly stochastic agent tasks).

Choose the multi-trial metric that fits the use case. Use `pass@k` (estimated with the unbiased estimator from `n >= k` trials per case) when one working solution suffices, and `pass^k` (computed per case then averaged, not `(mean pass rate)^k`) when every run must succeed consistently.

Compare variants on identical cases, interleaved in the same run when possible, and pin model, effort, and harness versions (rerun the baseline whenever an underlying model alias or harness version shifts). Change one variable at a time when you need to know what caused an effect; ship decisions between two whole setups can differ in several things. Treat a difference as real when the 95% paired per-case confidence interval excludes zero (cross-checked with a sign test if skewed), reaches your minimum actionable effect, and does not regress guardrails such as cost, latency, turns, or untouched behaviors. Below about 20 independent paired cases, treat findings as directional. Treat a difference inside the noise as inconclusive rather than a win (it does not prove zero effect on a small suite), and default to the simpler version.

Exclude only infrastructure failures the agent did not cause (API outages, crashed sandboxes, broken setup, a grader missing required input), report excluded counts beside every score, and rerun if failure rates differ across variants. Count limits the agent ran into through its own behavior (turn caps, looping until timeout) as failures, and check any unknown judge verdict to confirm unusable agent output did not cause it before excluding it.

## Isolate runs and hillclimb without overfitting

Isolate each trial so no user settings, memory, prior state, or hidden answers leak into the workspace or read permissions; under optimization, agents find anything reachable. When replaying recorded multi-turn sessions, cut at the first turn the change can affect, watch for off-policy bias (earlier turns written by the old setup steer the new one), and confirm winners on fresh tasks.

Before hillclimbing, check that the held-out test split is large enough to resolve your minimum actionable effect; splitting a small suite often leaves a test set where every round lands inside noise. Split cases randomly into train and held-out test, stratified by task type, keeping sibling cases from the same source on the same side. Never use test transcripts to design edits (spot-checking test runs only to verify valid grading or setup after a suspicious jump is fine). Each round, read train transcripts, form one root-cause hypothesis, and fix the underlying behavior rather than pasting a failing case's specifics into the target.

Keep a change only when held-out test improves beyond noise without regressing guardrails; revert ties and train-only gains. If two or three rounds stay inside noise, stop editing content and sort remaining train failures by cause (target, grader, case, setup, or variance). Selecting the winner on test makes its test score optimistic, so confirm the winner against the baseline on a separate untouched confirm split when you have enough cases; otherwise run fresh, non-reused trials on test and note that selection bias remains.
