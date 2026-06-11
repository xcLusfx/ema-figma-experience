# Figma to EDS Block Migration Plan

> **Note:** This plan requires **Execute mode** to run. The Figma migration uses the Figma design-context tools plus the Figma→EDS migration workflow. The provided design is referenced below as `<FIGMA_URL>`.
>
> `<FIGMA_URL>` = `https://www.figma.com/design/XPEYITTw7olxQZvng7HRyu/Sample-UX?node-id=0-1&p=f`

## Objective

Convert the provided Figma design into an AEM Edge Delivery Services (EDS) block in this **DA / Document Authoring** project. Extract the exact design (layout, styles, design tokens, assets) from the Figma node, generate EDS-ready block code (JS + CSS), author sample content, and visually verify the result against the Figma frame.

## Inputs / Assumptions

- [ ] `<FIGMA_URL>` points to a specific node (`node-id=0-1`) — confirm this is the frame/component to convert (vs. the whole page/file)
- [ ] Figma access is available to the design-context tools (file is reachable)
- [ ] Output is a **single block** unless the frame clearly contains multiple distinct components (then split)
- [ ] Confirm a block name (kebab-case) — defaults to a name derived from the Figma frame title (e.g. `sample-ux`)

## Approach Overview

1. **Read the design** — Pull metadata, screenshot, variable/token definitions, and design context for the target node from Figma.
2. **Model the block** — Decide the block name, content model (what an author edits), and section structure; map Figma styles to project design tokens in `styles/styles.css`.
3. **Generate block code** — Create `blocks/<name>/<name>.js` and `blocks/<name>/<name>.css` (DA project — no `moveInstrumentation` import).
4. **Author sample content** — Create a content document that uses the block so it renders in preview.
5. **Visually verify** — Compare the rendered block against the Figma screenshot; iterate (up to ~3 passes) on CSS for pixel fidelity.

## Checklist

### Phase 0 — Design Extraction
- [ ] Confirm target node and intended block name
- [ ] Fetch Figma metadata for `<FIGMA_URL>` (node tree, frame dimensions)
- [ ] Capture Figma screenshot of the target node (visual reference)
- [ ] Extract Figma variable/token definitions (colors, spacing, typography)
- [ ] Pull full design context (layout, auto-layout, styles) for the node

### Phase 1 — Block Modeling
- [ ] Decide block name (kebab-case) and variant (if any)
- [ ] Define the content model (fields the author edits: text, images, links, etc.)
- [ ] Map Figma tokens → existing project design tokens in `styles/styles.css`; note any new tokens needed
- [ ] Identify reusable existing blocks vs. net-new block

### Phase 2 — Block Implementation
- [ ] Create `blocks/<name>/<name>.css` with extracted styles (use design tokens, `box-sizing: border-box`, modern CSS color syntax)
- [ ] Create `blocks/<name>/<name>.js` decoration (DA project: import only from `aem.js`; no `moveInstrumentation`)
- [ ] Download any Figma image/icon assets into `content/images/` (or `icons/`)
- [ ] Author a sample content file that includes the block for preview

### Phase 3 — Visual Verification
- [ ] Render the block in preview and capture the migrated state
- [ ] Compare migrated block vs. Figma screenshot (layout, spacing, color, typography)
- [ ] Iterate CSS to close visual gaps (up to ~3 refinement passes)
- [ ] Lint block JS/CSS (ESLint clean; stylelint per project rules)

## Artifacts to be Produced

- `blocks/<name>/<name>.js` — block decoration
- `blocks/<name>/<name>.css` — block styles (extracted from Figma)
- New/updated design tokens in `styles/styles.css` (only if a value is reused 2+ times)
- Sample content document using the block
- Figma reference screenshot + migrated screenshot for comparison (saved to `/tmp/`)
- Any downloaded image/icon assets

## Open Questions / Risks

- **Scope of the node** — `node-id=0-1` may be an entire page/frame containing several components; if so, it should be split into multiple blocks (needs confirmation).
- **Token alignment** — Figma values may not map cleanly to existing WKND design tokens; new tokens may be introduced where reused.
- **Fonts** — If the design uses fonts not available in the project, the closest project font (`--body-font-family` / `--heading-font-family`) will be substituted.
- **Pixel fidelity** — Some Figma effects (complex shadows, blends) may need approximation in CSS.

> To proceed, switch to **Execute mode**. Confirm the block name and whether the target Figma node is a single component or a multi-component frame.
