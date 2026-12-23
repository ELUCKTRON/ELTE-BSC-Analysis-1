# 05 - Monotone Sequences and Infinite Limits

> Summary of lecture 05 of Analysis 1. Not official material.

## Monotone sequences
A real sequence is monotonically increasing if $a_n\le a_{n+1}$ for all $n$, and decreasing if $a_n\ge a_{n+1}$. With $<$ or $>$ it is strictly monotone.

> **Theorem.** A monotone sequence converges exactly when it is bounded. An increasing one tends to its supremum, a decreasing one to its infimum.

Why (increasing case): let $A$ be the supremum. $A-\varepsilon$ is not an upper bound, so some term $a_N$ is above it. All later terms are at least $a_N$ and at most $A$.

This proves convergence without knowing the limit, which is just what a recursion needs.

**Method for recursive sequences:**

1. Find the possible limits: replace $a_n$ and $a_{n+1}$ by $A$ and solve the equation.
2. Prove by induction that the sequence is bounded, usually by one of these values.
3. Prove that it is monotone.
4. It converges by the theorem; choose the right solution.

> **Example.** $a_1=1$, $a_{n+1}=\sqrt{2a_n+3}$. From $A^2=2A+3$ we get $A=3$ or $A=-1$. Induction: $a_n<3$ gives $a_{n+1}<\sqrt9=3$. Increasing: $a_{n+1}^2-a_n^2=-(a_n-3)(a_n+1)>0$ for $0<a_n<3$. So the sequence is increasing and bounded above, and the limit is $3$, since all the terms are positive.

> **Mistake.** Solving the equation for $A$ and stopping there. For $a_1=2$, $a_{n+1}=a_n^2$ the equation gives $0$ or $1$, but the sequence tends to $+\infty$. Step 1 only tells what the limit is if there is one.

## Bolzano-Weierstrass
> **Theorem.** Every real sequence has a monotone subsequence.

Why: call an index a peak if its term is larger than all later terms. With infinitely many peaks, the peaks form a decreasing subsequence. With finitely many, after the last peak every term has a later one that is at least as large, which gives an increasing subsequence.

> **Theorem (Bolzano-Weierstrass).** Every bounded sequence in $\mathbb{R}$ or $\mathbb{C}$ has a convergent subsequence.

For complex sequences, first choose a subsequence with convergent real parts, then a subsequence of that one with convergent imaginary parts.

## The number e
> **Theorem and definition.** The sequence $\left(1+\frac1n\right)^n$ is increasing and stays below $4$, so it converges. Its limit is Euler's number $e\approx2.718$.

Both parts use AM-GM. For "increasing", take $n$ copies of $1+\frac1n$ and one $1$. For the bound, take $n$ copies of $1+\frac1n$ and two copies of $\frac12$.

In exercises, bring the base to the form $1+\frac1m$ and adjust the exponent.

> **Example.** $\left(\frac{n+4}{n+1}\right)^{2n}=\left(1+\frac3{n+1}\right)^{2n}$. With $m=\frac{n+1}3$ the exponent is $2n=6m-2$, so the limit is $e^6$. A quick check: the base differs from $1$ by about $\frac3n$, and $\frac3n\cdot2n=6$.

## Cauchy's convergence test
> **Definition (Cauchy sequence).** For every $\varepsilon>0$ there is an $N$ such that $|a_n-a_m|<\varepsilon$ for all $m,n\ge N$.

> **Theorem (Cauchy).** A number sequence converges exactly when it is a Cauchy sequence.

One direction is the triangle inequality through the limit. For the other: a Cauchy sequence is bounded, so it has a convergent subsequence, and the late terms are close to that subsequence. The gain is that the test never mentions the limit. It is another form of the completeness of $\mathbb{R}$.

## Infinite limits
> **Definition.** $a_n\to+\infty$ if for every $P>0$ there is an $N$ with $a_n>P$ for all $n\ge N$. Similarly $a_n\to-\infty$ with $a_n<P$ for every $P<0$.

Such a sequence has a limit but is still called divergent; "convergent" always means a finite limit. Tending to $+\infty$ is stronger than being unbounded: $(-1)^nn$ is unbounded but has no limit.

Every monotone sequence has a limit: finite if it is bounded, infinite if it is not.

The limit rules stay true whenever the right side makes sense in $\overline{\mathbb{R}}$:

- $A+(+\infty)=+\infty$ for every $A>-\infty$.
- $A\cdot(+\infty)$ is $+\infty$ for $A>0$ and $-\infty$ for $A<0$.
- $\frac1{\pm\infty}=0$.
- If $b_n\to0$, then $\frac1{b_n}\to+\infty$ when the terms are positive from some index on, and $-\infty$ when they are negative. With both signs infinitely often there is no limit.

So $q^n\to+\infty$ for $q>1$.

> **Definition (indeterminate forms).** $(+\infty)-(+\infty)$, $0\cdot(\pm\infty)$, $\frac00$ and $\frac{\pm\infty}{\pm\infty}$ have no value: the result depends on the sequences.

When one of them appears, transform the formula first (factor out, divide, conjugate).

> **Example.** $n^3-5n^2=n^3\left(1-\frac5n\right)\to(+\infty)\cdot1=+\infty$.

**Proof by definition.** To show $\frac{n^2+1}{n+3}\to+\infty$, estimate downwards: for $n\ge3$ it is at least $\frac{n^2}{2n}=\frac n2$, and this is above $P$ when $n>2P$. Threshold: any $N\ge3$ with $N>2P$.

## In one minute
- Monotone and bounded means convergent, with limit $\sup$ or $\inf$.
- Recursion: candidates from the equation, then boundedness, then monotonicity.
- A bounded sequence always has a convergent subsequence.
- $\left(1+\frac1n\right)^n$ increases to $e\approx2.718$.
- Cauchy: the terms get close to each other, and that is the same as converging.
- $+\infty$ can be a limit, but the sequence still counts as divergent.
- For $\infty-\infty$, $0\cdot\infty$, $\frac00$ and $\frac\infty\infty$, transform first.
