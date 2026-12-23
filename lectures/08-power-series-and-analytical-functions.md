# 08 - Power Series and Analytical Functions

> Summary of lecture 08 of Analysis 1. Not official material.

## Function series
A function series $\sum f_n$ has functions as terms. For each fixed $x$ it becomes an ordinary series of numbers $\sum f_n(x)$, which may converge for some $x$ and diverge for others.

> **Definition (convergence set, sum function).** The convergence set $S$ is the set of all $x$ for which $\sum f_n(x)$ converges. On it, $f(x)=\sum f_n(x)$ is the sum function.

> **Example.** $\sum_{n\ge0}x^n$ is a geometric series for each $x$. It converges exactly for $|x|<1$, with sum function $\frac1{1-x}$.

> **Mistake.** Using the closed formula outside the convergence set. $\frac1{1-x}$ makes sense at $x=2$, but $1+2+4+\dots$ has no sum.

## Power series and the radius of convergence
> **Definition (power series).** A series $\sum_{n\ge0}a_n(x-x_0)^n$. The numbers $a_n$ are the coefficients and $x_0$ is the centre.

At $x=x_0$ it always converges, and its sum there is $a_0$. For other $x$ use the root test:

$$\sqrt[n]{|a_n(x-x_0)^n|}=|x-x_0|\sqrt[n]{|a_n|}\to|x-x_0|\cdot L$$

> **Theorem (radius of convergence).** Let $L$ be the limit of $\sqrt[n]{|a_n|}$ or of $\left|\frac{a_{n+1}}{a_n}\right|$, and $R=\frac1L$ with $\frac10=+\infty$ and $\frac1{+\infty}=0$. The series is absolutely convergent for $|x-x_0|<R$ and divergent for $|x-x_0|>R$.

So the convergence set is an interval around the centre in $\mathbb{R}$, and a disk in $\mathbb{C}$. There are three cases:

- $R=+\infty$: converges everywhere, for example $\sum\frac{x^n}{n!}$.
- $R=0$: converges only at the centre, for example $`\sum n!\,x^n`$.
- $0<R<+\infty$: the points with $|x-x_0|=R$ need a separate check.

At the border anything can happen. All three of these have $R=1$:

| Series | At $x=1$ | At $x=-1$ |
|---|---|---|
| $\sum x^n$ | divergent | divergent |
| $\sum\frac{x^n}n$ | divergent | conditionally convergent |
| $\sum\frac{x^n}{n^2}$ | absolutely convergent | absolutely convergent |

**Method:**

1. Read off $a_n$ and $x_0$. Write $(x+3)^n$ as $(x-(-3))^n$.
2. Compute $L$ and $R=\frac1L$.
3. Put the two border points into the series and test the two number series.

> **Example.** $\sum_{n\ge1}\frac{(x-1)^n}{n\cdot2^n}$: $\sqrt[n]{|a_n|}=\frac1{2\sqrt[n]n}\to\frac12$, so $R=2$ and the centre is $1$. At $x=3$ it is $\sum\frac1n$, divergent. At $x=-1$ it is $\sum\frac{(-1)^n}n$, convergent. The convergence set is $[-1,3)$.

> **Mistake.** Taking $L$ as the radius. The radius is the reciprocal. Another frequent slip is a wrong sign of the centre.

## Analytical functions
> **Definition (analytical function).** The sum function of a power series with $R>0$, defined on $B(x_0,R)$.

Constants and polynomials are analytical everywhere, since their power series simply stop. $\frac1{1-x}$ is analytical on $B(0,1)$.

**Expanding a fraction** around $x_0$. Bring it to the form $\frac{c}{1-q}$, where $q$ is a constant times $(x-x_0)$, then use the geometric series. It is valid for $|q|<1$.

> **Example (centre 0).** $\frac1{4-x}=\frac14\cdot\frac1{1-x/4}=\sum_{n\ge0}\frac{x^n}{4^{n+1}}$, valid for $|x|<4$.

> **Example (centre 1).** $\frac1{4-x}=\frac1{3-(x-1)}=\sum_{n\ge0}\frac{(x-1)^n}{3^{n+1}}$, valid for $|x-1|<3$.

In both cases the radius is the distance from the centre to the point $4$, where the fraction breaks down. If $x$ also stands in the numerator, first split off a constant, such as $\frac{x}{4-x}=\frac4{4-x}-1$.

## An important inequality
> **Theorem.** Let $f$ be analytical with radius $R$ and let $0<r<R$. Then there is an $M$ such that $|f(x)-f(y)|\le M|x-y|$ for all $x,y\in B(x_0,r)$.

In words: on a slightly smaller disk the function cannot change faster than a fixed rate. Two ideas prove it:

- $h^n-k^n=(h-k)(h^{n-1}+\dots+k^{n-1})$ takes the factor $x-y$ out of each term, and the second bracket is at most $`n\,r^{n-1}`$.
- $`\sum n\,a_n(x-x_0)^n`$ has the same radius as the original series, because $\sqrt[n]n\to1$. So $M=\sum_{n\ge1}n|a_n|r^{n-1}$ is finite.

This will give the limits of analytical functions in lecture 13.

## In one minute
- A function series is one number series for each $x$.
- A power series converges inside a radius $R$ and diverges outside it.
- $R=\frac1L$, with $L$ from the root or the ratio of the coefficients.
- Always test the two border points separately.
- An analytical function is the sum of a power series with positive radius.
- Expand fractions with the geometric series, after writing them as $\frac c{1-q}$.
- On smaller disks, $|f(x)-f(y)|\le M|x-y|$.
