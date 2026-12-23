# 02 - Inequalities, Functions and Polynomials

> Summary of lecture 02 of Analysis 1. Not official material.

## Triangle inequalities
> **Theorem.** For all real or complex $x,y$: $|x+y|\le|x|+|y|$ and $|x-y|\ge\bigl||x|-|y|\bigr|$.

Why: for real numbers add $-|x|\le x\le|x|$ and $-|y|\le y\le|y|$. For the second one, use the first on $x=(x-y)+y$, then swap the roles of $x$ and $y$. For complex numbers, squaring reduces the claim to $0\le(bc-ad)^2$.

The first inequality works for any finite number of terms. From here on, $\mathbb{K}$ means "either $\mathbb{R}$ or $\mathbb{C}$".

## Bernoulli's inequality
> **Theorem (Bernoulli).** If $n\in\mathbb{N}$ and $h>-1$, then $(1+h)^n\ge1+nh$.

Why (induction): multiply the statement for $n$ by $1+h>0$. The right side becomes $1+(n+1)h+nh^2$, and dropping $nh^2\ge0$ only makes it smaller.

For $h>0$ it is also what is left of the binomial theorem after keeping two terms. Keeping the term with $h^k$ instead gives a stronger version: $(1+h)^n>\binom nk h^k$ for $n>k$, so a power with base above $1$ beats a polynomial of degree $k$ in $n$.

> **Example.** How large must $n$ be so that $1.01^n>2$ for sure? Bernoulli gives $1.01^n\ge1+0.01n$, so any $n>100$ is enough. (The true limit is $70$; the inequality is rough but quick.)

## Arithmetic and geometric mean
For nonnegative numbers $x_1,\dots,x_n$ let

$$A_n=\frac{x_1+\dots+x_n}{n},\qquad G_n=\sqrt[n]{x_1\cdots x_n}$$

Both lie between the smallest and the largest of the numbers.

> **Theorem (AM-GM).** For positive numbers $G_n\le A_n$, with equality only when all the numbers are equal.

For $n=2$ the claim is $(\sqrt{x_1}-\sqrt{x_2})^2\ge0$. The general case goes by induction: take the largest number as the new one and compare with the first two terms of a binomial expansion.

> **Example.** A rectangle has perimeter $20$, so its sides satisfy $x+y=10$. Then $\sqrt{xy}\le5$ and the area is at most $25$, reached only by the square $x=y=5$.

The usual trick is to pad the product with ones. For $n$ factors $a,1,\dots,1$ it gives $\sqrt[n]a\le1+\frac{a-1}n$, which is used in lecture 04.

## Functions
A function $f\in A\to B$ may be defined on a part of $A$ only; that part is the domain $D_f$, and the set of its values is the range $R_f$. The notation $f:A\to B$ means that $D_f=A$. If no domain is given, take the largest set on which the formula makes sense.

> **Definition (injective, inverse).** $f$ is one-to-one if different inputs always give different outputs. Then $f^{-1}$ exists, with $D_{f^{-1}}=R_f$, and $f^{-1}(y)$ is the only $x$ with $f(x)=y$.

> **Definition (composition).** $(f\circ g)(x)=f(g(x))$, defined for those $x\in D_g$ for which $g(x)\in D_f$.

> **Example (inverse).** Let $f(x)=\frac{2x+1}{x-3}$, $x\ne3$. Solve $y(x-3)=2x+1$: $x(y-2)=3y+1$. There is exactly one solution for each $y\ne2$ and none for $y=2$. So $f$ is one-to-one, $`R_f=\mathbb{R}\setminus\{2\}`$ and $f^{-1}(y)=\frac{3y+1}{y-2}$.

> **Example (domain matters).** $x^2-4x$ is not one-to-one on $\mathbb{R}$, since $0$ and $4$ both give $0$. On $[2,+\infty)$ it is: from $y=(x-2)^2-4$ we get $f^{-1}(y)=2+\sqrt{y+4}$ for $y\ge-4$.

> **Mistake.** Giving only the formula of an inverse or of a composition. The domain is part of the answer.

## Polynomials and Horner's scheme
A nonzero polynomial $P(x)=a_nx^n+\dots+a_1x+a_0$ with $a_n\ne0$ has degree $n$. The zero polynomial has no degree.

Horner's scheme divides $P$ by $x-\alpha$ and computes $P(\alpha)$ at the same time:

```math
b_n=a_n,\qquad b_j=\alpha\,b_{j+1}+a_j\quad(j=n-1,\dots,0)
```

The numbers $b_n,\dots,b_1$ are the coefficients of the quotient, and $b_0=P(\alpha)$ is the remainder.

> **Example.** Divide $2x^3-3x^2-8x+12$ by $x-2$. The coefficients are $2,-3,-8,12$ and $\alpha=2$. The second row is $2$, then $2\cdot2-3=1$, then $2\cdot1-8=-6$, then $2\cdot(-6)+12=0$. So the polynomial equals $(x-2)(2x^2+x-6)$, and $2$ is a root.

> **Mistake.** Leaving out missing powers. For $x^3-1$ the first row is $1,0,0,-1$.

> **Theorem (root factor).** $\alpha$ is a root of $P\ne0$ exactly when $P(x)=(x-\alpha)S(x)$ for some polynomial $S$.

Repeat the division as long as the remainder is $0$. The number of times it works is the multiplicity of the root. In the example, $2$ is no root of $2x^2+x-6$, because its value there is $4$; the multiplicity is $1$.

## In one minute
- $|x+y|\le|x|+|y|$, and $|x-y|\ge||x|-|y||$, in $\mathbb{R}$ and in $\mathbb{C}$.
- Bernoulli: $(1+h)^n\ge1+nh$ for $h>-1$.
- The geometric mean is at most the arithmetic mean; they are equal only if all the numbers are equal.
- An inverse exists only for one-to-one functions, and its domain is the range of $f$.
- For $f\circ g$ keep only the $x$ with $g(x)\in D_f$.
- Horner: copy the first coefficient, then multiply by $\alpha$ and add the next one; the last number is $P(\alpha)$.
- $P(\alpha)=0$ means that $x-\alpha$ can be factored out.
