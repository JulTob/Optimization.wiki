# 🚚 Transport Problems

How to Move Things at Minimum Cost.

A farmer produces produces. A town needs them. Between them there are roads, trucks, and costs. Someone has to organize these, and that maybe can be you, if you read this carefully. Our problem is clear: ___How should we choose the shipments?___

This is a __transportation problem__: we decide __how much of the goods flows from each origin to certain destination__, subject to the rule that what leaves and what arrives must agree. No one is farming on the trucks, and no material goods are lost on the way. We then choose the feasible plan with the smallest total cost.

The same structure appears when we move physical products, distribute energy, allocate work, or compare probability distributions.

## 🔰 1. Give every quantity a meaning

Suppose we have origins $(i=1,\ldots,m)$ and destinations $(j=1,\ldots,n)$.

- **Supply** $(s_i)$: units available at origin $(i)$.
- **Demand** $(d_j)$: units required at destination $(j)$.
- **Unit cost** $(c_{ij})$: cost of sending one unit from $(i)$ to $(j)$.
- **Decision** $(x_{ij})$: how many units we actually send from $(i)$ to $(j)$.

The first three are **given**; only $(x_{ij})$ is chosen by the optimization.

```mermaid
flowchart LR
    A["Factory A · supply 3"] -->|"cost 2 per unit"| X["Town X · demand 2"]
    A -->|"cost 5 per unit"| Y["Town Y · demand 3"]
    B["Factory B · supply 2"] -->|"cost 4 per unit"| X
    B -->|"cost 1 per unit"| Y
```


Each arrow means that a shipment **can** use that route; the label is its *unit cost*, not an already chosen quantity.

## ⚜️ 2. Conservation comes before optimization

Goods cannot appear or disappear in transit. If every origin must dispatch all its supply and every destination must receive exactly its demand, we need

$$
\sum_{j=1}^{n} x_{ij}=s_i \quad \text{for each origin }i,
$$

$$
\sum_{i=1}^{m} x_{ij}=d_j \quad \text{for each destination }j,
$$

$$
x_{ij}\ge 0.
$$

These are **conservation constraints**. In this *balanced* form, feasibility also requires

$$
\boxed{\sum_i s_i=\sum_j d_j.}
$$

With every route available and nonnegative supplies and demands, this balance condition is sufficient for a feasible shipment plan. With forbidden routes or route capacities, further feasibility checks are needed.

If a factory may leave some supply unused, we replace its equality by $(\sum_j x_{ij}\le s_i)$; we still demand the required amount at every destination. We choose the constraints to match the physical story—not the other way round.

## ⚙️ 3. What makes a feasible plan *good*?

Every shipment costs $(c_{ij}x_{ij})$. Adding all routes gives

$$
C(x)=\sum_{i=1}^{m}\sum_{j=1}^{n}c_{ij}x_{ij}.
$$

The transportation problem is therefore

$$
\begin{aligned}
\min_{x} \quad & \sum_{i=1}^{m}\sum_{j=1}^{n}c_{ij}x_{ij}\\
\text{subject to}\quad
& \sum_j x_{ij}=s_i && \forall i,\\
& \sum_i x_{ij}=d_j && \forall j,\\
& x_{ij}\ge 0 && \forall i,j.
\end{aligned}
$$

Nothing in this formula refers to a particular number of factories or towns. Once we understand the model, changing its size changes the data—not its mathematical structure.

## 🧩 4. Solve a small example by reasoning

Use the diagram's supplies, demands, and costs. The total supply and demand are both $(5)$.

Let $(t=x_{AX})$, the quantity from A to X. Conservation forces **all remaining shipments**:

$$
\begin{aligned}
x_{AX}&=t,          & x_{AY}&=3-t,\\
x_{BX}&=2-t,        & x_{BY}&=t.
\end{aligned}
$$

Because shipments cannot be negative, $(0\le t\le 2)$.

Now substitute these quantities into the cost:

$$
\begin{aligned}
C(t)&=2t+5(3-t)+4(2-t)+1t\\
    &=23-6t.
\end{aligned}
$$

The cost *decreases* as $(t)$ increases. The largest allowed value is $(t=2)$, so our optimum is

$$
\boxed{x^*=
\begin{pmatrix} 
2 & 1 \\ 
0 & 2 \end{pmatrix},\qquad C(x^＊)=11.}
$$

```mermaid
sankey

A,X,2
A,Y,1
B,X,0
B,Y,2
``````
Read the rows as factories A and B, and the columns as towns X and Y. A ships 2 units to X and 1 to Y; B ships its 2 units to Y. Row totals are $((3,2))$, column totals are $((2,3))$, and the cost is $(2\cdot2+1\cdot5+2\cdot1=11)$.

**Why is this useful?** We did not have to guess four shipments separately. Conservation reduced the problem to one free decision, and the objective told us which feasible value to choose.

## 🪄 5. Check the result with a small reusable calculation

We can calculate the cost of **any candidate plan** without installing an optimization solver:

```python
def total_transport_cost(shipments, unit_costs):
    """Evaluate a plan; feasibility must be checked separately."""
    return sum(
        units * cost
        for shipment_row, cost_row in zip(shipments, unit_costs, strict=True)
        for units, cost in zip(shipment_row, cost_row, strict=True)
    )

costs = ((2, 5), (4, 1))
plan = ((2, 1), (0, 2))
assert total_transport_cost(plan, costs) == 11
```

`zip` pairs corresponding elements; `strict=True` raises an error if their lengths differ (Python 3.10+). `sum` adds the products. This function **evaluates**, but does not optimize or certify, a shipment plan. A production utility should also check rectangular shapes, finite values, nonnegative shipments and row/column conservation before calling a solver or reporting success.

A solver becomes useful when there are hundreds of routes or additional constraints. The model is a **linear program**; the mathematical formulation remains the same whether we solve it by hand or with software.

## ☯ 6. The geometry behind the model

Every nonnegative matrix $(x)$ satisfying the conservation equations belongs to the *feasible set*. This set is convex: if $(x)$ and $(y)$ are feasible, then every mixture

$$
z=\theta x+(1-\theta)y, \qquad 0\le\theta\le 1
$$

is also feasible. We are minimizing a **linear function** over that convex set. This is why transportation is a natural meeting point between *Operational Research* (the meaning and organization of resources) and *Convex Optimization* (the geometry of feasible decisions and optimality).

For the two-factory example, the feasible set is simply the interval $([0,2])$ in the coordinate $(t)$. The optimal plan is the endpoint $(t=2)$. In larger models, the geometry is a higher-dimensional polytope.

## 🌊 7. From shipping goods to moving probabilities

Now imagine each origin contains a fraction of total probability mass rather than physical inventory. We have probability weights \(p_i\ge0\) and $(q_j\ge0)$, with

$$
\sum_i p_i=\sum_j q_j=1.
$$

The transport plan becomes a **coupling** $(\gamma_{ij})$: how much probability mass travels from support point $(a_i)$ to support point $(b_j)$. Its row and column sums must reproduce $(p)$ and $(q)$.

If the cost is the squared distance between the support points,

$$
M_{ij}=\lVert a_i-b_j\rVert^2,
$$

we obtain the discrete squared **2-Wasserstein distance**:

```math
\begin{aligned}
W_2(p,q)^2
&= \min_{\gamma \ge 0}
\sum_{i,j} M_{ij}\gamma_{ij}\\
\text{subject to}\quad
&\sum_j \gamma_{ij}=p_i \quad \forall i,\\
&\sum_i \gamma_{ij}=q_j \quad \forall j.
\end{aligned}

```
Notice the distinction: the optimization produces $(W_2^2)$; to report $(W_2)$ itself, we take the square root. The support points and the meaning of distance matter; a generic shipping-cost matrix does not automatically define a Wasserstein metric.

A **Wasserstein barycenter** asks a further question: _which distribution_ $(r)$ _has the smallest combined transport distance to several given distributions?_ In a discrete grid-restricted model, we optimize both the shared distribution $(r)$ and the transport plans leading to it. This is the bridge to the former Practice 2 notebook.

## 💡 8. Where the basic model changes

- **Unequal supply and demand:** permit unused supply, shortages, or an explicitly penalized dummy origin/destination; do not add a free dummy route without interpreting it.
- **Limited roads or warehouses:** impose route capacities or delete forbidden arcs.
- **Discrete trucks or packages:** integer decisions may be needed; with integral supplies and demands, the basic transportation LP has an integral optimal extreme point, but additional constraints can change that property.
- **Nonlinear congestion or penalties:** the objective may cease to be linear. We must then check convexity before choosing a convex solver.

The lesson is broader than transportation: **first preserve the quantities and physical rules; then optimize what remains free**.

## 🔎 Practice

1. In our worked example, what is the cost of $(t=1)$? Verify that the row and column totals still agree.
2. Suppose the A → X route now costs 9 per unit instead of 2. Recalculate $(C(t))$. Is the same shipment optimal?
3. What changes if town Y needs 4 units while the factories still provide 5 units in total? Choose and justify your conservation constraints.

## Related pages and implementation

- [[Mathematical Modelling](https://github.com/JulTob/Optimization/wiki/B.-Modelizaci%C3%B3n)](https://github.com/JulTob/Optimization/wiki/B.-Modelizaci%C3%B3n) — turning a real problem into variables and restrictions.
- [[Constraints](https://github.com/JulTob/Optimization/wiki/A.4.-Restricciones)](https://github.com/JulTob/Optimization/wiki/A.4.-Restricciones) — what makes a plan feasible.
- [[Convexity](https://github.com/JulTob/Optimization/wiki/1.-Convexidad)](https://github.com/JulTob/Optimization/wiki/1.-Convexidad) — geometry of feasible decisions.
- [[Practice 1: Transportation problem](https://github.com/JulTob/Optimization/blob/main/Practicas/2026_2027_Enunciado_Pr%C3%A1ctica_1_e.ipynb)](https://github.com/JulTob/Optimization/blob/main/Practicas/2026_2027_Enunciado_Pr%C3%A1ctica_1_e.ipynb) — a larger computational example.

## Sources

- [[Fabio Furini, ](https://fabiofurini.github.io/network-optimization/flows/transportation-and-assignment/the-transportation-problem/)*[The Transportation Problem](https://fabiofurini.github.io/network-optimization/flows/transportation-and-assignment/the-transportation-problem/)*](https://fabiofurini.github.io/network-optimization/flows/transportation-and-assignment/the-transportation-problem/) — supply/demand balance and transport variables.
- [[Richard E. Rosenthal, ](https://gams.com/54/docs/UG_Tutorial.html)*[A GAMS Tutorial](https://gams.com/54/docs/UG_Tutorial.html)*](https://gams.com/54/docs/UG_Tutorial.html) — reusable algebraic formulation of the transportation model.
- [[Stephen Boyd and Lieven Vandenberghe, ](https://web.stanford.edu/~boyd/cvxbook/)*[Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/)*](https://web.stanford.edu/~boyd/cvxbook/) — convex feasible sets and optimality.
- [[Gabriel Peyré and Marco Cuturi, ](https://arxiv.org/abs/1803.00567)*[Computational Optimal Transport](https://arxiv.org/abs/1803.00567)*[ (2019)](https://arxiv.org/abs/1803.00567)](https://arxiv.org/abs/1803.00567) — probability couplings, Wasserstein distance and barycenters.
- [[Python documentation, ](https://docs.python.org/3/library/functions.html#zip)`[zip()](https://docs.python.org/3/library/functions.html#zip)`](https://docs.python.org/3/library/functions.html#zip) — matching iterables and checking lengths using `strict=True`.