---
name: xxd-panel-412
description: "XXD Panel 412｜Bright Linework Guide: keeps the photograph in the upper half and turns its subject and characteristic objects into a Japanese editorial illustration in the lower half. Rounded, uniform-weight black outlines shape simplified forms arranged frontally on a flat-coloured band; hard-edged fills, white spaces inside the lines and small touches of vivid colour keep the drawing clear. A thin rounded frame, a large geometric title, leader-line labels, tiny vertical side text and an exhibit caption organise the design, with the subject overlapping the title's feet. Colours come from the photograph in a high-key, vivid palette with strong black-and-white contrast. Text may be in any language; Chinese is in simplified characters. Outputs PNG top-bottom comparisons or design-only images from one photo or a folder. Use when the user invokes xxd-panel-412 or asks for a bright monoline guide-map illustration with a framed title and labels from a photo."
---

# XXD Panel 412

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph's true photographic look. In the lower half, distil the subject and characteristic objects into rounded, minimal large shapes, lined up frontally on one flat-coloured band against a bright neutral white ground. Use round-capped, uniform-weight black linework, hard-edge flat colour and white left inside the lines; the shapes rely on black outlines alone, with no shading, and vivid colours touch only small objects. Take hues from the photograph while keeping a high-key, vivid tone and strong black-and-white contrast. Let the subject overlap the feet of the title letters. Enclose the lower design with a thin black rounded frame; balance the title above the group, with the image and type filling most of the area and narrow margins. Place the largest heavy geometric block title at the upper left inside the frame, naming a concrete object or place in the photo. Add leader-line labels beside the subject, tiny vertical text outside both sides of the frame, and one exhibit-label caption below it. Keep the lettering like a guide map, rational and witty, and do not add musings. Text may be in any language; Chinese, when used, is in simplified characters. Reject shading on the outlined subjects, colours beyond the photo-derived vivid palette and small-object accents, reflective captions, and text that does not serve the guide-map layout.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-412/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-412-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
