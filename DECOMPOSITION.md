# Decomposition: three routes to a better shop

## 1. Subproblems and their boundaries

The task: find a good daily ordering policy for the shop, using three different routes, and
recommend one. I split it into seven named subproblems. Each does one thing and has one owner
(either supplied code, or code I write).

| # | Subproblem | What it is responsible for | What it is NOT responsible for |
|---|---|---|---|
| A | Shop and scoring | The shop dynamics (`ShopParams`, `day_outcome`, `InventoryEnv`) and the one scoring rule `score_policy` (exact expected discounted return, endless shop, gamma = 0.95, start stock 5). Supplied. | Choosing or improving any policy. |
| B | Order-up-to sweep | Simulate each level 0..10 for n episodes, keep the best mean. Needs only a simulator. Supplied. | Using P or R; learning from single days. |
| C | Value iteration | My `bellman_backup` (turns V into Q); the supplied driver repeats it until V settles. Needs the model (P, R). | Sampling days from the shop. |
| D | Q-learning | My `epsilon_greedy` (choice) and `q_update` (update); the supplied driver runs the days. Needs only experience. | Seeing P or R; scoring itself. |
| E | Comparison under one rule | Run B, C, D on the same shop, same gamma, same ten seeds; report score, regret, env steps, backups, seconds, spread. | Deciding which route is best. |
| F | Change one condition | Choose a delivery fee K > 0, re-run E; then give B and D the same number of days (Part 4c). | Changing the scoring rule or gamma. |
| G | Justification | Turn the measurements and the principles behind each route into a recommendation for a named kind of shop manager, with reversal conditions and limits. | Producing new numbers: it only uses numbers the notebook printed. |

Boundary rule: A is the only place where reward and score are defined. B, C and D produce a policy
and are never allowed to score themselves; E asks A to score all of them. This is what makes the
comparison fair.

## 2. Inputs, outputs and data flow

| Subproblem | Inputs | Outputs |
|---|---|---|
| A | `ShopParams` (capacity, prices, demand probabilities, fee K, horizon) | `InventoryEnv`; `transition_model` -> P (actions x states x states), R (states x actions); `score_policy(policy)` -> tenge |
| B | Shop (as simulator only), gamma, episodes per level, seed | Policy "order up to S*"; env steps used |
| C | P, R, legal-action mask, gamma | Policy (greedy in Q); number of sweeps; backups count; 0 env steps |
| D | Shop (as simulator only), gamma, number of days, seed, alpha, half-life, epsilon | Policy (greedy in Q); env steps = days; backups = days |
| E | Outputs of B, C, D; ten seeds | Table: score mean/sd/min/max, regret, cost columns; `results.json` rows |
| F | K; budgets 1,000 ... 100,000 days | Regret of B and D at each budget; table for Part 4c |
| G | Tables from E and F; the principles of each route | `JUSTIFICATION.md` |

Data flow:

```
ShopParams --> A --+--> simulator ------> B --\
                   |                           \
                   +--> simulator ------> D ----+--> policies --> A.score --> E --> F --> G
                   |                           /
                   +--> P, R (model) ---> C --/
```

Only C receives P and R. B and D receive nothing but the ability to simulate days. That
difference in inputs is the point of the lab, so the split follows it. F feeds back into A
(a new shop with fee K) and then repeats E on it.

## 3. Constraints, assumptions and the split

Constraints
- One scoring rule, one gamma (0.95), one shop per comparison, the same ten seeds (0..9) for every
  random route. Nothing may differ between routes except the route.
- Orders must fit on the shelf (stock + order <= capacity); illegal orders are masked in every route.
- Q-learning may not read P or R; value iteration may not draw days.
- Every number in the write-up must be one my own notebook printed.
- Deadline Sunday 6 December 2026, 23:59 (Asia/Almaty); DECOMPOSITION.md is committed before I open
  the notebook.

Assumptions
- The shop is synthetic: invented prices in tenge, invented demand, zero lead time, lost sales
  (no backlog), no terminal state (the 100-day cut is truncation, not termination).
- The score is exact (no simulation noise), so differences in score come from the routes alone.
- The endless-shop value iteration policy is optimal under the score, so regret >= 0.
- Simulated days stand in for real days; in a real shop they would cost real time (100,000 days
  is about 274 years).

Why this split
I split by what each route needs as input (a simulator, a model, experience), because that is what
decides which route a manager can use at all. Keeping A and E separate from B, C and D keeps the
score independent of the routes it judges.

Alternative considered and rejected: split by pipeline stage (a "data collection" stage, a
"learning" stage, an "evaluation" stage, shared by all routes). I rejected it because the routes
do not share stages. Value iteration has no data collection, the sweep has no learning step, and
Q-learning interleaves collection and learning in one loop. A stage-based split would force
artificial empty stages and would hide the very difference (model vs simulator vs experience)
that the comparison is about.
