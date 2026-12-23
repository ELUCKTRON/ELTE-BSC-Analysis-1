# 12 - Limits of Rational Functions

> Summary of lecture 12 of Analysis 1. Not official material.

A rational function is a quotient $\frac{P(x)}{Q(x)}$ of two nonzero polynomials. Let $P$ have degree $n$ and leading coefficient $a_n$, and let $Q$ have degree $m$ and leading coefficient $b_m$. Every limit of such a function can be found with one of two methods.

## At infinity: compare the degrees
Factor $x^m$, the highest power of the denominator, out of both polynomials and simplify. The denominator then tends to $b_m$, and the degrees decide the rest.

| Degrees | $x\to+\infty$ | $x\to-\infty$ |
|---|---|---|
| $n<m$ | $0$ | $0$ |
| $n=m$ | $\frac{a_n}{b_m}$ | $\frac{a_n}{b_m}$ |
| $n>m$ | $\frac{a_n}{b_m}\cdot(+\infty)$ | $\frac{a_n}{b_m}\cdot(-1)^{n-m}\cdot(+\infty)$ |

In short: only the leading terms count, so look at $\frac{a_n}{b_m}x^{n-m}$.

> **Example.** $\frac{3x^2-x}{5x^2+7}\to\frac35$ at both infinities, and $\frac{x+1}{x^2-4}\to0$. For $\frac{2x^4+1}{1-x^3}$ the leading part is $-2x$: the limit is $-\infty$ at $+\infty$ and $+\infty$ at $-\infty$.

> **Mistake.** Forgetting the sign $(-1)^{n-m}$ at $-\infty$, or using this table at a finite place. The leading terms say nothing about $x\to2$.

## At a finite place: factor out the root
Start by putting in $a$.

**Easy case.** If $Q(a)\ne0$, the limit is simply $\frac{P(a)}{Q(a)}$.

**Root case.** If $Q(a)=0$, then $x-a$ divides $Q$:

1. Factor $(x-a)^m$ out of $Q$ as often as possible, so that $Q(x)=(x-a)^mQ_1(x)$ with $Q_1(a)\ne0$. Horner's scheme does it quickly.
2. Factor $(x-a)^n$ out of $P$, but at most $m$ times: $P(x)=(x-a)^nP_1(x)$.
3. Simplify and compare $n$ with $m$.

Note that here $n$ and $m$ count root factors; they are not the degrees.

> **Case (equal).** If $n=m$, everything cancels, and the limit is $\frac{P_1(a)}{Q_1(a)}$.

> **Case (root left over).** If $n<m$, then $P_1(a)\ne0$ and $\frac{P(x)}{Q(x)}=\frac1{(x-a)^{m-n}}\cdot\frac{P_1(x)}{Q_1(x)}$. From the right the limit is $\frac{P_1(a)}{Q_1(a)}\cdot(+\infty)$, from the left it is $\frac{P_1(a)}{Q_1(a)}\cdot(-1)^{m-n}\cdot(+\infty)$.

So in the second case the limit exists when $m-n$ is even. When $m-n$ is odd, only the one-sided limits exist.

> **Example (cancels).** $\lim_{x\to3}\frac{x^2-2x-3}{x^2-9}$: both are $0$ at $3$. The fraction is $\frac{(x-3)(x+1)}{(x-3)(x+3)}=\frac{x+1}{x+3}\to\frac46=\frac23$.

> **Example (Horner twice).** $\lim_{x\to1}\frac{x^2+x-2}{x^3-3x+2}$. Horner with $\alpha=1$ on $1,0,-3,2$ gives $1,1,-2,0$, and once more $1,2,0$. So the denominator is $(x-1)^2(x+2)$ and the numerator is $(x-1)(x+2)$. The fraction equals $\frac1{x-1}$, which tends to $+\infty$ from the right and $-\infty$ from the left. There is no two-sided limit.

> **Example (even power).** $\frac{x-5}{(x-2)^2}\to-3\cdot(+\infty)=-\infty$ as $x\to2$.

> **Mistake.** Stopping at $\frac00$ and answering "does not exist", or answering $1$. The form $\frac00$ only means that there is still a common factor to cancel.

## Differences of roots
Fractions with square or cube roots are not rational functions, but the same idea works: create the factor $x-a$ and cancel it. Use $u-v=\frac{u^2-v^2}{u+v}$ for square roots, and $u-v=\frac{u^3-v^3}{u^2+uv+v^2}$ for cube roots.

> **Example (conjugate).** $\frac{\sqrt{x+7}-3}{x-2}=\frac{x+7-9}{(x-2)(\sqrt{x+7}+3)}=\frac1{\sqrt{x+7}+3}\to\frac16$ as $x\to2$.

> **Example (substitution).** For $\lim_{x\to1}\frac{\sqrt[3]x-1}{\sqrt x-1}$ put $x=t^6$ with $t\to1$: $\frac{t^2-1}{t^3-1}=\frac{t+1}{t^2+t+1}\to\frac23$.

## In one minute
- At infinity compare the degrees; only the leading terms matter.
- Equal degrees give the quotient of the leading coefficients; a larger denominator gives $0$.
- At $-\infty$ mind the sign $(-1)^{n-m}$.
- At a finite place put in $a$ first; if $Q(a)\ne0$, you are done.
- For $\frac00$ cancel the factor $x-a$, as often as it appears.
- If $x-a$ stays in the denominator, the result is infinite: even power, one limit; odd power, two different sides.
- With roots, multiply by the conjugate or substitute a power.
