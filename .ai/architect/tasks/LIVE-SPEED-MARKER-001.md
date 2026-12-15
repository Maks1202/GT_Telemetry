# LIVE-SPEED-MARKER-001

Status: AUTHORIZED (Develop)

## Goal

Show speed in km/h next to the car marker on the live PATH canvas and on the lap-view 2D PATH marker. Keep existing SPEED gauges unchanged.

## Scope

- `apps/web/src/live/LiveTelemetry.tsx`: after drawing the car arrow, draw a short speed label (km/h, one decimal, same formatting as the SPEED gauge) when `speedKmh` is finite.
- `apps/web/src/laps/LapView.tsx`: same for the 2D path marker using the selected sample’s `speedMps` converted with the existing `MPS_TO_KMH` factor.
- Label placement: near the arrow, readable, does not replace the arrow; hide or show em-dash behavior only via omitting the label when speed is missing (gauges already handle dash).
- No 3D changes. No server/protocol changes. No unit toggle.

## Acceptance

1. Live race page: with linked telemetry and motion, PATH arrow has a km/h label matching the SPEED gauge (within normal float formatting).
2. Lap view 2D: selecting a point on the path shows km/h beside the marker when the sample has speed.
3. Existing gauges still work; no change to pedal graph or track pin.
4. `npm run build` in `apps/web` passes.

## Out of scope

- 3D speed label, color-by-speed, mph, Mac↔Mint sync, data migrate closeout.
