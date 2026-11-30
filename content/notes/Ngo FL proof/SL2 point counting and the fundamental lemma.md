---
title: SL2 point counting and the fundamental lemma
description: "A blackboard talk on the signed lattice count for SL₂ and Ngô’s passage from Hitchin point counts to the local Lie algebra fundamental lemma."
tags:
  - fundamental-lemma
  - affine-springer-fibers
  - seminar-notes
stage: 🌱 seedling
date: 2026-11-30
---

# $SL_2$ point counting and the fundamental lemma

*Blackboard talk prepared on 30 November 2026. The starting point is the twisted square in Example 3.3 of [[Geometric stabilization]]. The chapter and proposition numbers below refer to Ngô’s [arXiv version](https://arxiv.org/abs/0801.0446v3).*

For a simple zero, the two $SL_2(F)$-orbits in one stable class contribute $q+1$ and $1$. Why does endoscopy ask for their difference? And how can knowing $(q+1)-1=q$ help prove an identity for an arbitrary singular fiber? **At a simple zero we can count both orbits. On a curve we can arrange for every zero but one to be simple, then solve for the remaining local count.** The support theorem connects these two steps.

For a 50-minute talk, use 15 minutes for the lattice count in §§1–2, 15 for the quotient and node in §§3–4, and 20 for the global argument in §§5–6. The $m=1$ calculation suffices on the board. The other shells in Figure 1 give the answer at any depth if time permits.

## 1. Two rational orbits in one stable class

Let $k=\mathbb F_q$ with $q$ odd, $\mathcal O=k[[\pi]]$, and $F=k((\pi))$. Choose a nonsquare $u\in k^\times$, write $\omega^2=u$, and put $E=F(\omega)$. The unramified elliptic endoscopic group of $G=SL_2$ is the norm-one torus $H=\ker(N_{E/F}:E^\times\to F^\times)$, viewed here on $F$-points. Its Lie algebra is the trace-zero line $F\omega$. Take

$$
a_H=\pi^m\omega,\qquad a=a_H^2=u\pi^{2m},\qquad m\geq 0.
$$

Multiplication by $a_H$ on $E$, in the ordered basis $(1,a_H)$, has matrix

$$
\gamma_0=\epsilon(a)=\begin{pmatrix}0&a\\1&0\end{pmatrix}.
$$

It has characteristic polynomial $t^2-a$. Every matrix with this polynomial gives the same $F[t]$-module $E$, so they are all $GL_2(F)$-conjugate. Two changes of basis give the same $SL_2(F)$-orbit precisely when their determinants differ by the determinant of a centralizing change of basis. The centralizer in $GL_2$ acts by $x\in E^\times$ and has determinant $N_{E/F}(x)$. Thus the rational orbits in the stable class are indexed by

$$
F^\times/N_{E/F}E^\times\;\xrightarrow[\sim]{\,v_F\bmod 2\,}\;\mathbb Z/2.
$$

Indeed, the norm is surjective on units for an unramified quadratic extension and $N(\pi)=\pi^2$. Write $\gamma_1=h^{-1}\gamma_0h$ with $h=\operatorname{diag}(1,\pi)$. In [[Endoscopy]] the character selects a Fourier coefficient of the orbital integrals. Here the nontrivial character is $\kappa(i)=(-1)^i$, and the Kostant section fixes which term has the plus sign:

$$
\mathbf O^\kappa_a=\mathbf O_{\gamma_0}-\mathbf O_{\gamma_1}.
$$

Write $1_{\mathfrak g}$ and $1_{\mathfrak h}$ for the characteristic functions of the integral Lie algebras. Normalize $SL_2(\mathcal O)$ and the compact torus $H(F)=H(\mathcal O)$ to have volume one, transporting the same torus measure to both centralizers. The stable torus integral is $1$: conjugation on $\mathfrak h$ is trivial, $a_H$ is integral, and the quotient of $H(F)$ by itself has mass one. The discriminant on the $G$ side has valuation $v_F(4a)=2m$, and on the torus side it has valuation zero. Thus Ngô 1.10.3 and 1.11.1 predict

$$
r=\tfrac12(2m-0)=m,\qquad
\mathbf O_{\gamma_0}(1_{\mathfrak g})-\mathbf O_{\gamma_1}(1_{\mathfrak g})
=q^m\,\mathbf{SO}_{a_H}(1_{\mathfrak h})=q^m. \tag{1.1}
$$

## 2. Count the lattices

For $K=SL_2(\mathcal O)$, the integrand at $gK$ is $1$ precisely when $\gamma_i g\mathcal O^2\subseteq g\mathcal O^2$. The centralizer $H(F)$ is compact of volume one, so integrating this left $H(F)$-invariant function on $H(F)\backslash SL_2(F)$ gives its integral on $SL_2(F)$. Each admissible right $K$-coset has volume one. **In this example an ordinary orbital integral is literally a number of lattices.**

Use $E$ as the common ambient space. The Kostant basis identifies the reference lattice with

$$
B_m=\mathcal O[a_H]=\mathcal O+\pi^m\mathcal O_E,\qquad
\operatorname{length}_{\mathcal O}(\mathcal O_E/B_m)=m.
$$

For $\gamma_0$ the lattices have determinant ideal $\bigwedge^2 B_m$. For $\gamma_1$, multiplication by $h$ takes them to $\gamma_0$-stable lattices with determinant ideal $\pi\bigwedge^2 B_m$. Scaling a lattice by $\pi$ changes its determinant valuation by two. Thus each $F^\times$-homothety class of stable lattices contributes exactly once to one of the two integrals.

Normalize the representative $L$ by $L\subseteq\mathcal O_E$ and $L\nsubseteq\pi\mathcal O_E$. It contains a unit, so $\mathcal O_E L=\mathcal O_E$. Its elementary divisors in $\mathcal O_E$ are $(0,j)$, where $j=\operatorname{length}(\mathcal O_E/L)$. Now

$$
\begin{aligned}
a_H L\subseteq L
&\iff B_m L\subseteq L\\
&\iff \pi^m\mathcal O_E\subseteq L\\
&\iff j\leq m .
\end{aligned}
$$

The middle equivalence uses $B_m L=L+\pi^m\mathcal O_E L$. The last one uses $\mathcal O_E/L\simeq\mathcal O/\pi^j$. The determinant of $L$ relative to $B_m$ has valuation $j-m$. Hence the shell $j$ contributes with sign $(-1)^{j-m}$.

![[../../attachments/sl2-point-counting-fig1-lattice-tree.svg]]

*Figure 1. Homothety classes within distance two of $[\mathcal O_E]$ in the lattice tree, drawn for $q=3$.*

The center has $j=0$. Its neighbors correspond to the lines in $\mathcal O_E/\pi\mathcal O_E\simeq k^2$. There are $q+1$ of them. At $m=1$ these neighbors have the Kostant parity, and the center has the other parity. This gives the first nontrivial computation:

$$
\mathbf O_{\gamma_0}=q+1,\qquad
\mathbf O_{\gamma_1}=1,\qquad
\mathbf O^\kappa_a=(q+1)-1=q.
$$

**Arbitrary depth.** In the lattice tree, each vertex past the center has one edge back and $q$ edges forward. Thus the shell sizes are $S_0=1$ and $S_j=(q+1)q^{j-1}$ for $j\geq1$. If $C_m$ is the signed count, all existing signs change when $m$ increases by one, and the new shell has positive sign. Hence

$$
C_0=1,\qquad C_m=S_m-C_{m-1}
       =(q+1)q^{m-1}-q^{m-1}=q^m
$$

by induction. This proves (1.1) at every depth for this elliptic torus. The arbitrary-depth tree count is a direct calculation for the talk. Ngô needs only the single-root, depth-one calculation to start his global proof.

**What $GL_n$ counts.** For a separable characteristic polynomial $P$, put $B=\mathcal O[t]/(P)$ and $E_P=F[t]/(P)$. Ngô 3.6.1 identifies the fiber with full $B$-lattices in $E_P$; the centralizer is $E_P^\times$. For the same quadratic polynomial as above, $E^\times=\pi^{\mathbb Z}\mathcal O_E^\times$. The first factor removes homotheties and the compact unit group has volume one. Summing its orbit sizes therefore counts every normalized lattice once. At $m=1$ the $GL_2$ integral is $1+(q+1)=q+2$. Fixing a determinant separates these same vertices into the two $SL_2$ counts, and $\kappa$ takes their difference.

## 3. How a point count becomes an orbital integral

The compact centralizer simplified §2. For general $G$ the stabilizer volumes matter. Let $a$ be integral and generically regular semisimple, $T=J_{a,F}$ its generic centralizer, $K=G(\mathcal O)$ of volume one, and $\mathcal M_a$ its affine Springer fiber. Choose a smooth integral model $J'\to J_a$ with connected fibers and the same generic torus. Put $K_T=J'(\mathcal O)$ and $\mathcal P'=\mathcal P(J')$. An object $x=(z,p)$ of $[\mathcal M_a/\mathcal P'](k)$ satisfies $p\sigma(z)=z$ for Frobenius $\sigma$. Its descent class records which rational orbit it belongs to. The weighted count is

$$
L_G^\kappa(a;J')=
\sum_{[x]}\frac{\kappa(\operatorname{cl}x)}{|\operatorname{Aut}(x)|}.
$$

To evaluate it, fix a class $\xi\in\ker[H^1(F,T)\to H^1(F,G)]$ and its representative $\gamma_\xi$. By the descent description in Ngô 8.2.4–8.2.6, the objects in this class up to isomorphism are the integral double cosets $T(F)gK$, meaning $\operatorname{Ad}(g^{-1})\gamma_\xi\in\mathfrak g(\mathcal O)$. Identify the centralizer of $\gamma_\xi$ with $T$. Its stabilizer on $gK$ is $T_g=T(F)\cap gKg^{-1}$. In the quotient by $\mathcal P'$ the automorphism group is $T_g/K_T$. Consequently

$$
\frac1{|\operatorname{Aut}(x)|}
=\frac{\operatorname{vol}(K_T,dt)}{\operatorname{vol}(T_g,dt)},\qquad
\operatorname{vol}_{dg/dt}\bigl(T(F)\backslash T(F)gK\bigr)
=\frac1{\operatorname{vol}(T_g,dt)} .
$$

Sum first over integral double cosets and then over $\xi$, multiplying by $\kappa(\xi)$. This gives Ngô 8.2.5:

$$
L_G^\kappa(a;J')
=\operatorname{vol}(K_T,dt)\,\mathbf O^\kappa_a(1_{\mathfrak g},dt). \tag{3.1}
$$

For matching $a_H$, Ngô 1.9.2 and 2.5.1 give the same generic torus and a map $J'\to J_a\to J_{H,a_H}$. Using this **same** $J'$ and $dt$ on the $H$ side gives $L_H^1=\operatorname{vol}(K_T,dt)\,\mathbf{SO}_{a_H}(1_{\mathfrak h},dt)$. This common factor is what will cancel at the very end.
