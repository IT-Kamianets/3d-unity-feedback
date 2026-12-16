# AI.md: 3d-unity-feedback (for coding agents)

`com.itkamianets.3d-unity-feedback` is cheap visual feedback for fights on the IT-Kamianets 3D Engine, made from
Unity primitives so it needs no art: growing rings and slashes, floor warnings, hit sparks and a small health bar
above a character. What an effect means and when it plays is the game's business; a game with real art replaces
these and the gameplay does not change. Namespace `ITKamianets.Engine.Feedback`, one Runtime assembly
`ITKamianets.Engine.Feedback` (references `ITKamianets.Engine.Combat`). There is no `Editor/` or `Tests/` folder.
Depends on `3d-unity-combat` (declared in `package.json`). Unity 6000.6. Version in `package.json`.

## Public API by file

| File | Public API |
| --- | --- |
| `Runtime/Fx.cs` | static `Fx`: `Material(Color)` (a plain lit material per colour, made once and reused), `Pulse(PrimitiveType, position, rotation, from, to, colour, life)` (returns the `GameObject`). A flat cylinder growing is a ring on the floor, a cube growing along one axis is a slash, a small sphere is a spark. |
| `Runtime/FxPulse.cs` | `sealed class FxPulse : MonoBehaviour`: `From`, `To`, `Life`; scales the object from `From` to `To` over `Life` seconds, then destroys it. Added by `Fx.Pulse`. |
| `Runtime/HealthBar3D.cs` | `sealed class HealthBar3D : MonoBehaviour` (requires `Health` from `3d-unity-combat`): `Height`, `Width`; draws a bar above the character that faces `Camera.main`, shrinks with `Health.Fraction`, and hides when the character dies. |
| `Runtime/ITKamianets.Engine.Feedback.asmdef` | The Runtime assembly. |

## Usage rules

- Call `Fx.Pulse` at the moment the game decides an effect happens (a swing, a shockwave, a telegraph before a
  heavy blow); this package does not listen to combat events on its own.
- Add `HealthBar3D` next to a `Health`; set `Height` and `Width` for the model before it starts (the bar is built in
  `Awake`).
- Use `Fx.Material(colour)` for any extra primitive instead of creating a material per effect.
- Keep it primitive and cheap: no art, no game rules. Floating damage numbers and a hit flash are on the roadmap,
  not here yet.
- The only dependency is `3d-unity-combat`; do not add another `3d-unity-*` reference.

## Traps

- `Fx.Material` uses the URP Lit shader and falls back to Standard. A project with neither renders pink.
- `Fx.Pulse` removes the primitive's collider, and `FxPulse` destroys the object when its life ends: do not keep a
  reference past `life` seconds, and do not parent anything that must outlive it.
- `FxPulse` and `HealthBar3D` run in `Update` / `LateUpdate` with `Time.deltaTime`. A `life` of 0 or less is raised
  to 0.01 s.
- `HealthBar3D` faces `Camera.main`: with no camera tagged `MainCamera`, the bar does not turn.
- The sources are indented with tabs; keep that.
- Every visible file or folder in this package needs its `.meta` with a unique guid, committed. Create C# files
  in Unity (it writes the `.meta`), or copy the guid format by hand and check with
  `node .release/check-package.mjs`. Never rename a file without its `.meta`: references use the guid.

## Verification honesty

CI does not run Unity (no license): C# is not compiled and `Tests/` do not run there. CI checks the changeset,
`package.json`, the `.meta` pairs and the release step. Compile and run the Test Runner (EditMode and PlayMode)
in Unity 6000.6 before opening a pull request and say so in it.

## Releasing

Not by hand. Add `.changeset/<topic>.md`; the owner merges; the "chore(release): publish" pull request bumps
`package.json` and writes `CHANGELOG.md`; merging it creates the tag `v<version>` and a GitHub release.
See `AGENTS.md` and `CONTRIBUTING.md`.
