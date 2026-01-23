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

## Test code

For Player
```lua
...
function behavior:start()
...
    local teamB = 2

    local ps = getPerceptionSystem()
    local perception = self.owner:getPerception()

    ps:addToTeam(teamB, perception)
...
end
...
```

For Enemy
```lua
behavior = {}

local function vecEqual(a, b)
    return math.abs(a.x - b.x) < 0.001 and math.abs(a.y - b.y) < 0.001 and math.abs(a.z - b.z) < 0.001
end

local function testEqual(name, expected, actual)
    if expected == actual then
        print("[OK]", name)
    else
        print("[FAIL]", name, "expected:", expected, "actual:", actual)
    end
end

local function testEqualFloat(name, expected, actual)
    if math.abs(expected - actual) < 0.001 then
        print("[OK]", name)
    else
        print("[FAIL]", name, "expected:", expected, "actual:", actual)
    end
end

local function testVec(name, expected, actual)
    if vecEqual(expected, actual) then
        print("[OK]", name)
    else
        print("[FAIL]", name,
            "expected:", expected.x, expected.y, expected.z,
            "actual:",   actual.x,   actual.y,   actual.z)
    end
end

function TestPerceptionComponent(self)

    local perception = self.owner:getPerception()

    if not perception then
        print("[ERROR] PerceptionComponent not found")
        return
    end

    print("=== PerceptionComponent test start ===")

    -- =========================
    -- SIGHT
    -- =========================

    perception:setCanSee(true); testEqual("CanSee", true, perception:getCanSee())

    local loseRadius = 30.0
    perception:setLoseRadius(loseRadius); testEqualFloat("LoseRadius", loseRadius, perception:getLoseRadius())

    local sightRadius = 25.0
    perception:setSightRadius(sightRadius); testEqualFloat("SightRadius", sightRadius, perception:getSightRadius())

    local fov = 90.0
    perception:setFieldOfView(fov); testEqualFloat("FieldOfView", fov, perception:getFieldOfView())

    local eyesOffset = Vector3.new(0.0, 1.7, 0.0)
    perception:setEyesOffset(eyesOffset); testVec("EyesOffset", eyesOffset, perception:getEyesOffset())

    perception:setCanSeeThroughObjects(true); testEqual("CanSeeThroughObjects", true, perception:getCanSeeThroughObjects())

    local sr, lr, fov2 = 40.0, 50.0, 110.0
    local eo2 = Vector3.new(0.1, 1.8, 0.0)
    local seeThrough = false

    perception:setSight(sr, lr, fov2, eo2, seeThrough)
    testEqualFloat("SetSight/SightRadius", sr, perception:getSightRadius())
    testEqualFloat("SetSight/LoseRadius",  lr, perception:getLoseRadius())
    testEqualFloat("SetSight/FOV",         fov2, perception:getFieldOfView())
    testVec("SetSight/EyesOffset", eo2, perception:getEyesOffset())
    testEqual("SetSight/CanSeeThroughObjects", seeThrough, perception:getCanSeeThroughObjects())

    -- =========================
    -- HEARING
    -- =========================

    perception:setCanHear(true); testEqual("CanHear", true, perception:getCanHear())

    local hearingRadius = 20.0
    perception:setHearingRadius(hearingRadius); testEqualFloat("HearingRadius", hearingRadius, perception:getHearingRadius())

    local threshold = 0.35
    perception:setThreshold(threshold); testEqualFloat("Threshold", threshold, perception:getThreshold())

    local sensitivity = 1.25
    perception:setSensitivity(sensitivity); testEqualFloat("Sensitivity", sensitivity, perception:getSensitivity())

    local hr2, th2, se2 = 35.0, 0.5, 2.0
    perception:setHearing(hr2, th2, se2)
    testEqualFloat("SetHearing/HearingRadius", hr2, perception:getHearingRadius())
    testEqualFloat("SetHearing/Threshold",     th2, perception:getThreshold())
    testEqualFloat("SetHearing/Sensitivity",   se2, perception:getSensitivity())

    print("=== PerceptionComponent test end ===")
end

local function TestPerceptionSystem(self)

    print("=== PerceptionSystem test start ===")

    local ps = getPerceptionSystem()

    local teamA = 1
    local teamB = 2
    local invalidTeam = 0xFFFFFFFF

    -- =========================
    -- REGISTER
    -- =========================

    testEqual("RegisterTeam A", true, ps:registerTeam(teamA))
    testEqual("RegisterTeam B", true, ps:registerTeam(teamB))
    testEqual("RegisterTeam duplicate", false, ps:registerTeam(teamA))
    testEqual("RegisterTeam invalid", false, ps:registerTeam(invalidTeam))

    -- =========================
    -- SIGHT / HEARING TARGETS
    -- =========================

    testEqual("AddSightTargetTeamIDsInTeam", true, ps:addSightTargetTeamIDsInTeam(teamA, teamB))
    testEqual("AddHearingSourceTeamIDsInTeam", true, ps:addHearingSourceTeamIDsInTeam(teamA, teamB))
    testEqual("AddSightTarget duplicate", false, ps:addSightTargetTeamIDsInTeam(teamA, teamB))
    testEqual("AddHearingSource duplicate", false, ps:addHearingSourceTeamIDsInTeam(teamA, teamB))
    testEqual("AddSightTarget not existing team", false, ps:addSightTargetTeamIDsInTeam(999, teamB))

    testEqual("RemoveSightTargetTeamIDsInTeam", true, ps:removeSightTargetTeamIDsInTeam(teamA, teamB))
    testEqual("RemoveHearingSourceTeamIDsInTeam", true, ps:removeHearingSourceTeamIDsInTeam(teamA, teamB))
    testEqual("RemoveSightTarget missing", false, ps:removeSightTargetTeamIDsInTeam(teamA, teamB))
    testEqual("RemoveHearingTarget missing", false, ps:removeHearingSourceTeamIDsInTeam(teamA, teamB))

    testEqual("ClearSightTargetTeamIDsInTeam", true, ps:clearSightTargetTeamIDsInTeam(teamA))
    testEqual("ClearHearingSourceTeamIDsInTeam", true, ps:clearHearingSourceTeamIDsInTeam(teamA))
    testEqual("ClearSightTargetTeamIDsInTeam not existing team", false, ps:clearSightTargetTeamIDsInTeam(999))
    testEqual("ClearHearingSourceTeamIDsInTeam not existing team", false, ps:clearHearingSourceTeamIDsInTeam(999))

    -- =========================
    -- ADD / REMOVE / CLEAR TEAM 
    -- =========================

    local perception = self.owner:getPerception()

    testEqual("AddToTeam null", false, ps:addToTeam(teamA, nil))
    testEqual("AddToTeam not existing team", false, ps:addToTeam(999, perception))
    testEqual("AddToTeam", true, ps:addToTeam(teamA, perception))
    testEqual("AddToTeam duplicate", false, ps:addToTeam(teamA, perception))
    testEqual("AddToTeam another team", false, ps:addToTeam(teamB, perception))

    testEqual("RemoveFromTeam", true, ps:removeFromTeam(perception))
    testEqual("RemoveFromTeam again", false, ps:removeFromTeam(perception))

    ps:addSightTargetTeamIDsInTeam(teamA, teamB)
    ps:addHearingSourceTeamIDsInTeam(teamA, teamB)
    ps:addToTeam(teamA, perception)

    testEqual("ClearTeam", true, ps:clearTeam(teamA))
    testEqual("ClearTeam not existing team", false, ps:clearTeam(999))

    testEqual("AddSightTargetTeamIDsInTeam after clear", true, ps:addSightTargetTeamIDsInTeam(teamA, teamB))
    testEqual("AddHearingSourceTeamIDsInTeam after clear", true, ps:addHearingSourceTeamIDsInTeam(teamA, teamB))
    testEqual("AddToTeam after clear", true, ps:addToTeam(teamA, perception))

    -- =========================
    -- UNREGISTER
    -- =========================

    testEqual("UnregisterTeam A", true, ps:unregisterTeam(teamA))
    testEqual("UnregisterTeam duplicate", false, ps:unregisterTeam(teamA))
    testEqual("UnregisterTeam not existing team", false, ps:unregisterTeam(999))

    testEqual("RegisterTeam again A", true, ps:registerTeam(teamA))

    print("=== PerceptionSystem test end ===")
end

function TestPerceptionComponentWithPerceptionSystem(self)

    print("=== PerceptionComponent with Perception System test start ===")

    local ps = getPerceptionSystem()
    local perception = self.owner:getPerception()

    local teamA = 1
    local teamB = 2

    ps:clearTeam(teamA)
    ps:clearTeam(teamB)

    perception:setCanSee(true)
    perception:setSight(10, 20, 90, Vector3.new(0.0, 0.0, 0.0), false)

    perception:setCanHear(true)
    perception:setHearing(1000, 0, 1)

    ps:addSightTargetTeamIDsInTeam(teamA, teamB)
    ps:addHearingSourceTeamIDsInTeam(teamA, teamB)
    ps:addHearingSourceTeamIDsInTeam(teamA, teamA)
    ps:addToTeam(teamA, perception)

    -- =========================
    -- CALLBACKS
    -- =========================

    -- ---------- SIGHT CALLBACK ----------
    local sightTargetId = nil

    local sightCbId = perception:addSightCallback(
        function(targetId, newCond)
            print("I can see", targetId, newCond)
        end)

    testEqual("AddSightCallback id valid", true, sightCbId ~= 0)

    -- perception:removeSightCallback(sightCbId)
    -- perception:clearSightCallbacks()

    -- ---------- HEARING CALLBACK ----------
    local hearingCbId = perception:addHearingCallback(
        function(sourceId, loudness)
             print("I can hear", sourceId, "with loudness", loudness)
        end)

    testEqual("AddHearingCallback id valid", true, hearingCbId ~= 0)

    -- perception:removeHearingCallback(hearingCbId)
    -- perception:clearHearingCallbacks()

    -- ---------- DAMAGE CALLBACK ----------
    local damageCbId = perception:addDamageCallback(
        function(instId, dmg)
            print("I can feel pain", instId, "with damage", dmg)
        end)

    testEqual("AddDamageCallback id valid", true, damageCbId ~= 0)

    -- perception:removeDamageCallback(damageCbId)
    -- perception:clearDamageCallbacks()

    print("=== PerceptionComponent with Perception System end ===")
end

function behavior:start()
    TestPerceptionComponent(self)
    TestPerceptionSystem(self)
    TestPerceptionComponentWithPerceptionSystem(self)
end

local first = true

function behavior:update(dt)
    if first then 
        first = false
        local perception = self.owner:getPerception()
        perception:makeNoise(75)
        perception:dealDamage(perception, 69)
    end
end

function behavior:destroy()

end

return behavior
```
