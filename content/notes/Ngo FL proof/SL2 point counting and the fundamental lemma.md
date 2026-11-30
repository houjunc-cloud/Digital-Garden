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

Let $k=\mathbb F_q$ with $q$ odd, $\mathcal O=k[[\pi]]$, and $F=k((\pi))$. Choose a nonsquare $u\in k^\times$, write $\omega^2=u$, and put $E=F(\omega)$. The nontrivial elliptic unramified datum for $G=SL_2$ has endoscopic group $H=\operatorname{Res}^{1}_{E/F}\mathbb G_m$. Thus $H(F)=\ker(N_{E/F}:E^\times\to F^\times)$ and $\mathfrak h(F)=F\omega$, the trace-zero line. Take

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

Indeed, the norm is surjective on units by the finite-field norm and Hensel lifting, and $N(\pi)=\pi^2$. Write $\gamma_1=h^{-1}\gamma_0h$ with $h=\operatorname{diag}(1,\pi)$. In [[Endoscopy]] the character selects a Fourier coefficient of the orbital integrals. Here the nontrivial character is $\kappa(i)=(-1)^i$, with the Kostant class as the origin. Thus

$$
\mathbf O^\kappa_a=\mathbf O_{\gamma_0}-\mathbf O_{\gamma_1}.
$$

Write $1_{\mathfrak g}$ and $1_{\mathfrak h}$ for the characteristic functions of the integral Lie algebras. Normalize $SL_2(\mathcal O)$ and the compact torus $H(F)=H(\mathcal O)$ to have volume one, transporting the same torus measure to both centralizers. The stable torus integral is $1$. Conjugation on $\mathfrak h$ is trivial, $a_H$ is integral, and the quotient of $H(F)$ by itself has mass one. The discriminant on the $G$ side has valuation $v_F(4a)=2m$, and on the torus side it has valuation zero. Thus Ngô 1.10.3 and 1.11.1 predict

$$
r=\tfrac12(2m-0)=m,\qquad
\mathbf O_{\gamma_0}(1_{\mathfrak g})-\mathbf O_{\gamma_1}(1_{\mathfrak g})
=q^m\,\mathbf{SO}_{a_H}(1_{\mathfrak h})=q^m. \tag{1.1}
$$

## 2. Count the lattices

Put $K=SL_2(\mathcal O)$ and $T_i=G_{\gamma_i}\simeq H$. By definition,

$$
\mathbf O_{\gamma_i}(1_{\mathfrak g})
=\int_{T_i(F)\backslash SL_2(F)}
  1_{\mathfrak g}(g^{-1}\gamma_i g)\,\frac{dg}{dt}.
$$

The integrand at $gK$ is $1$ precisely when $\gamma_i g\mathcal O^2\subseteq g\mathcal O^2$. Since $T_i(F)$ is compact of volume one, integrating this left-invariant function along the $T_i(F)$-fibers gives the same value upstairs on $SL_2(F)$. Each admissible right $K$-coset has volume one. **In this example an ordinary orbital integral is literally a number of lattices.**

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

**Arbitrary depth.** In the lattice tree, each vertex past the center has one edge back and $q$ edges forward. Thus the shell sizes are $|S_0|=1$ and $|S_j|=(q+1)q^{j-1}$ for $j\geq1$. If $C_m$ is the signed count, all existing signs change when $m$ increases by one, and the new shell has positive sign. Hence

$$
C_0=1,\qquad C_m=|S_m|-C_{m-1}
       =(q+1)q^{m-1}-q^{m-1}=q^m
$$

by induction. This proves (1.1) at every depth for this elliptic torus. The arbitrary-depth tree count is a direct calculation for the talk. Ngô needs only the single-root, depth-one calculation to start his global proof.

**What $GL_n$ counts.** For a monic, generically separable $P\in\mathcal O[t]$ of degree $n$, put $B=\mathcal O[t]/(P)$ and $E_P=F[t]/(P)$. Ngô 3.6.1 identifies the fiber with full $B$-lattices in $E_P$. The centralizer is $E_P^\times$. For the same quadratic polynomial as above, $E^\times=\pi^{\mathbb Z}\mathcal O_E^\times$. The first factor removes homotheties. With $\mathcal O_E^\times$ and $GL_2(\mathcal O)$ of volume one, summing the unit-group orbit sizes counts every normalized lattice once. At $m=1$ the $GL_2$ integral is $1+(q+1)=q+2$. Fixing a determinant separates these same vertices into the two $SL_2$ counts, and $\kappa$ takes their difference.

The split $GL_2$ node $P=t(t-\pi)$ from Example 8.2 of [[Affine Springer fibers and their symmetries]] gives a different check. Its two lattice orbits are represented by $\mathcal O^2$ and $B=\{(x,y)\in\mathcal O^2:x\equiv y\bmod\pi\}$. Their stabilizers are $(\mathcal O^\times)^2$ and $B^\times$. The ratio of the two residues gives $(\mathcal O^\times)^2/B^\times\simeq k^\times$, so the two orbit weights sum to $1+(q-1)=q$.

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

Sum first over integral double cosets and then over $\xi$, multiplying by $\kappa(\xi)$. This gives Ngô 8.2.5 in the form

$$
L_G^\kappa(a;J')
=\operatorname{vol}(K_T,dt)\,\mathbf O^\kappa_a(1_{\mathfrak g},dt). \tag{3.1}
$$

For matching $a_H$, Ngô 1.9.2 and 2.5.1 give the same generic torus and a map $J'\to J_a\to J_{H,a_H}$. Using this **same** $J'$ and $dt$ on the $H$ side gives $L_H^1=\operatorname{vol}(K_T,dt)\,\mathbf{SO}_{a_H}(1_{\mathfrak h},dt)$. This common factor is what will cancel at the very end.

## 4. The node in Ngô’s proof

Return to $m=1$. Over $\bar k$ the two eigenvalues are $\lambda,-\lambda$ with $v(\lambda)=1$. On an upper unipotent chart the affine Springer condition reads

$$
\begin{pmatrix}1&-z\\0&1\end{pmatrix}
\begin{pmatrix}\lambda&0\\0&-\lambda\end{pmatrix}
\begin{pmatrix}1&z\\0&1\end{pmatrix}
=\begin{pmatrix}\lambda&2\lambda z\\0&-\lambda\end{pmatrix},
\qquad z\in\pi^{-1}\breve{\mathcal O}/\breve{\mathcal O}\simeq\bar k .
$$

Here $\breve{\mathcal O}=\bar k[[\pi]]$. For each cocharacter the nonzero chart parameters form a $\mathbb G_m$-orbit. Adding $0$ and $\infty$ gives a projective line meeting its neighbors at the two endpoints (Ngô 8.3.6–8.3.7).

![[../../attachments/affine-springer-fig4-node-chains.svg]]

*Figure 2. The split geometric node from [[Affine Springer fibers and their symmetries]]. For $SL_2$ follow one row of constant determinant.*

After quotienting by the local Picard group $\mathcal P(J_a)$ there are two geometric strata. The open orbit has trivial stabilizer and contains the rational Kostant point, so it contributes $1$. All nodes form the other orbit, with stabilizer a one-dimensional residue torus $A$. A translation takes the Frobenius image of any node back to it, giving a descent object. Its twists are classified by $H^1(k,A)=0$ by Lang’s theorem. Thus the entire node stratum contributes its descent sign divided by $|A(k)|$.

In the split case $A=\mathbb G_m$, and the node has trivial descent class. In the nonsplit case Frobenius preserves the unique irreducible $\mathbb P^1$ containing the Kostant point and exchanges its endpoints. Label those endpoints $0,1$ and label the remaining nodes consecutively by $\mathbb Z$. Frobenius acts by $i\mapsto1-i$, so the displacement $1-2i$ is always odd. This is the nontrivial class in $H^1(k,\mathbb Z_{-})=\mathbb Z/2$, where Frobenius acts by $-1$ on the translation lattice. It supplies the minus sign. The two counts in Ngô 8.1.15 and 8.3.8 are therefore

$$
\begin{aligned}
\text{split:}\quad &1+\frac1{q-1}=\frac q{q-1},\\
\text{nonsplit:}\quad &1-\frac1{q+1}=\frac q{q+1}.
\end{aligned} \tag{4.1}
$$

How does $q/(q+1)$ recover the $q$ of §2? Normalize the maximal compact of the generic torus to volume one. At a simple zero, $J_a$ consists of norm-one units $x+y\lambda$ satisfying $x^2-\lambda^2y^2=1$. Its special fiber has $x=\pm1$. Selecting $x\equiv1\bmod\pi$ gives $J_a^0(\mathcal O)$, the kernel of reduction from the integral norm-one torus to its residue torus. Its index is $q-1$ in the split case and $q+1$ in the nonsplit case. For the natural quotient, Ngô 8.2.7 gives the same mass as (3.1) with $J'=J_a^0$. Dividing (4.1) by this subgroup’s volume gives $q$ in both cases.

This is where $SL_2$ enters the general proof. Let $\mathfrak D_H$ be the $H$-discriminant and $\mathfrak R_H^G$ the relative divisor defined by $\nu^*\mathfrak D_G=\mathfrak D_H+2\mathfrak R_H^G$. A section transverse to their union encounters only three possibilities for the discriminant orders and the relative order $(d_H,d_G,r)$, namely

$$
(0,0,0),\qquad (1,1,0),\qquad (0,2,1).
$$

The first two have zero-dimensional local fibers and the same neutral centralizer model, so their two masses agree and are nonzero. In the third, exactly one pair of opposite roots has valuation one. The $H$-fiber is regular, and the $G$-quotient reduces to the chain above, with $\kappa(\alpha^\vee)\ne1$. Thus at every transverse place $w$, for the same model $J'$ on both sides, Ngô 8.5.7 gives

$$
L_{G,w}^{\kappa}=q_w^{r_w}L_{H,w}^{1},\qquad L_{H,w}^{1}>0,
\qquad q_w=|k_w|,\quad r_w=\operatorname{ord}_w(a_H^*\mathfrak R_H^G). \tag{4.2}
$$

## 5. From simple zeros to a global trace identity

Take a smooth projective curve $X/k$ and a geometrically connected étale double cover, split at the marking $\infty$. Write $\mathcal L$ for its sign line, with $\mathcal L^{\otimes2}\simeq\mathcal O_X$. For the associated norm-one torus, an endoscopic parameter is a section $b\in H^0(X,D\otimes\mathcal L)$ and its $SL_2$ parameter is $a=b^2$. At $b\ne0$ the cover is the normalization of the spectral curve, so $a$ has anisotropic monodromy. A zero of $b$ of order $m_w$ gives the local depth $m_w$ of §1. Since $\deg\mathcal L=0$,

$$
R:=\sum_w[k_w:k]\,m_w=\deg D,\qquad
\prod_w q_w^{m_w}=q^{R}. \tag{5.1}
$$

Fix a marked parameter over $k$. Take a common smooth connected-fiber model $J'\to J_a\to J_{H,b}$ as in Ngô 8.4.1, small enough that its global Picard group $\mathcal P'$ is represented by an algebraic group. Write $B=\#(\mathcal P')^0(k)$. Over the regular semisimple open the bundle is determined up to Picard twisting. The product formula of [[The Hitchin fibration]] identifies the quotient groupoid with the product of the local quotient groupoids at the exceptional places (Ngô 8.4.2). A tuple has the product of the automorphism orders, and its global descent class is the sum of its local classes. Its character weight is therefore the product of the local weights. Taking the weighted sums and applying the equivariant trace formula (8.1.6, 8.4.3–8.4.4) gives

$$
\begin{aligned}
T_{G,\kappa}(a)&:=\sum_i(-1)^i
  \operatorname{Tr}(\sigma,H^i(\mathcal M_{\bar a})_\kappa)
  = B\prod_w L_{G,w}^{\kappa},\\
T_{H,1}(b)&:=\sum_i(-1)^i
  \operatorname{Tr}(\sigma,H^i(\mathcal M_{H,\bar b})_1)
  = B\prod_w L_{H,w}^{1}.
\end{aligned} \tag{5.2}
$$

Here $\sigma$ is geometric Frobenius and cohomology has $\overline{\mathbb Q}_\ell$ coefficients, $\ell\nmid q$. The factor $B$ restores the neutral Picard group after taking the quotient. Both lines use the same $B$. Factors outside the chosen finite exceptional set are $1$.

On the dense open where $b$ has simple zeros, substitute (4.2) in the first line of (5.2). Equation (5.1) then gives the global calculation

$$
T_{G,\kappa}(a)
= B\prod_w (q_w^{m_w} L_{H,w}^{1})
= q^{\deg D}\, T_{H,1}(b). \tag{5.3}
$$

**Why does this tell us anything at a multiple zero?** Equality on a dense open alone loses any cohomology supported on its complement. Ngô’s support theorem 7.6.6 rules out such extra simple constituents on the good part of the marked endoscopic base. On a smaller dense open the perverse constituents are pure local systems up to shift. Equation (5.3) holds over every finite extension. After applying $[-2R](-R)$ to the $H$ complex, purity separates the degrees in the traces of all Frobenius powers. Chebotarev identifies the semisimplified local systems. Their intermediate extensions are then determined on the good locus (Ngô §8.5). In particular (5.3) holds there too. The even shift preserves the alternating sign, and $(-R)$ multiplies the trace by $q^R$.

For the torus $H$, $\delta_H=0$ everywhere, so this already covers our marked anisotropic endoscopic base. In higher rank the good locus can be smaller. The argument below needs stabilization only there.

## 6. Leave one place unknown

Fix a local endoscopic parameter $b_v$ at a rational place $v$, with $m=\operatorname{ord}_v(b_v)$. To see what the trace identity proves, set aside the arbitrary-depth calculation in §2. We now use only the transverse calculation (4.2) at the *other* places.

**Prescribe the local fiber.** Globalize the quadratic datum so the cover has the prescribed fiber at $v$ and is split at $\infty$ (Ngô 8.6.3). Choose $N>m$ and $D$ of sufficiently large degree with a square root. After trivializing at $v$, evaluation $H^0(X,D\otimes\mathcal L)\to (D\otimes\mathcal L)|_{Nv}$ is onto by $H^1(X,D\otimes\mathcal L(-Nv))=0$. The sections with the same $N$-jet as $b_v$ form an affine space. Having only simple zeros away from $v$ and being nonzero at $\infty$ cuts out a nonempty open for $D$ large (8.6.4–8.6.6). Thus we get such a marked section $b'$ over $k_n=\mathbb F_{q^n}$ for **every sufficiently large** $n$.

One can check jet approximation by hand here. In a local trivialization $b'_v=u_0 b_v$ with $u_0\equiv1\bmod\pi$. Since $q$ is odd, $u_0=c^2$ for a unit $c$. Put $a_v=b_v^2$. Then

$$
\epsilon(u_0^2a_v)=
\operatorname{Ad}\!\begin{pmatrix}c&0\\0&c^{-1}\end{pmatrix}
\bigl(u_0\,\epsilon(a_v)\bigr).
$$

Multiplication by a unit preserves lattice stability, and the displayed conjugation is integral with determinant one. It identifies the target fiber, its centralizer action and its Kostant class after base change to $k_n$. The torus side is unchanged by unit scaling as well. For general $G$, Ngô 3.5.1 and 8.6.2 give the corresponding approximation for some $N$. The jet slice meets the anisotropic open once its codimension $N\operatorname{rk}G$ is smaller than $\deg D$, the lower bound for the codimension of the complement (6.5.1). Transverse auxiliary places have $\delta_{H,w}=0$. Taking $\deg D$ large enough that the prescribed $\delta_{H,v}$ lies below the bad-locus threshold puts the resulting section in the good locus (5.4.2, 7.6.4, 8.6.6).

**Divide out the auxiliary places.** Use $J'_v=J_{a_v}^0$ under the above identification. Apply (5.2) and (5.3) to $b'$ over $k_n$ and cancel the common positive Picard factor. In the product below $w$ ranges over places of $X_{k_n}$, $v$ stays rational, and $r_v=m$. Since $(q^n)^R=\prod_w q_w^{r_w}$, we obtain

$$
L_{G,v}^{\kappa}(k_n)\prod_{w\ne v}L_{G,w}^{\kappa}
= (q^n)^m L_{H,v}^{1}(k_n)
   \prod_{w\ne v}q_w^{r_w}L_{H,w}^{1}.
$$

Every auxiliary factor on the left equals the corresponding factor on the right by (4.2), and each is nonzero. Dividing gives $L_{G,v}^{\kappa}(k_n)=q^{nm}L_{H,v}^{1}(k_n)$ for the **fixed original local data**, in every sufficiently large degree $n$ (8.6.7–8.6.8). For instance, a double zero at $v$ leaves simple zeros of total degree $R-2$ elsewhere. Their powers account for $(q^n)^{R-2}$, leaving $(q^n)^2$ at $v$.

**Recover degree one.** The section $b'$ can vary with $n$. The local fiber in the last equality is fixed, so its Frobenius is fixed too. Multiply both sides by the common $\#\mathcal P_v(J'_v)^0(k_n)$. By 8.1.13, the two sides are alternating traces on finite-dimensional cohomology of local lattice quotients. Absorb $q^{nm}$ by a Tate twist $(-m)$. The difference is a finite sum $\sum_j c_j\alpha_j^n$ with distinct nonzero Frobenius eigenvalues $\alpha_j$. If it vanishes for $n=N_0,\ldots,N_0+s-1$, where $s$ is the number of eigenvalues, the Vandermonde matrix $(\alpha_j^i)_{0\le i<s}$ forces $c_j\alpha_j^{N_0}=0$ for every $j$. Hence it also vanishes at $n=1$ (8.1.14). Canceling the common neutral factor gives

$$
L_{G,v}^{\kappa}(k)=q^m L_{H,v}^{1}(k).
$$

Finally substitute (3.1) on both sides. The same positive volume $\operatorname{vol}(J'_v(\mathcal O_v),dt)$ cancels. At a place with residue field $k_v$, writing $r_v=\operatorname{ord}_v(a_H^*\mathfrak R_H^G)$, this is precisely the Lie algebra fundamental lemma:

$$
\boxed{\ \mathbf O_{a}^{\kappa}(1_{\mathfrak g},dt)
= |k_v|^{r_v}\,\mathbf{SO}_{a_H}(1_{\mathfrak h},dt).\ } \tag{6.1}
$$

The power is on the stable $H$ side. Some intermediate displays in arXiv 8.6.7–8.6.8 interchange the $G$ and $H$ labels. Equation (4.2) and the final display of 8.6.8 fix the direction.

## 7. Outlook

For the nontrivial unramified $SL_2$ datum, the direct lattice proof and the global proof now give the same $q^m$. The global proof still works when the singular target fiber has no explicit lattice classification. In Ngô’s equal-characteristic setting with $\operatorname{char}(k)\nmid |W|$, §8.6 applies the argument to the general endoscopic datum, with the Levi reductions in 8.6.1. Once the local identity is available at **every** place, one can multiply it in (5.2) without imposing transversality anywhere. This is how §8.7 completes [[Geometric stabilization]] on the full anisotropic locus.

## References

- B. C. Ngô, *Le lemme fondamental pour les algèbres de Lie*, Publ. Math. IHÉS 111 (2010), 1–169. For the target and normalizations read [§§1.10–1.11](https://arxiv.org/pdf/0801.0446#page=22). For the signed node and the orbital-integral dictionary read [8.1.15 and §§8.2–8.3](https://arxiv.org/pdf/0801.0446#page=161). For the support theorem and the passage from global to local read [7.6.6](https://arxiv.org/pdf/0801.0446#page=153) and [§§8.4–8.7](https://arxiv.org/pdf/0801.0446#page=175).

Related: [[Endoscopy]] · [[Affine Springer fibers and their symmetries]] · [[The Hitchin fibration]] · previous talk: [[Geometric stabilization]]
