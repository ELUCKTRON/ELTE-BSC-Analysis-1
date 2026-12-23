# 11 - One-sided Limits and Monotone Functions

> Summary of lecture 11 of Analysis 1. Not official material.

## One-sided limits
Sometimes $x$ may come to $a$ from one side only, or the two sides behave differently.

> **Definition (one-sided limits).** The right-hand limit $\lim_{x\to a+}f(x)$ is the limit at $a$ of $f$ restricted to $x>a$. The left-hand limit $\lim_{x\to a-}f(x)$ uses only $x<a$. In each case $a$ must be an accumulation point of the domain from that side.

Other notations are $f(a+0)$ and $f(a-0)$. At $+\infty$ only the left side exists and at $-\infty$ only the right side, so nothing new appears there.

As inequalities, only the condition on $x$ changes:

| Limit | Condition on $x\in D_f$ |
|---|---|
| two-sided | $0<\lvert x-a\rvert<\delta$ |
| from the right | $a<x<a+\delta$ |
| from the left | $a-\delta<x<a$ |

Because a one-sided limit is an ordinary limit of a restricted function, the transference principle and the rules for operations stay valid.

## The basic examples
$$\lim_{x\to a+}\frac1{(x-a)^n}=+\infty,\qquad\lim_{x\to a-}\frac1{(x-a)^n}=(-1)^n\cdot(+\infty)$$

For $n=1$ from the right: given $P>0$, take $\delta=\frac1P$; then $0<x-a<\frac1P$ gives $\frac1{x-a}>P$. Higher powers follow from the product rule.

So for even $n$ both sides give $+\infty$. For odd $n$ the sides have opposite signs and there is no two-sided limit.

> **Theorem (link to the two-sided limit).** If both one-sided limits exist and equal $A$, then $\lim_{x\to a}f(x)=A$. Conversely, if the limit is $A$, then each one-sided limit that makes sense is also $A$.

Why: take the smaller of the two $\delta$ values, one from each side.

**When to split into sides:** absolute values, functions defined by cases, and fractions whose denominator is $0$ at $a$.

> **Example (absolute value).** $f(x)=\frac{x^2-9}{|x-3|}$ at $3$. For $x>3$ it is $x+3\to6$. For $x<3$ it is $-(x+3)\to-6$. The one-sided limits differ, so there is no limit at $3$.

> **Example (sign analysis).** $f(x)=\frac{x-4}{x^2-x-2}=\frac{x-4}{(x-2)(x+1)}$ at $2$. The harmless part $\frac{x-4}{x+1}$ tends to $-\frac23$. From the right $\frac1{x-2}\to+\infty$, so $f\to-\infty$; from the left $f\to+\infty$.

> **Mistake.** Writing $\frac10=\infty$. The sign must be found on each side, and it can be different.

**Proof by definition for a one-sided infinite limit.** In the last example from the right, let $2<x<3$. Then $4-x>1$ and $x+1<4$, so $-f(x)=\frac{4-x}{(x-2)(x+1)}>\frac1{4(x-2)}$. For $P<0$ this is above $|P|$ when $x-2<\frac1{4|P|}$. So $`\delta=\min\{1,\frac1{4|P|}\}`$ works.

## Monotone functions
> **Definition.** $f$ is monotonically increasing if $x_1<x_2$ always gives $f(x_1)\le f(x_2)$, and decreasing if it gives $f(x_1)\ge f(x_2)$. With $<$ or $>$ it is strictly monotone.

> **Theorem.** A monotone function has a one-sided limit at each point that can be approached from that side. If $f$ is increasing, then $`\lim_{x\to a+}f(x)=\inf\{f(x):x>a\}`$ and $`\lim_{x\to a-}f(x)=\sup\{f(x):x<a\}`$. If $f$ is decreasing, swap $\inf$ and $\sup$.

The limits may be infinite, and $a$ may be $+\infty$ or $-\infty$.

Why (increasing, from the right, finite values): let $A$ be the infimum. $A+\varepsilon$ is not a lower bound, so $f(x_0)<A+\varepsilon$ for some $x_0>a$. All $x$ between $a$ and $x_0$ then satisfy $A\le f(x)\le f(x_0)<A+\varepsilon$. Take $\delta=x_0-a$.

> **Example.** Let $f(x)=x$ for $x<1$, $f(1)=2$ and $f(x)=x+2$ for $x>1$. The function is increasing. At $1$ the left limit is $1$, the right limit is $3$, and the value $2$ lies between them. A monotone function can only jump; it cannot oscillate.

A monotone sequence is a monotone function on $\mathbb{N}$, and the only accumulation point of $\mathbb{N}$ is $+\infty$. So the theorem on monotone sequences from lecture 05 is a special case.

> **Mistake.** Concluding that a monotone function has a two-sided limit everywhere. Only the one-sided limits are guaranteed.

## In one minute
- A one-sided limit is an ordinary limit with only $x>a$ or only $x<a$.
- The two-sided limit exists exactly when the sides that make sense agree.
- $\frac1{(x-a)^n}$: both sides $+\infty$ for even $n$, opposite signs for odd $n$.
- Split into sides for absolute values, cases and zero denominators.
- Monotone functions always have one-sided limits.
- Increasing: from the right it is the infimum, from the left the supremum.
