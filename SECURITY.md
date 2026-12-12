# Reporting a vulnerability

## Scope

A vulnerability in this repository is a defect that could mislead a reader or a
downstream implementation into trusting something that is not established. The most
important classes are:

- A theorem in the Lean development that compiles but does not prove what it claims,
  as happened with `relE_does_not_imply_disjointness` before it was corrected
  (see [`lean/STATUS.md`](lean/STATUS.md)).
- An error in the cryptographic reasoning of a chapter: a missing subgroup membership
  check, a reused nonce, an unbound transcript, or a protocol step that leaks the
  witness. The pitfall index ([`PITFALLS.md`](PITFALLS.md)) catalogues known concerns
  of this kind.
- A flaw in the CI guards that would let a file, a word or a claim through that
  should have been refused.
- An exposed secret in the history.

## How to report

Use GitHub's private vulnerability reporting on this repository (Settings, Security,
Advisories) or open a regular issue if the defect is not sensitive. For anything that
should not be public before a fix is in place, private reporting is preferred.

## What is not in scope

The code listings in the chapters are prose, not deployable software. They have never
been compiled or run, and the volume says so in its front matter and in
[`AUTHORING.md`](AUTHORING.md). A compilation error in a listing is a documentation
defect, not a vulnerability, and the right place for it is an ordinary issue.

## Response

A confirmed defect is either corrected or documented openly, with the same directness
already shown in [`lean/STATUS.md`](lean/STATUS.md), which states in its first section
that a green build is a check on form and not on meaning.

## Known limitations

The volume is explicit about what it has not established. The front page names what is
not claimed, [`lean/STATUS.md`](lean/STATUS.md) lists the open semantic gaps, and
[`SOURCE.md`](SOURCE.md) marks every unverified reference.
