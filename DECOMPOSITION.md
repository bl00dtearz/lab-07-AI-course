# Decomposition
Musagaliev Rakhat

## 1. Subproblems and boundaries
Goal: find a good ordering policy for the shop and decide which way of finding it to trust.

| # | Subproblem | Boundary (what it does / does NOT do) |
|---|---|---|
| S1 | Shop and scoring rule | Defines states, actions, rewards, exact score of a policy (gamma=0.95, endless shop). Supplied. Does not learn anything. |
| S2 | Order-up-to sweep | Simulates each level S=0..10 for n episodes, picks best mean. Searches only inside the order-up-to family. Never reads P or R. |
| S3 | Value iteration | Repeats the Bellman backup on the table P, R until V settles. Uses 0 days. Gives the optimum. |
| S4 | Q-learning | Learns Q(s,a) from sampled days only. Two parts: choice (epsilon-greedy) and update. Never reads P or R. |
| S5 | Change one condition | Adds delivery fee K, reruns S2-S4, computes regret. |
| S6 | Budget comparison | Gives sweep and Q-learning the same number of days (1,000 to 100,000). |
| S7 | Reporting | Writes results.json and the justification from printed numbers only. |

## 2. Inputs, outputs, data flow
- S1: input ShopParams, policy, gamma -> output score (tenge).
- S2: input shop simulator, n_episodes, seed -> output policy "order up to S", score.
- S3: input P (actions x states x states), R (states x actions), gamma -> output optimal policy, number of sweeps, backups.
- S4: input shop samples (s, a, r, s'), n_steps, alpha, epsilon, seed -> output greedy policy from Q.
- S2, S3, S4 all send their policy to S1. S1 returns the score. Regret = score(S3) - score(route).
- S5 changes the input of S1 (the fee) and feeds S2-S4. S6 changes only the day budget.
- S7 reads outputs of S1-S6.

## 3. Constraints, assumptions, justification of the split
- Constraints: numpy only, no GPU/API; same gamma, same scoring rule, same ten seeds for all routes; Q-learning and sweep cannot use P or R; the notebook must run top to bottom.
- Assumptions: demand distribution and prices are synthetic and fixed; lead time zero; lost sales; no end state (calendar cut is truncation); the simulator is the "real shop".
- Why this split: one subproblem per route, because the routes differ in what they need (simulator / model / experience). So I can change one route without touching the others, and all are scored by the same S1.
- Rejected alternative: split by learning stage (collect data -> estimate model -> plan). I rejected it because it hides the difference between the model-free routes and value iteration, and the lab compares exactly what each route needs.
