# agy-skills

Curated [Google Antigravity](https://antigravity.google/docs/skills/) agent skills stored under `.agents/skills/` so they auto-load in remote and local Antigravity sessions when this repository is attached or opened.

Sources (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for upstream MIT / CC-BY-4.0 licenses and notices):
- [rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills) (commit `d6dfede`) — 15 skills
- [obra/superpowers](https://github.com/obra/superpowers) v7.1.0 (commit `522986d`) — 15 skills
- [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) (commit `9dd1234`) — 18 skills
- [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) (commit `bf43556`) — 1 skill
- [AustinZ21/cinematic-skills](https://github.com/AustinZ21/cinematic-skills) (commit `0e5b3fe`) — 2 skills
- [khirendra03/antigravity-project-audit-framework](https://github.com/khirendra03/antigravity-project-audit-framework) v1.1.0 (commit `b4c8af2`) — 5 skills
- [heydamir/unslop](https://github.com/heydamir/unslop) (commit `86c7e48`, CC-BY-4.0) — 1 skill
- [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) (commit `1a49b22`) — 1 skill
- [backnotprop/pstack](https://github.com/backnotprop/pstack) (commit `b5c32a3`) — 5 skills
- [DannyMac180/skills](https://github.com/DannyMac180/skills) (`slop-editor`, commit `c664d65`) — 8 skills
- [wondelai/skills](https://github.com/wondelai/skills) (commit `b42b7c3`) — 6 skills
- [arjun988/blender-skills](https://github.com/arjun988/blender-skills) (Lite pack, commit `7867ac6`) — 19 skills

## Included Skills (96)

### From `rmyndharis/antigravity-skills` (15)

#### Skill Manager (1)
| Skill | Summary |
| :--- | :--- |
| [`antigravity-skills-manager`](.agents/skills/antigravity-skills-manager/SKILL.md) | Search, install, update, and list skills from the Antigravity Skill Vault via npm CLI. |

#### `core-dev` Bundle (10)
| Skill | Summary |
| :--- | :--- |
| [`api-design-principles`](.agents/skills/api-design-principles/SKILL.md) | REST and GraphQL API design principles, checklists, and reference guides. |
| [`architecture-patterns`](.agents/skills/architecture-patterns/SKILL.md) | Clean Architecture, Hexagonal Architecture, and Domain-Driven Design patterns. |
| [`backend-architect`](.agents/skills/backend-architect/SKILL.md) | Scalable API, microservices, and distributed systems architecture guidance. |
| [`code-refactoring-refactor-clean`](.agents/skills/code-refactoring-refactor-clean/SKILL.md) | Refactoring with clean code and SOLID design principles. |
| [`code-review-excellence`](.agents/skills/code-review-excellence/SKILL.md) | Structured, constructive code review practices. |
| [`debugger`](.agents/skills/debugger/SKILL.md) | Systematic debugging for errors, test failures, and unexpected behavior. |
| [`error-handling-patterns`](.agents/skills/error-handling-patterns/SKILL.md) | Exceptions, Result types, error propagation, and graceful degradation. |
| [`frontend-developer`](.agents/skills/frontend-developer/SKILL.md) | React, Next.js, responsive layouts, state management, and performance. |
| [`git-advanced-workflows`](.agents/skills/git-advanced-workflows/SKILL.md) | Rebasing, cherry-picking, bisect, worktrees, and reflog recovery. |
| [`test-automator`](.agents/skills/test-automator/SKILL.md) | Test automation frameworks, CI/CD integration, and quality engineering. |

#### Web & UI Selection (4 additional)
| Skill | Summary |
| :--- | :--- |
| [`javascript-pro`](.agents/skills/javascript-pro/SKILL.md) | Modern JavaScript (ES6+, async patterns, browser/Node APIs). |
| [`ui-ux-designer`](.agents/skills/ui-ux-designer/SKILL.md) | Interface designs, wireframes, design tokens, and design systems. |
| [`ui-visual-validator`](.agents/skills/ui-visual-validator/SKILL.md) | Visual UI testing, screenshot analysis, and design-system validation. |
| [`wcag-audit-patterns`](.agents/skills/wcag-audit-patterns/SKILL.md) | WCAG 2.2 accessibility auditing and remediation guidance. |

*(Note: `frontend-developer` is part of both `core-dev` and the Web & UI selection and is included once.)*

### From `obra/superpowers` v7.1.0 (15)

| Skill | Summary |
| :--- | :--- |
| [`brainstorming`](.agents/skills/brainstorming/SKILL.md) | Design exploration and planning before creative work or feature implementation. |
| [`diagnosing-superpowers`](.agents/skills/diagnosing-superpowers/SKILL.md) | Diagnose session issues (repeated work, ignored plans, stumbles, skill misses) and build bug reports. |
| [`dispatching-parallel-agents`](.agents/skills/dispatching-parallel-agents/SKILL.md) | Coordinate 2+ independent tasks with parallel subagents. |
| [`executing-plans`](.agents/skills/executing-plans/SKILL.md) | Execute implementation plans inline in the current session. |
| [`finishing-a-development-branch`](.agents/skills/finishing-a-development-branch/SKILL.md) | Guide integration decisions once implementation and tests are complete. |
| [`receiving-code-review`](.agents/skills/receiving-code-review/SKILL.md) | Evaluate and verify code review feedback rigorously before applying changes. |
| [`requesting-code-review`](.agents/skills/requesting-code-review/SKILL.md) | Request and structure code reviews after tasks or before merging. |
| [`subagent-driven-development`](.agents/skills/subagent-driven-development/SKILL.md) | Execute implementation plans using isolated subagents and review loops. |
| [`systematic-debugging`](.agents/skills/systematic-debugging/SKILL.md) | Root-cause tracing and defense-in-depth debugging before proposing fixes. |
| [`test-driven-development`](.agents/skills/test-driven-development/SKILL.md) | Red-green-refactor TDD workflow before writing implementation code. |
| [`using-git-worktrees`](.agents/skills/using-git-worktrees/SKILL.md) | Ensure isolated feature workspaces via native tools or git worktrees. |
| [`using-superpowers`](.agents/skills/using-superpowers/SKILL.md) | Skill discovery and invocation discipline (includes Antigravity tool mapping). |
| [`verification-before-completion`](.agents/skills/verification-before-completion/SKILL.md) | Require verified command output before claiming work is complete or passing. |
| [`writing-plans`](.agents/skills/writing-plans/SKILL.md) | Write structured multi-step implementation plans from specs before coding. |
| [`writing-skills`](.agents/skills/writing-skills/SKILL.md) | Author, edit, and test agent skills before deployment. |

### From `CloudAI-X/threejs-skills` (18)

| Skill | Summary |
| :--- | :--- |
| [`threejs-animation`](.agents/skills/threejs-animation/SKILL.md) | Keyframe, skeletal, morph-target, and procedural animation with clip blending (WebGL / WebGPU & TSL). |
| [`threejs-asset-pipeline`](.agents/skills/threejs-asset-pipeline/SKILL.md) | Inspect, validate, and shrink glTF assets with `gltf-transform`, Draco, meshopt, and KTX2. |
| [`threejs-audio`](.agents/skills/threejs-audio/SKILL.md) | Background music, positional 3D audio, autoplay handling, fades, and audio-reactive visuals. |
| [`threejs-exporters`](.agents/skills/threejs-exporters/SKILL.md) | Browser export to glTF/GLB, STL, USDZ, OBJ, PLY, HDR render targets, and screenshots. |
| [`threejs-fundamentals`](.agents/skills/threejs-fundamentals/SKILL.md) | Scene, camera, renderer, tone mapping, animation loop, transforms, and cleanup (WebGL / WebGPU & TSL). |
| [`threejs-geometry`](.agents/skills/threejs-geometry/SKILL.md) | Built-in shapes, 3D text, vertex buffers, merging, instancing, batching, point clouds, and lines. |
| [`threejs-interaction`](.agents/skills/threejs-interaction/SKILL.md) | Raycasting, camera controls, transform gizmos, drag, hover, and box selection. |
| [`threejs-labels`](.agents/skills/threejs-labels/SKILL.md) | Flat/3D DOM overlays, canvas-text sprites, occlusion, hotspots, and embedded HTML/iframes. |
| [`threejs-lighting`](.agents/skills/threejs-lighting/SKILL.md) | Physical light units, shadow maps, HDR environment lighting, light probes, and shadow tuning. |
| [`threejs-loaders`](.agents/skills/threejs-loaders/SKILL.md) | Loading glTF (Draco/meshopt/KTX2), models, textures, HDR/EXR environments, progress, and disposal. |
| [`threejs-materials`](.agents/skills/threejs-materials/SKILL.md) | Unlit, diffuse, specular, PBR, toon, point, line, and WebGPU/TSL node materials. |
| [`threejs-performance`](.agents/skills/threejs-performance/SKILL.md) | Render stats, draw-call reduction, merging, instancing, LOD, shadow cost, and GPU compute particles. |
| [`threejs-physics`](.agents/skills/threejs-physics/SKILL.md) | Rapier rigid bodies, colliders, fixed-step loops, collision events, ray casts, and character controllers. |
| [`threejs-postprocessing`](.agents/skills/threejs-postprocessing/SKILL.md) | Composer pass chains, bloom, DOF, AO, color grading, and WebGPU/TSL post-processing. |
| [`threejs-react-three-fiber`](.agents/skills/threejs-react-three-fiber/SKILL.md) | React Three Fiber & drei renderer setup, JSX scene graph, hooks, events, and adaptive performance. |
| [`threejs-shaders`](.agents/skills/threejs-shaders/SKILL.md) | Custom GLSL vertex/fragment shaders, uniforms, shader chunks, extending materials, and TSL porting. |
| [`threejs-textures`](.agents/skills/threejs-textures/SKILL.md) | Image loading, color spaces, UV transforms, cubemaps, HDR/KTX2, render targets, and texture memory. |
| [`threejs-webxr`](.agents/skills/threejs-webxr/SKILL.md) | VR/AR WebXR sessions, camera rigs, controllers/hands, grabbing, teleporting, and surface placement. |

### From `Moh4696/cinematic-skill` (1)

| Skill | Summary |
| :--- | :--- |
| [`cinematic-film`](.agents/skills/cinematic-film/SKILL.md) | Narrated code-generated cinematic films with continuous camera moves, timed voiceover, sound effects, and captions. |

### From `AustinZ21/cinematic-skills` (2)

| Skill | Summary |
| :--- | :--- |
| [`shot-director`](.agents/skills/shot-director/SKILL.md) | Plan, prompt, and critique shots like a director (22 camera moves, prompt templates, cheat sheets, failure checklist). |
| [`still-to-film`](.agents/skills/still-to-film/SKILL.md) | Turn still images into cinematic films using depth-parallax WebGL shots, optional Blender CG inserts, grading, and QA. |

### From `khirendra03/antigravity-project-audit-framework` v1.1.0 (5)

*(Skills only — the standalone repo's read-only `AGENTS.md`, rules, and helper scripts are intentionally kept separate so normal coding sessions stay writable.)*

| Skill | Summary |
| :--- | :--- |
| [`controlled-fix`](.agents/skills/controlled-fix/SKILL.md) | Implement only explicitly approved audit finding IDs with minimal diffs, regression tests, and honest verification. |
| [`full-project-audit`](.agents/skills/full-project-audit/SKILL.md) | Coordinate a read-only multi-specialist audit for bugs, security, data-integrity, and prioritized improvements. |
| [`project-discovery`](.agents/skills/project-discovery/SKILL.md) | Build a read-only inventory and architecture profile of an unfamiliar repository before auditing it. |
| [`release-readiness`](.agents/skills/release-readiness/SKILL.md) | Evaluate release go/no-go readiness without tagging, publishing, or deploying. |
| [`security-audit`](.agents/skills/security-audit/SKILL.md) | Defensive read-only security and dependency review (trust boundaries, injection, secrets metadata, lockfiles). |

### From `heydamir/unslop` (1) — CC BY 4.0

| Skill | Summary |
| :--- | :--- |
| [`unslop`](.agents/skills/unslop/SKILL.md) | Redesign generic AI-looking UI into characterful interfaces (spacing, color, icons, copy, type, layout, motion). |

### From `dickwu/apple-design-skill` (1)

| Skill | Summary |
| :--- | :--- |
| [`apple-design`](.agents/skills/apple-design/SKILL.md) | Review, audit, and build iOS, macOS, and cross-platform UIs against Apple's Human Interface Guidelines. |

### From `backnotprop/pstack` (5)

| Skill | Summary |
| :--- | :--- |
| [`architect`](.agents/skills/architect/SKILL.md) | Sketch types, signatures, and module structure before coding and stay aligned during implementation. |
| [`benchmark-checklist`](.agents/skills/benchmark-checklist/SKILL.md) | Vet performance measurements (limiters, repeatability, tuning, errors) before reporting or acting on numbers. |
| [`blast-radius`](.agents/skills/blast-radius/SKILL.md) | Trace what a change could break beyond the diff and verify safety by running real code. |
| [`statechart`](.agents/skills/statechart/SKILL.md) | Check TLA+ models with TLC or Lean 4 proofs and visualize counterexamples/proof graphs in Mermaid. |
| [`technical-writing`](.agents/skills/technical-writing/SKILL.md) | Diátaxis structure, Google developer style, STE instructions, and Global English technical-writing standard. |

### From `DannyMac180/skills` (`slop-editor`, 8)

| Skill | Summary |
| :--- | :--- |
| [`slop-editor`](.agents/skills/slop-editor/SKILL.md) | Route a writing piece to the right `slop-editor` editing stage. |
| [`slop-think`](.agents/skills/slop-think/SKILL.md) | Clarify what you are trying to say, to whom, and why before drafting prose. |
| [`slop-outline`](.agents/skills/slop-outline/SKILL.md) | Explore 3–4 distinct structural outlines before writing a draft. |
| [`slop-cold-read`](.agents/skills/slop-cold-read/SKILL.md) | Critique a draft as a cold first reader without rewriting it. |
| [`slop-cut`](.agents/skills/slop-cut/SKILL.md) | Audit a draft against the -10% rule, flagging hedges, filler, and dead weight. |
| [`slop-play`](.agents/skills/slop-play/SKILL.md) | Apply playful literary lenses to break flat, uniform phrasing. |
| [`slop-short`](.agents/skills/slop-short/SKILL.md) | Edit short-form posts for clarity, pull, compression, and voice. |
| [`slop-variations`](.agents/skills/slop-variations/SKILL.md) | Generate five distinct variations of a clunky sentence or paragraph. |

### From `wondelai/skills` (6)

| Skill | Summary |
| :--- | :--- |
| [`ddia-systems`](.agents/skills/ddia-systems/SKILL.md) | Database choice, sharding, replication, consistency, and distributed-data trade-offs. |
| [`design-everyday-things`](.agents/skills/design-everyday-things/SKILL.md) | Affordances, signifiers, feedback, conceptual models, and error-prevention UX principles. |
| [`refactoring-ui`](.agents/skills/refactoring-ui/SKILL.md) | Visual hierarchy, spacing, contrast, color, and layout fixes for web interfaces. |
| [`release-it`](.agents/skills/release-it/SKILL.md) | Timeouts, retries, health checks, circuit breakers, zero-downtime deploys, and stability patterns. |
| [`ux-heuristics`](.agents/skills/ux-heuristics/SKILL.md) | Usability audits, severity ranking, navigation/form checks, and flow evaluations. |
| [`web-typography`](.agents/skills/web-typography/SKILL.md) | Font pairing, sizing, line height, loading performance, and web readability. |

### From `arjun988/blender-skills` (Lite pack, 19)

| Skill | Summary |
| :--- | :--- |
| [`asset-optimization`](.agents/skills/asset-optimization/SKILL.md) | Validate and optimize polycount, topology, UV efficiency, materials, and naming. |
| [`blender-director`](.agents/skills/blender-director/SKILL.md) | Plan Blender asset pipelines and coordinate disciplines. |
| [`blender-modeler`](.agents/skills/blender-modeler/SKILL.md) | Core Edit Mode, modifiers, collections, precision modeling, and scene organization. |
| [`character-artist`](.agents/skills/character-artist/SKILL.md) | Anatomy, stylization, facial topology, clothing, hair, and animation-ready meshes. |
| [`environment-artist`](.agents/skills/environment-artist/SKILL.md) | Modular kits, buildings, terrain, vegetation, architecture, and composition. |
| [`export-pipeline`](.agents/skills/export-pipeline/SKILL.md) | Export to FBX, glTF, OBJ, USD, and Alembic with clean scale, pivots, and normals. |
| [`hard-surface`](.agents/skills/hard-surface/SKILL.md) | Hard-surface modeling for mechanical, architectural, vehicle, and sci-fi assets. |
| [`lighting`](.agents/skills/lighting/SKILL.md) | Three-point, HDRI, volumetric, rim, and mood lighting in Blender. |
| [`lookdev`](.agents/skills/lookdev/SKILL.md) | Iterative material, lighting, camera, and screenshot comparison loop. |
| [`materials`](.agents/skills/materials/SKILL.md) | PBR and stylized materials for metal, wood, concrete, fabric, glass, and weathering. |
| [`prop-artist`](.agents/skills/prop-artist/SKILL.md) | Everyday and hero prop modeling, furniture, tools, and kitbash parts. |
| [`qa-review`](.agents/skills/qa-review/SKILL.md) | Viewport screenshot QA, validation checklists, naming audits, and ship/no-ship gates. |
| [`realistic-style`](.agents/skills/realistic-style/SKILL.md) | Photorealistic art direction, photogrammetry cleanup, real-world scale, and PBR fidelity. |
| [`rendering`](.agents/skills/rendering/SKILL.md) | Cycles and Eevee sampling, denoising, camera setup, passes, and color management. |
| [`retopology`](.agents/skills/retopology/SKILL.md) | Low-poly, quad-dominant retopology with clean edge loops for animation. |
| [`sculpting`](.agents/skills/sculpting/SKILL.md) | Dyntopo, multiresolution, brushes, alphas, and organic/hard-surface detailing. |
| [`stylized-style`](.agents/skills/stylized-style/SKILL.md) | Shape language, exaggeration, color harmony, NPR shading, and hand-painted assets. |
| [`texture-workflow`](.agents/skills/texture-workflow/SKILL.md) | Atlases, AO/curvature/normal/roughness baking, decals, and memory optimization. |
| [`uv-workflow`](.agents/skills/uv-workflow/SKILL.md) | Seam placement, UV packing, texel density, UDIM, and lightmap UVs. |

## Related References (Not Bundled)

These repositories are linked rather than copied into `.agents/skills/`:
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — Curated collection of 134 website `DESIGN.md` design-system analyses (MIT License; not `SKILL.md` skills).
- [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) — Already provided by Antigravity's connected `gemini-api` plugin (Apache 2.0).
- [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) — Requires the owner-installed `100x CLI 0.2.1` binary (MIT License).
- [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) — 2D game-sprite suite (`220 MB` repo including `src/`; MIT License).
- [doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director) — Stickman animation skill (`782 MB` bundled media inside `skills/`; MIT License).

## Usage

### Remote / Cloud Projects
Attach `khirendra03/agy-skills` to a project in Antigravity so skills in `.agents/skills/` load automatically in remote conversations.

### Local Global Install (Desktop App / IDE / CLI)
Clone this repo and copy the skill folders to your global Antigravity skills directory:

```bash
git clone https://github.com/khirendra03/agy-skills.git
mkdir -p ~/.gemini/config/skills
cp -R agy-skills/.agents/skills/* ~/.gemini/config/skills/
```

### Add to a Specific Project
```bash
mkdir -p <project-root>/.agents/skills
cp -R agy-skills/.agents/skills/<skill-name> <project-root>/.agents/skills/
```

### Manual Upload
Any individual folder under `.agents/skills/<skill-name>/` can be uploaded directly via **Customizations > Skills** in the Antigravity UI.

### Native CLI Plugin Option for Superpowers
If you prefer managing Superpowers independently via the Antigravity CLI, you can also install it directly from upstream:

```bash
agy plugin install https://github.com/obra/superpowers
```
