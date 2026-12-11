# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Are regular polygons optimal for multicopy discrimination of pure rebits?

## Original statement

    Let $N$ and $k$ be positive integers. For $i=0,\ldots,N-1$, let
    $$
    u_i=
    \begin{pmatrix}
    \cos(\pi i/N)\\
    \sin(\pi i/N)
    \end{pmatrix},
    \qquad
    P_i=u_i u_i^{\mathsf T}.
    $$
    These projectors have equally spaced Bloch vectors in the $XZ$-plane. Does the regular polygon ensemble maximize the uniform-prior $k$-copy discriminability among all ensembles of $N$ pure rebits? Equivalently, does
    $$
    \operatorname{Discr}_k((\rho_i)_{i=0}^{N-1})
    \le \operatorname{Discr}_k((P_i)_{i=0}^{N-1})
    $$
    hold for every positive $N,k$ and every indexed family of $N$ pure rebit density matrices $(\rho_i)_{i=0}^{N-1}$?

## Source or original work

    Maria Kvashchuk, Polina Chernyshova, Lucas E. A. Porto, Ties-A. Ohst, Lucas B. Vieira, and Marco Túlio Quintino, The most discriminable quantum states in the multicopy regime, arXiv 2604.26927v3, 5 October 2026. Section Twelve, Question Two, and Section Eleven, subsection Three, page twenty-one. See Section Two, Definitions One through Three, page three, and Section Eight, subsections One and Two, pages sixteen and seventeen.

## Definitions and assumptions

    A pure rebit has density matrix $\rho=vv^{\mathsf T}$ for a real unit vector $v\in\mathbb R^2$. A label $i$ is sampled with probability $1/N$, and the receiver gets $k$ identical copies of its state, $\rho_i^{\otimes k}$. A joint positive operator-valued measure on $(\mathbb C^2)^{\otimes k}$ has one effect $M_i$ per label, with $M_i\succeq 0$ and $\sum_{i=0}^{N-1} M_i=I$. The $k$-copy discriminability is the optimal probability of identifying the prepared label,
    $$
    \operatorname{Discr}_k((\rho_i)_{i=0}^{N-1})
    =\max_{\{M_i\}}\frac1N\sum_{i=0}^{N-1}\operatorname{Tr}(\rho_i^{\otimes k}M_i).
    $$
    The maximum ranges over all such joint measurements.
