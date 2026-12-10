---
title: "Elementary Derivation of the Definite Integral of a Polynomial"
author: Rev. Thomas J. Pulickal
tags:
- math
---

After a series of essays here on seek(truth), I have gathered the pieces into a single, self-contained paper. It derives the definite integral of a polynomial from first principles, without derivatives and without assuming Faulhaber's formula, using only observable patterns in the binomial expansion. It is aimed at students who would like to see the formula emerge in a logical manner from basic ideas.

[**Download the PDF**](/media/pulickal-elementary-integral.pdf)

# The path that led here
The paper is the end of a journey that began with an intuition for the area under a curve, and each essay below closed a gap left by the one before it:

1. [Intuition and Proof for Area Under a Polynomial]({% post_url 2026-03-13-definite-integral-polynomial %}): the original proof, which assumed Faulhaber's formula.
2. [Deriving the Binomial Theorem by Accident]({% post_url 2026-10-28-deriving-binomial-theorem %}): where the binomial expansion came from.
3. [Deriving the Sum of Squares using Binomial Expansion]({% post_url 2026-11-01-deriving-sum-of-squares %}): the first use of the nested-expansion method.
4. [Deriving the Leading Term of the Sum of Powers]({% post_url 2026-11-06-deriving-leading-term-of-sum-of-powers %}): the last gap, which removed the need for Faulhaber's formula.

# What the paper does
Three short lemmas carry the argument: Pascal's rule, the binomial theorem, and the fact that the leading term of $1^p + 2^p + \cdots + n^p$ is $\frac{n^{p+1}}{p+1}$. From these, the limit of the Riemann sum of $c\,x^p$ over $[a,b]$ follows directly:

$$
\lim_{n \to \infty} \sum_{\lambda=1}^{n} f\left(\frac{\lambda(b-a)}{n}+a\right)\cdot \left(\frac{b-a}{n}\right) = \left[ \frac{c\,x^{p+1}}{p+1} \right]_a^b
$$

and any polynomial follows by adding up its terms.

*Thank you, Lord, for the joy of discovery.*
