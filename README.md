# Salem's construction: the exponents one and two of a Pisot polynomial

Preprint, version 2 of 18 December 2026, **not refereed**. Paper, all versions: https://doi.org/10.5281/zenodo.25382987 . This repository: https://github.com/elezior/salem-two-exponents .

Author: Timothy Alec Salem (independent researcher). Written with the assistance of an AI system (Claude,
Anthropic), under the author's direction.

## Result

Let `P` be the minimal polynomial of a Pisot number, `eps = sgn P(0)`, `S_m = z^m P + eps P*`, and let
`tau_m > 1` be the root of `S_m` when there is one (Salem's construction with exponent `m`). It is known that
`tau_m` is at least Lehmer's number 1.17628... for `m >= 3`, and for `m = 2` as soon as `tau_2 >= 1.015`
(doi:10.5281/zenodo.25092717); for `m = 2` below 1.015 the question is open. **This note does not answer it.**
It reduces it to one class of pairs.

The pair `(P, 2)` has an even Lorentzian lattice with an isometry `U`, a root `v_0`, a second isometry
`V = s_0 U`, where `s_0` is the reflection in `v_0`, and a number `c >= 0`, its mass at the point 1
(doi:10.5281/zenodo.25122079): `V` has finite order if `c > 1/2`, fixes an isotropic vector if `c = 1/2`, and
is hyperbolic if `c < 1/2`. Every pair `(P, m)` has a function `1/2 - z^m P / S_m = 1/2 + sum f_n(P, m) z^n`
with integer coefficients (doi:10.5281/zenodo.24662277). Put `psi(n) = <v_0, V^n v_0>`.

1. **Two identities (Proposition 1).** `psi(n) = 1 + f_n(P, 1)` for all `n >= 1`, and
   `<v_0, U v_0> = |P(0)| - 1`.
2. **Corollary 2.** `(P, 1)` produces a number `tau_1` exactly when the mass of `(P, 2)` is less than 1/2.
   Then `tau_1 < tau_2` and `psi(n) <= 1`.
3. **Level lowering (Theorem 3, new in version 2).** If `(P, 1)` produces `tau_1` and `f_n(P, 1) = 0` for
   some `n >= 2` (that is, `psi(n) = 1`), then `tau_1` is also produced by a pair `(P', m')` with `m' >= 2`,
   whose mass at 1 is at least `(n - 1)/2 >= 1/2`. The pair is explicit:
   `z^m' P' - P'* = (z - 1) S_1 / gcd(S_1, z^n - 1)`.
4. **No positive coefficient (Theorem 4, new in version 2).** If the mass of `(P, 2)` is less than 1/2 and
   `psi(n) <= 0` for all `n >= 1`, then `tau_2 > 203/200`, hence `tau_2` is at least Lehmer's number.
   (For mass at least 1/2 this was doi:10.5281/zenodo.25125829.)
5. **Reduction (Theorem 5 and Corollary 6, new in version 2).** Salem's construction with an exponent at
   least 2 produces no Salem number below Lehmer's number **if and only if** the pairs `(P, 2)` of mass at
   least 1/2 produce none. So the open question is reduced to the pairs for which `V` is not hyperbolic.
6. **Data.** Pairs of mass less than 1/2 without positive coefficient are not rare: 4936 of the 5491 pairs of
   mass less than 1/2 given by 7245 Pisot polynomials of degree at most 12 and small height. None occurs among
   the 576 pairs with `1.015 <= tau_2 <= 1.3`; the ten pairs of mass less than 1/2 in that list are all
   lowered by Theorem 3 to pairs of the same list (nine) or to `(z^7 - z^5 - z^4 - z^3 - z^2 - z - 1, 4)`.
7. **Four remarks on the core of a pair** (complements to doi:10.5281/zenodo.25377800).

What stays open (not proved here): no pair `(P, 2)` of mass at least 1/2 produces a Salem number below
Lehmer's number. It is known when no coefficient is positive (doi:10.5281/zenodo.25125829) and when the core
has finite order and the twist is at most 32 (doi:10.5281/zenodo.25377800).

## Versions

- Version 1 (18 December 2026): items 1, 2, 6 (first table), 7, and a weaker form of item 5 ("level raising").
- Version 2 (18 December 2026): Theorems 3, 4, 5 and Corollary 6; program `reduction.py`; second part of the
  Lean file.

## Files

- `salem_two_exponents.pdf`, `salem_two_exponents.tex`: the paper (12 pages).
- `code/two_exponents.py` (version 1): the identities on the 576 pairs of the earlier papers (exact integer
  arithmetic) and the family of 7245 Pisot polynomials with the first table of Section 5.
- `code/reduction.py` (version 2), three parts. Part 1: the constants of the proof of Theorem 4 (escape
  states, two polynomial identities, two numerical constants), exact. Part 2: Theorem 3 on the ten pairs of
  mass less than 1/2 of the list and on the 555 pairs of the family with a positive coefficient: the pair
  `(P', m')` is computed and tested (exact, except the Pisot test and the comparison of the roots, which are in
  floating point). Part 3: on the 4936 pairs without positive coefficient, the budget identity, the inequality
  of Lemma 9, the local lemma (Lemma 10) with every step of its proof, and the sharp form of Remark 13.
- Run both programs from inside `code/` with Python 3.12 and numpy.
- `code/out/`: the input data (the 576 pairs: `m2_9over8_6over5.json`, `m2_6over5_13over10.json`, from the
  earlier repositories) and the files written by the programs.
- `logs/`: the output of complete runs in this folder (18 December 2026); the two `stderr_*.txt` files are
  empty.

## Lean

File `SalemLean/TwoExponents.lean` of https://github.com/elezior/salem-lean , checked with Lean 4 and Mathlib.
Version 1: the identity `S_(m+1) = z S_m + eps P* (1 - z)`, the identity of Proposition 1(a) cleared of
denominators and two numerical inequalities. Version 2: the arithmetic of the local lemma (the two expressions
of `q(t)`, the expansion into `A_2 t^2 - A_1 t + A_0`, the step from the Lorentzian inequality, the
discriminant), the formulas for `delta = 0` and `delta = 2`, the escape states of Lemma 12 (for `m <= 4` on a
box which contains them, for `m >= 5` by inequalities) and the two numerical constants of the proof of
Theorem 4. The statements of the paper themselves are not formalised.

## Licence

Code: Apache-2.0. Paper: CC BY 4.0.
