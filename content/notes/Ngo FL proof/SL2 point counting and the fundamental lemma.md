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

# $\mathrm{SL}_2$ point counting and the fundamental lemma

At a nonsplit simple zero, count the lattices in the two rational orbits and take their difference. Multiply the local counts along a curve to get a global Frobenius trace. The support theorem extends this trace identity when zeros collide. Prescribe one such zero and divide out the other places to recover the local fundamental lemma.

## 1. Review · Which two orbits?

**The local field and its torus.** Let $k=\mathbb F_q$ have odd order $q$, let $\pi$ be a uniformizer, and write $\mathcal O=k[[\pi]]$, $F=k((\pi))$, with valuation $v_F(\pi)=1$. Choose a nonsquare $u\in k^\times$. The unramified quadratic extension $E=F(\omega)$, $\omega^2=u$, has integer ring $\mathcal O_E=\mathcal O[\omega]$. For $G=\mathrm{SL}_2$ take the endoscopic norm-one torus $H$. With $N_{E/F}$ the field norm and $\mathfrak g,\mathfrak h$ the Lie algebras of $G,H$,
$$
H(F)=\{x\in E^\times:N_{E/F}(x)=1\},\qquad
\mathfrak g(F)=\mathfrak{sl}_2(F),\qquad \mathfrak h(F)=F\omega .
$$

**The stable class.** At integer depth $m\geq0$ take $b=\pi^m\omega$ and $a=b^2$. The invariant is $\chi=-\det$. Multiplication by $b$ in the basis $(1,b)$ gives the Kostant representative $\epsilon(a)$. Changing the determinant parity gives a second representative.
$$
\gamma_0=\epsilon(a)=\begin{pmatrix}0&a\\1&0\end{pmatrix},\qquad
h=\operatorname{diag}(1,\pi),\qquad \gamma_1=h^{-1}\gamma_0 h .
$$
All matrices with characteristic polynomial $t^2-a$ are conjugate under $\mathrm{GL}_2(F)$. Multiplication by an element of the centralizer $E^\times$ changes a conjugator’s determinant by its norm. Norms contain every unit and have even valuation. Thus one stable class splits into two $\mathrm{SL}_2(F)$-orbits, indexed by
$$
F^\times/N_{E/F}E^\times \xrightarrow[\sim]{\,v_F\bmod 2\,}\mathbb Z/2,
\qquad \kappa(i)=(-1)^i\quad(i=0,1).
$$

**The quantity to compute.** Set $K=G(\mathcal O)$ and $T_i=G_{\gamma_i}\simeq H$, the centralizer of $\gamma_i$. Choose Haar measures $dg,dt$ giving $K,H(\mathcal O)=H(F)$ volume one, and transport $dt$ to each $T_i$. Let $1_{\mathfrak g},1_{\mathfrak h}$ denote the indicators of the respective integral Lie algebras. Write
$$
O_i=\int_{T_i(F)\backslash G(F)}1_{\mathfrak g}(g^{-1}\gamma_i g)\,\frac{dg}{dt},
\qquad O_a^\kappa=O_0-O_1 .
$$
The torus acts trivially on $b$, so its stable orbital integral is $\mathrm{SO}_b=1_{\mathfrak h}(b)=1$. The exponent is half the difference of discriminant orders, $r=(v_F(4a)-0)/2=m$. The target in Ngô 1.11.1 is
$$
\boxed{O_a^\kappa=q^m \mathrm{SO}_b.}
$$
Only determinant parity survives in the rational orbit label. Fixing the Kostant lattice tells us which of the two classes to count positively.

## 2. Review · From a disc to the Hitchin fiber

**One disc.** The affine Springer fiber $M_a$ parametrizes lattices on which $\gamma_0$ is integral. Over an algebraic closure $\bar k$ of $k$, put $\breve{\mathcal O}=\bar k[[\pi]]$ and $\breve F=\bar k((\pi))$. Let $J_a$ be the centralizer of $\epsilon(a)$ over $\mathcal O$. A smooth model $J'\to J_a$ with connected fibers and the same generic torus gives the local symmetry group $P=P(J')$ acting by multiplication:
$$
M_a(\bar k)=\{gG(\breve{\mathcal O}):g\in G(\breve F),\
g^{-1}\gamma_0g\in\mathfrak g(\breve{\mathcal O})\},\qquad
P(\bar k)=J_a(\breve F)/J'(\breve{\mathcal O}).
$$
In the quotient $[M_a/P]$, a rational object $x$ is a geometric lattice $z$ with a descent element $p\in P(\bar k)$ satisfying $p\sigma(z)=z$, where $\sigma$ is geometric Frobenius. The class of $p$ in Galois cohomology is $\operatorname{cl}(x)\in H^1(k,P)\simeq H^1(F,H)=F^\times/N_{E/F}E^\times$ (Ngô 8.2.4). Thus $\kappa(\operatorname{cl}(x))$ reads off the parity in §1. For an integral double coset $T_i(F)gK$, put $U=J'(\mathcal O)$ and $S_g=T_i(F)\cap gKg^{-1}$, identifying the generic centralizers. Then
$$
\operatorname{Aut}(x)=S_g/U,\qquad
\frac1{|\operatorname{Aut}(x)|}=\frac{\operatorname{vol}_{dt}(U)}{\operatorname{vol}_{dt}(S_g)}.
$$
The quotient volume of this coset is $1/\operatorname{vol}_{dt}(S_g)$. Summing over isomorphism classes $[x]$ gives the signed mass $C_G^\kappa$. The same model maps to the torus model and gives the stable mass $C_H^1$ with trivial character:
$$
C_G^\kappa:=\sum_{[x]}\frac{\kappa(\operatorname{cl}(x))}{|\operatorname{Aut}(x)|}
=\operatorname{vol}_{dt}(U)O_a^\kappa,\qquad C_H^1=\operatorname{vol}_{dt}(U)\mathrm{SO}_b .
$$

**One curve.** Let $X/k$ be a smooth projective geometrically connected curve, $D$ a high-degree line bundle with a square root. An étale geometrically connected double cover $Y\to X$ defines a norm-one torus on $X$ and its sign line $\mathcal L$ with $\mathcal L^{\otimes2}\simeq\mathcal O_X$. Mark a sheet over a split rational point $\infty$. Globalize $b$ to a section of $D\otimes\mathcal L$. A point of the Hitchin fiber $\mathcal M_{G,a}$ is a determinant-trivialized rank-two bundle $V$ with trace-zero Higgs field $\phi:V\to V\otimes D$ satisfying $-\det\phi=a=b^2$. In the torus fiber $\mathcal M_{H,b}$ a point is an $H$-torsor with fixed Higgs field $b$. In the spectral equation $y^2=a$, $y$ is the fiber coordinate of $D$.

![[../../attachments/sl2-point-counting-fig2-local-spectrum.svg]]

*Figure 1. At a simple zero choose local coordinates over $\bar k$ so that $b=t$. The branches $y=\pm t$ meet at the node $p$. Its preimages $p_+,p_-$ lie on the two separate branches of the normalization.*

The cover $Y$ is the normalization for $b\ne0$. Monodromy exchanges the sheets, so the global Picard symmetry has finite component group. This is the anisotropic locus, where the Hitchin fiber is proper and its cohomology gives a point count.

## 3. The signed lattice count

In the basis $(1,b)$, the Kostant lattice is the order $B_m=\mathcal O[b]=\mathcal O+\pi^m\mathcal O_E$ of colength $m$ in $\mathcal O_E$. Scale each $F^\times$-homothety class to its unique representative $L\subseteq\mathcal O_E$ containing a unit. Its elementary divisors are $(0,j)$, so $\mathcal O_E L=\mathcal O_E$ and $\mathcal O_E/L\simeq\mathcal O/\pi^j$. Hence
$$
bL\subseteq L
\iff B_mL=L+\pi^m\mathcal O_E\subseteq L
\iff \pi^m\mathcal O_E\subseteq L
\iff j\le m .
$$
The coset $gK$ in $O_i$ contributes exactly when $\gamma_i g\mathcal O^2\subseteq g\mathcal O^2$. Since $T_i(F)$ is compact of volume one, each admissible lattice counts once. Relative to $B_m$, the determinant valuation is $0$ in $O_0$ and $1$ after transport by $h$ in $O_1$. For the normalized representative it is $j-m$. Rescaling by $\pi$ adds two. **The inequality $j\le m$ cuts out the ball. The parity of $j-m$ tells us which orbit to count.**

![[../../attachments/sl2-point-counting-fig1-lattice-tree.svg]]

*Figure 2. The lattice tree for $q=3$. Its vertices are homothety classes. The shell $S_j$ consists of the vertices at edge distance $d(v,v_0)=j$ from $v_0=[\mathcal O_E]$. Its sign at depth $m$ is $(-1)^{j-m}$.*

The center has $q+1$ neighbors, the lines in $k^2$. Every later vertex has one edge back and $q$ forward. At $m=1$ the neighbors have positive sign:
$$
O_0=q+1,\qquad O_1=1,\qquad O_a^\kappa=(q+1)-1=q .
$$
Increasing $m$ reverses every old sign and adds a positive shell. With $D_m$ the signed count at depth $m$,
$$
|S_0|=D_0=1,\qquad
D_m=|S_m|-D_{m-1}=(q+1)q^{m-1}-q^{m-1}=q^m
$$
by induction for $m\ge1$. For $\mathrm{GL}_2$ the same nonsplit polynomial gives **addition**. In $E^\times=\pi^{\mathbb Z}\mathcal O_E^\times$ the first factor removes rescalings. Give $\mathrm{GL}_2(\mathcal O)$ and $\mathcal O_E^\times$ volume one. For the split node with polynomial $t(t-\pi)$ the two lattice orbits have stabilizers $(\mathcal O^\times)^2$ and the pairs of units with equal residues. Their index is $q-1$ by taking the ratio of residues. With hyperspecial volumes one, the ordinary $\mathrm{GL}_2$ integrals at depth one are
$$
\text{nonsplit: } (q+1)+1=q+2,\qquad
\text{split: }1+(q-1)=q .
$$

## 4. A node in the quotient

Set $m=1$ and allow either the split or the nonsplit quadratic torus. On the split side there is a single rational orbit, so the local character is trivial. Over $\breve F$, write the eigenvalues as $\pm\lambda$ with $\pi$-adic valuation one. Put $n(z)=\left(\begin{smallmatrix}1&z\\0&1\end{smallmatrix}\right)$. Integrality on this chart is exactly
$$
n(z)^{-1}\operatorname{diag}(\lambda,-\lambda)n(z)
=\begin{pmatrix}\lambda&2\lambda z\\0&-\lambda\end{pmatrix},
\qquad z\in\pi^{-1}\breve{\mathcal O}/\breve{\mathcal O}\simeq\bar k .
$$
Each translate of the orbit $z\ne0$ closes to a projective line with two endpoints. Adjacent lines share a node (Ngô 8.3.6–7). In the quotient by the natural local Picard group $P(J_a)$, defined as in §2 using $J_a$ itself, the open orbit contains the rational Kostant point, with trivial stabilizer. All nodes form one orbit with one-dimensional torus stabilizer $A$. Lang’s theorem gives one descended isomorphism class on that stratum.

![[../../attachments/sl2-point-counting-fig3-frobenius-chain.svg]]

*Figure 3. In the nonsplit case Frobenius exchanges the eigenlines. It preserves the orange projective line through the Kostant point and exchanges its endpoints $0,1$.*

On the integer labels of the nodes, $\sigma(i)=1-i$. Their displacement $1-2i$ is odd, so the node has sign $-1$. For the split torus the node sign is $+1$. Let $\eta=1$ for the split torus and $\eta=-1$ for the nonsplit torus. The quotient mass in Ngô 8.3.8 is
$$
|A(k)|=q-\eta,\qquad
\underbrace{1}_{\text{open orbit}}+
\underbrace{\frac{\eta}{q-\eta}}_{\text{node orbit}}
=\frac q{q-\eta}.
$$
To recover the orbital integral, use $J'=J_a^0$, the model obtained by taking the identity component in each fiber (Ngô 8.2.7). A norm-one unit in the order has the form $x+yb\in\mathcal O[b]$, with $x,y\in\mathcal O$ and $x^2-b^2 y^2=1$. Selecting $x\equiv1\bmod\pi$ gives the kernel of reduction from the maximal compact of the unramified torus. Its index is $q-\eta$. With that maximal compact of volume one,
$$
\operatorname{vol}_{dt}(J_a^0(\mathcal O))=\frac1{q-\eta},\qquad
C_G^\kappa=\frac q{q-\eta}=q\,C_H^1,\qquad O_a^\kappa=q .
$$
The denominator measures the symmetry of the node. It cancels against the volume of the same compact subgroup on both sides.

**Why rank one suffices on the transverse open.** In general, let $d_G,d_H$ be the orders of the two discriminants and $r=(d_G-d_H)/2$ the local transfer exponent. At transverse places Ngô 8.5.7 gives precisely
$$
(d_H,d_G,r)=(0,0,0),\quad(1,1,0),\quad(0,2,1).
$$
In the first two cases the local masses agree. In the third, only one opposite pair of roots has positive valuation, and its quotient is the chain just counted.

## 5. Multiply on the curve

For the global section $b$ of §2, let $w$ run over closed points of $X$, with residue field $k_w$, size $q_w=|k_w|$ and zero order $m_w=\operatorname{ord}_w(b)$. Since $\mathcal L^{\otimes2}$ is trivial, $\deg\mathcal L=0$. Counting zeros with multiplicity gives
$$
R:=\deg D=\sum_w[k_w:k]\,m_w,\qquad q^R=\prod_w q_w^{m_w}.
$$
Choose a common global model $J'\to J_a\to J_{H,b}$ with connected fibers, where $J_{H,b}$ is the torus centralizer. Write $\mathcal P'$ for its Picard group of torsors (shrink $J'$ as in Ngô 8.4.1) and $B=\#(\mathcal P')^0(k)$ for the point count of its identity component. Denote the local masses of §2 by $C_{G,w}^\kappa,C_{H,w}^1$. Gluing local lattices multiplies stabilizer orders and character weights. The quotient product formula and the equivariant trace formula (8.4.2–4) give
$$
\begin{aligned}
T_{G,\kappa}&:=\sum_i(-1)^i\operatorname{Tr}\bigl(\sigma\mid H^i(\mathcal M_{G,\bar a})_\kappa\bigr)
=B\prod_w C_{G,w}^\kappa,\\
T_{H,1}&:=\sum_i(-1)^i\operatorname{Tr}\bigl(\sigma\mid H^i(\mathcal M_{H,\bar b})_1\bigr)
=B\prod_w C_{H,w}^1 .
\end{aligned}
$$
Here $H^i$ is degree-$i$ étale cohomology of the geometric fiber, with coefficients $\overline{\mathbb Q}_\ell$ for a prime $\ell\nmid q$. The subscript selects the eigenspace for the Picard component group. Here $\kappa$ is the sign character and $1$ the trivial character. Bars denote base change to $\bar k$. All but finitely many factors equal one.

**Why start with simple zeros?** Where $m_w=0$, the two factors agree. Where $m_w=1$, §4 computes their ratio. For any common model the volumes cancel. Thus at every transverse place (8.5.7),
$$
C_{G,w}^\kappa=q_w^{m_w} C_{H,w}^1\ne0
\quad\Longrightarrow\quad
T_{G,\kappa}=B\prod_w q_w^{m_w}C_{H,w}^1=q^R T_{H,1}.
$$

![[../../attachments/sl2-point-counting-fig5-colliding-zeros.svg]]

*Figure 4. In the family $b_s(t)=t^2-s$ over $\bar k$, $t$ is the curve coordinate. At a nonzero parameter $s=s_0$ the roots are $\pm\sqrt{s_0}$. At $s=0$ they coincide.*

A summand supported only where zeros collide would be invisible to this calculation. Ngô’s support theorem 7.6.6 excludes such summands on the good marked endoscopic base. For this torus the affine part of the endoscopic Picard has dimension zero, so the good locus covers the marked anisotropic base. On the simple-zero open the trace identity holds over every finite extension. After the cohomological shift $[-2R]$ and Tate twist $(-R)$ on the $H$ side, purity separates the degrees and Chebotarev identifies the semisimplified local systems. Their intermediate extensions therefore agree on the good locus (§8.5). The shift is even and the twist contributes $q^R$. This is the part of stabilization used in §8.6. The full stabilization in §8.7 follows after the local lemma.

## 6. Recover the local identity

**Prescribe one disc.** Fix a rational place $v$ with completed ring $\mathcal O_v=k[[\pi]]$, local parameter $b_v\ne0$ of order $m$ in the integral torus Lie algebra, and $a_v=b_v^2$. Globalize the cover with its prescribed fiber at $v$ and a split marking at $\infty$. Trivialize $D$ at $v$. For $N>m$ and $D$ sufficiently positive, evaluation onto the $N$-jet is surjective because $H^1(X,D\otimes\mathcal L(-Nv))=0$. In the prescribed jet slice there is a nonempty open where the other zeros are simple and $b'(\infty)\ne0$. It has a marked section $b'$ over $k_n=\mathbb F_{q^n}$ for every sufficiently large $n$ (8.6.3–6).
$$
b'_v\equiv b_v\bmod\pi^N
\ \Longrightarrow\ e=b'_v/b_v\equiv1\bmod\pi
\ \Longrightarrow\ e=c^2\quad(c\text{ a unit}).
$$
The last step is Hensel’s lemma in odd characteristic. With $h_c=\operatorname{diag}(c,c^{-1})$ one has $\epsilon(e^2a_v)=h_c(e\,\epsilon(a_v))h_c^{-1}$. Unit scaling preserves integral lattices, and $h_c$ identifies the centralizer actions. This fixes the target local data as $b'$ varies.

![[../../attachments/sl2-point-counting-fig4-discriminant-divisor.svg]]

*Figure 5. Over $k$, a zero divisor $2v+w_1+w_2$ with $v,w_1,w_2$ distinct rational places and $v$ the target. The two simple zeros account for $q^2$ of the global $q^4$.*

**Cancel away from the target.** Use $J'_v=J_{a_v}^0$ at $v$. Over $k_n$, write $q_w=|k_w|=(q^n)^{[k_w:k_n]}$ for a closed point of the base-changed curve $X_{k_n}$. Cancel the common Picard factor $B$ from the trace identity of §5. Since $(q^n)^R=\prod_w q_w^{m_w}$, what remains is
$$
C_{G,v}^\kappa(k_n)\prod_{w\ne v} C_{G,w}^\kappa
=(q^n)^m C_{H,v}^1(k_n)\prod_{w\ne v}q_w^{m_w} C_{H,w}^1 .
$$
Every auxiliary factor matches and is nonzero by §5. Division gives $C_{G,v}^\kappa(k_n)=q^{nm}C_{H,v}^1(k_n)$ for every large $n$.

**Why does degree one follow?** Multiply both sides by $\#P_v^0(k_n)$, where $P_v$ is the common local Picard group of $J'_v$. Ngô 8.1.13 expresses both sides as traces of $\sigma^n$ on fixed cohomology of local lattice quotients, with the factor $q^{nm}$ absorbed by $(-m)$. The eigenspace stays fixed even over splitting fields. Write the trace difference using the distinct nonzero eigenvalues $\alpha_1,\ldots,\alpha_s$ with signed multiplicities $d_1,\ldots,d_s$. For any sufficiently large integer $M$,
$$
\sum_{j=1}^s d_j\alpha_j^{M+i}=0\ (0\le i<s)
\ \Longrightarrow\
(d_j\alpha_j^M)_{j=1}^s=0
\ \Longrightarrow\
\sum_{j=1}^s d_j\alpha_j=0 .
$$
The first implication uses the invertible Vandermonde matrix $(\alpha_j^i)_{0\le i<s,\,1\le j\le s}$. At $n=1$ cancel the neutral count and $\operatorname{vol}_{dt}(J'_v(\mathcal O_v))$ from §2. The surviving factor gives the local Lie algebra fundamental lemma
$$
\boxed{O_{a_v}^\kappa=q^m \mathrm{SO}_{b_v}.}
$$

## References

B. C. Ngô, *Le lemme fondamental pour les algèbres de Lie*. [Statement, §§1.10–1.11](https://arxiv.org/pdf/0801.0446#page=22) · [Local counts, §§8.1–8.3](https://arxiv.org/pdf/0801.0446#page=161) · [Support theorem 7.6.6](https://arxiv.org/pdf/0801.0446#page=153) · [Global to local, §§8.4–8.7](https://arxiv.org/pdf/0801.0446#page=175).

Related: [[Endoscopy]] · [[Affine Springer fibers and their symmetries]] · [[The Hitchin fibration]] · previous talk: [[Geometric stabilization]]
