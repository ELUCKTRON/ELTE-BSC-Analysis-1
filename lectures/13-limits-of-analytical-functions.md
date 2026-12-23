# 13 - Limits of Analytical Functions

> Summary of lecture 13 of Analysis 1. Not official material.

## The main theorem
The definition of a finite limit at a finite place works for functions $\mathbb{K}\to\mathbb{K}$ too, with the disks $B(a,\delta)$ in the complex case. So real and complex functions can be handled together.

> **Theorem.** Let $f(x)=\sum_{n\ge0}a_n(x-x_0)^n$ with radius of convergence $R>0$. Then $\lim_{x\to a}f(x)=f(a)$ for every $a\in B(x_0,R)$.

In words: inside the disk of convergence the limit is found by putting in $a$.

Why: choose $r$ with $|a-x_0|<r<R$. By the inequality from lecture 08 there is an $M>0$ with $|f(x)-f(a)|\le M|x-a|$ on $B(x_0,r)$. For a given $\varepsilon$ take $`\delta=\min\{\frac\varepsilon M,\ r-|a-x_0|\}`$. The second part keeps $x$ inside the smaller disk, the first makes the difference less than $\varepsilon$.

So $\exp$, $\sin$, $\cos$, $\sinh$ and $\cosh$ have the limit $f(a)$ at every $a$. For example $e^x\to1$, $\sin x\to0$ and $\cos x\to1$ as $x\to0$.

## Three basic limits of type 0/0
$$\lim_{x\to0}\frac{\sin x}x=1,\qquad\lim_{x\to0}\frac{1-\cos x}{x^2}=\frac12,\qquad\lim_{x\to0}\frac{e^x-1}x=1$$

All three are proved in the same way:

1. Write the numerator as a power series.
2. Divide each term by the power of $x$ in the denominator.
3. The result is a new power series $g$ that converges everywhere. It equals the fraction for $x\ne0$, and the value at $0$ does not influence the limit.
4. By the theorem, the limit is $g(0)$, the constant term.

> **Example (sine).** $\frac{\sin x}x=1-\frac{x^2}{3!}+\frac{x^4}{5!}-\dots$ for $x\ne0$, and the constant term is $1$.

> **Example (a new one).** $\frac{e^x-1-x}{x^2}=\frac1{2!}+\frac x{3!}+\frac{x^2}{4!}+\dots\to\frac12$ as $x\to0$.

> **Mistake.** Replacing $\sin x$ by $x$ inside a sum. In $\frac{\sin x-x}{x^3}$ this would give $0$, but the series gives $-\frac1{3!}+\frac{x^2}{5!}-\dots\to-\frac16$.

## Using them in exercises
The basic limits also hold with another expression $u$ in place of $x$, as long as $u\to0$ and $u\ne0$ near the point. The same $u$ must stand in both places.

**Method:**

1. Put in $a$. If the result is not indeterminate, stop.
2. If $x$ does not tend to $0$, substitute $t=x-a$.
3. Divide the numerator and the denominator by the same power of $x$.
4. Correct the constants so that the basic limits appear.

> **Example (constants).** $\frac{\sin5x}{\sin2x}=\frac{\sin5x}{5x}\cdot\frac{2x}{\sin2x}\cdot\frac52\to\frac52$.

> **Example (square).** $\frac{1-\cos4x}{3x^2}=\frac{1-\cos4x}{(4x)^2}\cdot\frac{16}3\to\frac12\cdot\frac{16}3=\frac83$.

> **Example (sum).** $\frac{e^{2x}-1+\sin x}{x}=2\cdot\frac{e^{2x}-1}{2x}+\frac{\sin x}x\to2+1=3$.

> **Example (shift).** $\lim_{x\to\pi}\frac{\sin x}{x-\pi}$: with $t=x-\pi$ we have $\sin(t+\pi)=-\sin t$, so the limit is $-1$.

> **Example (power of cosine).** For $\frac{1-\cos^2x}{x^2}$ factor the numerator as $(1-\cos x)(1+\cos x)$. The limit is $\frac12\cdot2=1$.

> **Mistake.** Using $\frac{\sin x}x\to1$ at the wrong place. As $x\to\pi$ the fraction tends to $\frac0\pi=0$, and as $x\to+\infty$ it also tends to $0$, because $|\sin x|\le1$. The value $1$ belongs to $x\to0$ only.

> **Mistake.** Dividing $1-\cos x$ by $x$ only and expecting $\frac12$. We have $\frac{1-\cos x}x=x\cdot\frac{1-\cos x}{x^2}\to0$. The $\frac12$ needs the square.

## In one minute
- Inside the disk of convergence, an analytical function has the limit $f(a)$ at $a$.
- The reason is $|f(x)-f(a)|\le M|x-a|$ on a smaller disk.
- $\frac{\sin x}x\to1$, $\frac{1-\cos x}{x^2}\to\frac12$ and $\frac{e^x-1}x\to1$ as $x\to0$.
- Proof pattern: expand, divide, read the constant term.
- Match the argument and the denominator, and correct with constants.
- If $x\to a\ne0$, substitute $t=x-a$ first.
- When leading terms cancel in a sum, use more terms of the series.
