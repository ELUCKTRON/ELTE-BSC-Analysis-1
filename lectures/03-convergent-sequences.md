# 03 - Convergent Sequences

> Summary of lecture 03 of Analysis 1. Not official material.

## Sequences and subsequences
A sequence in $H$ is a function $a:\mathbb{N}\to H$; its $n$-th term is written $a_n$. It can be given by a formula ($a_n=\frac1n$) or by a recursion ($a_{n+1}=a_n+a_{n-1}$ with two starting values). The index may also start at another integer.

A strictly increasing sequence of indices $n_1<n_2<\dots$ picks out a subsequence $(a_{n_k})$. For example, $n_k=2k$ keeps the terms with even index.

## The definition of the limit
The neighbourhood $B(a,r)$ is the set of points closer to $a$ than $r$: the interval $(a-r,a+r)$ in $\mathbb{R}$, an open disk in $\mathbb{C}$.

> **Definition (convergence).** The sequence $(a_n)$ converges to $A\in\mathbb{K}$ if for every $\varepsilon>0$ there is an $N$ such that $|a_n-A|<\varepsilon$ for all $n\ge N$. Otherwise it is divergent.

In words: whatever tolerance you ask for, from some index on all the terms stay within it. $N$ is called a threshold index, and it may depend on $\varepsilon$.

The limit is unique. If there were two, take disjoint neighbourhoods around them; late terms would have to lie in both.

> **Example (proof by definition).** Show that $\frac{4n+1}{2n+3}\to2$. The difference is $\left|\frac{4n+1-2(2n+3)}{2n+3}\right|=\frac5{2n+3}<\frac5{2n}$. This is below $\varepsilon$ when $n>\frac5{2\varepsilon}$, so any $N>\frac5{2\varepsilon}$ works. For $\varepsilon=0.01$ take $N=251$.

**Steps for such a proof:**

1. Write $|a_n-A|$ as one fraction and simplify it.
2. Make it larger but simpler: bigger numerator, smaller denominator, until it looks like $\frac cn$.
3. Solve $\frac cn<\varepsilon$ for $n$ and name the threshold.

If the denominator has minus signs, such as $n^3-7n^2$, first require $n$ to be large enough that the subtracted part is at most half of the leading term.

> **Mistake.** Estimating in the wrong direction. The expression may only be replaced by something larger; then the larger one being below $\varepsilon$ is enough.

## Showing divergence
A sequence converges exactly when all of its subsequences converge, and then they have the same limit. So two subsequences with different limits prove divergence. For $(-1)^n$ the even terms tend to $1$ and the odd terms to $-1$.

Basic limits so far: a constant sequence tends to the constant, and $\frac1n\to0$ by the Archimedean property.

## Limits and ordering
> **Theorem.** If $\lim a_n<\lim b_n$, then $a_n<b_n$ from some index on.

Why: use half the distance of the limits as $\varepsilon$. Then all late $a_n$ are below the midpoint and all late $b_n$ are above it.

> **Theorem.** If both sequences converge and $a_n\le b_n$ from some index on, then $\lim a_n\le\lim b_n$.

> **Mistake.** Keeping a strict sign in the limit. We have $0<\frac1n$ for every $n$, but both limits are $0$. In the limit $<$ may turn into $\le$.

## Limits and boundedness
> **Definition (bounded sequence).** $(a_n)$ is bounded if some $M>0$ satisfies $|a_n|\le M$ for every $n$.

> **Theorem.** Every convergent sequence is bounded.

Why: with $\varepsilon=1$ all the late terms satisfy $|a_n|<1+|A|$, and the finitely many early terms have a largest absolute value.

So an unbounded sequence such as $n^2$ is divergent. The converse is false: $(-1)^n$ is bounded and divergent.

## Zero sequences
A zero sequence is one that tends to $0$. Five short facts carry all the limit rules of the next lecture:

| Name | Statement |
|---|---|
| T1 | $a_n\to A$ exactly when $a_n-A\to0$ |
| T2 | $a_n\to0$ exactly when $\lvert a_n\rvert\to0$ |
| T3, majorant | if $\lvert a_n\rvert\le b_n$ from some index on and $b_n\to0$, then $a_n\to0$ |
| T4, sum | the sum of two zero sequences is a zero sequence |
| T5, product | zero sequence times bounded sequence is a zero sequence |

T4 is proved by giving each sequence half of the tolerance, $\frac\varepsilon2$. T5 is proved by asking for $|a_n|<\frac\varepsilon M$, where $M$ is the bound of the other factor.

> **Example.** $\frac{\sin n}{n}\to0$: the factor $\frac1n$ tends to $0$ and $|\sin n|\le1$, so T5 applies although $\sin n$ itself has no limit.

## In one minute
- $a_n\to A$: for every $\varepsilon>0$ there is an $N$ with $|a_n-A|<\varepsilon$ for all $n\ge N$.
- A limit is unique, and every subsequence has the same limit.
- Proof by definition: simplify $|a_n-A|$, estimate it by $\frac cn$, solve for $n$.
- Two subsequences with different limits mean divergence.
- Convergent implies bounded, but not the other way round.
- Inequalities survive the limit only in the weak form $\le$.
- Zero sequence times bounded sequence tends to $0$.
