# Integral Formal Abel–Jacobi Germs: Selmer Descent and Cyclotomic Frobenius

**Author:** Tom Gatward  
**ORCID:** [0009-0009-1167-6421](https://orcid.org/0009-0009-1167-6421)  
**Research notes:** 13 December 2026

## Overview

This repository contains two companion research notes in arithmetic geometry developing applications of the **integral formal Abel–Jacobi germ (IFAG)**, including its target group law, to crystalline Frobenius, integral Bloch–Kato Selmer conditions and arithmetic descent.

The motivating example is the genus-two curve

$$C: y^2=x^5+x+1, \qquad J=\operatorname{Jac}(C),$$

marked at infinity, with good base $R=\mathbb Z[1/966]$ and excluded primes $S=\{2,3,7,23\}$.

The first note develops integral descent and explicit Frobenius calculations. The second uses filtered crystalline realizations to construct a common cyclotomic modification over the integers, with a multiplicative action on an fpqc quotient stack. Together they investigate how marked local geometric data and arithmetic realizations can be organized into coherent global structures.

## Papers

| Research note | Description |
| --- | --- |
| [Integral descent and marked Frobenius calculations for a genus-two Jacobian](IFAG_descent_Tom_Gatward%281%29.pdf) | Integral Selmer descent, isogeny compatibility, marked defect lattices, explicit crystalline Frobenius and local finite conditions. 16 pages. |
| [A cyclotomic modification and its Frobenius action over the integers](Cyclotomic_Frobenius_Tom_Gatward%281%29.pdf) | Cyclotomic modifications, exponent schemes, fpqc torsor descent, Frobenius rigidity, nontriviality of source frames and degree-one full faithfulness. 22 pages. |

Recommended reading order: integral descent first, cyclotomic Frobenius second.

## 1. Integral descent and marked Frobenius

The first note studies the rank-five integral Galois representation

$$T_\ell=\left(\bigwedge^2 H^1_{\mathrm{\acute et}}(J_{\overline{\mathbb Q}},\mathbb Z_\ell)\right)_{\mathrm{prim}}(1), \qquad \ell\notin S.$$

Its principal results are presented as follows:

- **Integral Selmer descent.** For the first-layer torsion extension $L=\mathbb Q(J[p]:p\notin S)$, restriction identifies the integral Bloch–Kato Selmer group with the Galois-invariant subgroup of the continuous Selmer group defined in the note:

  $$H^1_f(\mathbb Q,T_\ell)\simeq \mathcal S(L,T_\ell)^{\operatorname{Gal}(L/\mathbb Q)}.$$

  The descent does not require division by the degrees of finite extensions in the tower.
- **Geometric and finite descent.** Compatible classes on quotient Jacobians give an integral equalizer description. For the primes 5 and 11, this reduces to one isogeny square over three number fields of degrees 156, 1464 and 228384, including when the coefficient prime is 5 or 11.
- **Marked Frobenius image lattices.** For a smooth proper marked curve with largest gap $m$ and $p>m$, the note identifies truncated integral defect kernels with iterated crystalline Frobenius images:

  $$K_{mp^a}=F_p^aH_p, \qquad a\geq 0.$$

  For the marked genus-two example, $m=3$.
- **Explicit crystalline Frobenius.** The affine chart, formal disc and punctured-disc transition function yield the residue-matrix formula $F=G^{-1}R$, recovering the full operator rather than only its image lattice.
- **Local integral Selmer conditions.** A filtered divided-Frobenius map on the primitive exterior square gives kernel and cokernel descriptions of local invariants and the integral finite condition. The note provides exact arithmetic certificates at 5, 11, 13, 17 and 19.
- **Specialization at 5.** The note identifies 150 of the 156 Lagrangian kernels as specializing to the Frobenius kernel, with minimum ramification index six, and discusses the loss of Hodge information under trace.

The computed local finite groups at the matching coefficient prime are:

| Prime $p$ | $H^1_f(\mathbb Q_p,T_p)$ |
| --- | --- |
| 5 | $\mathbb Z_5^3$ |
| 11, 13 | $\mathbb Z_p\oplus\mathbb Z/p\mathbb Z$ |
| 17, 19 | $\mathbb Z_p$ |

These are local results, not computations of the global Selmer rank.

## 2. Cyclotomic modification and Frobenius action

The second note introduces a connected exponent scheme $Y$ over $\mathbb Z$, an integral frame group $K$ and the fpqc quotient stack

$$X=[\operatorname{Spf}\mathbb Z[[t]]/K].$$

Writing $q=1+t$, the exponent action covers $q\mapsto q^a$. The associated rank-four bundle $\mathcal E$ carries a multiplicative modification

$$\Phi:\operatorname{act}^*\mathcal E\longrightarrow\operatorname{pr}_2^*\mathcal E,$$

with Cartier determinant divisor

$$\operatorname{div}(\det\Phi)=2V([a]_q), \qquad [a]_q=\frac{q^a-1}{q-1}.$$

The note develops the following results:

- **Simultaneous comparison:** a rational formal comparison series with integral local gauge changes and convergence on the complex and $p$-adic open unit discs.
- **Integral torsor descent:** an analytic integrality lemma and an fpqc torsor construction yielding coherent multiplication and descent of the bundle modification.
- **Local Frobenius compatibility:** at each good prime, the local arrow at $a=p$ is a height-one Wach Frobenius in an appropriate frame and specializes at $t=0$ to the crystalline matrix $F_p$.
- **Primitive exterior square:** the normalized rank-five modification has elementary exponents $(-1,0,0,0,1)$ at the good-prime cyclotomic divisor.
- **Frobenius rigidity:** a finite configuration of moving Hodge planes determines projective Frobenius under the stated independence and pairing criterion, certified at $p=11,13,17,19,29,31,37$.
- **Obstruction to a global frame:** the relation $F_5^2=-5I$ obstructs a single compatible frame over the exponent scheme in this construction, explaining the role of the quotient stack.
- **Degree-one full faithfulness:** a simultaneous construction for principally polarized abelian varieties with good reduction outside a fixed finite set $S$ containing 2 and 3 recovers rational homomorphisms and their integral localization away from $S$, using the known Ogus full-faithfulness theorem and torsion crystalline comparison.
- **Off-diagonal obstruction:** the reduction-prime/coefficient-prime pair $(5,11)$ exhibits why the same integral arrow fibre cannot encode all off-diagonal Frobenius actions.

## Relationship between the papers

The common mechanism is the recovery of arithmetic structure from marked integral expansions, together with the additional transition and filtered realization data needed to recover the full Frobenius operators.

The first note develops the local and Selmer-theoretic arithmetic. The second organizes the supplied Frobenius operators into a common geometric action and establishes what that action can and cannot recover. The cyclotomic construction depends on its input realizations; it is not a construction of all of them from a universal arithmetic base.

## Scope and research status

These are research notes offered for independent mathematical verification, not peer-reviewed publications. Their stated results use established comparison, monodromy and full-faithfulness theorems where indicated. No claim of publication priority is made.

The following remain open within this research programme:

- Determination of the global Bloch–Kato Selmer rank, construction of the required global motivic classes and proof of the leading-value formula.
- The general Birch and Swinnerton-Dyer and Bloch–Kato conjectures.
- A realization-independent arithmetic product, full off-diagonal and archimedean comparisons, and intrinsic descent of all realizations.
- Scholze's proposed global shtuka over $\operatorname{Spec}\mathbb Z$ and a universal Weil cohomology theory.

At the excluded primes, the cyclotomic note uses auxiliary split data rather than actual bad-reduction monodromy. Its degree-one result should not be interpreted as full faithfulness for arbitrary motives.

## Reproducibility

The papers contain explicit formulas, precision bounds, arithmetic certificates and references. They describe Python 3.9+ verification scripts for the finite calculations. The two supplied PDFs do not include separate script files; the commands below are intended for use once the corresponding scripts are added to the repository:

```bash
python3 verify_ifag.py
python3 verify_cyclotomic_planes.py
```

Run with assertions enabled (without `-O`). The finite computations test point counts, Frobenius matrices, congruences, Smith valuations and plane rigidity as applicable. They do not substitute for the mathematical proofs of descent and comparison.

## Citation

If you use or discuss these notes, please cite them separately:

```bibtex
@unpublished{Gatward2026IFAGDescent,
  author = {Gatward, Tom},
  title  = {Integral Descent and Marked Frobenius Calculations for a Genus-Two Jacobian},
  year   = {2026},
  month  = dec,
  note   = {Research note, 13 December 2026; ORCID: 0009-0009-1167-6421}
}

@unpublished{Gatward2026CyclotomicFrobenius,
  author = {Gatward, Tom},
  title  = {A Cyclotomic Modification and Its Frobenius Action over the Integers},
  year   = {2026},
  month  = dec,
  note   = {Research note, 13 December 2026; ORCID: 0009-0009-1167-6421}
}
```

## AI disclosure

The integral descent note explicitly acknowledges AI assistance in its preparation. This README was also prepared with AI assistance from the supplied research notes. The mathematical arguments and computational claims are offered for independent verification.

## Licensing

No repository-wide license is specified in the supplied materials. Please consult the author regarding reuse, redistribution or adaptation until a license is provided.

## Keywords

Integral formal Abel–Jacobi germ · arithmetic geometry · genus-two Jacobian · crystalline Frobenius · Bloch–Kato Selmer groups · integral descent · Wach modules · cyclotomic modifications · fpqc torsors · Ogus realization · arithmetic shtukas · Birch and Swinnerton-Dyer conjecture
