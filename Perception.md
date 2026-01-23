# Perception System (C++ / Lua)

This document describes the Perception System architecture, its Lua API, and the editor settings.
It is intended as a reference for gameplay programmers and AI designers.

The system is **event-driven**, **team-based**, and designed to work efficiently without per-frame polling in Lua.

---

# Architecture Overview

The Perception System consists of two core parts:

- **PerceptionComponent** — defines what a GameObject can perceive
- **PerceptionSystem** — defines relationships between teams (who can see / hear whom)

A `PerceptionComponent` must be registered in a `PerceptionSystem` team in order to interact with others.

---

## PerceptionComponent

`PerceptionComponent` is attached to a `GameObject` and represents its senses:
- Sight
- Hearing
- Damage awareness

### Lua Access

```lua
local perception = self.owner:getPerception()

If the GameObject does not have a PerceptionComponent, this returns nil

### Sight (Vision)

#### Enable / Disable Sight

```lua
perception:setCanSee(true)
perception:getCanSee() -> bool
```

Disabling sight completely removes the component from sight checks.

#### Sight Radius

```lua
perception:setSightRadius(25.0)
perception:getSightRadius()
```

Maximum distance at which a target can be initially detected.

#### Lose Radius

```lua
perception:setLoseRadius(30.0)
perception:getLoseRadius()
```

Distance at which a previously visible target is lost.
This is typically larger than SightRadius to avoid flickering visibility.

#### Field of View (FOV)

```lua
perception:setFieldOfView(90.0)
perception:getFieldOfView()
```

Value is in degrees
Represents the full vision cone

#### Eyes Offset

```lua
perception:setEyesOffset(Vector3.new(0.0, 1.7, 0.0))
perception:getEyesOffset()
```

Offset of the vision origin relative to the GameObject position.
Commonly used to place eyes above the ground.

#### See Through Objects

```lua
perception:setCanSeeThroughObjects(true)
perception:getCanSeeThroughObjects()
```

true → ignores occlusion
false → performs physics raycast for line-of-sight

#### Combined Sight Setup

```lua
perception:setSight(
    sightRadius,
    loseRadius,
    fieldOfView,
    eyesOffset,
    canSeeThroughObjects
)
```

Convenience method for fast AI setup.

