# Justification: which route to recommend

All numbers below were printed by my notebook (gamma = 0.95, scoring = exact expected discounted
return of the policy from start stock 5 in an endless shop, ten seeds 0..9 for the random routes).
"Lecture shop" means fee K = 0; "fee shop" means K = 200 tenge per delivery.

## 1. How I applied the three routes

- **Order-up-to sweep:** each of the 11 levels was simulated for 30 episodes of 100 days (33,000 days
  per run); the best mean was kept. It needs only a simulator.
- **Value iteration:** my `bellman_backup` computes Q(s,a) = R(s,a) + gamma * sum_s' P(s'|s,a) V(s'),
  using the model P, R. It passed `check_bellman_backup` and converged in 386 sweeps (lecture shop).
  It uses 0 days of experience.
- **Q-learning:** my `epsilon_greedy` picks a random legal order with probability epsilon, otherwise
  the best legal one; my `q_update` moves Q(s,a) towards r + gamma * max_a' Q(s',a'), bootstrapping
  also on the last day of an episode (truncation, not termination). Both passed `check_q_learning`.
  I used the defaults (alpha = 0.5, half-life 50, epsilon = 0.2); I did not change them.
- **Changed condition:** a delivery fee K = 200, chosen because table 4a shows the best order-up-to
  rule losing 983.3 tenge against the optimum there (54.3 at K = 50, 352.1 at K = 100, 1,896.2 at
  K = 300), a clear loss that is not just noise.

## 2. Principles behind each route

- **Sweep:** it searches a one-parameter family of policies ("top up to S") by simulation. It can only
  ever return a member of that family. If the optimal policy is not in the family, no amount of
  simulation fixes that.
- **Value iteration:** the Bellman optimality backup is a contraction with factor gamma in the max
  norm, so repeating it converges to the unique fixed point V*, and the greedy policy for V* is
  optimal. This needs the model (P, R) and a table small enough to sweep (here 11 states).
- **Q-learning:** the same backup, but replacing the expectation over next states by one sampled
  day. With every state-action pair visited enough and a decaying step size it converges to Q*.
  It needs no model, but its answer is a noisy estimate that depends on how many days it has seen
  and on its step size.

## 3. Empirical evidence

**Lecture shop (K = 0), 100,000 Q-learning days.** Optimum 8,460.2 tenge. Sweep: regret 0.0 on all
ten seeds (it picks level 4 each time, 33,000 days). Value iteration: regret 0.0, 0 days, 25,476
backups, 0.01 s. Q-learning: mean regret 39.2 (sd of score 41.5, worst score 8,341.5).
Here the simple rule is already optimal ("order up to 4 when stock <= 3").

**Fee shop (K = 200).** Optimum 6,065.5, policy "order up to 6 when stock <= 2" (reorder only when
stock is low, then order a lot). Sweep: regret 983.3 on every seed (sd 0.0), because it always picks
order-up-to-4, which re-orders every day. Q-learning: mean regret 86.2 (sd 108.2, worst seed score
5,691.6, i.e. regret 373.9). Value iteration: regret 0.0.

**Same number of days (K = 200, regret in tenge, mean over ten seeds).**

| days | Q-learning mean (max) | sweep mean (max), days it used |
|---|---|---|
| 1,000 | 641.8 (1,424.8) | 1,004.2 (1,192.5), 2,200 |
| 3,000 | 351.4 (747.6) | 1,004.2 (1,192.5), 2,200 |
| 10,000 | 204.6 (687.3) | 1,004.2 (1,192.5), 9,900 |
| 30,000 | 46.2 (135.5) | 983.3 (983.3), 29,700 |
| 100,000 | 86.2 (373.9) | 983.3 (983.3), 99,000 |

## 4. Recommendation and defence

I recommend **value iteration for a manager who can write down the model**: a shop with a small
number of stock levels, a demand distribution estimated from sales records, and a fixed delivery
fee. On the fee shop it is exactly optimal, needs no days of experience, and ran in 0.01 s. The
sweep cannot reach that optimum at all (regret 983.3 tenge at both 30,000 and 100,000 days, and
about 1,004 on average at the smaller budgets), because the best policy is not of the order-up-to form. Q-learning gets close
but, with a day costing a real day, its 100,000 days are not available.

For a manager **without a trusted demand model** who can still run (or simulate) the shop, I
recommend **Q-learning**: in my table its mean regret was below the sweep's at every budget from
1,000 days upward (641.8 vs 1,004.2 at 1,000 days; 46.2 vs 983.3 at 30,000 days), at the price of
a wide spread across seeds (max regret 1,424.8 at 1,000 days).

## 5. What would reverse the choice, and what this cannot settle

- **Fee near zero:** at K = 0 the sweep scores exactly the optimum (regret 0.0) with no model and no
  learning code, so the simplest route wins.
- **Demand unknown or drifting:** value iteration is only as good as its P; if the demand estimate is
  wrong or changes, Q-learning (or re-estimating P) becomes the better choice.
- **Large state space:** the table of P would not fit or sweeping it would be too slow; sample-based
  routes scale better.
- **Limits of my comparison:** one synthetic shop, one gamma, one set of Q-learning settings (I did
  not tune them), ten seeds. Q-learning's regret was 46.2 at 30,000 days and 86.2 at 100,000 days,
  so more days did not mean a better policy in this run; with ten seeds I cannot say whether this is
  noise from the greedy policy changing or something systematic. Wall-clock times are one run on
  one machine. A difference smaller than the spread across seeds (e.g. Q-learning's sd of 108.2) is
  not a finding. The comparison cannot say how a real manager would estimate P, or what a real day
  costs.

## AI-use declaration

I used an AI assistant (Claude) to read the assignment, to write drafts of `bellman_backup`,
`epsilon_greedy`, `q_update`, `DECOMPOSITION.md` and this file, and to run the notebook and
collect its output. I [re-ran the notebook in Colab myself and checked that the numbers match /
rewrote the text in my own words / ...]. I can explain the Bellman backup and the Q-learning update
in my own words. The numbers above come from the notebook run saved in this repository.
