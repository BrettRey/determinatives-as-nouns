# Can the Codex Chapter 5 statements enter the matrix?

Short answer: yes as a staged evidence and dimension-discovery layer; no as
1,759 ready-made matrix columns.

The staging import lives locally in
`reviews/external-cgel-ch5-20261025/matrix-import/`. It keeps the CGEL quotes
in the gitignored review area and leaves the canonical codebook and matrix
unchanged.

## What the staging pass found

- 1,759 Codex statements were matched against all 190 current codebook
  columns, including all 102 possibility columns.
- 145 statements have a relatively close textual match to an existing column:
  100 possibility, 26 superseded, 10 form, 5 derived, and 4 lexeme columns.
- 862 are provisional candidates for new form-level possibility dimensions.
- 670 first need translation from category-, phrase-, or construction-level
  claims into form-level possibilities.
- 48 are mainly lexeme-specific evidence, 30 were Codex-borderline, and 4 are
  direct taxonomy/definition statements.
- The statements group into 329 review batches by candidate family, Codex
  kind, and provisional disposition.

The similarity scores locate possible existing columns. They don't establish
that a Codex statement and a current definition mean the same thing.

## Why unchanged import would break the design

The matrix codes word forms by explicit possibilities within frames. Many
Codex statements instead describe categories, NPs, constructions, agreement
processes, or named lexeme classes. Turning all 1,759 into columns would
create 276,163 cells for the current 157 forms, before frame splits. It would
also swamp the existing 102 possibility dimensions and make the results track
CGEL's Chapter 5 topic allocation rather than a balanced category test.

Nor can cells be inferred mechanically. A statement may support a `y` for
named forms after adjudication, but absence from the extraction is not an `n`.
Out-of-domain forms remain `x`, and `n` still requires adversarial evidence.

## Next operation

Distill the 329 review batches into a smaller Brett-approved dimension set.
For each retained dimension, specify bearer/domain, source-free `◇P`
definition, frames, absence partner, polarity, mechanism, and super-column.
Then generate blind coding packets for all 157 forms. Only after that should
the canonical codebook files be extended.
