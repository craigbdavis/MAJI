# The dispatch stamp

Draft v0.1 — 2026-12-17. Answers §9 open item 4 of
`MAJI_Analysis_Whiteboard_Dispatch_Architecture_v0_1`, and takes a position on
open item 5.

## Why this exists now

§3.1 argued the dispatch is an unregistered artifact: outputs are registered,
the instruction that produced them is not. That was a reconstructability gap in
an architecture where the surfaces were still distinct.

Since the Cowork/chat merge there is no surface name left to record. One
conversation is deliberative or executing depending on a dropdown, and nothing
in the product records which way it was set. The stamp is now the only
mechanism that can carry that fact.

## Open item 4 is already answered — by your own tool

Not the registry. A **separate dispatch log**, which `qmf.py` has expected all
along:

- `dispatch_dirs` exists in `qmf.project.json`, and currently defaults to `[]`
- `rbqm.py scan --dispatches DIR` reads `.md` and `.txt` files from those dirs
- `scan_dispatches()` finds registry ids in them and apportions each file's
  line count across the ids it names, feeding attention-proportionality
- registry field `reproduced_by_ref` is documented as *"the dispatch/registry_id
  that demonstrated it"*
- `NO_SCRIPT_PROSE` already treats the literal word `dispatch` in
  `primary_script` as a declaration that no script artifact exists

So the wiring is built and unused. The missing pieces are a stamp format and a
populated `dispatch_dirs`.

**Wiring, one line.** In `qmf.project.json`:

```json
"dispatch_dirs": ["ABACUS_SILAS_manuscript/dispatches"]
```

## The stamp

Head of every dispatch file. `DX-YYMMDD-NN` matches the date convention
already in use (`260914`, `261215`).

```markdown
---
dispatch:   DX-261217-01
issued:     2026-12-17
surface:    app              # app | code | science
reach:      C:\Users\davis\OneDrive\Documents\Pfizer\ABACUS
permission: auto             # auto | manual
registry:   NG-239-FIG-C-ZONE
attention:  <state>          # HUMAN ONLY — never filled by an agent
---

## Asked
One paragraph. Bounded.

## Premises
- Each thing this dispatch treats as already true.

## Out of scope
- What the result may not be cited for.
```

### Field notes

| Field | Answers |
|---|---|
| `surface` + `reach` + `permission` | Replaces the surface name the merge removed. `reach: none` **is** the whiteboard; a path **is** execution. `permission` records whether it acted unasked. |
| `registry` | §3.1. Also the only thing that makes the file visible to `scan_dispatches` — an unnamed dispatch contributes nothing. |
| `Premises` | §2.2. The dispatch presents interpretation to the executing side as data. Listing premises is what lets them be attacked later as hypotheses. |
| `Out of scope` | §3.3, the TEST 5 trap. Scope lives in the dispatch; the artifact travels without it. The back-reference carries it. |
| `attention` | §2.3. Nothing else in the system can record the state a dispatch was composed in. |

## Open item 5: where the friction belongs

§5.3 is right that mechanical capture satisfies SILAS and not ChristMAGE — an
automatic log of an inattentive dispatch records the inattention faithfully and
corrects nothing. But that is not an argument against automation. It is an
argument about *which field* must stay manual.

Six of the seven header fields are harvestable: an agent can supply the date,
surface, reach, permission and registry ids without you. `attention:` cannot be
harvested by anything, because the only instrument that can read it is you.

So: **automate six, require one.** The friction is load-bearing and it is one
line long. A dispatch issued without stopping to answer it is exactly the
abdication §4.1 describes, and the blank field is the evidence.

Agents filling this stamp must leave `attention:` empty rather than guess. A
guessed value destroys the only signal the field carries.

## Closing the loop

The artifact points back at the dispatch, so scope travels with the result:

- registry row → `reproduced_by_ref: DX-261217-01`
- artifact README → the same id, as the September ABACUS inventory already did
  informally with *"Built 2026-09-14 (Cowork session)"*

Then `reconstruct` walks artifact → dispatch → premises → scope.

## Measurement hazards

Three, read out of `scan_dispatches` rather than assumed. All are reasons to
keep dispatch files short and honest, and to re-run `rbqm.py calibrate` after
adopting the stamp — the attention baseline shifts the moment these files start
existing.

1. **Boilerplate counts as scrutiny.** Attribution uses the whole file's line
   count, header included. A 12-line stamp on a 20-line dispatch makes most of
   the attributed "attention" template.

2. **Naming more ids dilutes each one.** Lines are split *pro rata* across the
   ids mentioned. A dispatch that honestly names five rows gives each a fifth of
   what a single-id dispatch would. Do not let that discourage naming all five;
   do know the number means less than it looks.

3. **Example ids in a template are live.** Any real registry id appearing in a
   file under `dispatch_dirs` is counted, including one left in by accident.
   Keep placeholders unmatchable.

One deliberate use of the same machinery: `recheck_pat` detects *re-measure,
re-hash, re-verify, two-engine, both engines, byte-identical*. When a dispatch
genuinely is a re-verification, use that vocabulary so RBQM sees it.

## Unresolved — and a flag on the source

`attention:` has no controlled vocabulary, and the source it was taken from does
not check out.

§2.3 of the dispatch architecture attributes a four-state model to "the Directed
Attention Companion", naming **Fresh** and **Attenuated**. §8 of that same
document rates the model THICK, *"Retrieved from project knowledge"*.

Searched 2026-12-17: the phrase "Directed Attention" appears in no Drive file
and in none of the 39 synced skills. The only occurrence reachable from this
session is §2.3 itself. Craig does not recognise the name.

This does **not** establish that the Companion is fictitious. MAJI project
knowledge is not readable from a Code session, and it may simply live there. It
does establish that the THICK rating is unsupported by anything outside the
document that assigned it — the independence problem §7 raised about its own
convergences, now pointed at one of its own citations.

Two things follow:

1. **The design does not depend on it.** The argument that exactly one field
   must be human-supplied stands on its own ground. Only the vocabulary was
   borrowed.
2. **Do not fill the vocabulary from the Companion until the Companion is
   found.** If it cannot be produced, `attention:` should take a scale defined
   outright rather than inherit terms from an unverified citation. A field whose
   whole value is that it is not fabricated must not be seeded from a source
   that might be.

### Provenance of this draft

Written in Claude Code, 2026-12-17, against `qmf.py` as installed in the session
bundle. Everything about `dispatch_dirs`, `scan_dispatches`, `reproduced_by_ref`
and the three measurement hazards was read out of that source. The §2.3 and §8
material was taken from the dispatch architecture document and, until the search
above, was carried forward without re-verification — the §2.2 failure that
document itself describes.
