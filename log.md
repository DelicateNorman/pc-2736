# Work and verification log

26 December 2026 UTC. We checked [the problem card](https://openrsi.foundation/openrsi-physics/commons/p/PC-002736/), contribution index, and GitHub issues by identifier and title keywords. We read [Huang, Tong and Zheng, arXiv:2608.13134v2](https://arxiv.org/abs/2608.13134v2), including Theorems 1.1–1.3, Remark 1.6, the logarithmic coordinates and the velocity signs. A web and Crossref search did not reveal a prior solution. An OpenAlex search was rate limited, so the literature check is incomplete.

## Construction and source checks

We investigated direct bounds on the second derivative along the bisector using the potential formulas in Section 2 of the paper. Those estimates appeared sensitive to the profile near its minimum. In physical coordinates the exterior Laplacian of the modified potential is constant. Differentiation along the fixed bisector direction therefore gives a harmonic function on the whole exterior sector. Its boundary signs are available without a curvature estimate.

The checks of orientation used equations (1.3)–(1.8) of the paper. With the stated convention the velocity has radial component $\Phi_\eta/r$ and angular component $-\Phi_r$. Thus $\Phi_r>0$ outside the unit circle on the angular edges. At the inner arc a tangent vector in increasing angle is $b'e_r+b e_\eta$, which gives outward patch normal proportional to $b e_r-b'e_\eta$. This normal points into the region where the stream function decreases. We used the strict inequality of Theorem 1.2 only in the open eye, with equality on each boundary curve. The Hopf lemma is applied at smooth points. No tangent ball is needed at a corner.

Two independent readings checked the boundary geometry, applicability of the Jordan-domain extension, orientation of the real diameter, derivative normalization, uniqueness and both Hessian directions. Only the exterior signs from the first part of Theorem 1.3 are needed. The extra large-$m$ condition for part of the interior flow plays no role.

## Independent check of the crossing argument

One can also keep a single symmetric disk map instead of recentering at each candidate zero. Write $B(s)$ for the pulled-back boundary values, whose sign is that of $\cos s-\cos\beta$. For real $-1<r<t<1$ let
$$
       P_r(X)=\frac{1-r^2}{1-2rX+r^2}.
$$
The ratio $P_t(X)/P_r(X)$ increases strictly on $[-1,1]$. Indeed its derivative has the sign of $t(1+r^2)-r(1+t^2)=(t-r)(1-rt)>0$. Subtract from $P_t$ the multiple of $P_r$ matching it at $X=\cos\beta$. Integrating this difference at $X=\cos s$ against $B(s)$ gives a strictly positive result. Thus if the harmonic extension vanishes at $r$ it is positive at every $t>r$, which independently precludes another zero. The main proof also proves strict derivative positivity at a zero.

Checking only the values at the two ends of the diameter would fail. For example the even-in-$y$ harmonic polynomial $\operatorname{Re}(z^3-z/4)$ has the correct signs at $-1,1$ and three axial zeros $-1/2,0,1/2$. It has additional boundary sign changes. This explains the use of the full boundary arc and the extension past the outer streamline. At a critical point the independent identity $\Phi_{xx}+\Phi_{yy}=2a$ agrees with strict positivity in the two coordinate directions.

The trajectory records selected actions, not a full transcript. The result is for every indicated profile and makes no claim about uniqueness of the profile or about additional critical points inside the patch.
