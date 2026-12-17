# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Bounded additive error in the Erdős–Trotter antichain threshold

## Original statement

    Does there exist an absolute constant $C>0$ such that $n_0(r)\le 2r+C$ for every integer $r\ge 4$?

## Source or original work

    Yixin He and Quanyu Tang, arXiv:2602.09803v2 (21 March 2026). Section 5, Problem 5.1, printed p. 10, with the threshold from Definition 1.3.

## Definitions and assumptions

    Let $n$ and $r$ be positive integers with $r\ge 2$. A family $\mathcal F\subseteq 2^{[n]}$, where $[n]=\{1,\ldots,n\}$, is admissible if $A\not\subseteq B$ for all distinct $A,B\in\mathcal F$ and for each size $t$ that occurs in $\mathcal F$, at least $r$ distinct members have cardinality $t$.
    
    Let $g(n,r)$ be the maximum number of distinct cardinalities attained by an admissible family. Let $n_0(r)$ be the least nonnegative integer $N$ such that $g(n,r)=n-3$ for every integer $n>N$.
