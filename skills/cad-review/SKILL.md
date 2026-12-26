---
name: lab-cad-review
description: CAD exchange file review checklist, avoiding unsupported claims about feature history.
---
# Review a neutral CAD exchange file

A neutral CAD artifact can represent geometric solids and surfaces without the parametric modeling history a native authoring file might contain. Do not rename the extension to pretend a conversion happened. Preserve the downloaded original; use a compatible import command and save a separate native copy only if requested.

Check: actual content/file type and size, source app/version and target app/version, imported body count, whether the intended shape is preserved, units and critical dimensions against the supplied drawing. Native feature history is a separate check: open the feature tree and verify editable sketches and operations. A screenshot or rendered model is not evidence of that check.

If a sketch seems unresponsive after changing view orientation, check whether the active sketch plane is perpendicular to the viewing direction. Viewing orientation alone does not change the sketch plane. Use the application’s documented normal-to-sketch command; do not invent a shortcut for an unverified version.

If an exchange file will not open, record the exact error, filter selected in the Open dialog, detected file type, and target application version. Test with a non-destructive reference copy. Do not modify default templates, licensing, or user settings without clear authorization.

Synthetic example LAB-DEMO-17: neutral STEP file, target application not specified; geometry import demonstrated one solid, but target-native feature history is NOT_TESTED. Do not tell the recipient it is a verified native parametric model.
