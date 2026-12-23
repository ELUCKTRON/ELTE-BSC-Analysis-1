# 06 - Numerical Series

> Summary of lecture 06 of Analysis 1. Not official material.

## What an infinite sum means
> **Definition (series, sum).** The partial sums of $\sum a_n$ are $S_n=a_1+\dots+a_n$. The series is convergent if $(S_n)$ has a finite limit, and this limit is the sum of the series. Otherwise it is divergent.

So a series question is always a sequence question about $S_n$. The first index may be any integer; changing finitely many terms changes the sum but not the convergence. Convergent series can be added term by term and multiplied by a constant.

> **Example (telescoping).** $\frac1{n(n+2)}=\frac12\left(\frac1n-\frac1{n+2}\right)$. In $S_n$ almost everything cancels: $S_n=\frac12\left(1+\frac12-\frac1{n+1}-\frac1{n+2}\right)\to\frac34$.

## Geometric series
> **Theorem.** $\sum q^n$ converges exactly when $|q|<1$. Then the sum is $\frac1{1-q}$ if it starts at $n=0$, and $\frac q{1-q}$ if it starts at $n=1$.

Why: for $q\ne1$ the partial sum is $`q\,\frac{q^n-1}{q-1}`$ (start at $1$), and $q^n\to0$ exactly for $|q|<1$. A handy form: the sum is "first term over one minus the quotient", whatever the first index is.

> **Example.** $\sum_{n=1}^\infty\frac{2^{n+1}-1}{3^n}=2\sum_{n=1}^\infty\left(\frac23\right)^n-\sum_{n=1}^\infty\left(\frac13\right)^n=2\cdot2-\frac12=\frac72$.

## Necessary condition and Cauchy criterion
> **Theorem (zero sequence test).** If $\sum a_n$ converges, then $a_n\to0$.

Why: $a_n=S_n-S_{n-1}$, and both partial sums tend to the same limit.

Use it to prove divergence: if the terms do not tend to $0$, the series diverges at once. For example $\sum\left(\frac{n}{n+1}\right)^n$ diverges, because its terms tend to $\frac1e$.

> **Mistake.** Concluding convergence from $a_n\to0$. The harmonic series $\sum\frac1n$ has terms tending to $0$, but it diverges.

The proof for the harmonic series groups the terms in blocks of length $1,2,4,8,\dots$: each block has a sum of at least $\frac12$, so $S_{2^n}\ge1+\frac n2$.

> **Theorem (Cauchy criterion).** $\sum a_n$ converges exactly when for every $\varepsilon>0$ there is an $N$ with $|a_n+a_{n+1}+\dots+a_m|<\varepsilon$ for all $m\ge n\ge N$.

In words: every late block has a tiny sum, however long it is.

## Series with nonnegative terms
Here $S_n$ is increasing, so the series converges exactly when the partial sums are bounded above. We write $\sum a_n<\infty$ or $\sum a_n=\infty$.

> **Theorem (comparison).** Let $0\le a_n\le b_n$ from some index on. If $\sum b_n<\infty$, then $\sum a_n<\infty$. If $\sum a_n=\infty$, then $\sum b_n=\infty$.

> **Theorem (p-series).** For $p>0$, $\sum\frac1{n^p}$ converges exactly when $p>1$.

This uses Cauchy's condensation principle: for a decreasing sequence $a_n\ge0$, the series $\sum a_n$ and $\sum2^ka_{2^k}$ behave the same way. With $a_n=n^{-p}$ the second one is a geometric series with quotient $2^{1-p}$, and this is below $1$ exactly for $p>1$.

**Method** for fractions of powers of $n$:

1. Compare the leading powers: the terms behave like $\frac1{n^p}$, where $p$ is the degree of the denominator minus the degree of the numerator.
2. If $p>1$, look for an upper bound $\frac c{n^p}$. If $p\le1$, look for a lower bound.
3. Make a fraction larger with a bigger numerator or a smaller denominator, and smaller the other way round.

> **Example.** $\sum\frac{n+3}{n^3+1}$ behaves like $\sum\frac1{n^2}$. Proof: $\frac{n+3}{n^3+1}\le\frac{4n}{n^3}=\frac4{n^2}$, so it converges. On the other side $\sum\frac{n}{n^2+1}\ge\sum\frac{n}{2n^2}=\frac12\sum\frac1n=\infty$.

> **Example (difference of roots).** $\frac{\sqrt{n+1}-\sqrt n}{n}=\frac1{n(\sqrt{n+1}+\sqrt n)}\le\frac1{2n^{3/2}}$, so the series converges.

> **Mistake.** Comparing in the useless direction. Being smaller than a divergent series, or larger than a convergent one, proves nothing.

## Alternating series
> **Theorem (Leibniz).** Let $a_1\ge a_2\ge\dots>0$. Then $\sum(-1)^{n-1}a_n$ converges exactly when $a_n\to0$.

Why: the partial sums with even index increase, those with odd index decrease, and the even ones stay below the odd ones. Both converge, and their distance $a_{2n+1}$ tends to $0$, so they have the same limit.

> **Example.** $1-\frac12+\frac13-\frac14+\dots$ converges, and so does $\sum\frac{(-1)^{n-1}}{n^p}$ for every $p>0$.

> **Mistake.** Forgetting to check that the terms decrease. Tending to $0$ is not enough on its own.

## In one minute
- The sum of a series is the limit of its partial sums.
- Geometric: convergent for $|q|<1$, with sum first term over $1-q$.
- Terms not tending to $0$ mean divergence; terms tending to $0$ prove nothing.
- For nonnegative terms, bounded partial sums are enough.
- $\sum\frac1{n^p}$ converges exactly for $p>1$.
- Compare with the leading powers, in the useful direction.
- Leibniz: alternating signs, decreasing size and limit $0$ give convergence.
