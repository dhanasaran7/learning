# Apprenticeship Current State

Last updated: 2026-12-02 (Asia/Kolkata)

## Tracking policy

- The repository-root `CURRENT_STATE.md` is the portable record of apprenticeship progress and is the version to consult from GitHub or the mobile app.
- This local project copy is maintained as a mirror for the ChatGPT project context.
- At the end of each learning session, update both copies with demonstrated evidence, remaining gaps, and the exact next task. They are separate files and do not synchronize automatically.
- Never put credentials, employer information, private logs, or personal sensitive data in either copy.

## Direction and stage

- Target: Platform / SRE, progressing toward AI Platform and Infrastructure Engineering.
- Current stage: Stage 1 — Engineering depth and failure analysis.
- Current flagship project: `failure-lab`.
- Day 1: Linux Process Autopsy + AI Foundations — completed learning session.

## Demonstrated progress

### Linux process foundations

- The learner ran and recorded process-inspection commands using `ps`, `/proc/<PID>/status`, and `top` for a harmless `sleep 600` process.
- Reviewed evidence captured process PID `2749`, PPID `542`, state `S`, one thread, `VmSize` 3124 kB, `VmRSS` 1104 kB, and 0.0 CPU. The learner explained the fields, elapsed time versus CPU use, and program versus process versus thread.
- The learner developed a connected beginner-level model of booting: firmware/UEFI, bootloader, kernel, root filesystem, systemd (PID 1), processes, threads, system calls, virtual memory, and physical RAM.

### AI foundations

- GitHub commit `e3af092` contains `ai-learning/learning-note.md` and `ai-learning/linear_regression.py`.
- The note correctly defines feature, target, prediction, parameter, error, squared loss, training, inference, weight, bias, gradient, and learning rate using the house-price example.
- The implementation trains a one-feature linear-regression model, updates weight and bias with gradients, predicts size 4, and includes range checks for the expected answer near 9.
- The learner explained why negative error means the prediction is too low, why errors are squared, how an excessive learning rate can overshoot, and which parameters change during training.

## Evidence limitations and corrections

- `failure-lab/01-process/evidence/lab.pid` records sleep PID `1284`, which does not match the inspected PID `2749`. Treat `1284` as stale historical data; never use it later to stop a process.
- The `$!` explanation needs one precise wording correction: a process's PID stays the same while that process lives. Starting another background job changes what `$!` stores; it does not change the earlier process's PID.
- The reviewed environment did not have a runnable Python interpreter available, so the regression program was code-reviewed but its printed output was not independently run in this session.

## Competency snapshot

- Linux process inspection: L1 — can explain and capture a harmless process. Next growth: compare live process states and resource use over time.
- Linear-regression foundations: L1 — can explain the learning loop and has implemented a small version. Next growth: run it locally, read its output, and deliberately change one setting.
- Incident/debugging: not yet assessed. No production-impacting action has been attempted.

## Market context

The initial live job-market sample was checked on 2026-11-11 across India, Germany, Ireland, the Netherlands, and Australia. Repeated signals included Linux, Kubernetes, cloud, infrastructure as code, CI/CD, observability, incident ownership, security, and scripting. AI-platform roles added model lifecycle, evaluation, monitoring, and cost concerns. This was a snapshot; refresh it at the next weekly review or before a major direction decision.

## Exact next task — Day 2

1. Make a small correction commit: add a note beside `lab.pid` that PID `1284` is stale and that the inspected process was PID `2749`; correct the `$!` wording above. Do not use either old PID to kill anything.
2. Run `python3 ai-learning/linear_regression.py` in the learner's Linux environment and save the four printed training lines plus `Checks passed.` in an evidence file.
3. Change only `learning_rate` from `0.1` to `1.0`, run it again, record what happens to loss, then restore `0.1`.
4. Begin Day 2: capture a process tree and compare a sleeping process with a short, harmless CPU-working process. Explain the observations in first-person words before moving to the next systems concept.

## Evidence to bring next time

- The correction commit hash.
- Output from both regression runs and a one-paragraph explanation of the difference.
- Day 2 process-tree and process-comparison output.
