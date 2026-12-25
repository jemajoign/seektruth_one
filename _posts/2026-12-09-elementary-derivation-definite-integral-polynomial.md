---
title: "Elementary Derivation of the Definite Integral of a Polynomial"
author: Rev. Thomas J. Pulickal
version: v1.1 (2026-12-25)
tags:
- math
---

After the immense excitement of discovery over the last month, I decided to formalize the proof for the 'area under a curve'. 
This is a proof for the standard formula for the definite integral of any polynomial. It  doesn't assume Faulhaber's formula (as I had originally done) 
or assume derivates. It simply uses observable patterns in numbers and works its way from there. I thank God for all of this.
I know it is simple, but it is also amazing. How blessed are we to experience such wonders! All glory and praise to him from whom all good things come!

[**Download the PDF**](/media/pulickal-elementary-integral.pdf)

# The path that led here
The paper is the end of a journey that began with an intuition for the area under a curve, and each essay below closed a gap left by the one before it:

1. [Intuition and Proof for Area Under a Polynomial]({% post_url 2026-03-13-definite-integral-polynomial %}): the original proof, which assumed Faulhaber's formula.
2. [Deriving the Binomial Theorem by Accident]({% post_url 2026-10-28-deriving-binomial-theorem %}): where the binomial expansion came from.
3. [Deriving the Sum of Squares using Binomial Expansion]({% post_url 2026-11-01-deriving-sum-of-squares %}): the first use of the nested-expansion method.
4. [Deriving the Leading Term of the Sum of Powers]({% post_url 2026-11-06-deriving-leading-term-of-sum-of-powers %}): the last gap, which removed the need for Faulhaber's formula.

One thing to note. I left out proofs for the binomial expansion and for one of Pascal's identities from the paper so that it did not get too long. Those two proofs are listed below. 
Together with these proofs, the paper builds up the idea of definite integration all the way up from basic/intuitive ideas of mathematics.

## Pascal's Identity

If $$\binom{p}{m} = \frac{p!}{m!(p-m)!}$$, where $$p$$ is a natural number and $$m$$ is a nonnegative integer such that $$m \le p-1$$, then

$$
\begin{align*}
\binom{p}{m}+\binom{p}{m+1}
&= \frac{p!}{m!(p-m)!} + \frac{p!}{(m+1)!(p-(m+1))!} \\
&= \frac{m+1}{m+1} \cdot \frac{p!}{m!(p-m)!} + \frac{p-m}{p-m} \cdot \frac{p!}{(m+1)!(p-m-1)!} \\
&= \frac{(m+1)p! + (p-m)p!}{(m+1)!(p-m)!}
= \frac{(p+1)p!}{(m+1)!(p-m)!} \\
&= \frac{(p+1)!}{(m+1)!((p+1)-(m+1))!}
= \binom{p+1}{m+1}
\end{align*}
$$

## Binomial Expansion

Let $$P(p)$$ be the claim that $$(a+b)^p = \sum_{i=0}^{p} \binom{p}{i} a^{p-i} b^i$$, where $$a, b$$ are real numbers.

1. **Base case:** $$P(1)$$ is true, since $$(a+b) = a + b$$.
2. **Assumption:** Assume $$P(p-1)$$ is true for $$p>1$$, i.e. $$(a+b)^{p-1} = \sum_{i=0}^{p-1} \binom{p-1}{i} a^{p-1-i} b^i$$.
3. **Induction:**

$$
\begin{align*}
(a+b)^{p} &= (a+b)\sum_{i=0}^{p-1} \binom{p-1}{i} a^{p-1-i} b^i \\
&= \sum_{i=0}^{p-1} \binom{p-1}{i} a^{p-i} b^i + \sum_{i=0}^{p-1} \binom{p-1}{i} a^{p-1-i} b^{i+1}
\end{align*}
$$

Re-index $$i \to i+1$$ in the first summation, separating its first term. Separate the last term of the second summation.

$$
\begin{align*}
(a+b)^{p}
&= a^p + \sum_{i=0}^{p-2} \binom{p-1}{i+1} a^{p-1-i} b^{i+1} + \sum_{i=0}^{p-2} \binom{p-1}{i} a^{p-1-i} b^{i+1} + b^p \\
&= a^p + \sum_{i=0}^{p-2} \left[\binom{p-1}{i+1} + \binom{p-1}{i}\right] a^{p-1-i} b^{i+1} + b^p \\
&= \binom{p}{0}a^p + \sum_{i=0}^{p-2} \binom{p}{i+1} a^{p-1-i} b^{i+1} + \binom{p}{p}b^p \quad \text{(Pascal's identity)} \\
&= \binom{p}{0}a^p + \sum_{i=1}^{p-1} \binom{p}{i} a^{p-i} b^i + \binom{p}{p}b^p \quad \text{(re-index } i \to i-1\text{)} \\
&= \sum_{i=0}^{p} \binom{p}{i} a^{p-i} b^i
\end{align*}
$$

