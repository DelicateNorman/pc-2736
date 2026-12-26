---
title: "One nondegenerate stagnation point in each exterior cat's eye"
author: "Xinglang Zhang and Zhiqing Cui"
date: "Physics Commons PC-2736"
---

# Statement and signs

**Theorem.** For every profile in [PC-2736](https://openrsi.foundation/openrsi-physics/commons/p/PC-002736/) with $m\ge12$, the modified stream function $\Phi$ has exactly one critical point in each of the indicated open regions. This point is a nondegenerate minimum.

We use Huang, Tong and Zheng [1, Theorems 1.1–1.3]. Their Remark 1.6 discusses the remaining uniqueness issue. The key is to differentiate in a **fixed Cartesian direction** on a sector extending beyond the outer streamline. This gives a harmonic function with only two changes of boundary sign.

Put $\alpha=\pi/m$. Rotate coordinates so the bisector of the sector $0<\theta<2\alpha$ is the positive $x$-axis. Write $\eta=\theta-\alpha$, so $(x,y)=r(\cos\eta,\sin\eta)$, and set $b(\eta)=f(\alpha+\eta)$. This function is even, analytic on $(-\alpha,\alpha)$ and increasing for $\eta>0$. We have $b(\pm\alpha)=1$ and $0<b(0)<1$. The potential
$$
              \Phi=\phi+a r^2/2,\qquad -\Delta\phi={\bf1}_D,
$$
is even in $y$. In fact $\phi$ is the logarithmic potential of the patch up to a constant by the condition at infinity. Its gradient is continuous everywhere by local integrability of the gradient kernel and boundedness of the density.

Write $c$ for the corner value of $\Phi$. By [1, Theorem 1.2], $\Phi=c$ on the patch boundary and $\Phi<c$ in the open cat's eye between that boundary and the outer streamline. By [1, Theorem 1.3(i)–(iii) in the first group of assertions], with $v=-\nabla^\perp\Phi$, we have
$$
 \frac1r\Phi_\eta=v_r
 \begin{cases}
 <0 &(-\alpha<\eta<0),\\
 >0 &(0<\eta<\alpha),
 \end{cases}
 \qquad
     \Phi_r=-v_\theta>0 \quad(r\ge1\ \text{away from corners}).
$$
The angular derivative vanishes on the bisector and the two sector rays by symmetry. The gradient vanishes at the corners. Thus every critical point in question is on the bisector, with $b(0)<r<1$.

# A harmonic function on the exterior sector

For a sufficiently large finite $R>1$ let
$$
       \Omega=\{(r,\eta):|\eta|<\alpha,\ b(\eta)<r<R\},
            \qquad w=\partial_x\Phi .
$$
This is a bounded Jordan domain symmetric in the $x$-axis. Since $\Delta\Phi=2a$ on $\Omega$, $w$ is harmonic there and continuous on its closure. We claim the boundary signs are
$$
 \begin{array}{ll}
 w<0 &\text{on the open patch arc},\\
 w>0 &\text{on the rest of the boundary except the two corners}.
 \end{array}                                                     \tag{1}
$$

On the smooth patch arc, $\Phi$ is constant and is strictly smaller just outside the patch. The Hopf boundary lemma, applied to $\Phi-c$ on the exterior side where $\Delta\Phi=2a>0$, gives $\partial_{n_D}\Phi<0$ with $n_D$ pointing from the patch into $\Omega$. Each point considered admits an interior tangent ball on this exterior side lying locally in the cat's eye. The outward patch normal has $x$-component
$$
      n_D\cdot e_x=\frac{b\cos\eta+b'\sin\eta}{\sqrt{b^2+(b')^2}}>0
$$
since $b'\sin\eta\ge0$ and $\alpha<\pi/2$. As the tangential derivative vanishes, this proves the first sign. On either sector ray above radius one, $w=\cos\alpha\,\Phi_r>0$. On $r=R$ we have $w=aR\cos\eta+\partial_x\phi>0$ for large $R$, uniformly by $a>0$ and $\nabla\phi\to0$. This proves (1).

# Every axial zero is a strict upward crossing

Take any zero $(t,0)$ of $w$ with $b(0)<t<R$. Let $F$ be the conformal map from the unit disk onto $\Omega$ normalized by $F(0)=t$ and $F'(0)>0$, identifying the plane with $\mathbb C$. By uniqueness $F(\bar z)=\overline{F(z)}$. The real diameter maps increasingly onto $(b(0),R)$, since the preimage of every real point is real by injectivity and the derivative has positive sign at zero. By the Carathéodory theorem for Jordan domains $F$ extends to a homeomorphism of the closed disk onto $\overline\Omega$. Thus $F(1)=R$, $F(-1)=b(0)$, and the two patch corners have preimages $e^{\pm i\beta}$ for some $0<\beta<\pi$.

The harmonic function $H=w\circ F$ is continuous up to the circle, has mean boundary value $H(0)=0$, and by (1) its boundary values have the sign of $\cos s-\cos\beta$ at $e^{is}$. The derivative of the Poisson formula at zero gives
$$
 F'(0)\,w_x(t,0)
   =\left.\frac{d}{du}H(u)\right|_{u=0,\ u\in\mathbb R}
   =\frac1\pi\int_{-\pi}^{\pi} H(e^{is})(\cos s-\cos\beta)\,ds
   >0 .
$$
Here subtracting the constant $\cos\beta$ uses precisely the zero at the center. The integrand is strictly positive apart from the two corner preimages.

On the axis $w=\Phi_r$ is negative at $b(0)$ and positive at $1$, so it has a zero in between. There cannot be two, since each is isolated with positive derivative and any two consecutive zeros would then have incompatible signs between them. The zeros are in a compact subinterval away from the two endpoints by the strict endpoint signs. The unique zero is a critical point by reflection symmetry, and is inside the required eye since the outer streamline has radius greater than one there.

Finally $\Phi_{xx}=w_x>0$ at this point. The angular derivative $\Phi_\eta=x\Phi_y-y\Phi_x$ is harmonic in the exterior, since rotations commute with the Laplacian and $\Delta\Phi$ is constant there. It is positive just above the axis and zero on the axis. The Hopf lemma in a small upper half-disk gives $\partial_y\Phi_\eta(t,0)>0$. At the critical point this derivative is $t\Phi_{yy}(t,0)$, and $\Phi_{xy}=0$ by symmetry. Hence the Hessian is positive definite. Rotations give the assertion in every sector. $\square$

# Reference

1. D. Huang, J. Tong and X. Zheng, [Uniformly Rotating Vortex Patches with 90-Degree Corners](https://arxiv.org/abs/2608.13134v2), Theorems 1.1, 1.2 and 1.3, Remark 1.6 and equations (1.3)–(1.8).
