---
name: rhino-architectural-reverse-modeling-mode-a
description: >
  Build and revise accurate, detailed, editable architectural models from photos,
  descriptions, dimensions or drawings. Use Rhino MCP by default. Deliver the
  native model and agreed camera views, with dimensioned drawings when selected.
---

# Architectural reverse modeling

Version 2026-12-07.03

Use the building evidence or the user's design intent to produce a detailed, editable architectural model. Apply the same accuracy standard throughout. Choose construction methods for the building at hand. Combine checks or reuse findings while their evidence and geometry remain valid. Before extending work that depends on a judgment, state its basis and test the current geometry in a way that could reveal an error. Identify the actual feature compared, correct significant mismatches and recheck the affected geometry.

## Establish the brief

Carry forward confirmed decisions on revisions. At the start, resolve these two delivery choices with the user. Ask only for choices still open, together where possible.

- **Which cameras should be delivered?** Agree on the photo, page or viewing direction for each. One specified camera calls for one delivered view. Use additional source views as evidence throughout modeling.
- **Which formal plans, elevations or sections are required?** The user may choose none, specific sheets or a full set. For specific sheets, establish the floor, elevation direction or cut location. Selected sheets require native drawing views and layouts, dimensions, solid cut fills and printed PDFs. Working plans, elevations and sections remain necessary for modeling checks under every choice.

Clarify other missing conditions only when they materially affect the result, such as the extent of interiors, underground work or surroundings. When photos cannot establish absolute scale, obtain a known dimension or agree on provisional scale or relative proportions. Identify dimensions as supplied, measured from a stated source or inferred. Resolve major conflicts about size, topology, form or use before building dependent parts. Continue independent work.

**Use Rhino MCP and deliver a native `.3dm` by default.** Follow an explicit choice of another application. If Rhino MCP is unavailable, check its connection and active document, then report any remaining blocker. Changing applications requires the user's explicit agreement. On a new or changed execution path, use a small amount of representative geometry to check document access, materials, display and output early. For software-specific mechanics, see [Application tools](references/application-tools.md) and [Rhino tooling](TOOLING.md).

## Read and reconcile the sources

Inventory every supplied project file. Read booklets page by page, including text, captions, legends, dimensions and every figure on each page. Locate material with thumbnails, then inspect clear originals at sufficient scale. Consolidate duplicates while retaining page or figure identifiers. For a large set, index the part, source and fact established.

For each part built or changed, find everywhere it appears in photos, drawings and descriptions. Trace the same edge, opening or intersection across directions and floors. Use oblique, rear, close and sectional views to resolve depth and occlusion. Check orientation, floor, date, projection and revision before resolving inconsistent sources. If uncertainty remains, identify the feature, the sources examined and the extent of the inference. Apply what supplementary evidence establishes.

For a spoken, written or dimensional brief, translate intent into dimensions, spatial relationships and editable controls. Iterate from the actual model and update the conditions affected by new instructions. Photo registration requires a corresponding photograph. See [Measurement and evidence](references/checks.md) or [Typological constraints](references/typological-constraints.md) when scale or inference needs further work.

## Choose the controls before subdividing the form

For every component, read the same junction with its neighbors in plan, elevation and section, then check it in perspective or against the site photo. Track a common endpoint, edge or opening. Extract a working view or cut where a junction is hidden. Identify which relationships come from the source and which can only be tested for internal consistency.

Surface fairness is a basic modeling requirement wherever the design calls for a smooth freeform surface. Shape the parent surface so its sections turn smoothly and its curvature varies without unintended ripples, dents or bulges. Preserve intentional ridges, folds and changes of concavity supported by the sources or brief. Treat illustrative markups as design intent unless the user identifies them as measured profiles.

Before panelizing, arraying or populating a building part, explain which spaces, dimensions and junctions govern it, which elements follow them and where a further view or cut is needed. Choose controls independently by part and check their interfaces where systems meet.

| When the evidence shows | Establish | Test before detailing |
|---|---|---|
| A grid, levels and repeated bays | Supported axes, levels and depths, and one bay connecting slab, opening and facade divisions. | Check rhythm and floor relationships in plan, elevation and section. Locate exceptions at ends and transitions. |
| A continuous roof or envelope | Overall rise and fall, ground contacts and opening boundaries. Distinguish actual creases from panel seams and shadows. Shape the whole with shared guide curves or sections before choosing patch boundaries. | Use a fixed oblique or aerial view that reveals depth and sections through changes of curvature. Check where transitions begin and end, continuity across smooth patches and the direction change at actual creases. |
| Folded plates or faceted volumes | Defining vertices, ridges, adjacent planes and the edge shared by each pair. | Check slopes, changes in fold direction and closure of intersections from complementary views, including faces hidden in the principal view. |

Correct controlling geometry first, then update dependent parts. See [Form verification](references/form-verification.md).

## Match cameras and check the evolving model

For each selected reference photograph, match and save a named view as soon as the primary geometry can locate its camera. Check projection, pitch, vertical correction, aspect ratio and crop against stable features distributed across the frame and at different depths. Keep those views fixed for subsequent comparisons.

For photo-based work, compare the actual model with the original photographs **when the primary form is established, before repeating representative assemblies, after changes affecting either, and before delivery**. Check the primary form from the principal and supplementary directions before detailing. At each applicable checkpoint, capture the current model at the corresponding fixed cameras and put the images side by side or overlay them at the same framing. Show the user the comparisons underlying the judgment. Point to specific matches and discrepancies in proportions, defining silhouettes, openings, relative positions and occlusions. Use close-ups or cuts for junctions too small to judge in the full frame. Distinguish geometry, projection, occlusion and illumination. Choose measures appropriate to the evidence and feature. A universal percentage or pixel tolerance cannot establish acceptance.

**If correcting one view breaks another**, hold the cameras fixed. Trace the disputed feature and stable references outside it, distributed across the frame and at different depths. A local discrepancy calls for checking the geometry across views. Cut through the changing region and revise guide curves, sections or patch boundaries if the existing controls cannot express both observed shapes. Recheck every matched camera showing the revised feature or a change in what it hides or reveals before extending dependent work.

Recalibrate a camera only when the independent references outside the disputed feature show a consistent projection error. Retain the original view, save the recalibration under a separate name, test it on the same references and identify the final view used for that photo. If those references are insufficient, consult other photographs, drawings or dimensions. Discuss ambiguity that still affects the main form or use. With a single view or a description, use available cuts, dimensions and spatial relationships and state the limits of the evidence.

## Construct and organize editable assemblies

Build a representative junction before repeating it. Identify the continuous member, the terminating member and any intentional opening or gap. Generate adjoining parts from a common edge, finished face or host opening. Inspect thickness, setbacks, support and termination in close views and actual cuts. Sample both typical and changing locations. Isolate suspect solids, measure gaps, overlaps or protrusions in the saved geometry, and distinguish intended clearances and bearings from errors. Repair the generating boundary and remeasure at the same cuts, including ends and variants.

Model recognizable components as complete assemblies. Check position, number, section, level and connection against evidence. Follow circulation over its full route, width and served levels, including protection, thresholds and support. Where necessary parts are obscured, use compatible editable details, mark the inferred location and basis, and identify unresolved proprietary or concealed details. Assess evidence and construction plausibility separately. For component-specific checks, including stairs, landings, handrails and lifts, see [Architectural construction logic](references/architectural-construction-logic.md).

Decide how to select, control and repeat the first representative assembly. For revisions, inspect the existing layer tree, block definitions and groups, and reuse suitable conventions.

- Use true Rhino parent and child layers organized around visibility and locking. Keep the top level manageable, name objects that share a layer, and put guide curves and sections on switchable control layers.
- Use a named block definition with a stable insertion point for approved types that should change together. Place instances, model real variants separately, and keep individually shaped parts editable.
- Use named groups for assemblies that should be selected together while their members retain individual layers, materials and geometry.

## Review the whole agreed scope

Verify each applicable requirement on the model. A recognizable overall silhouette can still contain a consequential local error.

- **Form and dimensions.** Verify overall proportions, distinguishing local features, openings, masses and spatial organization. Measure explicit dimensions, counts, levels and spacing on the geometry. Reconcile partial and overall dimensions and resolve conflicting evidence at its source.
- **Freeform surface fairness.** Before detailing and again on the saved model, cut neighboring sections through transitions in more than one direction and inspect the surface between them with reflection stripes or a curvature diagnostic. If either check reveals an unsupported irregularity, revise the controlling geometry and repeat the checks and affected camera comparisons before delivery.
- **Assembly and detail.** Within whole-building scope, include floor slabs at each level, applicable circulation, ground contact or supports, and roof closure. Model the interior structure to the agreed extent and evidence. Resolve visible facade divisions, frames, returns, depths, openings and connections. Use geometry for detail affecting silhouette or usable space and materials for fine surface texture.
- **Materials and site.** Assign appropriate optical and surface properties, texture scale, direction and mapping. Record texture or procedural material sources and identify inferred appearances. Build the agreed surroundings and check the building's relationship to terrain and paving. See [Material review](references/material-review-display.md).
- **Editability and presentation.** Locate the controlling dimensions, forms and modules. Confirm that systems, parts and assemblies can be selected and modified, assets resolve, and named views reproduce the agreed renders. Check formal drawings against the selected scope.

Use independent review where it can prevent consequential rework. At intake, delegate source interpretation only for genuine ambiguities. Before developing dependents of a complex form control or repeating a complex junction, give a separate reviewer the source evidence and corresponding model views or cuts. Ask for specific discrepancies, consequences and limits of visibility. Use review at meaningful checkpoints, including final review as warranted, and combine overlapping checks. Recheck corrections or respond with evidence. The model author remains responsible for the entire scope. If delegation is unavailable, check directly and disclose that independent review was unavailable. See [Reviewer instructions](REVIEWER.md), [Focused review](references/strict-review.md) and the optional [review packet helper](tools/review_packet.py).

## Deliver from the final saved model

Return to the original files in page order. Locate every recognizable supplementary detail affecting form or construction, and every user-marked area, in the saved model, its cuts or its actual views. For each agreed photo camera, compare the final base render with its original. Include foreground and background relationships within scope. Revisit prior discrepancies at the same edges, openings or cuts. Follow changes through shared controls, block instances, interfaces and neighboring parts. From the last saved model regenerate affected renders and drawings, then update their comparisons, photorealistic images and PDFs. Reuse checks only where the change has no effect.

**Continue correcting clear discrepancies that the available evidence can resolve.** A progress preview may show work still under correction. If remaining uncertainty changes the main form or use, discuss the specific alternatives and evidence needed before proceeding with the dependent work. At delivery identify other inferences by location, basis and the material that could verify them.

- **Native model.** Deliver the editable native file (`.3dm` for Rhino, `.blend` for Blender) with named controls, materials and accessible or packed assets. Reopen it and check the units, main objects, materials and named views. Confirm that the opening view shows the entire modeled subject. Test parent-layer visibility, shared definitions across repeated instances and membership of selected groups. Try edits to a definition in a copy. Correct organization errors and reopen to verify. Protect the user's existing edits during tests.
- **Camera outputs.** Render each agreed camera from the final model and preserve its named view and settings. Match reference direction, projection, aspect ratio and crop on photo work. For description-led work use the agreed views to show design intent. Keep extra diagnostic views as working material.
- **Formal drawings, when selected.** Create named views and layouts in the same Rhino file. Cut plans and sections through the actual model, project elevations orthographically, and save viewports, scales and print settings. Mark cut location and direction on associated plans. A full set covers applicable floors, elevation directions and key sections. For a partial commission produce the selected sheets.
  - Dimension overall plan length and width, major segments, grid spacing where applicable and critical clear dimensions. Attach extension lines to the measured axes, faces or edges. Elevations show principal levels, roof edge and overall height. Dimension relevant openings and offsets. Sections show the zero datum, internal and external ground levels, floors and roof, floor-to-floor and critical clear heights, plus level changes, headroom or projections where applicable.
  - Use editable, geometry-derived dimensions. State units, match precision to the source and annotate provisional values. Reconcile dimension chains and level differences. Use heavy outlines and solid fills for cut solids, keep openings clear, draw glazing and frames lightly and distinguish cut, visible and overhead edges. Print the selected layouts to PDF and inspect every page at its intended sheet size. Check scale, dimension text and extensions, fills, openings, collisions and clipping, then correct and re-export.
- **Photorealistic presentation for every agreed camera.** For photo work, compose one page per camera in this order: original photograph, same-camera base render of the final model, and photorealistic image. Verify the base render first, then use it as the image-generation input with camera, crop and building geometry locked. Check all three images. If image generation changes the architecture, regenerate the image. If the base render disagrees with established evidence, repair the model and update the affected outputs.
  - Follow the [MIR visual reference](https://www.mir.no/) with restrained color, natural light and consistent grading across views. Specify weather, light direction and palette for each image. Align sky brightness, shadows and reflections with the same moment and retain material texture, roughness and scale. For exteriors, ground the building in the observed terrain, street and surrounding context. For interiors, show appropriate activity and visible surroundings. Label inferred entourage as illustrative and preserve legibility of openings, circulation and junctions. The modeled site follows the agreed scope.
  - Apply directional motion blur to **every depicted person**, indoors and outdoors. Match blur to movement, speed and distance while keeping posture and scale legible. Inspect each image enlarged and correct frozen figures or blur crossing architectural edges.
- **Handoff.** List the native model, camera renders and comparisons, key editing controls, and any selected layouts and drawing PDFs. Rate completion by actual building part or space. For each, state the comparison source, what matches, remaining differences and confidence in the evidence. Report the checks actually completed and any outstanding limitations.
