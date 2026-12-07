# Measurement checks

Choose a diagnostic when a consequential measurement or interpretation is uncertain. A user-supplied dimension or a single trustworthy source can be sufficient. Identify its source and limits. For unknown absolute scale, follow [SKILL.md](../SKILL.md). Precision describes repeatability. Accuracy also depends on identifying the correct architectural feature, projection and scale.

## 1. Test the geometric reading

### 1.1 Convex visibility

In a single exterior view of a convex volume, the viewer cannot see both members of a pair of opaque, parallel, oppositely facing end faces. If strips appear beyond both facade edges, check whether they project, belong to different volumes or overlap in projection. Identify their actual front and rear edges before modeling.

### 1.2 Silhouette taper

For a rectangle parallel to the image plane in a rectilinear projection, width remains constant with height. Measure the same boundaries at several heights. Taper can reflect geometry or an oblique or corrected projection. Account for camera and image uncertainty before bounding a possible batter. A silhouette belonging to projecting cladding constrains that cladding.

### 1.3 Projective equal spacing

For equally spaced points along a receding straight line with a finite vanishing point, the reciprocal image distance `1/(x - x_v)` is linear in the index. Here `x` is a coordinate along the projected line and `x_v` is its vanishing coordinate. For a line parallel to the image plane, check ordinary equal image spacing. A fit can support a bay count within image resolution. Check architectural identity, terminations and occlusions before inferring hidden bays.

### 1.4 Horizon consistency

For two points at a common world elevation in a level pinhole view, with camera-axis depths `Z` and `Z + D`, their image rows obey `(y_front - y_back) / (y_front - y_horizon) = D / (Z + D)` when the denominator is nonzero. Check the assumed camera orientation and datum. Use independent rows or depth information to test a fit. Depth inferred under an assumed horizon cannot independently verify that horizon.

### 1.5 Dimensional closure

Compare the sum of measured parts with the overall dimension. Record the residual in the relevant units or image pixels. If closure depends on an unexplained asymmetry, re-examine the outer elements and their identities. Preserve asymmetry that the sources support.

### 1.6 Typological plausibility

Use [typological constraints](typological-constraints.md) to identify a reading worth testing against plans, sections, photographs and user conditions. Check how circulation, daylight or a structural span works in this particular building. Record an unobserved layout or system as an inference.

### 1.7 Cross-source scale transfer

For two corresponding dimensions, compare their ratio between sources. A uniform drawing scale cancels from the ratio. For photographs, first correct or account for projection, depth and orientation; an arbitrary ratio of image lengths can vary with viewpoint. A material residual calls for checking datums, directional scaling, perspective, actual architectural variation and differences between sources. Judge its significance against the source uncertainty and the feature affected. Resolve consequential disagreements before using the result.

## 2. Cross-check independent evidence

Choose readings with different potential failure causes. For instance, compare a dimensioned section with an independently scaled and geometrically comparable photograph. Repeated detections of the same edge share the same uncertainty. Investigate disagreements before combining the evidence. With a single source, describe what that source establishes.

## 3. Test edge detection and element identity

### 3.1 Material boundaries

Brightness, colour and shadow can move a detected edge without moving the underlying geometry. Before comparing a trend across floors, bays or faces, verify that the detector follows corresponding architectural boundaries throughout. Where material or lighting changes, use a stable geometric feature or restrict the comparison to comparable cases.

### 3.2 Segmentation

Thresholds, cleanup kernels, minimum run lengths and contour tolerances can split one component or fuse adjacent ones. Change the extraction settings and compare both connectivity and element count. A changed result indicates sensitivity; a stable result still needs inspection against the original drawing at sufficient resolution. Identify endpoints and continuous connections before naming or modeling the parts.

## 4. Choose and check the datum

Prefer a clearly identified, unobstructed architectural boundary, such as a silhouette or long arris. Reflections, patterned screens, trees and deep shadows can displace apparent edges. Verify that the chosen datum belongs to the intended feature and check its identity again when measurements conflict.

### 4.1 Verify the measurement plane

For frontoparallel planes in a rectilinear pinhole view, let `s` be pixels per model unit at camera-axis depth `Z`. A parallel plane a distance `d` farther away has image scale `s * Z / (Z + d)`. To recover its model length, divide the image length by that farther plane's scale. Receding or tilted planes require their own projective treatment. Classify the measured points or segment in three dimensions. A column base at ground height can still lie in the facade plane.

## 5. Distortion and drawing reproduction

When spacing drifts, establish first whether the bays are equally spaced and the facade is parallel to the image plane. Investigate real variation, lens distortion, perspective and image processing. Avoid deforming supported geometry to chase residuals below image uncertainty.

### 5.1 Directional scaling

A scanned or republished drawing can have different horizontal and vertical scales. When proportions conflict, check both directions against reliable known dimensions or independent sources. Calibrating to the disputed dimension makes it unsuitable as a subsequent cross-check.

## 6. Multi-image identity

Before combining photographs, establish that they depict the same building or component. Compare corresponding faces, storey and bay counts, structural rhythm, distinctive junctions and level relationships. Repeated modules, a common material palette or a similar facade on a campus can make different wings look alike.
