# Mythfall Build 0.2 — Combat Polish

## Changes
- Added floating damage-number feedback to Ash Hound when hit.
- Added lightweight animated ember streaks around player sword swings.
- Kept effects Tween-based and node-local to avoid relying on GPU particle systems, suitable for the Compatibility renderer and Intel HD 4600 target.

## Validation
- Changes committed to `main`.
- Not yet validated in Godot at runtime. Please run the project and test attacks against the Ash Hound before treating this milestone as verified.

## Next combat tasks
- Improve hit-stop and enemy stagger readability.
- Add attack combo feedback and enemy attack telegraph visuals.
- Replace prototype polygon character/enemy visuals with custom art.
