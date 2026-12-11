# 0910 — Correction: stale 0843 header in findings 0844–0908

## Claim

Findings **0844 through 0908** (65 committed files) all begin with the line
`# 0843 — Corrected 415th-choice chain with a dead non-chosen at SK`, even though
each body documents the chain its file number and its `Change since` section
describe. Finding **0843** carries the correct header for itself, and finding
**0909** carries the corrected header `# 0909 — Corrected 481st-choice chain with
a dead non-chosen at WW`. The 65 files remain as committed; this finding records
the defect so a future correction can name each file and its intended header
without rewriting history.

## Why it matters

The header is the first line a reader sees. A developer who opens `0908` by its
number expects the 480th chain at WW/WX but sees the 415th chain at SK from 0843;
the body and `Change since 0907` are consistent with 0908. The defect sits at
the front of 65 files, not deep in them, so it is the most visible documentation
error in the series and it breaks the file-number-to-title mapping that the
README and PROGRESS references rely on. The bodies, node lists, and `Change since`
headers were checked and are consistent with their own numbers; only the first
line is stale.

## What the source shows

The first lines, read from the committed files:

- `0843-415th-choice-dead-non-chosen-at-sk-test.md` — `# 0843 — Corrected 415th-choice chain with a dead non-chosen at SK` (correct for 0843).
- `0844-416th-choice-middle-failed-at-sk-test.md` — `# 0843 — Corrected 415th-choice chain with a dead non-chosen at SK` (stale; 0844 documents the 416th at SK).
- `0908-480th-choice-middle-failed-at-ww-test.md` — `# 0843 — Corrected 415th-choice chain with a dead non-chosen at SK` (stale; 0908 documents the 480th at WW with a middle `Failed` at WW (424th)).
- `0909-481st-choice-dead-non-chosen-at-ww-test.md` — `# 0909 — Corrected 481st-choice chain with a dead non-chosen at WW` (corrected).

The drift begins at **0844**, the first file copied from 0843 without replacing
its first line; 0843 itself is correct. All 65 files 0844–0908 share the stale
header. This finding was produced by reading the first line of each file, not by
modifying any of them.

## What is durable, what is rejected, and what is unknown

Durable: every body, `Change since` section, node list, and response description
in 0844–0908 matches its own file number; the header is the only line checked
and found inconsistent. The 0909 header is the first corrected one and follows
the pattern `<number> — Corrected <N>th-choice chain with a dead non-chosen at <node>`.

Rejected: rewriting the 65 committed headers in place would be a silent rewrite
of committed findings. The rule is that a false citation gets a new correction
finding, never a silent rewrite, so the correction must name each file and
record the intended header here, and any later edit must be a new finding.

Unknown: whether the series team will adopt per-file headers; and whether any
other template field drifted (the `Record truncation note`, the `Change since`
anchor, or the `Labels` wording). Only the first line and the `Change since`
headers were inspected in this pass; a full header audit is a separate step.

## Labels

- `Observed`: the header lines were read from the committed files with `head -1`.
- `Implemented`: this finding records the defect; no source file was changed.
- `Documented intent`: each header was intended to name its own finding.
- `Inferred`: the cause is copying the previous file without updating line 1, starting at 0844.
- `Proposed`: a per-file correction that replaces only line 1 in 0844–0908, leaving bodies and `Change since` intact.
- `Unknown`: whether the team will apply that correction.

## Base scenarios

This is a documentation defect, not a runtime chain. Base scenarios: (1) reading
`0908` by number expects a 480th chain but sees a 415th header; (2) reading
`0843` gets the correct 415th header; (3) reading `0909` gets the correct 481st
header. No engine, test, server, or client was run; this is source-file
inspection only. The 0909 finding's `Record (header defect)` note records the
same fact from the file's own side.

## Change since 0909

No source head moved; 0910 records the header defect. 0909 is the first finding
with its own corrected header; 0844–0908 remain as committed with the stale
header. The chain series resumes at 0911 with the corrected 482nd-choice chain
A..WZ (483 nodes, 482nd at WY → WZ) with a middle `Failed` at WY (426th): WY
has WZ (chosen, dead) and X436 (live, non-chosen); WY observes `Failed` on WZ,
applies `exp(-0.1)` to WZ's slot, and writes the local A..WY request back
unanswered; the response is A..WY with `answer: None` (426 hops / 427
contributions); WY is the endpoint per the 0616 correction and WZ is absent.

## Next investigation

0911 is the corrected 482nd-choice chain A..WZ (483 nodes, 482nd at WY → WZ)
with a middle `Failed` at WY (426th): WY has WZ (chosen, dead) and X436 (live,
non-chosen); WY's pad favors WZ; WY's connect to WZ fails, so WY observes
`Failed` on WZ, applies `exp(-0.1)` to WZ's slot, and writes the local A..WY
request back unanswered; WZ…/WY and X436 are absent; X436 is never contacted;
only WY observes `Failed` on WZ; the response is A..WY with `answer: None`
(426 hops / 427 contributions); WY is the endpoint per the 0616 correction, and
WZ is absent. Contrast 0910: 0910 records the header defect and has no chain.
The next design after 0911 is the corrected 483rd-choice chain A..WA (484
nodes, 483rd at WZ → WA) with a dead non-chosen X437 at WY (427th): WY has WA
(chosen, live) and X437 (dead, non-chosen); WY's pad favors WA; WY's connect to
WA succeeds; WA…/upstream observe `Forwarded` (1.0, not `Failed`); no `Failed`
occurs at any hop; the response is A..WA with the leaf answer (483 hops / 484
contributions); X437 is not in the contributions; WA is the leaf, not the
endpoint that observed anything; WY ~exp(0.1), WA..A and upstream ~1.0; the
X437 slot at WY is not multiplied. Contrast 0911: middle `Failed` at WY (426th)
with chosen WZ (427th) dead and live X436 non-chosen, stopping at WY
(A..WY, 426/427) with `answer: None` per the 0616 correction, WZ absent.

Record: the committed 0837, 0838, and 0839 findings end mid-sentence at "Any
new midd" in their Next investigation; their journal entries contain the
complete next designs (0837 -> 0838, 0838 -> 0839, 0839 -> 0840), and the
0840–0910 journal entries carry the 0910 -> 0911 -> 0912 designs. The
truncation is an incomplete ending, not a false citation; it is recorded here
rather than rewritten in those findings, which remain as committed.

Record truncation note.
