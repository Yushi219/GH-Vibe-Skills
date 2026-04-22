# GH Vibe

![GH Vibe](gh-vibe.png)

**A Claude Code / Claude Agent skill that turns AI-assisted parametric scripting into a structured, debuggable, architect-friendly process — not a 500-line code dump.**

GH Vibe is a skill for architects and computational designers who work with **Grasshopper, GHPython, Rhino C#, RhinoCommon**, or the Ladybug Tools ecosystem. Instead of letting Claude just generate one giant script, it walks the conversation through a 7-step flow that keeps the designer in the driver's seat.

## The 7-step flow

1. **Quick Problem Framing** — just enough to steer a good search.
2. **Survey Existing Solutions** — time-boxed scan of McNeel Discourse, Hydra, Food4Rhino, Ladybug/Honeybee/Dragonfly/Butterfly. If something already covers 60–80%, you get a concrete download path, labeled plugin dependencies, a quick-start, a fit assessment, and a single route recommendation.
3. **Define the Problem** — full design brief with Context / Components / Criteria, now informed by what already exists.
4. **Write Pseudocode** — logic first, code second.
5. **Build Incrementally** — simplest workable version first; one module at a time; readable code over clever one-liners.
6. **Debug Systematically** — classify → inspect real data → narrow the range → minimal fix.
7. **Iterate and Refine** — test, observe, ask why, adjust one thing, learn the pattern.

The skill mirrors the user's language (中文问就中文答, English in → English out) and keeps identifiers in English.

## When it triggers

- "帮我写一个 Grasshopper / GHPython / C# 脚本"
- "我想做一个 Rhino / Grasshopper 参数化工具"
- "有没有现成插件 / 别人做过这个吗 / 能不能用 Ladybug / Honeybee"
- "这个 RhinoCommon / Grasshopper 报错怎么修"
- "为什么这个脚本结果是空的 / 不对"
- "帮我拆一下这个工具应该怎么一步步写"
- Same intents in English, or even just a mention of Grasshopper, Rhino, Data Tree, parametric tool, computational design.

## Folder structure

```
gh-vibe/
├── SKILL.md                         # The skill itself
├── README.md                        # This file
├── gh-vibe.png                      # Cover poster
├── references/
│   ├── pattern-search.md            # Step 2 playbook — where to search, how to judge fit
│   ├── design-brief-template.md     # Step 3 template
│   ├── rhinocommon-tips.md          # RhinoCommon / GHPython common traps
│   ├── gh-data-tree.md              # Data Tree / List / Item traps
│   └── debug-checklist.md           # Step 6 systematic debug checklist
└── evals/
    └── evals.json                   # Test prompts used during skill development
```

## Install

### As a local project skill (recommended for now)

Drop the `gh-vibe/` folder into your Claude Code project's `.claude/skills/` directory:

```
<your-project>/
└── .claude/
    └── skills/
        └── gh-vibe/
            ├── SKILL.md
            └── ...
```

### As a global skill

Drop it into `~/.claude/skills/gh-vibe/` (Unix) or `%USERPROFILE%\.claude\skills\gh-vibe\` (Windows) to make it available across all projects.

Restart Claude Code and the skill should be auto-discovered.

## Design principles

- **Simplest workable version first.** Don't lead with the fancy implementation if a short one meets the requirement.
- **Never present a known-inferior implementation first.** No fake teaching detours.
- **Match input strategy to task type.** Pure geometry → typed hints; anything touching layer / attributes / object identity → Guid or `No Type Hint`.
- **Step 2 stays in its lane.** When nothing matches, 2–4 sentence honest summary, then move on.
- **Explain the *why*.** The user is an architect, not a professional developer — transfer judgment, not just code.

## License

MIT.
