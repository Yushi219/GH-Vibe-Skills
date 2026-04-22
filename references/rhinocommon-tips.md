# RhinoCommon / GHPython Common Traps

Short, practical checklist. Not a full API reference — these are the recurring traps that waste the most time.

## Object type vs. GUID

- `rs.AddCurve(...)` returns a **GUID** (Guid), not a Curve object. Most RhinoCommon methods want a Curve, not a GUID.
- In GHPython, inputs wired from Rhino geometry are usually already **GeometryBase** objects (Curve, Brep, Mesh), not GUIDs. You rarely need to `rs.coercecurve(...)` them.
- If you see an error like `'Guid' object has no attribute 'PointAtStart'` — you have a GUID where you need a Curve. Coerce it: `curve = rs.coercecurve(guid)`.
- Mixing `rhinoscriptsyntax` (GUID-based, works on active Rhino doc) with `Rhino.Geometry` (object-based, works anywhere) is the #1 source of this confusion. Pick one style per script when possible.

## RhinoDoc vs ghdoc

- `scriptcontext.doc` inside GHPython by default points to the **Grasshopper document** (`ghdoc`), NOT the Rhino document.
- If you want to read layers, named views, or baked objects from the Rhino file, you have to switch context:
  ```python
  import scriptcontext as sc
  import Rhino
  sc.doc = Rhino.RhinoDoc.ActiveDoc
  # ... do your Rhino-doc work ...
  sc.doc = ghdoc   # switch back!
  ```
- Forgetting to switch back causes subtle bugs: subsequent `rs.Add*` calls bake to Rhino instead of passing through GH.

## Layer / attribute lookups

- Layer names are **case-sensitive** and can contain `::` for sublayers (`Walls::Interior`).
- `obj.Attributes.LayerIndex` gives an int; use `doc.Layers[index].FullPath` or `.Name` to get the string.
- For geometry coming through GH inputs, you usually have the **geometry but not its Rhino attributes** — you need to look up the original Rhino object via its GUID or re-fetch by layer.
- When matching layer names to a dictionary, normalize first: `.strip().lower()` both sides. Trailing spaces and case mismatches are brutal.

## GHPython input access modes

- **Item access**: input is a single value per run. The script runs once per item, `x` is the item itself.
- **List access**: input is a Python list. `x` is the whole list; the script runs once total.
- **Tree access**: input is a `DataTree[T]`. You get the whole tree; iterate paths yourself.
- Wrong mode = either "only the first item processes" (set list to item) or "nested list of lists when you expected flat" (set item to list).

## GHPython type hint — pick by task type

Type hint choice is the #1 source of "my script can't see the layer / attributes / original object."

- **Pure geometry processing** (transform, intersect, measure, etc.) → use **typed geometry** hints: `Curve`, `Brep`, `Mesh`, `Point3d`. Simplest, avoids coercion boilerplate. GHPython hands you a clean RhinoCommon object.
- **Anything touching object identity** (layer name, attributes, user text, the original Rhino object behind the geometry) → use **`Guid`** if the input is always a referenced Rhino object, or **`No Type Hint`** when inputs can be a mix (Guid, GH goo with `ReferenceID`, or raw geometry). Typed geometry hints strip out the ReferenceID and leave you with no way back to the original doc object.

Rule of thumb: if the script body mentions `rs.ObjectLayer`, `sc.doc.Objects.FindId`, `Attributes`, or `UserString`, **do not use a typed geometry hint**.

## Output structure

- If you want a flat list, just assign `a = my_list`.
- If you want a DataTree, build one explicitly:
  ```python
  from Grasshopper import DataTree
  from Grasshopper.Kernel.Data import GH_Path
  tree = DataTree[object]()
  for i, branch in enumerate(branches):
      tree.AddRange(branch, GH_Path(i))
  a = tree
  ```
- Assigning a list-of-lists to output does **not** auto-build a tree in the way you might hope.

## Printing / debugging

- `print(...)` in GHPython goes to the "out" output of the component. Wire a panel to it.
- Print **types and counts** first, values second:
  ```python
  print(type(x), len(x) if hasattr(x, '__len__') else 'scalar')
  print(x[:3] if hasattr(x, '__getitem__') else x)
  ```
- For Brep/Curve/Mesh objects, `.IsValid` and `.IsValidWithLog(out log)` are your friends — they tell you if the geometry is even well-formed before you operate on it.

## API gotchas worth flagging

- `Curve.DuplicateCurve()` returns a **copy**, not the same instance. Don't expect `is` comparisons to work.
- Many RhinoCommon methods return `Curve` or `Brep` objects that may be **null** on failure — check `if result is None:` before using.
- `Brep.CreateBooleanUnion` returns an **array** of Breps (could be empty). Don't assume length 1.
- Tolerances matter: most boolean/intersection ops need `doc.ModelAbsoluteTolerance`. Don't hardcode `0.001`.

## When in doubt

Tell the user to consult the official docs:
- RhinoCommon: https://developer.rhino3d.com/api/rhinocommon/
- Grasshopper SDK: https://developer.rhino3d.com/api/grasshopper/

Do not fabricate method signatures. If you're not sure a method exists or what its parameters are, say so and point to the docs.
