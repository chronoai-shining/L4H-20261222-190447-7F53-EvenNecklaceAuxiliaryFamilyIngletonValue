# Ingleton value of the auxiliary family for the even necklace distributions

## Original statement

Let $k\ge 2$ and $n=2k$, and let $p_0,\dots,p_{k-1}\ge 0$ with $\sum_{j<k}p_j=\frac{1}{2n}$. Put $\delta_{2i}=i$ and $\delta_{2i+1}=-(i+1)$. For every residue $a$ modulo $n$ and every $j<k$, let $(a,b,c,d)$ take the value $(a,\,a,\,a+\delta_j,\,a-\delta_j)$ and the value $(a,\,a+1,\,a-\delta_j,\,a+1+\delta_j)$, computed modulo $n$, with probability $p_j$ each. Then $(a,b)$ has the $n$-necklace distribution, and with $x_j=2np_j$ for $j<k$, $x_k=0$ and $J(x)=-x\log x$, the Ingleton value is $\square(abcd)=-3\sum_{i<k}J(x_i)+2\sum_{i<k}J(x_i+x_{i+1})+J(x_0+x_0)-J(2)$.

## Source or original work

Laszlo Csirmaz and Elod P. Csirmaz, arXiv 2612.04559 version 2, Section 8, opening paragraph, page 25, proved in Sections 8.1 and 8.2, pages 26 to 27.

## Definitions and assumptions

All four coordinates are residues modulo $n$. The Ingleton expression (2) is $\square(abcd)=-I(a,b)+I(a,b\mid c)+I(a,b\mid d)+I(c,d)$ with $I(a,b)=H(a)+H(b)-H(ab)$ and $I(a,b\mid c)=H(ac)+H(bc)-H(abc)-H(c)$, where Shannon entropies use natural logarithms and $J(0)=0$. The $n$-necklace distribution gives probability $\frac{1}{2n}$ to each pair with $b\equiv a$ or $b\equiv a+1\pmod n$ and probability $0$ to the other pairs.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 8, The Ingleton score of the necklace distribution, introduction before Section 8.1

https://arxiv.org/pdf/2612.04559v2

Paper 6b2a2e67c055d8e48efa9c48 / 3 / s8intro

SHA-256: 536f79cf4a62d4d96463ae48757beb94d6ef9ef156bd05e6f74aa122e0f3ccc0

Page 25, Section 8, opening paragraph, second sentence, upper bounds on the Ingleton score of the even necklace distributions from the family of Sections 8.1 and 8.2

This section describes the pattern found and the resulting upper bounds on the Ingleton score of these distributions.
