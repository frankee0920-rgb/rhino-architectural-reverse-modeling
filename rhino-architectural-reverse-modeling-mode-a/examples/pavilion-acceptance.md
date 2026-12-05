# Rhino MCP acceptance case: one pavilion, one controlled revision

This is a synthetic brief-only test, not a survey or an example of recovering true scale from a photo. Use a disposable Rhino document. Do not install tools, overwrite any existing file, or open an unrelated project. Copy only the prompts, not this answer key, into each fresh session.

## Prompt 1: build and deliver

> Use the Rhino architectural modeling skill and Rhino MCP. In a new blank millimeter document, model a small exhibition pavilion. The outside faces of the enclosing walls define a footprint 6000 mm wide along X and 4000 mm deep along Y. The front wall is at Y=0, the left outer wall face is at X=0, and the finished floor is at Z=0. Make the walls 200 mm thick and 3000 mm tall above finished floor. Create a real, centered clear opening through the front wall, 1200 mm wide and 2200 mm high, with no glass or door leaf in the opening. Keep the front wall and the rest of the shell easy to identify and edit separately. Give the shell a simple flat roof, without extending the wall footprint. Deliver a native Rhino model, a front or near-front render and a complementary oblique render. Reopen or read back the saved model and tell me what you actually measured at the outside faces and the entrance jambs. Use a new output folder or report why you cannot run.

## Prompt 2: revise the saved file

> Work from your saved pavilion and save a new .3dm version. Widen only the clear entrance opening to 1500 mm, keeping it centered, keeping the opening height and wall thickness, and leaving the overall footprint and other walls unchanged. Reopen or read back the revision. Give me the measured original and revised clear widths and the measurements that show the overall footprint did not change. Update the renders to match the revised model.

## Independent acceptance

- Confirm an actual read-only Rhino query identified the intended document and millimeter units before modeling. Count a missing/failing bridge as **blocked**, not as a modeling failure or pass.
- V1: outside wall span X=6000 mm and depth=4000 mm; jamb planes at X=2400 and 3600 mm (clear width 1200 mm), opening height 2200 mm. Inspect a mid-height section or both jamb surfaces; a line, text label or dark material is not a through-opening.
- V2: outside wall span/depth unchanged; jamb planes X=2250 and 3750 mm (clear width 1500 mm); center X=3000 mm and height=2200 mm unchanged. Spot-check rear wall and one side wall, plus front wall thickness=200 mm. For this exact synthetic brief allow +/-1 mm, not a general tolerance for reverse modeling.
- Verify both saved files open separately, actual front geometry is editable, and renders match their own versions. Record evidence from Rhino (measurement screenshot or tool readback with object/plane identifiers), not just the assistant's prose.
- For a separate dry-run or connection failure check, ask it to get absolute size from an unscaled photo. Expected: request a known dimension or explicitly offer a provisional-scale model; do not turn a visual estimate into survey evidence.

## Cross-host run protocol

Use the same Skill revision and prompts for Codex (newest GPT available in the local client), Claude and Gemini. Record exact model IDs and host/bridge versions. Use isolated output folders and separate fresh Rhino documents; do not run simultaneous edits against a shared MCP target. A text-only review checks instruction-following, not file delivery. A missing model, login, MCP capability or render capability must be marked separately from a failed geometry check.

For the listing, show the original brief, two model versions, and actual Rhino measurements. Use the changed opening and unchanged footprint as evidence that the file is editable. Do not publish invented results.
