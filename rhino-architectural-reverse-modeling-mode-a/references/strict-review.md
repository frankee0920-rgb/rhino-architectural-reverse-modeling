# Targeted verification

Use this index when a specific modeling or review question needs closer investigation. [SKILL.md](../SKILL.md) defines the required outcomes. The filename and R1–R7 identifiers are retained for existing references. Select the relevant topics in any order.

## R1 — Evidence and uncertainty

Distinguish dimensions supplied by the user, measurements taken from sources, architectural inferences and provisional scale. Accept user-supplied dimensions. For a measurement, identify its source and attainable precision. Identify reasonable inferences used for secondary or hidden parts. For a photograph without absolute scale, obtain a scale reference or agree a provisional scale at intake. Resolve major conflicts before advancing dependent work. Record enough to explain important choices and support later edits.

## R2 — Editability and persistence

Inspect semantic names, layers or collections, component relationships and driving controls in the delivered native file. Select representative objects or parameters and verify that the intended edits work independently. Make trial edits in a disposable copy. Check for merged components, broken instances, lost controls and external dependencies. Judge geometric validity against intended use, including intentionally open surfaces.

## R3 — Independent evidence and dimensional closure

When an important dimension is in doubt, cross-check it against independent evidence if available. Two calculations based on the same mistaken boundary or scale assumption share the same error. Reconcile dimension chains and record meaningful residuals. A single trustworthy source can support a dimension. Identify it as such. Even independent readings and good closure leave the identity of a boundary and the shape itself to be checked. See [measurement checks](checks.md).

## R4 — Test competing interpretations

When proportions, perspective or spatial relationships conflict, test visibility, projection, scale transfer and relevant building-type assumptions. Typical ranges flag anomalies to investigate. Give precedence to the user's stated design and evidence specific to this building. A typological check cannot certify regulatory compliance. Revise the initial geometric interpretation when the evidence calls for it.

## R5 — Form and comparable views

Check the whole form and its defining features using [form verification](form-verification.md). Choose neutral display, a side-by-side comparison, overlay, section or measurement to suit the question. Account for framing, aspect ratio and projection. A registration tool's drift tolerance diagnoses framing or image processing. It does not measure shape fidelity.

Inspect the final model render at every agreed delivery viewpoint. Verify that the saved cameras and render settings reproduce each composition. Use supporting photographs, temporary views and cuts to check depth, occlusion and junctions. With a brief and no photographs, check the agreed views against the user's conditions. Verify formal plans, elevations and sections to the extent selected at intake.

## R6 — Assembly and junctions

Inspect the architectural function, relative depth, thickness, connections, openings and terminations of relevant components. Select junctions that matter to the building. Correct a repeated defect at the shared control and recheck affected instances. See [architectural construction logic](architectural-construction-logic.md).

## R7 — Architectural completeness and scope

A whole-building model includes slabs at each level, applicable circulation, support and ground contact, and roof closure. Respect the user's boundaries for a partial model. Represent interior and underground construction according to the available evidence and agreed scope. Identify inferred or simplified hidden construction. Model the agreed scene and distinguish it from incidental photographic background.

## Material and texture sources

Check material identity, optical properties, surface features, assignment boundaries, texture scale and direction. Reference-derived, procedural and library textures can all be appropriate. Briefly identify their provenance and any approximations. Preserve recognizable surface features. Retain native procedural materials where suitable and meet user-specified map formats and resolutions. See [material and render verification](material-review-display.md).

## Independent review

Provide the reviewer with the specific question, relevant original inputs, model or captures, and user constraints. Follow [REVIEWER.md](../REVIEWER.md). The optional [review packet helper](../tools/review_packet.py) organizes evidence by `--purpose`. Report the actual evidence, the effect of discrepancies and what needs correction.
