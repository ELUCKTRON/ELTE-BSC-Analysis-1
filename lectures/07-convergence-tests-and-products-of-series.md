# 07 - Convergence Tests and Products of Series

> Summary of lecture 07 of Analysis 1. Not official material.

## Absolute and conditional convergence
> **Definition.** $\sum a_n$ is absolutely convergent if $\sum|a_n|$ converges. It is conditionally convergent if it converges but $\sum|a_n|$ does not.

> **Theorem.** Absolute convergence implies convergence.

Why: by the triangle inequality $|a_n+\dots+a_m|\le|a_n|+\dots+|a_m|$, so the Cauchy criterion passes from the absolute values to the series itself.

The converse is false. $\sum\frac{(-1)^{n-1}}{n^p}$ is absolutely convergent for $p>1$ and conditionally convergent for $0<p\le1$. If only finitely many terms are negative (or positive), the two notions are the same.

> **Theorem (rearrangement).** If $\sum a_n$ is absolutely convergent, every reordering of its terms is absolutely convergent too, with the same sum.

> **Mistake.** Reordering a series that is only conditionally convergent. The theorem does not cover it, and its sum can really change.

## Root test and ratio test
Compute one of these limits, if it exists in $[0,+\infty]$:

$$L=\lim_{n\to\infty}\sqrt[n]{|a_n|}\qquad\text{or}\qquad L=\lim_{n\to\infty}\left|\frac{a_{n+1}}{a_n}\right|$$

> **Theorem (both tests).** If $L<1$, the series is absolutely convergent. If $L>1$, it is divergent and even $|a_n|\to+\infty$. If $L=1$, the test says nothing.

Why (root test): for $L<1$ pick $q$ with $L<q<1$. From some index on $|a_n|<q^n$, and the geometric series is a convergent upper bound. For $L>1$ pick $1<q<L$; then $|a_n|>q^n$, so the terms cannot tend to $0$. In the ratio test, multiplying the inequalities for consecutive terms gives $`|a_k|<c\,q^k`$ and the same argument.

If both limits exist, they are equal. If the ratio limit exists, so does the root limit, but not the other way round: for $a_n=\frac1{2^n}$ with odd $n$ and $a_n=\frac2{2^n}$ with even $n$, the ratios jump between $1$ and $\frac14$, while the root tends to $\frac12$. So the root test is the stronger one.

| Terms contain | Try first |
|---|---|
| $n!$, or products that grow by one factor | ratio test |
| everything to the power $n$ | root test, with $\sqrt[n]n\to1$ |
| only powers of $n$ | comparison with $\frac1{n^p}$; both tests give $L=1$ |
| alternating signs and $L=1$ | Leibniz for convergence, comparison for absolute convergence |

> **Example (ratio).** $`\sum\frac{3^n\,n!}{n^n}`$: the ratio is $`\frac{3(n+1)\,n^n}{(n+1)^{n+1}}=\frac3{(1+1/n)^n}\to\frac3e>1`$, so the series diverges. With $2^n$ instead of $3^n$ the limit is $\frac2e<1$ and it converges.

> **Example (root).** $\sum\left(\frac{n+1}{3n}\right)^n$: the root is $\frac{n+1}{3n}\to\frac13$, so it is absolutely convergent.

> **Mistake.** Reading "every ratio is below $1$" as $L<1$. For $\frac1n$ every ratio is $\frac n{n+1}<1$, but the limit is $1$ and the series diverges.

## Order of attack for any series
1. Do the terms tend to $0$? If not, it diverges.
2. Is it geometric or telescoping? Then even the sum can be found.
3. Factorials or $n$-th powers: ratio or root test.
4. Fractions of powers of $n$: comparison.
5. Changing signs: test the absolute values first, then Leibniz.

## Product of series
Multiplying two series "every term by every term" gives an infinite table $a_ib_j$. The Cauchy product adds this table along its diagonals.

> **Definition (Cauchy product).** The Cauchy product of $\sum_{n\ge0}a_n$ and $\sum_{n\ge0}b_n$ is $\sum_{n\ge0}c_n$ with $c_n=\sum_{k=0}^na_kb_{n-k}$.

This is the same rule that collects equal powers when two polynomials are multiplied.

> **Theorem.** If both series are absolutely convergent with sums $A$ and $B$, their Cauchy product is absolutely convergent with sum $AB$.

Why: the partial sum of the product covers a triangle of the table, while the product of the partial sums covers the whole square. The missing part is bounded by late blocks of $\sum|a_n|$ and $\sum|b_n|$, and these tend to $0$.

> **Example.** Multiply $\sum\frac1{3^n}$ by itself. Then $c_n=\sum_{k=0}^n\frac1{3^k}\cdot\frac1{3^{n-k}}=\frac{n+1}{3^n}$, so $\sum_{n\ge0}\frac{n+1}{3^n}=\left(\frac32\right)^2=\frac94$. Subtracting $\sum\frac1{3^n}=\frac32$ gives $\sum_{n\ge0}\frac n{3^n}=\frac34$.

## In one minute
- Absolutely convergent series converge and may be reordered freely.
- Conditional convergence: the series converges, but its absolute values do not.
- Root and ratio test: $L<1$ converges absolutely, $L>1$ diverges, $L=1$ is undecided.
- Factorials call for the ratio test, $n$-th powers for the root test.
- Fractions of powers of $n$ always give $L=1$; use comparison.
- Cauchy product: $c_n=a_0b_n+a_1b_{n-1}+\dots+a_nb_0$.
- For absolutely convergent series the product has the sum $AB$.
