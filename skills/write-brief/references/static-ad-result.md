# Delivering the images

Inspect each finished run with get_static_ad_run in parallel. If you already waited for the runs with this tool, use the images and statuses it returned.

Use the safe-zone check internally. When `safeZoneIssues.overall` is `warnings`, make at most one corrective edit per user request with generate_static_ad. Set `basedOnRunId` to the affected run and name only the flagged element and where it should move. The renderer chooses dimensions. Wait for the corrected render. Its completion belongs to the same request, so deliver it even if it still warns. Direction-fidelity warnings and quirk judgments do not trigger another render. For a fix the person explicitly asks for, make a targeted edit of the named run.

In Yolodex chat, deliver one gallery using ![Generated statics](static-run:<runId>,<runId>,...). For one image, use ![<headline>](static-run:<runId>). Outside the app, deliver the finished images using the returned image URLs. Include each success once, skipping images already delivered. If a run failed, say so briefly beside any successes. The images are the whole reply unless the user asked for explanation or critique.
