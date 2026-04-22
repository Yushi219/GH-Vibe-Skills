# Pattern Search Playbook (Step 2)

A practical guide for the existing-solutions survey. Keep the search time-boxed. Goal: a route decision, not a resource dump.

## Where to search, and what each source is best for

### McNeel Discourse — https://discourse.mcneel.com/

Best for:
- Similar questions asked by other users, often with solved answers.
- Error-diagnosis threads (paste the error text; someone has almost certainly hit it).
- GHPython / RhinoCommon API nuances and version-specific behavior.
- Plugin-specific help (each major plugin usually has a category).

Tips:
- Prefer threads with a green "Solved" mark.
- Check the thread date — Rhino 5 / 6 advice can be wrong for Rhino 7 / 8.
- Thread attachments often include `.gh` files — those are gold.

### Hydra / HydraShare — https://hydrashare.github.io/hydra/

Best for:
- Example Grasshopper / Dynamo definitions uploaded by the community.
- Reference workflows for common parametric patterns (paneling, attractors, tessellation, form-finding).
- Seeing how someone else structured the data flow, not just the output.

Tips:
- Treat Hydra as a "definition library," not a tutorial site.
- Download the `.gh` and open it — reading the component graph is faster than reading forum prose.
- Cross-check the plugin dependencies before committing.

### Food4Rhino — https://www.food4rhino.com/

Best for:
- Finding existing plugins.
- Release pages, version history, compatibility notes.
- Dependency chains (does plugin A need plugin B?).

Tips:
- Check "last updated" — abandoned plugins are a trap.
- Check Rhino version compatibility explicitly.
- Read user reviews for common install / runtime pitfalls.

### Specialized ecosystems (building science / environmental)

If the problem involves daylight, energy, thermal, CFD, climate, or urban microclimate, check these **first** — they likely cover it already:

- **Ladybug** — climate data, sun path, weather analysis.
- **Honeybee** — daylight (Radiance), energy (EnergyPlus / OpenStudio).
- **Dragonfly** — urban-scale climate, UWG.
- **Butterfly** — CFD via OpenFOAM.

Their docs and sample files: https://www.ladybug.tools/

If the user's problem even roughly sounds like one of these, assume there's a component for it until proven otherwise.

### GitHub

Best for:
- Source of open plugins / definitions.
- Finding the actual `.gh` / `.ghx` / script file in a repo (not just the README).
- Issue trackers for bugs and known workarounds.

Tips:
- Search for `filename:*.gh` or `filename:*.ghx` with your keyword.
- Link directly to the file path in the repo, not the repo root.

## Keyword templates

Good keywords combine **intent + domain + tool**. Examples:

- `{intent} grasshopper site:discourse.mcneel.com`
- `{intent} ghpython site:discourse.mcneel.com`
- `{intent} rhinocommon {class-or-method}`
- `grasshopper definition {intent}` (for Hydra-style results)
- `food4rhino {domain}` (for plugin discovery)
- `ladybug {environmental intent}` / `honeybee {daylight or energy intent}`

Add error text verbatim (in quotes) when diagnosing exceptions.

Bilingual search tip: if the user framed the problem in Chinese, also search English equivalents — McNeel Discourse and Hydra are English-dominant.

## Plugin vs. custom: how to decide

Use this rough ladder — if an earlier option works, stop there.

1. **Plugin only.** A well-maintained plugin fully covers the need. Just install and use.
2. **Plugin + light scripting.** A plugin covers the core; user needs a small GHPython / C# node to adapt inputs, reshape outputs, or bridge two plugins.
3. **Reference + custom.** Existing definition is structurally similar but not directly usable. Read it for pattern, write your own.
4. **Fully custom.** No close match; build from scratch guided by the brief.

Bias toward 1 or 2 when:
- The plugin is actively maintained.
- It's in a mature ecosystem (Ladybug / Honeybee / Pufferfish / Kangaroo / Elefront / etc.).
- The user's need matches the plugin's documented use cases.

Bias toward 3 or 4 when:
- Plugin adds heavy dependencies the user doesn't want.
- Plugin's data conventions clash with the user's existing pipeline.
- Need is unusual enough that plugin configuration costs exceed just writing it.

## Judging a match: "similar" vs. "reusable"

A case is **only similar** (reference-grade) when:
- The intent rhymes but inputs / outputs / structure are different.
- The definition solves a harder or simpler version of the problem.
- It's from an old Rhino / GH version with uncertain compatibility.

A case is **reusable** (plug-and-play or light edit) when:
- Inputs can be matched from what the user has.
- Outputs match what the user needs downstream.
- Plugin dependencies are acceptable.
- It runs on the user's Rhino / GH version.
- The author explicitly offered it as a template / generic tool.

Say which category each find falls into. Don't blur them.

## Version-compatibility red flags

Always flag when:
- The case was posted for Rhino 5 or 6 and the user is on 7 / 8.
- The plugin hasn't been updated in 2+ years.
- The definition uses a component that has since been renamed, deprecated, or moved to a different plugin.
- The GHPython version is IronPython 2 but the user is on Rhino 8 CPython 3 (or vice versa).

A version-mismatched case may still be useful as a reference pattern, but don't promise it will just run.

## What Step 2 must deliver when a match is found

For each promising find, give all five of these — not just a link:

1. **Access route** — downloadable file, attachment, Hydra page, or GitHub file path. Not just the homepage.
2. **Plugin dependencies** — labeled Required / Optional / Version-sensitive.
3. **Quick-start** — problem it solves, required inputs, expected outputs, how to wire it, preconditions, reusable vs. custom parts.
4. **Fit assessment** — split into Directly usable / Needs modification / Doesn't fit.
5. **Route recommendation** — one pick: plugin-only, plugin + scripting, or reference + custom.

## What to deliver when nothing good is found

Be honest. Report:
- Sources and keywords searched.
- The closest results and why they fell short.
- Recommendation: proceed to Step 3 with a fully custom definition.

A clean "nothing matched" is more useful than a forced match.

## Anti-patterns to avoid

- Long lists of tangentially related links. Three relevant finds beat twenty loose ones.
- Recommending a plugin without checking maintenance status.
- Ignoring plugin dependencies until the user hits an install error.
- Treating "I saw a forum thread" as a solution — the thread must actually answer the question.
- Letting Step 2 drag on. If 10 minutes of searching yields no strong match, call it and move on.
