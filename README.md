# Amdahl's Law applied to snowflake warehouse cost optimization

### Interactive page: https://victor-cakess.github.io/snowflake-calculator/

## 1. Motivation

When running analytical workloads on Snowflake, one of the most consequential decisions is choosing the right virtual warehouse size. Larger warehouses provide more compute nodes and therefore more parallelism, but they also consume more credits per second. At first I knew that doubling the size of the warehouse didn't neccessarily halved the duration, but I didn't know by how much the duration actually decreased, until now. So to answer the question:

**For a given workload, what is the smallest warehouse size that meets a performance target while minimizing cost?**

we must go back a few years before the birth of Cristiano Ronaldo. Amdahl's Law, originally formulated by Gene Amdahl in 1967 to describe the theoretical limits of parallel computing speedup, provides the mathematical framework to answer this question.

---

## 2. Amdahl's Law

### 2.1 Statement

Amdahl's Law states that the maximum speedup achievable by parallelizing a task is fundamentally limited by the portion of the task that must remain sequential (serial), as stated in 'Systems Performance: Enterprise and the Cloud", by Brendan Gregg.

### 2.2 Formal definition

Given a task with total execution time $T_1$ on a single processing unit:

$$S(N) = \frac{T_1}{T(N)} = \frac{1}{(1 - P) + \dfrac{P}{N}}$$

Where:

| Symbol | Definition |
|--------|-----------|
| $S(N)$ | Speedup achieved with $N$ parallel processors |
| $T_1$ | Baseline execution time on a single processor (or smallest warehouse) |
| $T(N)$ | Execution time with $N$ parallel processors |
| $P$ | The fraction of the task that is perfectly parallelizable, where $0 \leq P \leq 1$ |
| $(1 - P)$ | The fraction of the task that is strictly serial and cannot benefit from parallelism |
| $N$ | The number of parallel processors |

### 2.3 Things to keep in mind

As $N \to \infty$:

$$S_{\max} = \frac{1}{1 - P}$$

No matter how many processors you throw at the problem, the serial fraction $(1 - P)$ imposes a hard ceiling on speedup. If 10% of a task is serial ($P = 0.9$), the maximum theoretical speedup is $1 / 0.1 = 10\times$, regardless of whether you use 100 or 10,000 processors.

---

## 3. Mapping to Snowflake's compute model

### 3.1 Snowflake warehouse sizing

Snowflake virtual warehouses are available in discrete T-shirt sizes. This is critical. This is what possibilitated this article, for Databricks, for example, the sheer number of elements you can customize in the cluster makes the problem MUCH more difficult. Not impossible, but difficult. Anyways, in Snowflake, each step up doubles the number of compute nodes and doubles the credit consumption rate:

| Warehouse Size | Relative Nodes ($N$) | Credits per Hour |
|----------------|----------------------|------------------|
| X-Small (XS)   | 1                    | 1                |
| Small (S)       | 2                    | 2                |
| Medium (M)      | 4                    | 4                |
| Large (L)       | 8                    | 8                |
| X-Large (XL)    | 16                   | 16               |
| 2X-Large (2XL)  | 32                   | 32               |
| 3X-Large (3XL)  | 64                   | 64               |
| 4X-Large (4XL)  | 128                  | 128              |

**Critical observation:** The credit rate scales linearly with the number of nodes. If $N$ is the node count relative to XS, then:

$$\text{Credits per hour} = N$$

This linear cost scaling is the foundation of the cost model.

### 3.2 What constitutes the serial fraction in Snowflake

The serial fraction $(1 - P)$ in a Snowflake query includes all stages that cannot be distributed across nodes:

- **Query parsing and compilation:** The SQL text must be parsed, validated, and compiled into an execution plan. This happens on a single thread.
- **Metadata operations:** Pruning decisions, access control checks, and micro-partition metadata lookups are centralized.
- **Query optimization:** The optimizer evaluates join orders, predicate pushdowns, and other plan alternatives sequentially.
- **Result assembly and serialization:** The final result set must be gathered from all nodes, merged, and serialized for return to the client.
- **Network transfer:** Returning the result to the client is a single-stream operation.
- **Sequential scan bottlenecks:** If a query touches a single micro-partition or requires ordered operations that cannot be distributed, that portion is serial.

The parallelizable fraction $P$ includes:

- **Table scans** across multiple micro-partitions (distributed across nodes).
- **Hash joins and aggregations** that can be partitioned and executed independently.
- **Filter evaluation** applied in parallel across partitions.
- **Sort operations** that can be decomposed into parallel partial sorts followed by a merge.

---

## 4. Deriving the execution time function

### 4.1 Baseline

Let $T_1$ be the measured execution time of a query on an X-Small warehouse (where $N = 1$). This is our reference point.

### 4.2 Execution time at warehouse size $N$

Applying Amdahl's Law, the execution time on a warehouse with $N$ relative nodes is:

$$T(N) = T_1 \left[(1 - P) + \frac{P}{N}\right]$$

**Interpretation of each term:**

- $T_1 \cdot (1 - P)$: The time spent on the serial portion. This is constant regardless of $N$, so it does not shrink when you add more nodes.
- $T_1 \cdot \dfrac{P}{N}$: The time spent on the parallelizable portion, which divides evenly across $N$ nodes.

### 4.3 Behavior at the extremes

**All serial** ($P = 0$):

$$T(N) = T_1 \cdot [(1 - 0) + 0] = T_1$$

Scaling has zero effect. The query takes the same time on XS as on 4XL.

**All parallel** ($P = 1$):

$$T(N) = T_1 \cdot \left[0 + \frac{1}{N}\right] = \frac{T_1}{N}$$

Perfect linear scaling. Doubling nodes halves execution time. It will never be the case due to other constraints, but let's simplify for now.

**Typical workload** ($P = 0.85$):

| $N$ (Size) | $T(N) / T_1$ | Speedup |
|------------|---------------|---------|
| 1 (XS)     | 1.000         | 1.00x   |
| 2 (S)      | 0.575         | 1.74x   |
| 4 (M)      | 0.363         | 2.76x   |
| 8 (L)      | 0.256         | 3.90x   |
| 16 (XL)    | 0.203         | 4.92x   |
| 32 (2XL)   | 0.177         | 5.65x   |
| 64 (3XL)   | 0.163         | 6.13x   |
| 128 (4XL)  | 0.157         | 6.38x   |

Note the diminishing returns: going from XS to S gives 1.74x speedup, but going from 3XL to 4XL gives only an incremental 0.25x improvement.

---

## 5. Building the cost model

### 5.1 Defining variables

| Symbol | Definition | Unit |
|--------|-----------|------|
| $C(N)$ | Total cost of executing one query on a warehouse of size $N$ | Dollars |
| $N$ | Warehouse size in XS-equivalents: $N \in \{1, 2, 4, 8, 16, 32, 64, 128\}$ | Dimensionless |
| $T(N)$ | Execution time at warehouse size $N$ | Seconds |
| $T_b(N)$ | Billable time at warehouse size $N$, accounting for the 60-second minimum | Seconds |
| $r$ | Credit price per credit-hour (depends on Snowflake edition and contract) | $/credit-hour |

### 5.2 The 60-Second billing minimum

Snowflake bills per second, but with an important constraint: each time a warehouse resumes from a suspended state to serve a query, a **minimum of 60 seconds** is charged regardless of actual execution time. This means the billable duration is not $T(N)$ but rather:

$T_b(N) = \max\left(T(N), 60\right)$

This introduces a **flat cost floor** for fast queries. If a query completes in 24 seconds, Snowflake still bills for 60 seconds. Within a fixed warehouse size, there is no cost difference between a query that finishes in 10 seconds and one that finishes in 55 seconds. However, scaling up to a larger warehouse still increases cost because the credit rate (N) doubles, even though the billing floor remains 60 seconds.

### 5.3 The cost equation

The cost of a query is:

$C = \text{(credits per second)} \times \text{(billable time in seconds)} \times \text{(price per credit-second)}$

Since credits per hour $= N$, credits per second $= N / 3600$. Therefore:

$C(N) = \frac{N \cdot T_b(N) \cdot r}{3600}$

Substituting the billable time:

$\boxed{C(N) = \frac{N \cdot \max\Big(T(N), 60\Big) \cdot r}{3600}}$

### 5.4 Expanding the cost function into two separate regimes

The $\max$ operator creates two distinct regimes:

**Regime 1: $T(N) \geq 60$ (execution time exceeds the billing minimum)**

The billing minimum is not active. $T_b(N) = T(N)$, and the cost follows the standard Amdahl's expansion:

$C(N) = \frac{N \cdot T(N) \cdot r}{3600} = \frac{T_1 \cdot r}{3600} \cdot N \cdot \left[(1-P) + \frac{P}{N}\right]$

Distributing $N$:

$C(N) = \frac{T_1 \cdot r}{3600} \left[N(1 - P) + P\right]$

This is a **linear function in $N$** with slope $\dfrac{T_1 \cdot r}{3600} \cdot (1 - P)$.

**Regime 2: $T(N) < 60$ (execution time is below the billing minimum)**

The billing minimum dominates. $T_b(N) = 60$, and the cost simplifies to:

$C(N) = \frac{N \cdot 60 \cdot r}{3600} = \frac{N \cdot r}{60}$

This is also linear in $N$, but it depends **only on warehouse size and credit rate**, meaning that the query's actual execution time and parallelizability are irrelevant. You are paying for idle compute.

**The crossover point** between regimes occurs at the warehouse size $N_c$ where $T(N_c) = 60$:

$T_1 \left[(1-P) + \frac{P}{N_c}\right] = 60$

$N_c = \frac{P}{\dfrac{60}{T_1} - (1-P)}$

For warehouse sizes below $N_c$, queries take longer than 60 seconds and you are in Regime 1 (Amdahl's cost). For sizes above $N_c$, queries finish under 60 seconds and you are in Regime 2 (flat billing floor cost). Note that $N_c$ only exists when $T_1 > 60$, if the baseline query already runs under 60 seconds on XS, every warehouse size is in Regime 2.


### 5.5 Analysis of the full cost function

**Key observations:**

1. **If $P = 1$ (fully parallel) and $T(N) \geq 60$:** $C(N) = \dfrac{T_1 \cdot r}{3600} \cdot [0 + 1] = \dfrac{T_1 \cdot r}{3600}$. Cost is **constant** regardless of warehouse size. Scaling is ALMOST free, so you gain speed without paying more. This is because the wall-clock time shrinks at exactly the same rate that the per-second cost increases. Mind the 60 seconds floor tho, this is what won't garantee the free lunch.

2. **If $P = 0$ (fully serial):** $C(N) = \dfrac{T_1 \cdot r}{3600} \cdot N$ when $T(N) \geq 60$, or $C(N) = \dfrac{N \cdot r}{60}$ when below the floor. Cost grows linearly with $N$ in both cases, but execution time does not decrease at all. Every dollar spent on scaling is wasted.

3. **For any $0 < P < 1$:** Cost always increases with $N$, but the rate of increase is proportional to $(1 - P)$ in Regime 1. In Regime 2, the rate is $r/60$ regardless of $P$. A highly parallel workload ($P = 0.95$) has a shallow cost slope in Regime 1; a moderately parallel workload ($P = 0.7$) has a steep one.

---

## 6. The optimization problem

### 6.1 Problem statement

We want to find the warehouse size $N^*$ that **minimizes cost** while **meeting a performance SLA** (maximum acceptable query execution time $T_{\max}$):

$\min_{N} \quad C(N) = \frac{N \cdot \max\big(T(N), 60\big) \cdot r}{3600}$

$\text{subject to:} \quad T(N) \leq T_{\max}$

### 6.2 Solving the constraint

Starting from the time constraint:

$$T(N) \leq T_{\max}$$

$$T_1 \left[(1 - P) + \frac{P}{N}\right] \leq T_{\max}$$

Divide both sides by $T_1$ (which is positive):

$$(1 - P) + \frac{P}{N} \leq \frac{T_{\max}}{T_1}$$

Isolate the parallel term:

$$\frac{P}{N} \leq \frac{T_{\max}}{T_1} - (1 - P)$$

Let $D = \dfrac{T_{\max}}{T_1} - (1 - P)$. Then:

$$\frac{P}{N} \leq D$$

$$N \geq \frac{P}{D}$$

Substituting $D$ back:

$$\boxed{N \geq \frac{P}{\dfrac{T_{\max}}{T_1} - (1 - P)}}$$

### 6.3 Feasibility condition

The denominator $D = \dfrac{T_{\max}}{T_1} - (1 - P)$ must be positive for a solution to exist:

$$\frac{T_{\max}}{T_1} > (1 - P)$$

$$T_{\max} > T_1 (1 - P)$$

**Interpretation:** $T_1(1 - P)$ is the irreducible serial time, the absolute minimum execution time achievable even with infinite parallelism. If your SLA target is tighter than this floor, **no warehouse size can satisfy it.** The query must be rewritten to reduce the serial fraction before scaling can help and you deserve a congrats on writting such an inefficient and bad query. Those subqueries and CTEs were a good idea at first huh? 

### 6.4 Selecting the optimal discrete size

Since $C(N)$ is monotonically increasing in $N$, the cost-optimal choice is the **smallest valid $N$** that satisfies the SLA constraint. And since Snowflake warehouses come in powers of 2, we round up to the next power of 2:

$$\boxed{N^* = \left\lceil \frac{P}{\dfrac{T_{\max}}{T_1} - (1 - P)} \right\rceil_{\text{pow2}}}$$

Where $\lceil \cdot \rceil_{\text{pow2}}$ denotes rounding up to the nearest value in $\{1, 2, 4, 8, 16, 32, 64, 128\}$.

### 6.5 Cost at optimal size

Once $N^*$ is determined, the cost per query execution (considering regime 1) is:

$$C(N^{\ast}) = \frac{T_1 \cdot r}{3600} \left[N^{\ast}(1 - P) + P\right]$$

---

## 7. That one time the university teacher gave an example and said "in the test it will be similar" but it wasn't

### 7.1 Given

| Parameter | Value |
|-----------|-------|
| $T_1$ (baseline on XS) | 120 seconds |
| $P$ (parallel fraction) | 0.85 |
| $T_{\max}$ (SLA target) | 30 seconds |
| $r$ (credit rate) | $3.00 / credit-hour |

### 7.2 Check feasibility

$$T_1(1 - P) = 120 \times 0.15 = 18 \text{ seconds}$$

Since $T_{\max} = 30 > 18$, the SLA is feasible.

### 7.3 Compute minimum $N$

$$D = \frac{30}{120} - (1 - 0.85) = 0.25 - 0.15 = 0.10$$

$$N_{\min} = \frac{0.85}{0.10} = 8.5$$

### 7.4 Round up to nearest valid size

$N_{\min} = 8.5$. The next power of 2 at or above 8.5 is 16.

$$N^* = 16 \quad \text{(XL warehouse)}$$

### 7.5 Verify execution time

$$T(16) = 120 \times \left[0.15 + \frac{0.85}{16}\right] = 120 \times [0.15 + 0.053125] = 120 \times 0.203125 = 24.375 \text{ seconds}$$

$24.375 < 30$, so the SLA is satisfied.

Could we have used $N = 8$ (L warehouse) instead?

$$T(8) = 120 \times \left[0.15 + \frac{0.85}{8}\right] = 120 \times [0.15 + 0.10625] = 120 \times 0.25625 = 30.75 \text{ seconds}$$

$30.75 > 30$, the SLA is **not** satisfied. This confirms $N^* = 16$ is the correct minimum.

### 7.6 Compute cost

Since $T(16) = 24.375 < 60$, the 60-second billing minimum applies. The billable time is 60 seconds, not 24.375:

$$C(16) = \frac{16 \times 60 \times 3.00}{3600} = \frac{2880}{3600} = \$0.80$$

Note: without the billing minimum, the cost would have been:

$$C_{\text{no floor}}(16) = \frac{16 \times 24.375 \times 3.00}{3600} = \$0.325$$

The billing minimum increases the actual cost by a factor of 2.46x in this case. This is the penalty for having a fast query on a large warehouse.

For comparison, the XS baseline cost (where $T(1) = 120 > 60$, so the billing minimum does not apply):

$$C(1) = \frac{1 \times 120 \times 3.00}{3600} = \$0.10$$

The XL warehouse costs 8x more per query execution but runs 4.92x faster. The billing minimum significantly erodes the cost efficiency of scaling for this workload.

---

## 8. Empirically estimating $P$ by solving for the parallel fraction

### 8.1 The problem

The entire model depends on knowing $P$, but $P$ is not directly observable. It must be estimated empirically from benchmark measurements.

### 8.2 Method: two-point measurement

Run the same query on two different warehouse sizes and measure the execution times. The most practical pair is XS ($N_1 = 1$) and S ($N_2 = 2$).

Let:

- $T_1$ = execution time on XS (where $N = 1$)
- $T_2$ = execution time on S (where $N = 2$)

The observed speedup is:

$$S_{\text{obs}} = \frac{T_1}{T_2}$$

### 8.3 Derivation

From Amdahl's Law, the theoretical speedup at $N = 2$ is:

$$S(2) = \frac{1}{(1 - P) + \dfrac{P}{2}}$$

Setting $S_{\text{obs}} = S(2)$:

$$S_{\text{obs}} = \frac{1}{(1 - P) + \dfrac{P}{2}}$$

Solve for $P$. Multiply both sides by the denominator:

$$S_{\text{obs}} \cdot \left[(1 - P) + \frac{P}{2}\right] = 1$$

Expand:

$$S_{\text{obs}} \cdot (1 - P) + S_{\text{obs}} \cdot \frac{P}{2} = 1$$

$$S_{\text{obs}} - S_{\text{obs}} \cdot P + \frac{S_{\text{obs}} \cdot P}{2} = 1$$

Factor out $P$:

$$S_{\text{obs}} + P \left(\frac{S_{\text{obs}}}{2} - S_{\text{obs}}\right) = 1$$

$$S_{\text{obs}} + P \cdot S_{\text{obs}} \left(\frac{1}{2} - 1\right) = 1$$

$$S_{\text{obs}} - \frac{P \cdot S_{\text{obs}}}{2} = 1$$

Isolate $P$:

$$\frac{P \cdot S_{\text{obs}}}{2} = S_{\text{obs}} - 1$$

$$P = \frac{2(S_{\text{obs}} - 1)}{S_{\text{obs}}}$$

### 8.4 Final formula

$$\boxed{P = \frac{2(S_{\text{obs}} - 1)}{S_{\text{obs}}}}$$

### 8.5 Generalized formula for any two sizes

If instead of XS and S, you measure on two arbitrary sizes $N_a$ and $N_b$ (where $N_b > N_a$), and the observed speedup between them is $S_{\text{obs}} = T(N_a) / T(N_b)$, then the derivation generalizes to:

$$S_{\text{obs}} = \frac{(1 - P) + P / N_a}{(1 - P) + P / N_b}$$

This is a single equation in one unknown ($P$), solvable algebraically:

$$S_{\text{obs}} \cdot \left[(1 - P) + \frac{P}{N_b}\right] = (1 - P) + \frac{P}{N_a}$$

$$S_{\text{obs}}(1 - P) + \frac{S_{\text{obs}} \cdot P}{N_b} = (1 - P) + \frac{P}{N_a}$$

Group terms with $P$ on one side:

$$(S_{\text{obs}} - 1)(1 - P) = \frac{P}{N_a} - \frac{S_{\text{obs}} \cdot P}{N_b}$$

$$(S_{\text{obs}} - 1) - (S_{\text{obs}} - 1) P = P \left(\frac{1}{N_a} - \frac{S_{\text{obs}}}{N_b}\right)$$

$$(S_{\text{obs}} - 1) = P \left[(S_{\text{obs}} - 1) + \frac{1}{N_a} - \frac{S_{\text{obs}}}{N_b}\right]$$

$$\boxed{P = \frac{S_{\text{obs}} - 1}{(S_{\text{obs}} - 1) + \dfrac{1}{N_a} - \dfrac{S_{\text{obs}}}{N_b}}}$$

### 8.6 Yet another example on the sizing obtained empirically, I should teach yes or no

Suppose on XS ($N = 1$) a query takes 120s, and on S ($N = 2$) it takes 68.57s.

$$S_{\text{obs}} = \frac{120}{68.57} \approx 1.75$$

$$P = \frac{2(1.75 - 1)}{1.75} = \frac{2 \times 0.75}{1.75} = \frac{1.50}{1.75} \approx 0.857$$

This tells us approximately 85.7% of the query workload is parallelizable.

### 8.7 Practical considerations for accurate estimation

1. **Run multiple iterations.** Snowflake query times have variance due to caching, cloud resource contention, and warehouse warm-up. Run the query at least 3-5 times on each size and use the median.

2. **Disable result caching.** Set `ALTER SESSION SET USE_CACHED_RESULT = FALSE;` before benchmarking. Otherwise the second run may return instantly from cache, giving a meaningless $T_2$.

3. **Use a fresh warehouse.** Suspend and resume the warehouse between size changes to avoid warm-cache effects from the prior run's micro-partition data.

4. **Validate with a third data point.** After estimating $P$ from XS and S, predict the execution time on M ($N = 4$) using the formula and compare against the actual measurement. If the prediction is within 10-15%, the model is reliable. If not, the workload may have non-linearities that Amdahl's Law does not capture (e.g., memory spill thresholds (most probable cause), network saturation).

---

## 9. Summary of equations

| Equation | Purpose |
|----------|---------|
| $T(N) = T_1 \left[(1 - P) + \dfrac{P}{N}\right]$ | Execution time at warehouse size $N$ |
| $S(N) = \dfrac{1}{(1 - P) + P/N}$ | Speedup at warehouse size $N$ |
| $C(N) = \dfrac{N \cdot \max(T(N), 60) \cdot r}{3600}$ | Cost per query at warehouse size $N$ (with 60s billing minimum) |
| $N^* = \left\lceil \dfrac{P}{T_{\max}/T_1 - (1-P)} \right\rceil_{\text{pow2}}$ | Optimal warehouse size for a given SLA |
| $T_{\max} > T_1(1 - P)$ | Feasibility condition for SLA |
| $P = \dfrac{2(S_{\text{obs}} - 1)}{S_{\text{obs}}}$ | Estimate $P$ from XS vs. S benchmark |
| $P = \dfrac{S_{\text{obs}} - 1}{(S_{\text{obs}} - 1) + 1/N_a - S_{\text{obs}}/N_b}$ | Estimate $P$ from any two warehouse sizes |

---

## 10. Limitations and caveats

1. **Amdahl's Law assumes perfect parallelization of the parallel fraction.** In practice, communication overhead between nodes, data skew across micro-partitions, and resource contention introduce sub-linear scaling even within the "parallel" portion.

2. **$P$ is not constant across warehouse sizes.** At very large warehouse sizes, coordination overhead grows, and the effective serial fraction increases. The model is most accurate within a range of 2-3 size steps from the measurement points.

3. **Memory spill effects are not captured.** If a query spills to disk on XS but fits in memory on M, the jump in performance from XS to M will exceed what Amdahl's Law predicts. In this case, the model underestimates the benefit of scaling up.

4. **The 60-second billing minimum creates a cost floor.** The model now accounts for this via $\max(T(N), 60)$, but in practice the minimum applies per warehouse resume event. If a warehouse is already running and serves multiple queries back-to-back within the same active session, the 60-second minimum is only incurred once at startup, not per query. The model assumes one query per resume cycle, which is the conservative (worst-case) cost estimate.

5. **Multi-cluster warehouses (scale-out) introduce a different dimension.** This model covers scaling up (larger single warehouse). Scaling out (multiple clusters handling concurrent queries) involves queuing theory and is a separate optimization problem.

6. **Caching and warehouse warm-up are not modeled.** Real-world performance depends heavily on whether micro-partition data is already in the SSD cache from prior queries. That's why the benchmarking must be done on cold clusters.

---

## References

- Amdahl, Gene M. "Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities." AFIPS Spring Joint Computer Conference, 1967.
- Rathijit Sen, Abhishek Roy, Alekh Jindal, "Predictive Price-Performance Optimization for Serverless Query Processing", 2021.
- Gregg, Brendan "Systems Performance: Enterprise and the Cloud", 2013.
- Snowflake Documentation: Warehouse Considerations — https://docs.snowflake.com/en/user-guide/warehouses-considerations
- Snowflake Documentation: Credit Usage — https://docs.snowflake.com/en/user-guide/credits
