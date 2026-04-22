# Grasshopper Data Tree / List / Item Traps

Data Tree mismatches are the most common source of "why is the output empty / wrong shape?" bugs. This file covers the recurring patterns.

## Mental model

- **Item**: a single value.
- **List**: an ordered collection of values, one path/branch.
- **Tree**: a nested structure. Paths like `{0;1;2}` identify branches; each branch holds a list of items.

A DataTree is a dict-like structure `{path → list<item>}`, not a list-of-lists. The path structure carries meaning.

## Access modes in GHPython

Set per input via right-click → Type hint / Access:

| Access | `x` is | When to use |
|--------|--------|-------------|
| Item   | single value, script runs per item | You want Grasshopper to iterate for you |
| List   | Python list of all items in the branch | You need to operate on the whole list (e.g. sort, closest-pair) |
| Tree   | `DataTree[T]` | You need to preserve or reshape the branch structure |

Common mistake: input has multiple branches but access is set to List → you only get the **first branch's** items, silently.

## Flatten / Graft / Simplify — what they do

- **Flatten**: collapses all branches into one `{0}` branch. Good when you truly don't care about structure. Bad when downstream components rely on branch correspondence.
- **Graft**: puts each item on its own branch. Good for "do this operation per-item in isolation." Bad when you then try to feed it into something expecting a list.
- **Simplify**: removes redundant path levels (e.g. `{0;0;3}` → `{3}` if the leading zeros are shared across all branches). Useful but can surprise you — the simplified path might not line up with another tree's paths anymore.

Rule of thumb: if you're about to add a Flatten or Graft to "make it work", stop and ask *why* the tree is the shape it is. You're often papering over a real mismatch.

## Path alignment

Most "longest list" / "cross-reference" bugs come from two trees whose paths don't line up.

- `{0;0}, {0;1}, {0;2}` vs. `{0}, {1}, {2}` → will **not** match naturally. Need to Simplify or restructure one side.
- Different branch counts: component may silently repeat the last item, or skip, depending on data-matching mode (Shortest List / Longest List / Cross Reference).

Diagnosis tool: **Param Viewer** (GH component, toggle "Draw Tree"). It shows the actual tree structure. Always check both inputs before debugging logic.

## Empty branches

- `{0;2}: <empty>` is valid and **different** from "no branch at path {0;2}". Some components treat them the same, some don't.
- Operations that filter (e.g. Cull Pattern, Dispatch) will produce empty branches where everything got filtered out. Downstream code must handle them.
- In GHPython tree iteration: `for i in range(tree.BranchCount): branch = tree.Branch(i)` — `branch` may be empty. Check `if branch.Count == 0: continue` or handle the empty case.

## Length mismatches within a branch

- If two parallel lists in the same branch have different lengths, most components use the data-matching mode (Shortest by default). You may silently drop data.
- Fix: make lengths match explicitly (repeat, pad, or prune) before the zip-style operation.

## Output structure mismatch

Symptom: your GHPython output looks "right" in the panel but downstream components behave weirdly.

Check:
1. Is it a flat list but you wanted a tree? (See `rhinocommon-tips.md` → Output structure for how to build a DataTree.)
2. Is it a tree but you wanted a flat list? Assign `a = flat_list` instead of building a tree.
3. Is it a list-of-lists assigned directly to output? GHPython will wrap it as a single branch containing weird nested objects. Build a DataTree explicitly.

## Debugging tree issues

In order:
1. Wire a **Param Viewer** to every suspicious input and output. Enable "Draw Tree."
2. Compare **path structures** of the two inputs you're trying to combine. Are they the same shape?
3. Check **branch counts** and **items-per-branch** with Tree Statistics component (or print `tree.BranchCount`, `tree.Branch(i).Count` in GHPython).
4. Only after structure is confirmed correct, look at values.

Do not Flatten everything as a fix. That's a symptom-suppressor, not a solution. Understand the structure first, then decide if flattening is actually what you want.
