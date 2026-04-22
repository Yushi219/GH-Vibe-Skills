# Design Brief Template (Step 1)

Use this template to pin down the problem before any code. Fill in all three sections. If a field can't be filled, that's a clarifying question for the user.

---

## Context / 背景

- **Project**: what is this for? (e.g. facade optimization, room layout analysis, site massing)
- **Use scenario**: who runs this tool and when? (design exploration? production documentation? one-off study?)
- **Upstream**: what produces the input? (Rhino model from architect? CSV from Excel? another GH file?)
- **Downstream**: what consumes the output? (bake to Rhino? feed next GH cluster? export to file?)

## Components / 组成

- **Inputs**: each input, with concrete type and expected count/structure.
  - e.g. `curves: list<Curve>`, closed planar, one per room boundary
  - e.g. `height_map: dict<str, float>`, keyed by layer name
- **Outputs**: each output, with type and structure.
  - e.g. `rooms_by_type: Tree<Brep>`, branched by room type string
- **Core transformation**: in one sentence, what does the tool do?
  - e.g. "Extrude room boundaries to heights determined by their layer's type-mapped height."

## Criteria / 成功标准

- **What does "it works" look like?**
  - e.g. "every input curve produces exactly one Brep output, grouped by type, with correct height."
- **Ground truth / reference case**: is there a known-good input where the user already knows the expected output?
- **Visual check**: can the user spot-check the result in the viewport? What would they look for?
- **Edge cases to handle**: open curves? self-intersecting? missing layer? empty input branch?

## Open questions

List anything ambiguous. Do not guess — ask the user.

- e.g. "Should curves on unrecognized layers be skipped, or raised as an error?"
- e.g. "If two curves overlap, do we merge them or keep both?"
