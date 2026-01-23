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


# Table of Contents

1. [PerceptionComponent](## PerceptionComponent)
2. [Callbacks (Events)](### Callbacks (Events))
3. [Noise Emission](### Noise Emission)
4. [Damage Perception](### Damage Perception)
5. [PerceptionSystem](## PerceptionSystem)

---

## PerceptionComponent

`PerceptionComponent` is attached to a `GameObject` and represents its senses:
- Sight
- Hearing
- Damage awareness

### Editor Settings

![1bc7bcc0-056d-4469-bfa5-82bbcfe2fad3](https://github.com/user-attachments/assets/9c5cdbfb-c45e-47f3-ad0d-72b5d1c08b00)

About valuables read below

### Lua Access

```lua
local perception = self.owner:getPerception()
```

If the GameObject does not have a PerceptionComponent, this returns nil


### Sight (Vision)

#### Enable / Disable Sight

```lua
perception:setCanSee(true)
perception:getCanSee() -> bool
```

Disabling sight removes the component from sight checks.

#### Sight Radius

```lua
perception:setSightRadius(25.0)
perception:getSightRadius() -> float
```

Maximum distance at which a target can be initially detected.

#### Lose Radius

```lua
perception:setLoseRadius(30.0)
perception:getLoseRadius() -> float
```

Distance at which a previously visible target is lost.
This is typically larger than SightRadius to avoid flickering visibility.

#### Field of View (FOV)

```lua
perception:setFieldOfView(90.0)
perception:getFieldOfView() -> float
```

Value is in degrees
Represents the full vision cone

#### Eyes Offset

```lua
perception:setEyesOffset(Vector3.new(0.0, 1.7, 0.0))
perception:getEyesOffset() -> Vector3
```

Offset of the vision origin relative to the GameObject position.
Commonly used to place eyes above the ground.

#### See Through Objects

```lua
perception:setCanSeeThroughObjects(true)
perception:getCanSeeThroughObjects() -> bool
```

true → ignores occlusion
false → performs physics raycast for line-of-sight

#### Combined Sight Setup

```lua
perception:setSight(sightRadius, loseRadius, fieldOfView, eyesOffset, canSeeThroughObjects)
```
Convenience method for fast AI setup.

### Hearing

#### Enable / Disable Hearing

```lua
perception:setCanHear(true)
perception:getCanHear() -> bool
```

Disabling hearing removes the component from hear checks.

#### Hearing Radius

```lua
perception:setHearingRadius(20.0)
perception:getHearingRadius() -> float
```

Maximum distance at which sounds can be perceived.

#### Threshold

```lua
perception:setThreshold(0.35)
perception:getThreshold() -> float
```

Minimum loudness required for a sound to be considered.

#### Sensitivity

```lua
perception:setSensitivity(1.25)
perception:getSensitivity() -> float
```

Multiplier applied to incoming sound loudness.

#### Combined Hearing Setup

```lua
perception:setHearing(radius, threshold, sensitivity)
```

Convenience method for fast AI setup.

### Callbacks (Events)

#### Sight Callbacks

Callbacks are triggered only when state changes, not every frame.

##### Adding
```lua
local cbId = perception:addSightCallback(
    function(targetId, newCondition)
        print("Sight changed:", targetId, newCondition)
    end) -> uint
```
`targetId` — UUID of the perceived object

`newCondition`:
- **true** → target became visible
- **false** → target was lost

##### Removing
```lua
perception:removeSightCallback(cbId)
```

##### Clear (Removing all)
```lua
perception:clearSightCallbacks()
```

#### Hearing Callback

Callbacks are triggered only when makeNoise() (see below) triggers them.

##### Adding
```lua
local cbId = perception:addHearingCallback(
    function(sourceId, loudness)
        print("Heard noise from:", sourceId, loudness)
    end) -> uint
```
`sourceId` — UUID of the perceived object

`loudness` - float number after modification with sensetivity

##### Removing
```lua
perception:removeHearingCallback(cbId)
```

##### Clear (Removing all)
```lua
perception:clearHearingCallbacks()
```

#### Damage Callback

Callbacks are triggered only when dealDamage() (see below) triggers them.

##### Adding
```lua
local cbId = perception:addDamageCallback(
    function(instigatorId, damage)
        print("Received damage from:", instigatorId, damage)
    end) -> uint
```
`instigatorId` — UUID of the perceived object

`damage` - float number from dealDamage()

##### Removing
```lua
perception:removeDamageCallback(cbId)
```

##### Clear (Removing all)
```lua
perception:clearDamageCallbacks()
```

### Noise Emission
```lua
perception:makeNoise(loudness)
```

Emits a sound event

`loudness` (float) is an abstract intensity value

Triggers hearing callbacks on valid listeners

Team filtering rules apply (see below in Perception System)

### Damage Perception
```lua
perception:dealDamage(instigatorPerception, damageAmount)
```
`instigatorPerception` (PerceptionComponent) — source of damage

`damageAmount` (float) — arbitrary value

Triggers damage callbacks

---

## PerceptionSystem

The `PerceptionSystem` manages team relationships and perception rules.

Here all return bool
- **true** - action successfully finished
- **false** - something is wrong, action denied

### Lua Access

```lua
local ps = getPerceptionSystem()
```

### Team Registration and Unregistration
```lua
ps:registerTeam(teamId) -> bool
ps:unregisterTeam(teamId) -> bool
```

`teamId` is uint32

### Team Membership
```lua
ps:addToTeam(teamId, percComp) -> bool
ps:removeFromTeam(percComp) -> bool
```

`percComp` is PerceptionComponent

### Clearing Teams
```lua
ps:clearTeam(teamId) -> bool
```

Removes:

- All team members

- All sight target relationships (see below)

- All hearing source relationships (see below)

### Sight Relationships
```lua
ps:addSightTargetTeamIDsInTeam(observerTeam, targetTeam) -> bool
```

Members of observerTeam can see members of targetTeam

Removal:

```lua
ps:removeSightTargetTeamIDsInTeam(observerTeam, targetTeam) -> bool
ps:clearSightTargetTeamIDsInTeam(observerTeam) -> bool
```
### Hearing Relationships
```lua
ps:addHearingSourceTeamIDsInTeam(listenerTeam, sourceTeam) -> bool
```

Members of listenerTeam can hear sounds from sourceTeam

Removal:

```lua
ps:removeHearingSourceTeamIDsInTeam(listenerTeam, sourceTeam) -> bool
ps:clearHearingSourceTeamIDsInTeam(listenerTeam) -> bool
```