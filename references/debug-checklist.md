# Systematic Debug Checklist (Step 4)

When a parametric script breaks, resist the urge to rewrite. Diagnose first. This checklist keeps you honest.

## 1. Classify the symptom

Pick the category before guessing at causes. Each has a different likely root cause.

| Symptom | Most likely cause family |
|---------|--------------------------|
| API error / exception | Wrong object type, wrong doc context, method doesn't exist on this version |
| Output is empty | Input was empty, filter removed everything, wrong access mode, silent exception swallowed |
| Output has wrong values | Logic bug, wrong mapping, unit/tolerance mismatch |
| Output has wrong structure (tree/list) | Access mode, missing graft/flatten, list-of-lists assigned to output |
| "Works" but nothing visible in viewport | Baked to wrong doc, output not connected, geometry invalid, object on hidden layer |
| String/name matching fails | Case sensitivity, trailing whitespace, sublayer path (`A::B`), unicode |

Don't skip this step. The fix for "empty output" is very different from the fix for "wrong values."

## 2. Inspect real data, not assumed data

Before touching logic, insert prints at each stage:

```python
print("stage 1 input:", type(x), len(x) if hasattr(x,'__len__') else x)
print("stage 1 sample:", x[0] if hasattr(x,'__getitem__') and len(x) else None)
```

For each checkpoint, confirm:
- **Type** — is it what you expected? (Curve vs GUID, list vs tree, str vs int)
- **Count** — how many items? Is it zero? One? Thousands?
- **Sample** — what does a single element actually look like?
- **Validity** — for geometry, `.IsValid`?

If any of these surprise you, the bug is upstream of the stage you were blaming.

## 3. Binary-search the pipeline

Find the **last** stage where the data looked right, and the **first** stage where it looked wrong. The bug lives between them.

This is faster than reading the whole script top-to-bottom. Five prints is usually enough to isolate any bug to within 10 lines.

## 4. Check the usual suspects

Before anything exotic, eliminate these:

- [ ] **Empty input.** Is `x` actually empty? A disconnected wire, a filtered-out branch, or a missing layer produces this silently.
- [ ] **Wrong doc context.** `scriptcontext.doc` is `ghdoc` by default. If reading Rhino layers/objects, you need `Rhino.RhinoDoc.ActiveDoc`. (See `rhinocommon-tips.md`.)
- [ ] **Wrong access mode.** List access on a tree input gives you just the first branch. (See `gh-data-tree.md`.)
- [ ] **Tree path mismatch.** Two inputs you're combining have different branch shapes. Use Param Viewer.
- [ ] **Case / whitespace in strings.** Normalize: `.strip().lower()` both sides.
- [ ] **GUID vs geometry object.** Method call is failing because you have a GUID where a Curve is needed.
- [ ] **Tolerance.** Boolean/intersection ops need the doc tolerance, not a hardcoded constant.
- [ ] **`None` return from RhinoCommon.** Many methods return null on failure. You're calling `.something` on None.

Most "mystery bugs" are on this list.

## 5. API errors — consult the docs

If you see an error from RhinoCommon or Grasshopper SDK that you don't immediately recognize:

- Do **not** guess at method signatures or invent overloads.
- Tell the user which API and method is involved, and point them at:
  - RhinoCommon: https://developer.rhino3d.com/api/rhinocommon/
  - Grasshopper SDK: https://developer.rhino3d.com/api/grasshopper/
- If you have WebFetch / WebSearch available, look it up. Don't hallucinate.

## 6. Minimal fix

Once you know the cause:

- Change the **smallest possible thing** that addresses the root cause.
- Do not refactor while fixing. Cleanup is a separate task.
- Do not rewrite the whole function. Patch the specific line.
- Keep the debug prints in for one more run, confirm the fix, *then* clean them up.

If you find yourself tempted to rewrite — stop. Re-read step 1. You probably haven't actually confirmed the cause yet.

## 7. Write down what you learned

After the bug is fixed, note the pattern:

- What was the symptom?
- What was the actual cause?
- What would have caught it faster?

This is how the user builds their own debugging instinct over time. Offer a one-line "lesson" after each fix.
