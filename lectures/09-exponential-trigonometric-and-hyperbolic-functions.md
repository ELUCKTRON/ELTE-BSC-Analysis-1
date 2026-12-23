# 09 - Exponential, Trigonometric and Hyperbolic Functions

> Summary of lecture 09 of Analysis 1. Not official material.

## Five functions defined by power series
$$\exp x=\sum_{n=0}^\infty\frac{x^n}{n!}=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\dots$$

$$\sin x=\sum_{n=0}^\infty(-1)^n\frac{x^{2n+1}}{(2n+1)!}\qquad\cos x=\sum_{n=0}^\infty(-1)^n\frac{x^{2n}}{(2n)!}$$

$$\sinh x=\sum_{n=0}^\infty\frac{x^{2n+1}}{(2n+1)!}\qquad\cosh x=\sum_{n=0}^\infty\frac{x^{2n}}{(2n)!}$$

> **Theorem.** All five series are absolutely convergent for every $x\in\mathbb{K}$, so each radius is $+\infty$.

Why: by the ratio test. For $\exp$ the ratio is $\frac{|x|}{n+1}\to0$. For the others it is $|x|^2$ over two growing factors.

How to remember them: $\cosh$ takes the even powers of the exponential series and $\sinh$ the odd ones. $\cos$ and $\sin$ are the same with alternating signs. So $\cos$ and $\cosh$ are even functions, $\sin$ and $\sinh$ are odd.

At $0$: $\exp0=\cos0=\cosh0=1$ and $\sin0=\sinh0=0$.

For real $x$ these are the functions known from school. The proof needs later tools (limits of functions and integrals).

## How they are connected
> **Theorem (Euler).** For every $x\in\mathbb{K}$: $\exp x=\cosh x+\sinh x$ and $\exp(ix)=\cos x+i\sin x$.

Why: split the exponential series into even and odd powers. For $ix$, use $i^{2n}=(-1)^n$ and $i^{2n+1}=i(-1)^n$.

Writing the same for $-x$, then adding and subtracting, gives

$$\cosh x=\frac{e^x+e^{-x}}2,\quad\sinh x=\frac{e^x-e^{-x}}2,\quad\cos x=\frac{e^{ix}+e^{-ix}}2,\quad\sin x=\frac{e^{ix}-e^{-ix}}{2i}$$

> **Example.** $\exp(i\pi)=\cos\pi+i\sin\pi=-1$.

## Addition formulas
> **Theorem.** $\exp(x+y)=\exp x\cdot\exp y$ for all $x,y\in\mathbb{K}$.

Why: take the Cauchy product of the two series. Its $n$-th term is $\frac1{n!}\sum_k\binom nkx^ky^{n-k}=\frac{(x+y)^n}{n!}$ by the binomial theorem.

With $y=-x$ it follows that $\exp(-x)=\frac1{\exp x}$, so $\exp$ is never $0$, not even for complex numbers.

The other formulas come from writing the function with $\exp$:

| Formula | With $y=x$ |
|---|---|
| $\cos(x+y)=\cos x\cos y-\sin x\sin y$ | $\cos2x=\cos^2x-\sin^2x$ |
| $\sin(x+y)=\sin x\cos y+\cos x\sin y$ | $\sin2x=2\sin x\cos x$ |
| $\cosh(x+y)=\cosh x\cosh y+\sinh x\sinh y$ | $\cosh2x=\cosh^2x+\sinh^2x$ |
| $\sinh(x+y)=\sinh x\cosh y+\cosh x\sinh y$ | $\sinh2x=2\sinh x\cosh x$ |

With $y=-x$ the two cosine rows give $\cos^2x+\sin^2x=1$ and $\cosh^2x-\sinh^2x=1$.

> **Mistake.** Mixing up the signs. The hyperbolic version has $+$ in $\cosh(x+y)$ and $-$ in $\cosh^2x-\sinh^2x=1$; for the trigonometric functions it is exactly the other way round.

> **Example (complex argument).** For real $x,y$: $\exp(x+iy)=e^x(\cos y+i\sin y)$. Its absolute value is $e^x$, because $|\cos y+i\sin y|=1$.

## The exponential function and powers of e
> **Theorem.** $\exp1=e$, that is $\sum_{n=0}^\infty\frac1{n!}=\lim\left(1+\frac1n\right)^n$.

Why: expand the power with the binomial theorem. Its $k$-th term is $\frac1{k!}$ times factors $1-\frac jn$ that are at most $1$. So the power is at most the partial sum of $\sum\frac1{k!}$, which gives $e\le\exp1$. For the other direction keep only the terms up to a fixed $m$ and let $n\to\infty$; then let $m$ grow.

The addition formula now gives $\exp r=e^r$ for rational $r$: for example $(\exp\frac pq)^q=\exp p=e^p$. It is true for all real exponents too, so we may write $e^x$ for $\exp x$.

## e is irrational
> **Theorem (error of the series).** With $S_n=\sum_{k=0}^n\frac1{k!}$ we have $0<e-S_n<\frac1{n\cdot n!}$.

Why: the rest of the series is $\frac1{n!}$ times a sum that is smaller than the geometric series with quotient $\frac1{n+1}$, and that sums to $\frac1n$.

> **Example.** For $n=6$ the error is below $\frac1{6\cdot720}\approx0.00023$. The sum is $S_6\approx2.71806$, so $e$ is $2.718$ to three decimals.

> **Theorem.** $e$ is irrational.

Why: suppose $e=\frac pq$ and use the estimate with $n=q$, multiplied by $q!$. Then $`0<e\,q!-S_q\,q!<\frac1q\le1`$. Both products are integers, but there is no integer strictly between $0$ and $1$.

Even more is true: $e$ is transcendental, meaning it is no root of any nonzero polynomial with rational coefficients. As a result, $1,e,e^2,\dots$ are linearly independent over $\mathbb{Q}$.

## In one minute
- Know the five series; each converges for every real and complex $x$.
- Even powers: $\cos$, $\cosh$. Odd powers: $\sin$, $\sinh$. Alternating signs: $\cos$, $\sin$.
- Euler: $e^{ix}=\cos x+i\sin x$.
- $e^{x+y}=e^xe^y$ comes from the Cauchy product and the binomial theorem.
- $\cos^2x+\sin^2x=1$, but $\cosh^2x-\sinh^2x=1$.
- $e=\sum\frac1{n!}$, with an error below $\frac1{n\cdot n!}$ after the term $\frac1{n!}$.
- $e$ is irrational, and even transcendental.
