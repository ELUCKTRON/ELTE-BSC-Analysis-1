# 10 - Limits of Functions

> Summary of lecture 10 of Analysis 1. Not official material.

## Where a limit makes sense
For a limit at $a$ we need points of the domain as close to $a$ as we like, but different from $a$.

> **Definition (accumulation point).** $a\in\overline{\mathbb{R}}$ is an accumulation point of $H$ if every neighbourhood of $a$ contains a point of $H$ other than $a$. The set of these points is $H'$. A point of $H$ that is not in $H'$ is isolated.

The neighbourhoods of $+\infty$ are the half-lines $(\frac1r,+\infty)$, and those of $-\infty$ are $(-\infty,-\frac1r)$.

> **Example.** For $`H=(0,1)\cup\{5\}`$ the accumulation points are all of $[0,1]$. The point $0$ is one of them although it is not in $H$; the point $5$ is isolated.

## The definition
> **Definition (limit).** Let $a\in D_f'$. Then $\lim_{x\to a}f(x)=A$ if for every $\varepsilon>0$ there is a $\delta>0$ such that $f(x)\in B(A,\varepsilon)$ for every $x\in D_f$ in $B(a,\delta)$ with $x\ne a$.

$A$ is unique. Both $a$ and $A$ may be finite, $+\infty$ or $-\infty$, which gives nine cases. Build each case from two halves:

| $x\to$ | which $x$ | $f(x)\to$ | what must hold |
|---|---|---|---|
| $a$ finite | there is $\delta>0$: $0<\lvert x-a\rvert<\delta$ | $A$ finite | for each $\varepsilon>0$: $\lvert f(x)-A\rvert<\varepsilon$ |
| $+\infty$ | there is $R>0$: $x>R$ | $+\infty$ | for each $P>0$: $f(x)>P$ |
| $-\infty$ | there is $R<0$: $x<R$ | $-\infty$ | for each $P<0$: $f(x)<P$ |

> **Mistake.** Thinking that $f(a)$ matters. The condition $x\ne a$ excludes it: the function may be undefined at $a$, or have a completely different value there.

## Proof by definition
**Finite limit at a finite place:**

1. Simplify $|f(x)-A|$ and take out the factor $|x-a|$.
2. Restrict $x$ first, for example to $|x-a|<1$, and bound the other factor by a constant $c$.
3. Choose $`\delta=\min\{1,\frac\varepsilon c\}`$.

> **Example.** Show $\lim_{x\to2}\frac{x^2-4}{x^2-2x}=2$. For $x\ne2$ the fraction is $\frac{x+2}x$, and $\left|\frac{x+2}x-2\right|=\frac{|x-2|}{|x|}$. If $|x-2|<1$, then $x>1$, so this is below $|x-2|$. Hence $`\delta=\min\{1,\varepsilon\}`$ works.

**Infinite limit:** bound the harmless factors from below, and leave the one that blows up.

> **Example.** Show $\lim_{x\to1}\frac{x+1}{(x-1)^2}=+\infty$. If $|x-1|<1$, then $x+1>1$ and the fraction is above $\frac1{(x-1)^2}$. This is above $P$ when $|x-1|<\frac1{\sqrt P}$. So $`\delta=\min\{1,\frac1{\sqrt P}\}`$ works.

## Transference principle
> **Theorem (transference).** $\lim_{x\to a}f(x)=A$ exactly when $f(x_n)\to A$ for every sequence $(x_n)$ in $`D_f\setminus\{a\}`$ with $x_n\to a$.

It moves every question about functions to sequences. One direction puts the definitions together. For the other, if $A$ were not the limit, then for each $\delta=\frac1n$ there would be a bad point $x_n$; these points tend to $a$, but their values stay away from $A$.

> **Example (no limit).** $\sin\frac1x$ has no limit at $0$. For $x_n=\frac1{2n\pi}$ the values are $0$, and for $y_n=\frac1{2n\pi+\pi/2}$ they are $1$. Both sequences tend to $0$.

> **Mistake.** Checking one sequence and claiming the limit exists. One sequence can only disprove it; existence needs all of them.

## Operations
> **Theorem.** The limit of $f+g$, $f-g$, $fg$, $\frac fg$ and $cf$ at $a$ is the same operation on the limits, whenever the right side is defined in $\overline{\mathbb{R}}$ and $a$ is an accumulation point of the new domain.

The proof is one line with the transference principle and the rules for sequences. The indeterminate forms are the same as before: $\infty-\infty$, $0\cdot\infty$, $\frac00$, $\frac\infty\infty$.

From $\lim_{x\to a}c=c$ and $\lim_{x\to a}x=a$ we get, for $n\in\mathbb{N}$:

- $\lim_{x\to a}x^n=a^n$.
- $x^n\to+\infty$ as $x\to+\infty$. As $x\to-\infty$ the limit is $(-1)^n\cdot(+\infty)$, so the parity of $n$ decides.
- $\frac1{x^n}\to0$ at both infinities.

**Polynomials.** At a finite place $\lim_{x\to a}P(x)=P(a)$. At infinity factor out the highest power; only the leading term $a_nx^n$ counts.

> **Example.** $-2x^3+100x^2\to(-2)\cdot(-1)^3\cdot(+\infty)=+\infty$ as $x\to-\infty$.

## In one minute
- A limit at $a$ needs $a\in D_f'$, but not $a\in D_f$, and $f(a)$ plays no role.
- Definition: every neighbourhood of $A$ gets a neighbourhood of $a$ that is mapped into it.
- Proofs: take out $|x-a|$, bound the rest near $a$, choose $\delta$ as a minimum.
- Transference: function limits are sequence limits along every allowed sequence.
- Two sequences with different results prove that there is no limit.
- The rules for operations are the same as for sequences.
- Polynomials: put in $a$ at finite places, look at the leading term at infinity.
