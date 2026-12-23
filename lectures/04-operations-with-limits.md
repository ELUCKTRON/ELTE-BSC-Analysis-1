# 04 - Operations with Limits

> Summary of lecture 04 of Analysis 1. Not official material.

## The limit rules
> **Theorem (operations).** If $a_n\to A$ and $b_n\to B$ (finite limits), then $|a_n|\to|A|$, $a_n\pm b_n\to A\pm B$, $a_nb_n\to AB$ and $ca_n\to cA$. If also $B\ne0$, then $\frac{a_n}{b_n}\to\frac AB$.

All of these come from the zero sequence facts of lecture 03. For the product write

```math
a_nb_n-AB=(a_n-A)\,b_n+A\,(b_n-B)
```

Each part is a zero sequence times a bounded one. For the reciprocal, $B\ne0$ guarantees $|b_n|>\frac{|B|}2$ from some index on, so $\frac1{b_n}$ is bounded.

> **Theorem (roots and powers).** If $a_n\ge0$ and $a_n\to A$, then $\sqrt[q]{a_n}\to\sqrt[q]A$. For positive terms and a positive limit, $a_n^r\to A^r$ for every fixed rational $r$.

> **Theorem (sandwich).** If $a_n\le b_n\le c_n$ from some index on and $(a_n)$, $(c_n)$ have the same limit $A$, then $b_n\to A$ too.

> **Mistake.** Using a rule backwards. $|a_n|$ can converge while $a_n$ does not, for example $(-1)^n$. And the rules need a fixed number of terms or factors: $\left(1+\frac1n\right)^n$ does not tend to $1$, although every factor does.

## Limits to know by heart
| Sequence | Limit | Condition |
|---|---|---|
| $\frac1n$ | $0$ | |
| $q^n$ | $0$ | $\lvert q\rvert<1$ |
| $q^n$ | $1$ | $q=1$ |
| $q^n$ | divergent | $\lvert q\rvert>1$, or $\lvert q\rvert=1$ and $q\ne1$ |
| $\sqrt[n]a$ | $1$ | $a>0$ |
| $\sqrt[n]n$ and $\sqrt[n]{n^r}$ | $1$ | $r$ rational |
| $n^kq^n$ | $0$ | $\lvert q\rvert<1$, $k\in\mathbb{N}$ |
| $\frac{x^n}{n!}$ | $0$ | any $x\in\mathbb{K}$ |

Why they hold:

- For $0<|q|<1$, Bernoulli applied to $\frac1{|q|}>1$ gives $|q|^n\le\frac{c}{n}$ with a constant $c$. For $|q|>1$ Bernoulli shows that $|q|^n\ge1+n(|q|-1)$ is unbounded.
- For $\sqrt[n]a$ with $a>1$, AM-GM on $a,1,\dots,1$ gives $1<\sqrt[n]a\le1+\frac{a-1}n$. For $a<1$ take the reciprocal.
- For $\sqrt[n]n$, AM-GM on $\sqrt n,\sqrt n,1,\dots,1$ gives $1<\sqrt[n]n\le1+\frac{2\sqrt n-2}n$.
- $`|n^kq^n|=\bigl(\sqrt[n]{n^k}\,|q|\bigr)^n`$, and the base is below some fixed $s<1$ from some index on.
- In $\frac{|x|^n}{n!}$ all factors $\frac{|x|}j$ with $j>|x|$ are below $1$, and the last one, $\frac{|x|}n$, tends to $0$.

The growth order, slowest first, is: powers of $n$, then exponentials $a^n$ with $a>1$, then $n!$.

## Three standard methods
**1. Divide by the fastest term.** For fractions of polynomials it is the highest power of $n$; for exponentials it is the one with the largest base.

> **Example.** $\frac{2\cdot5^n+n^2 3^n}{5^{n+1}-4^n}=\frac{2+n^2(3/5)^n}{5-(4/5)^n}\to\frac25$.

**2. Multiply by the conjugate** when two roots are subtracted.

> **Example.** $\sqrt{n^2+3n}-n=\frac{3n}{\sqrt{n^2+3n}+n}=\frac3{\sqrt{1+3/n}+1}\to\frac32$.

**3. Sandwich** for $n$-th roots. Find a lower and an upper bound whose $n$-th roots are easy.

> **Example.** For $\sqrt[n]{2^n+3^n}$: $3^n\le2^n+3^n\le2\cdot3^n$, so the root is between $3$ and $3\sqrt[n]2\to3$. The limit is $3$.

> **Mistake.** Writing "$`\infty-\infty=0`$". In method 2 both parts grow without bound, but the difference tends to $\frac32$.

## Complex sequences
Write $z_n=a_n+b_ni$ with real $a_n$ and $b_n$. The key estimate is that both $`|\mathrm{Re}\,z|`$ and $`|\mathrm{Im}\,z|`$ are at most $|z|$, and $`|z|\le|\mathrm{Re}\,z|+|\mathrm{Im}\,z|`$.

> **Theorem.** $(z_n)$ is bounded, or convergent, exactly when its real part and its imaginary part both are. In the convergent case $\lim z_n=\lim a_n+i\lim b_n$.

> **Example.** $z_n=\frac{2n-1}{n}+\frac{n}{n^2+1}i\to2+0i=2$.

## In one minute
- Sums, products, quotients (denominator limit not $0$), roots and fixed powers go through the limit.
- Sandwich: the same limit on both sides forces the middle.
- $q^n\to0$ exactly for $|q|<1$.
- $\sqrt[n]a\to1$ and $\sqrt[n]n\to1$.
- $n^k$ loses against $a^n$ with $a>1$, and $a^n$ loses against $n!$.
- Divide by the fastest growing term; use the conjugate for differences of roots.
- A complex sequence converges exactly when its real and imaginary parts converge.
