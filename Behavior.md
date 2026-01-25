# Behavior Controller System (C++ / Lua)

This document describes the **Behavior Controller** architecture, execution model, and Lua API.
It is intended as a practical reference for **gameplay programmers and AI designers**.

The system combines:

* **Finite State Machine (FSM)**
* **Utility-based pattern selection**
* **Sequential actions**
* **Lua-driven logic**
* **Shared blackboard (MemoryBoard)**

All high-level behavior logic is authored in **Lua**, while execution, ordering, and safety are handled in **C++**.

---

# High-Level Architecture

```
BehaviorController
 ├─ States
 │   ├─ Patterns (utility-based choice)
 │   │   ├─ Actions (sequential execution)
 │   │   └─ Lua callbacks
 │   └─ Conditional Transitions
 └─ MemoryBoard (shared blackboard + callbacks)
```

### Core Ideas

* **State** — high-level AI mode (Idle, Combat, Patrol, etc.)
* **Pattern** — a behavior option inside a state (Attack, Chase, Reload)
* **Action** — atomic step executed sequentially (MoveTo, Aim, Shoot)
* **Utility** — Lua function deciding which pattern to run
* **MemoryBoard** — typed key-value storage shared across logic layers

---

# Execution Model

### Update Flow (per frame)

1. `BehaviorController::Update()`
2. Check **conditional transitions** on current state
3. If entering state → call `OnStateEnter`
4. Select **Pattern** with highest utility
5. Execute **Actions sequentially**
6. Handle completion / failure / abort
7. Exit or switch state if needed

No polling from Lua is required — Lua only reacts when called.

---

# Lua Access

```lua
local bc = self.owner:getBehavior()
```

Returns `BehaviorController` or `nil` if missing.

---

# Enabling / Disabling

```lua
bc:setIsEnabled(true)
bc:getIsEnabled() -> bool
```

Disabled controllers do **not update**.

---

# States

## Creating States

```lua
bc:S_add("Idle")
bc:S_add("Combat")
bc:S_setInitial("Idle")
```

## State Callbacks

```lua
bc:S_setOnEnter("Idle", function(goid, bc) end)
bc:S_setOnUpdate("Idle", function(goid, bc, dt) end)
bc:S_setOnAbort("Idle", function(goid, bc) end)
bc:S_setOnExit("Idle", function(goid, bc) end)
```

### Semantics

* **OnEnter** — first frame when state starts
* **OnUpdate** — every frame while state active
* **OnAbort** — state interrupted by transition
* **OnExit** — state finished normally

---

# Conditional Transitions (FSM)

Transitions are evaluated **before state execution**.

```lua
bc:CT_add("Idle", "Combat", function(goid, bc)
    return bc:MB_getBool("EnemyVisible") == true
end)
```

### API

```lua
bc:CT_add(from, to, checkFunc)
bc:CT_has(from, to) -> bool
bc:CT_changeToState(from, oldTo, newTo)
bc:CT_changeCheckFunc(from, to, newFunc)
bc:CT_remove(from, to)
```

If condition returns `true`, the controller switches state immediately.

---

# Patterns (Utility Behaviors)

Patterns exist **inside states** and compete by utility value.

## Creating Patterns

```lua
bc:P_add("Combat", "Attack")
bc:P_add("Combat", "Chase")
```

## Utility Function

```lua
bc:P_setEvaluateUtility("Combat", "Attack", function(goid, bc)
    local ammo = bc:MB_getInt("Ammo") or 0
    return ammo > 0 and 10 or -100
end)
```

* Highest utility wins
* If utility function is missing → `-inf`

---

## Pattern Callbacks

```lua
bc:P_setOnStart("Combat", "Attack", function(goid, bc) end)
bc:P_setOnUpdate("Combat", "Attack", function(goid, bc, dt) end)
bc:P_setOnAbort("Combat", "Attack", function(goid, bc) end)
bc:P_setOnComplete("Combat", "Attack", function(goid, bc, result) end)
```

`result`:

* `1` — succeeded
* `2` — failed

---

# Actions (Sequential Steps)

Actions execute **in order** inside a Pattern.

## Creating Actions

```lua
bc:A_add("Combat", "Attack", "Aim")
bc:A_add("Combat", "Attack", "Shoot")
```

Insert at index:

```lua
bc:A_insert("Combat", "Attack", "Reload", 1)
```

---

## Action Callbacks

```lua
bc:A_setOnStart("Combat", "Attack", "Aim", function(goid, bc) end)

bc:A_setOnUpdate("Combat", "Attack", "Aim", function(goid, bc, dt)
    return 0 -- Running
end)

bc:A_setOnComplete("Combat", "Attack", "Aim", function(goid, bc, result) end)
bc:A_setOnAbort("Combat", "Attack", "Aim", function(goid, bc) end)
```

### Action Return Values

```lua
0 -> Running
1 -> Succeeded
2 -> Failed
```

* `Succeeded` → next action
* `Failed` → pattern fails
* `Running` → action continues

---

# Abort System

* State change triggers **Abort**
* Current action receives `OnActionAbort`
* Pattern receives `OnPatternAbort`
* State receives `OnStateAbort`

Manual trigger:

```lua
bc:trigger("Idle")
```

---

# MemoryBoard (Blackboard)

Typed shared storage with **change callbacks**.

## Setters

```lua
bc:MB_setInt("Ammo", 30)
bc:MB_setFloat("Health", 100.0)
bc:MB_setBool("EnemyVisible", true)
bc:MB_setString("Target", "Player")
bc:MB_setVector3("LastPos", Vector3.new(...))
bc:MB_setUUID("TargetId", uuid)
```

## Getters

```lua
bc:MB_getInt("Ammo")        -> int | nil
bc:MB_getFloat("Health")    -> float | nil
bc:MB_getBool("EnemyVisible") -> bool | nil
```

Returns `nil` if key missing or type mismatch.

---

## Callbacks

```lua
local id = bc:MB_addCallback("Ammo", function(key, newValue)
    print("Ammo changed", newValue)
end)

bc:MB_removeCallback("Ammo", id)
bc:MB_clearCallbacks("Ammo")
```

Callbacks trigger **only on value change**.

---

# Debug / Introspection

```lua
bc:getAllStates() -> table
bc:S_getCurrent() -> string
bc:P_getAllActions(state, pattern) -> table
bc:P_count(state, pattern) -> int
```

---

# Design Notes

* Lua never controls flow directly — only returns intent
* C++ guarantees ordering, safety, and lifecycle
* Utility selection avoids hard-coded FSM explosion
* MemoryBoard replaces global state and polling

---

# Typical Use Case

* **FSM** for macro behavior
* **Utility AI** inside states
* **Action chains** for animation / gameplay sync

This system scales cleanly from simple NPCs to complex combat AI.

---

If you want next:

* real AI example (Idle → Patrol → Combat)
* diagram version
* comparison with BT / GOAP
* editor workflow

Just say the word.
