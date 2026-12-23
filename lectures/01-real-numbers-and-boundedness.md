# 01 - Real Numbers and Boundedness

> Summary of lecture 01 of Analysis 1. Not official material.

## The axioms of the real numbers
Everything in the course is built on a short list of properties that we accept without proof. All other rules of arithmetic follow from them.

| Group | What it says |
|---|---|
| Addition | commutative, associative, there is a $0$, every $x$ has an opposite $-x$ |
| Multiplication | commutative, associative, there is a $1\ne 0$, every $x\ne 0$ has a reciprocal $x^{-1}$ |
| Distributive law | $x(y+z)=xy+xz$ |
| Ordering | total order; adding any $z$, or multiplying by $z\ge 0$, keeps $\le$ |
| Completeness (Dedekind) | two nonempty sets, one fully to the left of the other, have a separator |

> **Axiom (completeness).** If $A,B\subset\mathbb{R}$ are nonempty and $a\le b$ for all $a\in A$, $b\in B$, then some $s\in\mathbb{R}$ satisfies $a\le s\le b$ for all $a\in A$, $b\in B$.

The rational numbers satisfy every group except the last one. The sets $`\{r\in\mathbb{Q}: r>0,\ r^2<2\}`$ and $`\{r\in\mathbb{Q}: r>0,\ r^2>2\}`$ have only $\sqrt2$ between them, and $\sqrt2$ is not rational. So completeness is exactly what separates $\mathbb{R}$ from $\mathbb{Q}$.

Two identities that return in many proofs:

$$a^n-b^n=(a-b)\sum_{i=0}^{n-1}a^{n-1-i}b^i,\qquad (a+b)^n=\sum_{k=0}^{n}\binom nk a^{n-k}b^k$$

The absolute value $|x|$ is the distance of $x$ from $0$, and $|x-y|$ is the distance between $x$ and $y$. The extended line $`\overline{\mathbb{R}}=\mathbb{R}\cup\{-\infty,+\infty\}`$ adds two ideal elements, smaller and larger than every real number.

## Bounded sets, minimum and maximum
> **Definition (bounds).** $K$ is an upper bound of a nonempty set $H$ if $x\le K$ for all $x\in H$; $L$ is a lower bound if $x\ge L$ for all $x\in H$. The set is bounded if it has both.

An equivalent test: $H$ is bounded exactly when one number $M>0$ satisfies $|x|\le M$ for every $x\in H$.

A maximum is an upper bound that belongs to the set, and a minimum is a lower bound that belongs to the set. They do not always exist: the interval $(0,1)$ has neither.

## Supremum and infimum
> **Theorem (supremum).** Every nonempty set $H\subset\mathbb{R}$ that is bounded above has a least upper bound. It is written $\sup H$.

Why: let $B$ be the set of all upper bounds. $H$ lies to the left of $B$, so completeness gives a separator $s$. It is an upper bound (it is right of $H$) and no upper bound is smaller (it is left of $B$).

The mirror statement gives the greatest lower bound $\inf H$ of a set bounded below. For unbounded sets we write $\sup H=+\infty$ or $\inf H=-\infty$.

**How to prove that a number is the supremum.** Show two things for $\alpha$:

1. $x\le\alpha$ for every $x\in H$.
2. For every $\varepsilon>0$ some $x\in H$ satisfies $x>\alpha-\varepsilon$.

For the infimum, turn the inequalities around and use $\alpha+\varepsilon$.

> **Example.** Let $`H=\{\frac{3n+1}{n+2}: n\in\mathbb{N}\}`$. Rewrite the fraction as $3-\frac{5}{n+2}$. It grows with $n$, so the minimum is the first element, $\frac43$. Always $3-\frac5{n+2}<3$, and $3-\frac5{n+2}>3-\varepsilon$ as soon as $n>\frac5\varepsilon-2$. So $\sup H=3$, and there is no maximum because $3\notin H$.

> **Mistake.** Calling the supremum the maximum. The maximum exists only when $\sup H\in H$, and then the two are equal.

Intervals can be recognised without endpoints: a nonempty set is an interval exactly when, together with any two of its points, it contains everything between them.

## Roots, powers and logarithms
All of these are defined with the supremum:

- The root $\sqrt[n]{a}$ for $a\ge0$ is the only $x\ge0$ with $x^n=a$; it equals $`\sup\{t\ge0: t^n\le a\}`$. Odd roots also exist for negative numbers.
- For $a>0$ and a rational exponent, $a^{p/q}=\sqrt[q]{a^p}$.
- For $a>1$ and real $x$, $`a^x=\sup\{a^r: r\in\mathbb{Q},\ r<x\}`$. For $0<a<1$ use the infimum.
- The logarithm $\log_a b$ is the only $x$ with $a^x=b$ (for $a>0$, $a\ne1$, $b>0$).

The usual school identities stay valid.

## Archimedean ordering
> **Theorem.** The set $\mathbb{N}$ is not bounded above.

Why: otherwise $\alpha=\sup\mathbb{N}$ would exist. Then $\alpha-1$ is not an upper bound, so some $n_0>\alpha-1$. But then $n_0+1>\alpha$ is also a natural number, a contradiction.

Three consequences are used all the time:

- For $x,y>0$ there is an $n$ with $nx>y$, however small $x$ is.
- For every $\varepsilon>0$ there is an $n$ with $\frac1n<\varepsilon$.
- Every open interval $(a,b)$ contains a rational number: choose $q$ with $\frac1q<b-a$; the steps $\frac pq$ are then too short to jump over the interval.

## In one minute
- $\mathbb{R}$ is a complete ordered field; $\mathbb{Q}$ is an ordered field but not complete.
- Bounded above and nonempty means that $\sup H$ exists; bounded below means that $\inf H$ exists.
- Proof of a supremum: it is an upper bound, and $\alpha-\varepsilon$ is not one.
- A maximum exists exactly when $\sup H\in H$.
- For fractions, split off the constant first, then read the supremum and the infimum.
- $\mathbb{N}$ is unbounded, so $\frac1n$ gets below every positive number.
- There is a rational number in every open interval.
