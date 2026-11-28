# JUSTIFICATION
Musagaliev Rakhat

## 1. How I applied the three routes

All three routes were scored by one rule: the exact expected discounted return from start stock 5 in an endless shop, gamma = 0.95. Regret is the optimum minus the route's score, in tenge. I ran the stochastic routes (sweep and Q-learning) on the same ten seeds (0 to 9).

- **Order-up-to sweep:** 30 simulated episodes of 100 days for each of the 11 levels, then the best mean level is kept. It uses 33,000 env steps per run and no backups.
- **Value iteration:** I wrote the backup `q = R + gamma * sum_s2 P[a, s, s2] * V[s2]`. It passed `check_bellman_backup`. It uses 0 days of experience and reads the table P and R.
- **Q-learning:** I wrote epsilon-greedy and the update `Q(s,a) += alpha * (r + gamma * max_a' Q(s',a') - Q(s,a))`. Both passed `check_q_learning`. The update bootstraps from the next state also on the last day of a 100-day episode, because the calendar cut is truncation, not termination. I did not change the defaults: alpha = 0.5, half-life 50, epsilon = 0.2. Q-learning used 100,000 days in Parts 3 and 4b.

Shops: the lecture shop (K = 0) and the shop with a delivery fee K = 200 tenge.

**Why K = 200.** In the table of Part 4a the best order-up-to rule (level 4 at every fee) loses 0.0 tenge at K = 0 and 54.3 at K = 50, but 352.1 at K = 100, 983.3 at K = 200, 1,896.2 at K = 300 and 2,864.5 at K = 400. I chose K = 200 because the loss is already large (983.3 tenge, optimum 6,065.5) and the fee is not extreme. At K = 200 the optimal policy is "order up to 6 when stock <= 2", which is not an order-up-to rule.

## 2. Computational principles

**Value iteration.** The Bellman optimality backup is a contraction with factor gamma = 0.95 in the max norm. So repeating it converges to one fixed point, the optimal value function, from any start. The driver stops when no value moves more than 1e-6 tenge. At K = 200 it used 24,882 backups. The price is that it needs the model P and R. With the model it needs no days at all (0 env steps, 0.02 s per run).

**Q-learning.** It is model-free and off-policy: it updates one entry from one observed day and learns the greedy policy while acting epsilon-greedy. It converges when every (state, action) pair is visited again and again and the step size decays. Here the step size decays with the number of visits of each pair. Epsilon = 0.2 keeps exploration going. Because each backup is one sampled day, the estimate is noisy, so different seeds give different policies.

**Order-up-to sweep.** It estimates each level by Monte Carlo from simulated returns, so it needs a simulator but not the table. It searches only the order-up-to family. With a fixed delivery cost the best policy has the form "order up to S when stock <= s" with s < S - 1, which is outside this family. So more simulation cannot remove the gap: it can only find the best level inside the family.

## 3. Empirical evidence

**Lecture shop (K = 0), 10 seeds, 100,000 Q-learning days, 30 sweep episodes per level.** Optimum is 8,460.2 tenge.

| route | score mean | sd | regret mean | env steps | backups | sec/run |
|---|---|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 0.0 | 33,000 | 0 | 0.41 |
| value iteration | 8,460.2 | 0.0 | 0.0 | 0 | 25,476 | 0.02 |
| Q-learning | 8,421.0 | 41.5 | 39.2 | 100,000 | 100,000 | 2.78 |

All ten sweeps picked level 4, and value iteration's policy is "order up to 4 when stock <= 3", which is the same rule. So without a fee the sweep is as good as the optimum. Q-learning's mean regret is 39.2 tenge with min score 8,341.5 and max 8,460.2.

**Shop with fee K = 200, same seeds and days.** Optimum is 6,065.5 tenge.

| route | score mean | sd | min | max | regret mean | env steps | backups | sec/run |
|---|---|---|---|---|---|---|---|---|
| order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 | 33,000 | 0 | 0.41 |
| value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 | 0 | 24,882 | 0.02 |
| Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 | 100,000 | 100,000 | 2.84 |

The sweep picked level 4 in all ten runs (sd 0.0), and its regret 983.3 is exactly the loss of the best order-up-to level in the table of 4a. So the sweep finds the best rule it can, and the loss comes from the family.

**Same number of days (K = 200, 10 seeds), regret in tenge.**

| days | Q-learning mean | Q sd | Q max | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|
| 1,000 | 641.8 | 355.3 | 1,424.8 | 2,200 | 1,004.2 | 1,192.5 |
| 3,000 | 351.4 | 221.3 | 747.6 | 2,200 | 1,004.2 | 1,192.5 |
| 10,000 | 204.6 | 203.2 | 687.3 | 9,900 | 1,004.2 | 1,192.5 |
| 30,000 | 46.2 | 40.5 | 135.5 | 29,700 | 983.3 | 983.3 |
| 100,000 | 86.2 | 108.2 | 373.9 | 99,000 | 983.3 | 983.3 |

Q-learning's mean regret is below the sweep's at all five budgets. The sweep does not get better with more days: 983.3 at 30,000 and at 100,000. Q-learning gets much better from 1,000 to 30,000 days (641.8 to 46.2). Its mean at 100,000 days (86.2) is higher than at 30,000 days (46.2), but the sds are 40.5 and 108.2, so this difference is within the spread of ten seeds and I do not count it as a finding. It only shows that more days did not clearly help beyond 30,000 here.

## 4. Defence of the choice

**My recommendation depends on what the manager has.**

1. **A manager who knows the demand distribution and the prices (has the table): value iteration.** It gives the exact optimum (regret 0.0 at K = 0 and at K = 200), needs 0 days and 0.02 s per run, and has no seed spread. At K = 200 it earns 983.3 tenge more than the best order-up-to rule (6,065.5 against 5,082.2).
2. **A manager with only a simulator (no table) and a delivery fee: Q-learning.** At the same days it had lower mean regret than the sweep at every budget I tried, and with 30,000 days its worst run had regret 135.5, compared to 983.3 of the sweep.
3. **A manager with no fee (K = 0): the sweep is enough.** Its regret was 0.0 in all ten runs, and it needs no learning code.

**A real shop cannot buy 100,000 days:** it is about 274 years (100,000 / 365). Even 1,000 days is nearly three years. So Q-learning from scratch in a real shop is not realistic. It makes sense when the days come from a simulator or from old sales records. For a real manager, value iteration on an estimated model is the practical route, if the model is good.

## 5. Limits and sensitivity

- **What would reverse the choice.** If the fee is near zero, the best order-up-to rule is already optimal (regret 0.0 at K = 0, 54.3 at K = 50 in 4a), and the simple sweep wins on simplicity. If the manager has no model and no simulator, value iteration and the sweep are not possible, and only real days are left. If the model is wrong, value iteration finds the optimum of the wrong shop. I did not test this.
- **Sensitivity.** I tested one shop, one gamma (0.95), one start stock (5), one fee in detail (K = 200) and ten seeds. Q-learning has a wide spread (sd 108.2 at 100,000 days), so one run is not reliable. At 1,000 days the worst Q-learning run (regret 1,424.8) is worse than the worst sweep run (1,192.5), although the sweep used 2,200 days there, more than the budget.
- **Hyperparameters.** I did not tune alpha, half-life or epsilon. Other values could change the Q-learning numbers.
- **Synthetic shop.** Prices and demand are invented, with 11 stock levels. With a large state space the table method of value iteration and Q-learning would not work in this form.
- **What this comparison cannot say.** Which route is best for a real shop, because the demand is not known there and cannot be sampled for free.

## AI-use declaration

I used Claude (Anthropic) to help with understanding that laboratory work. I ran the notebook myself, and every number above comes from my own notebook output.
