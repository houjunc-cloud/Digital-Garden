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

For $\mathrm{SL}_2$, a signed lattice count gives $q$ at a simple endoscopic zero. For general $G$, a transverse crossing of the relative discriminant singles out one pair of roots, so the same rank-one calculation applies. Multiply along the curve, extend the global identity by the support theorem, then divide out the transverse places to recover the identity at a prescribed place.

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

**One disc.** The affine Springer fiber $M_a$ parametrizes lattices on which $\gamma_0$ is integral. Over an algebraic closure $\bar k$ of $k$, put $\breve{\mathcal O}=\bar k[[\pi]]$ and $\breve F=\bar k((\pi))$. Let $J_a$ be the centralizer of $\epsilon(a)$ over $\mathcal O$. Choose a smooth model $J'\to J_a$ with connected fibers and the same generic torus. Its local Picard group $P=P(J')$ acts by multiplication.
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

**One curve.** Let $X/k$ be a smooth projective geometrically connected curve, $D$ a high-degree line bundle with a square root. An étale geometrically connected double cover $Y\to X$ defines a norm-one torus on $X$ and its sign line $\mathcal L$ with $\mathcal L^{\otimes2}\simeq\mathcal O_X$. Mark a sheet over a split rational point $\infty$. The two Hitchin bases and the endoscopic map are
$$
\mathcal A_H=H^0(X,D\otimes\mathcal L)
\xrightarrow{\ \nu:\,b\mapsto b^2=a\ }
\mathcal A_G=H^0(X,D^{\otimes2}).
$$
In the fiber $\mathcal M_{G,a}$ a point is a rank-two bundle $V$ with a determinant trivialization and a trace-zero field $\phi:V\to V\otimes D$ satisfying $-\det\phi=a$. In $\mathcal M_{H,b}$ it is an $H$-torsor with fixed field $b$. The spectral curve has equation $y^2=a$ in the fiber coordinate $y$ of $D$.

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

The center has $q+1$ neighbors, the lines in $k^2$. Every later vertex has one edge back and $q$ forward. At $m=1$ the neighbors contribute positively, giving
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

At $m=1$ allow a split or nonsplit torus. The split case has one rational orbit. Over $\breve F$ the eigenvalues are $\pm\lambda$ with $v_F(\lambda)=1$. For $n(z)=\left(\begin{smallmatrix}1&z\\0&1\end{smallmatrix}\right)$, integrality gives
$$
n(z)^{-1}\operatorname{diag}(\lambda,-\lambda)n(z)
=\begin{pmatrix}\lambda&2\lambda z\\0&-\lambda\end{pmatrix},
\qquad z\in\pi^{-1}\breve{\mathcal O}/\breve{\mathcal O}\simeq\bar k .
$$
The translates of $z\ne0$ close to projective lines joined at their endpoints. Modulo the local Picard group $P(J_a)$ of §2, the open orbit contains the Kostant point with trivial stabilizer. The nodes form one orbit with torus stabilizer $A$ of dimension one. Lang’s theorem gives one rational class there.

![[../../attachments/sl2-point-counting-fig3-frobenius-chain.svg]]

*Figure 3. In the nonsplit case Frobenius exchanges the eigenlines. It preserves the orange projective line through the Kostant point and exchanges its endpoints $0,1$.*

Number the nodes by $i\in\mathbb Z$. In the nonsplit case $\sigma(i)=1-i$, so the odd displacement $1-2i$ gives sign $-1$. The split sign is $+1$. Writing $\eta$ for this sign, Ngô 8.3.8 gives
$$
|A(k)|=q-\eta,\qquad
\underbrace{1}_{\text{open orbit}}+
\underbrace{\frac{\eta}{q-\eta}}_{\text{node orbit}}
=\frac q{q-\eta}.
$$
Take $J'=J_a^0$, the fiberwise identity component. A norm-one unit $x+yb\in\mathcal O[b]$ satisfies $x^2-b^2y^2=1$. The condition $x\equiv1\bmod\pi$ selects the reduction kernel in the maximal compact torus subgroup. Its index is $q-\eta$. Normalizing the compact volume to one gives
$$
\operatorname{vol}_{dt}(J_a^0(\mathcal O))=\frac1{q-\eta},\qquad
C_G^\kappa=\frac q{q-\eta}=q\,C_H^1,\qquad O_a^\kappa=q .
$$
**Where general $G$ reduces to rank one.** Let $d_H,d_G,r$ be the contact orders with the $H$-, $G$- and relative discriminants. The pullback of the $G$-discriminant is the $H$-discriminant plus twice the relative divisor. A transverse section meets at most one of the latter two, with order one. Hence
$$
(d_H,d_G,r)=(0,0,0),\quad(1,1,0),\quad(0,2,1).
$$
In the first two cases both fibers are zero-dimensional and the masses agree (8.5.8). In the third, $d_H=0$ makes the common centralizer torus unramified. Over $\breve F$ let $\Phi$ be its roots in $G$, $\gamma$ the integral diagonalized element and $n_\beta=v_F(d\beta(\gamma))$ the valuation in root direction $\beta$. Then
$$
2=d_G=\sum_{\beta\in\Phi}n_\beta,\qquad n_{-\beta}=n_\beta\in\mathbb Z_{\ge0}.
$$
Exactly one pair $\pm\alpha$ has value one. It lies outside the roots of $H$, so $\kappa(\alpha^\vee)\ne1$ on its coroot $\alpha^\vee$. Only its coordinate $z$ survives on each chart (8.3.6). The Picard group translates the resulting chains, and the quotient gives the same factor $q$ (8.5.9).

## 5. Multiply on the curve

For the global section $b$ of §2, let $w$ run over closed points of $X$, with residue field $k_w$, size $q_w=|k_w|$ and zero order $m_w=\operatorname{ord}_w(b)$. Since $\mathcal L^{\otimes2}$ is trivial, $\deg\mathcal L=0$. Counting zeros with multiplicity gives
$$
R:=\deg D=\sum_w[k_w:k]\,m_w,\qquad q^R=\prod_w q_w^{m_w}.
$$
Choose a common connected-fiber model $J'\to J_a\to J_{H,b}$, where $J_{H,b}$ is the torus centralizer. Let $\mathcal P'$ be its Picard group of torsors (Ngô 8.4.1), and $B=\#(\mathcal P')^0(k)$ its neutral point count. Write $C_{G,w}^\kappa,C_{H,w}^1$ for the masses of §2 at $w$. Gluing local quotient objects $x_w$ to $x$ gives
$$
|\operatorname{Aut}(x)|=\prod_w|\operatorname{Aut}(x_w)|,\qquad
\kappa(\operatorname{cl}(x))=\prod_w\kappa(\operatorname{cl}(x_w)).
$$
Taking masses and restoring the neutral Picard factor gives the trace formula (8.4.2–4):
$$
\begin{aligned}
T_{G,\kappa}&:=\sum_i(-1)^i\operatorname{Tr}\bigl(\sigma\mid H^i(\mathcal M_{G,\bar a})_\kappa\bigr)
=B\prod_w C_{G,w}^\kappa,\\
T_{H,1}&:=\sum_i(-1)^i\operatorname{Tr}\bigl(\sigma\mid H^i(\mathcal M_{H,\bar b})_1\bigr)
=B\prod_w C_{H,w}^1 .
\end{aligned}
$$
Bars denote base change to $\bar k$. Here $H^i$ is degree-$i$ étale cohomology over $\overline{\mathbb Q}_\ell$, $\ell$ a prime not dividing $q$. Subscripts $\kappa,1$ select the sign and trivial eigenspaces of the Picard component group. Almost all local factors equal one.

**Why start with simple zeros?** Where $m_w=0$, the two factors agree. Where $m_w=1$, §4 computes their ratio. For any common model the volumes cancel. Thus at every transverse place (8.5.7),
$$
C_{G,w}^\kappa=q_w^{m_w} C_{H,w}^1\ne0
\quad\Longrightarrow\quad
T_{G,\kappa}=B\prod_w q_w^{m_w}C_{H,w}^1=q^R T_{H,1}.
$$

![[../../attachments/sl2-point-counting-fig5-colliding-zeros.svg]]

*Figure 4. In the family $b_s(t)=t^2-s$ over $\bar k$, $t$ is the curve coordinate. At a nonzero parameter $s=s_0$ the roots are $\pm\sqrt{s_0}$. At $s=0$ they coincide.*

For $\mathrm{GL}_n$ roots are eigenvalue differences. Three eigenvalues coinciding modulo $\pi$ give three vanishing root pairs. A cohomology summand supported only at such collisions would escape every transverse count. The support theorem 7.6.6 excludes extra summands on the good locus (the whole marked anisotropic base for our torus). On the transverse open the trace identity holds over every finite extension. On the $H$ side the even shift in $[-2R](-R)$ preserves the sign and the twist supplies $q^R$. Purity separates degrees, Chebotarev identifies the semisimplified local systems, and intermediate extension gives the identity throughout the good locus (§8.5).

## 6. Recover the local identity

**Prescribe one disc.** For general $G$, a sufficiently long jet fixes the target affine Springer fibers and their Picard actions (8.6.2). In our torus example take a rational place $v$, $\mathcal O_v=k[[\pi]]$, a nonzero torus parameter $b_v$ of order $m$, and $a_v=b_v^2$. Globalize the cover with the prescribed fiber at $v$ and a split marking at $\infty$. Trivialize $D$ at $v$. For $N>m$ and $D$ sufficiently positive, $H^1(X,D\otimes\mathcal L(-Nv))=0$ gives surjectivity onto the $N$-jet. The open slice with this jet, simple zeros away from $v$ and $b'(\infty)\ne0$ has a marked section $b'$ over $k_n=\mathbb F_{q^n}$ for every sufficiently large $n$ (8.6.3–6).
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
The first implication uses the invertible Vandermonde matrix $(\alpha_j^i)_{0\le i<s,\,1\le j\le s}$. At $n=1$ cancel the neutral count and the common volume from §2. For general $G$ the remaining factor is $q^{r_v}$, with $r_v$ the relative contact order at the prescribed place. Here $r_v=m$, giving
$$
\boxed{O_{a_v}^\kappa=q^m \mathrm{SO}_{b_v}.}
$$

## References

B. C. Ngô, *Le lemme fondamental pour les algèbres de Lie*. [Statement, §§1.10–1.11](https://arxiv.org/pdf/0801.0446#page=22) · [Local counts, §§8.1–8.3](https://arxiv.org/pdf/0801.0446#page=161) · [Support theorem 7.6.6](https://arxiv.org/pdf/0801.0446#page=153) · [Global to local, §§8.4–8.7](https://arxiv.org/pdf/0801.0446#page=175).

Related: [[Endoscopy]] · [[Affine Springer fibers and their symmetries]] · [[The Hitchin fibration]] · previous talk: [[Geometric stabilization]]
