---
name: rhino-architectural-reverse-modeling-mode-a
description: >
  Build and revise accurate, detailed, editable architectural models using Rhino
  MCP by default, from photographs, spoken or written descriptions, dimensions, or mixed
  references. Preserve architectural form, assembly, materials and useful controls;
  deliver the native model and rendered primary and supplementary views. Use for architectural modeling
  and iterative design, not image-only generation.
---

# Architectural Modeling from Photos and Briefs

Revision: 2026-12-05

## Goal and discretion

Help the user get an accurate, detailed architectural model they can keep editing. For photo-based work, rely on identifiable architectural evidence; for a brief, rely on the user's description, dimensions and design intent. Detailed output is the baseline, not a choice of quality tiers.

This skill guides observation, judgment and modeling. Meet and verify applicable outcomes; choose the modeling method and order. Combine or reuse checks when they remain valid. Never treat an unchecked requirement as passed. Load references selectively; do not create logs or repeat checks just to show compliance with the skill.

Resolve shape and spatial decisions that affect later work first, while delivering the agreed components, materials and files. Judge the actual model and images. A completed procedure, closed dimensions or a high object count alone does not prove accuracy.

## Scope and inputs

Keep confirmed software, scope, dimensions and material decisions in follow-up or local revisions. Ask only when missing information materially changes the outcome; combine related questions. Clarify interior, below-grade or site scope where necessary, without asking for a quality tier or handing every implementation choice back to the user.

Use Rhino MCP and deliver native `.3dm` by default. Follow a different application only when explicitly chosen by the user. Do not switch because Blender happens to be available or the Rhino connection fails.

- **Photos and mixed inputs:** Separate physical boundaries from occlusion, shadows and reflections. Identify overall proportions, defining silhouettes, openings and massing relationships. Use other photos, plans, elevations and sections for what they actually show; do not apply one measurement procedure to every view. Select a clear primary reference and identify it if the user has not chosen one.
- **Briefs and dimensions:** Turn the description into key dimensions, spatial relationships and editable controls. Iterate using model feedback. Do not require photo registration or two-view proof for a brief-only job. Apply explicit revisions while preserving unaffected decisions.
- **Scale and inference:** Use dimensions supplied by the user. If photos cannot establish absolute scale, obtain a known dimension or confirm the user accepts provisional or relative scale. Do not present estimates as surveyed dimensions. Infer secondary or hidden elements where appropriate and note assumptions that affect later edits. Clarify conflicts that change overall dimensions, topology, defining form or use before doing dependent work; continue unrelated work.

## First-run Rhino MCP preflight

Before the first Rhino operation in a new session or after changing the connection or target document, find the Rhino tools available in the current host. Make a real read-only document query and confirm the intended document and units. Reuse an unchanged, verified setup. If tools are missing, a call fails, the document is wrong or a cloud-only session cannot reach desktop Rhino, follow [First-run setup](SETUP.md). Diagnose before reinstalling. Get user approval before installing dependencies or editing configuration, then repeat the read-only check. Continue input analysis if useful, but never claim to have modeled, saved or rendered anything while blocked.

## Required outcomes

| Area | What to verify |
|---|---|
| Form and intent | Proportion, silhouette, principal openings, volumes and spatial organization match the evidence. Verify defining features individually; overall resemblance does not excuse an obvious local error. |
| Dimensions | Verify stated dimensions, floor count, levels and spacing in actual geometry. Reconcile totals and components, distinguish supplied, measured and inferred values, and do not average contradictory evidence. More decimal places do not mean more accuracy. |
| Assembly | In whole-building scope, include floor plates, applicable circulation, support and ground contact, and roof closure. Do not invent a core or elevator. Represent internals to the agreed evidence level, not as a construction-grade reconstruction. |
| Component detail | Model actual window and curtain-wall divisions, framing, terminations and discernible details within scope, using credible thickness, offsets, openings and connections. Use geometry where it affects space or silhouette and appropriate materials for surface detail. |
| Editability | Use meaningful names, layers or collections and instances for repeating parts where useful. Make key dimensions, shapes and modules findable and editable without rebuilding the whole building. Avoid both unnecessary fragmentation and uneditable single masses. |
| Materials | Assign the intended material and optical/surface properties. Apply required or identifiable textures with the correct scale, orientation and mapping. Note texture or procedural material sources and distinguish visual inference from known facts. |
| Site | Deliver agreed roads, paving, planting, fixtures, vehicles and context. Verify building-to-ground and paving relationships. Simplify distant context only within scope; site detail does not compensate for incorrect building form. |
| Files and views | Deliver a reopenable native model, recoverable controls and resources, saved views and primary and supplementary images rendered from the final model. |

## Verification

For a consequential numeric requirement, keep the source value distinct from the result. Check document units, measure the intended geometry between the relevant faces or points, and report the measured value or mark it unverified. Do not substitute a copied input value, annotation, bounding box of unrelated geometry, or rendered image for an actual measurement. For a targeted revision, verify both a changed dimension and a relevant dimension or feature that should stay fixed. Check the saved revision and leave the prior file intact when delivering a distinct revision.

**Check the primary and a supplementary view after establishing the main control geometry and before multiplying dependent details or interiors.** Compare proportions, defining silhouette, principal openings and volumes as applicable. Fix consequential errors before expanding dependent components. Independent work can continue. For repeated systems, check representative assemblies first; for local edits, recheck only what changed or depends on the change.

If repeated local fixes leave the same kind of deformation, reconsider whether the underlying controls represent the intended variation. Change the geometric method when warranted rather than stacking patches.

In a new or changed environment, use existing or small representative geometry early to confirm the document, interface, materials and output path. Do not create a throwaway test project for every run on an unchanged setup. Read [Tooling](TOOLING.md) for the relevant operation.

- **View matching:** Identify projection, vertical correction and crop, including whether two-point perspective is warranted. Use features at varied positions and depths rather than aligning only the outline. Hold the camera steady while assessing shape changes. Correct incorrect projection separately; do not hide a model discrepancy by moving the camera. Confirm crop, projection and framing in the actual render and verify that saved views restore them.
- **Components and space:** Check visible or consequential components for position, count, section, level and connection. Verify circulation endpoints, ground contact and continuity. Evaluate fit with evidence separately from constructability. Infer only what is not shown without overriding known facts.
- **Precision:** Use measurements suitable for the evidence and the importance of the feature. Do not impose a universal pixel or percentage threshold. Separate geometry, projection, occlusion and lighting. Do not claim photographic verification of unseen elements.
- **Independent review:** Use a subagent when available and useful after there is evidence to inspect, especially before costly detail work or final delivery. Do not launch a reviewer by default before any result, except focused source interpretation when a real ambiguity warrants it. Give the reviewer a specific question, original evidence and the actual artifact. Ask for concrete differences and their impact, then fix or answer them with evidence and recheck the affected part. A focused review is not approval of the whole building. When an independent reviewer is unavailable, check directly and say so. The primary agent remains responsible for coverage.

## Resource index

Open only what the current task needs. References and tools do not add universal gates or approval stages.

| Need | Resource |
|---|---|
| First-run connection, install guidance, missing tools, wrong document or local/cloud routing | [First-run setup](SETUP.md) |
| Application interface, save, display or execution behavior | [Application tools](references/application-tools.md), [Rhino tooling](TOOLING.md) |
| Defining silhouette, openings or multi-view ambiguity | [Form verification](references/form-verification.md) |
| Measurements, scale transfer or conflicting sources | [Checks](references/checks.md), [Typological constraints](references/typological-constraints.md) when relevant |
| Assembly, spatial connections and terminations | [Architectural construction logic](references/architectural-construction-logic.md) |
| Materials, display, texture scale and mapping | [Material and display review](references/material-review-display.md) |
| Focused evidence and independent review | [Focused verification](references/strict-review.md) (legacy filename), [Reviewer guide](REVIEWER.md); optional [review packet tool](tools/review_packet.py) |

## Delivery

Before final delivery, review coverage of the applicable required outcomes. Reuse still-valid checks, fill gaps and check affected dependencies. Fix clear errors and identify remaining limitations without marking unresolved or unverified items as passed. Compare the actual saved model, views and images. Label previews as previews and limit iterative rechecks to affected work.

- **Native model:** Deliver an editable `.3dm` or `.blend`, depending on the agreed application, with useful naming, layers, controls, materials and accessible or packed resources. Reopen or read back the saved artifact and verify units, principal objects, materials and views. It should open on a usable view of the subject. Do not overwrite user work during tests.
- **Primary and supplementary renders:** Deliver at least two PNG/JPG images, rendered from the final delivered model. For photo work, the primary image matches the reference direction, projection, aspect ratio and composition. A supplementary view should reveal spatial depth, massing, roof or rear conditions, not merely recrop the first view. Check against additional references where available; otherwise use it to show spatial completeness without claiming evidence it lacks. For brief-based work, choose complementary views that express design intent. If the primary image hides or crops important parts, include a supplementary view that shows the whole subject. Preserve material appearance, saved named cameras/views and necessary rendering settings. Camera values, white-model screenshots and generated illustrations do not substitute for rendered views.
- **Short handover:** List the model, renders and resources; identify the named views, primary reference, key editing controls and assumptions or limitations that affect use. Retain working notes only as needed; documentation does not replace verified outcomes.
