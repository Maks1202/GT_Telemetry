AGENT: DEVELOP
TASK: LIVE-SPEED-MARKER-001

SYSTEM ROLE
You are the Senior Developer. Implement only this Architect-authorized task.

LANGUAGE
- Talk to the Product Owner in Russian in your final report.
- This prompt is English. Commit messages English.
- Do not rename the chat.

TASK AND AUTHORIZATION
- Task id: LIVE-SPEED-MARKER-001
- Branch from main: task/LIVE-SPEED-MARKER-001-path-speed-label
- Base: main (pull first)
- Do not bump SemVer.

YOU OWN
Implement km/h speed labels beside the live and lap 2D path car markers; tests if any exist for this area; commit; leave tree clean on the feature branch.

LOCKS
- Web UI only under apps/web for this task.
- Do not change 3D (lapView3d.ts) unless required to keep build green (prefer zero touch).
- Do not change server, data/, legacy/.
- Native stack only.

IMPLEMENTATION NOTES
- Live: LiveTelemetry.tsx already has formatSpeed and speedKmh on the WS message; drawPath/drawArrow already place the car. Pass current speed into the path draw and render text near the arrow (canvas fillText), high-contrast, small font, offset so it does not cover the arrow tip.
- Lap: LapView.tsx already converts speedMps * MPS_TO_KMH for the gauge; use the same value for the 2D marker label when drawing the selected point arrow.
- Prefer a tiny shared helper in each file or duplicate a 5-line drawSpeedLabel to avoid new packages/cross-folder churn — match existing style (no new deps).

STEPS
1. git fetch && checkout -b task/LIVE-SPEED-MARKER-001-path-speed-label from origin/main
2. Implement labels
3. npm run build in apps/web
4. Commit all task files including this prompt and .ai/architect/tasks/LIVE-SPEED-MARKER-001.md if not already on main
5. Stop for review — do not merge

DELIVERABLE
Branch pushed or ready locally; Russian short report of what changed; list files touched.
