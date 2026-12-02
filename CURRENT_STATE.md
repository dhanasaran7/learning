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

- `failure-lab/01-process/evidence/correction-notes.md` documents that `lab.pid` value `1284` is stale and that the inspected process was PID `2749`. Old PIDs must never be reused later to stop a process.
- `own-words-notes.md` now correctly distinguishes a process's stable PID from `$!`, which changes when the shell starts a newer background job.
- `ai-learning/evidence/default-learning-rate.txt` records a successful default run: loss falls from 27.666667 to 0.000012, the size-4 prediction is 9.006713, and the checks pass.
- `ai-learning/evidence/learning-rate-1.0.txt` is byte-for-byte identical to the default-rate file. It is not valid evidence of a `learning_rate = 1.0` run and must be repeated if the optional comparison is desired.

## Competency snapshot

- Linux process inspection: L1 — can explain and capture a harmless process. Next growth: compare live process states and resource use over time.
- Linear-regression foundations: L2 — built and ran a small gradient-descent implementation with documented output. Next growth: deliberately vary one setting and interpret the changed behavior.
- Incident/debugging: not yet assessed. No production-impacting action has been attempted.

## Market context

The initial live job-market sample was checked on 2026-11-11 across India, Germany, Ireland, the Netherlands, and Australia. Repeated signals included Linux, Kubernetes, cloud, infrastructure as code, CI/CD, observability, incident ownership, security, and scripting. AI-platform roles added model lifecycle, evaluation, monitoring, and cost concerns. This was a snapshot; refresh it at the next weekly review or before a major direction decision.

## Exact next task — Day 2

1. Begin Day 2: capture a process tree and compare a sleeping process with a short, harmless CPU-working process. Explain the observations in first-person words before moving to the next systems concept.
2. Optional Day 1 follow-up: set `learning_rate = 1.0`, save the real output to `ai-learning/evidence/learning-rate-1.0.txt`, then restore `learning_rate = 0.1`. The saved output must differ from the default-rate output.

## Evidence to bring next time

- Day 2 process-tree and process-comparison output.
- If completing the optional follow-up: a genuine `learning_rate = 1.0` output and a one-paragraph explanation of the difference.

