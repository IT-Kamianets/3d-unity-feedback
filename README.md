# 3d-unity-feedback

Cheap visual feedback for fights on the IT Kamianets 3D Engine, made from Unity primitives so it needs no art.

### Install

In Unity open Window > Package Manager > + > Add package from git URL and enter the URL with the version tag:

```text
https://github.com/IT-Kamianets/3d-unity-feedback.git#v<version>
```

or add it to `Packages/manifest.json` of the game (pin a tag, never a branch):

```json
{
  "dependencies": {
    "com.itkamianets.3d-unity-feedback": "https://github.com/IT-Kamianets/3d-unity-feedback.git#v0.1.1"
  }
}
```

The versions are the tags `v0.2.0`, `v0.3.0` and so on, listed on the [releases page](https://github.com/IT-Kamianets/3d-unity-feedback/releases) with their changelog. Unity needs 6000.6 or newer.

The packages it depends on are listed in `package.json`; add them to the game's `Packages/manifest.json` the same way.

### Logic

- `Fx.Pulse` makes a primitive that grows from one size to another and disappears: a flat cylinder growing is a ring on the floor (a shockwave, or a red warning that fills up before a heavy blow), a cube growing along one axis is a slash, a small sphere is a hit spark. `Fx.Material` gives a plain lit material of one colour, made once and reused.
- `HealthBar3D` goes next to a `Health` (from `3d-unity-combat`) and draws a small bar above the character that faces the camera and shrinks as health drops. It hides when the character dies.

What the effects mean and when they play is the game's business. When a game has real art, it replaces these with its own and the gameplay does not change.

### Status

v0.1: `Fx`, `FxPulse`, `HealthBar3D`. Used by Temnorid Arena, Caravan Guard, Conquest, Dungeons, Legends, Detective, Escape and Master.

### Roadmap

- Floating damage numbers.
- A hit flash on the damaged character.
