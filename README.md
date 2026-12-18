# Salem's construction: the exponents one and two of a Pisot polynomial

Preprint of 18 December 2026, **not refereed**. Paper, all versions: https://doi.org/10.5281/zenodo.25382987 . This repository: https://github.com/elezior/salem-two-exponents .

Author: Timothy Alec Salem (independent researcher). Written with the assistance of an AI system (Claude,
Anthropic), under the author's direction.

## Result

Let `P` be the minimal polynomial of a Pisot number, `eps = sgn P(0)`, `S_m = z^m P + eps P*`, and let
`tau_m > 1` be the root of `S_m` when there is one (Salem's construction with exponent `m`). It is known that
`tau_m` is at least Lehmer's number 1.17628... for `m >= 3`, and for `m = 2` as soon as `tau_2 >= 1.015`
(doi:10.5281/zenodo.25092717); for `m = 2` below 1.015 the question is open. **This note does not answer it.**
It relates the exponent 2 to the exponent 1 of the same polynomial.

The pair `(P, 2)` has an even Lorentzian lattice with an isometry `U`, a root `v_0` and a second isometry
`V = s_0 U`, where `s_0` is the reflection in `v_0` (doi:10.5281/zenodo.25122079); every pair `(P, m)` has a
function `1/2 - z^m P / S_m = 1/2 + sum f_n(P, m) z^n` with integer coefficients (doi:10.5281/zenodo.24662277).

1. **Two identities (Proposition 1).** `<v_0, V^n v_0> = 1 + f_n(P, 1)` for all `n >= 1`, and
   `<v_0, U v_0> = |P(0)| - 1`.
2. **Corollary 2.** `(P, 1)` produces a number `tau_1` exactly when the mass of `(P, 2)` at the point 1 is less
   than 1/2. Then `<v_0, V^n v_0> <= 1`, and equality for some `n` implies that `tau_1^n` is produced with an
   exponent at least 2. If `tau_2 < 2.618`, then `|P(0)| <= 3`.
3. **Level raising (Theorem 3).** If Salem's construction with an exponent at least 2 produces a Salem number
   below Lehmer's number, there is a smallest one, `tau*`, and for every pair `(P, 2)` which produces it:
   either its mass at 1 is at least 1/2, or `(P, 1)` produces a Salem number `tau_1 < tau*` with
   `|P(0)| <= 3`, which is produced by no pair with an exponent at least 2.
4. **Pairs of mass less than 1/2 without positive coefficient** (all `<v_0, V^n v_0> <= 0`) exist: 4936 of the
   5491 pairs of mass less than 1/2 given by 7245 Pisot polynomials of degree at most 12 and small height. None
   occurs among the 576 pairs with `1.015 <= tau_2 <= 1.3`.
5. **Four remarks on the core of a pair** (complements to doi:10.5281/zenodo.25377800): the core has a strictly
   smaller spectral radius; the axis of a hyperbolic core crosses no mirror; an isometry which differs from the
   core by an odd number of reflections preserves no chamber; the twist theorem holds for every stable part of
   the mirrors which carries the negative square.

So the open question for the exponent 2 would follow from two statements, neither of which is proved here:
(I) no pair `(P, 2)` of mass at least 1/2 produces a Salem number below Lehmer's number; (II) no Salem number
produced with exponent 1 and `|P(0)| <= 3`, and with no exponent at least 2, is smaller than all the Salem
numbers produced with an exponent at least 2.

## Files

- `salem_two_exponents.pdf`, `salem_two_exponents.tex`: the paper (6 pages).
- `code/two_exponents.py`: the checks and the tables of the paper. Run it from inside `code/` with Python 3.12
  and numpy. Part A: the identities on the 576 pairs of the earlier papers (exact integer arithmetic). Part B:
  the family of 7245 Pisot polynomials and the table of Section 3.
- `code/out/`: the input data (the 576 pairs: `m2_9over8_6over5.json`, `m2_6over5_13over10.json`, from the
  earlier repositories) and the file written by the program.
- `logs/`: the output of a complete run in this folder (18 December 2026); `stderr_two_exponents.txt` is empty.

## Lean

The identity `S_(m+1) = z S_m + eps P* (1 - z)`, the identity of Proposition 1(a) cleared of denominators and
two numerical inequalities are checked in Lean 4 in the file `SalemLean/TwoExponents.lean` of
https://github.com/elezior/salem-lean . The statements of the paper are not formalised.

## Licence

Code: Apache-2.0. Paper: CC BY 4.0.
