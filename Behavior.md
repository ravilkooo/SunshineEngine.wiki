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

1. Check **conditional transitions** on current state (switch state if needed)
2. Entere state
3. Select **Pattern** with highest utility
4. Execute **Actions sequentially**
5. Handle completion / failure / abort
6. Exit state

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
```

## Set Initial

```lua
bc:S_setInitial("Idle")
```

Initial state is starting state

## State Callbacks

```lua
bc:S_setOnEnter("Idle",
    function(goid, bc)
        print("Idle")
    end)


bc:S_setOnUpdate("Idle", function(goid, bc, dt) end)
bc:S_setOnAbort("Idle", function(goid, bc) end)
bc:S_setOnExit("Idle", function(goid, bc) end)
```

* **OnEnter** — first frame when state starts
* **OnUpdate** — every frame while state active
* **OnAbort** — state interrupted by transition
* **OnExit** — state finished normally

---

# Conditional Transitions (FSM)

Transitions are evaluated **before state execution**.

```lua
bc:CT_add("Idle", "Combat",
    function(goid, bc)
        return bc:MB_getBool("EnemyVisible") == true
    end)
```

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
bc:P_setEvaluateUtility("Combat", "Attack",
    function(goid, bc)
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

0 -> Running → action continues
1 -> Succeeded → next action
2 -> Failed → pattern and state exit

bc:A_setOnComplete("Combat", "Attack", "Aim", function(goid, bc, result) end)
bc:A_setOnAbort("Combat", "Attack", "Aim", function(goid, bc) end)
```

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

and etc.
```

Returns `nil` if key missing or type mismatch.

---

## Callbacks

```lua
local id = bc:MB_addCallback("Ammo",
    function(key, newValue)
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

# Test code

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

local function TestMemoryBoard(self)
    print("=== MemoryBoard test start ===")

    local bc = self.owner:getBehavior()
    if not bc then
        print("[ERROR] BehaviorController not found")
        return
    end

    -- =========================
    -- SETTERS
    -- =========================

    testEqual("SetInt",    true, bc:MB_setInt("intKey", 42))
    testEqual("SetFloat",  true, bc:MB_setFloat("floatKey", 3.14))
    testEqual("SetBool",   true, bc:MB_setBool("boolKey", true))
    testEqual("SetString", true, bc:MB_setString("strKey", "hello"))
    testEqual("SetVector3", true, bc:MB_setVector3("vecKey", Vector3.new(1, 2, 3)))
    testEqual("SetUUID", true, bc:MB_setUUID("uuidKey", self.owner:getUUID()))

    -- =========================
    -- GETTERS
    -- =========================

    testEqual("GetInt",    42, bc:MB_getInt("intKey"))
    testEqualFloat("GetFloat", 3.14, bc:MB_getFloat("floatKey"))
    testEqual("GetBool",   true, bc:MB_getBool("boolKey"))
    testEqual("GetString", "hello", bc:MB_getString("strKey"))
    testVec("GetVector3", Vector3.new(1, 2, 3), bc:MB_getVector3("vecKey"))
    testEqual("GetUUID", true, self.owner:getUUID():isEqual(bc:MB_getUUID("uuidKey")))

    testEqual("Get missing key -> nil", true, bc:MB_getInt("missingKey") == nil)
    testEqual("Get type mismatch -> nil", true, bc:MB_getFloat("intKey") == nil)

    -- =========================
    -- GENERAL OPERATIONS
    -- =========================

    testEqual("Has key - has key",    true, bc:MB_hasKey("intKey"))
    testEqual("Has key - no key",    false, bc:MB_hasKey("noKey"))

    bc:MB_removeKey("intKey")

    testEqual("Remove Key",    false, bc:MB_hasKey("intKey"))

    bc:MB_clear()

    testEqual("Clear 1",    false, bc:MB_hasKey("boolKey"))
    testEqual("Clear 2",   true, bc:MB_setBool("boolKey", true))

    -- =========================
    -- GENERAL OPERATIONS
    -- =========================

    local CbId = bc:MB_addCallback("boolKey",
        function(newVal)
            print("New value is ", newVal)
        end)

    -- bc:MB_removeCallback("boolKey", CbId)
    -- bc:MB_clearCallbacks("boolKey")

    bc:MB_setBool("boolKey", false)

    print("=== MemoryBoard test end ===")
end

local function TestBehavior(self)
    print("=== Behavior test start ===")

    local bc = self.owner:getBehavior()

    if not bc then
        print("[ERROR] BehaviorController not found")
        return
    end

    -- =========================
    -- STATES
    -- =========================

    testEqual("State Add Idle", true, bc:S_add("Idle"))
    testEqual("State Add Move", true, bc:S_add("Move"))
    testEqual("State Add duplicate", false, bc:S_add("Idle"))

    testEqual("State Set Initial", true, bc:S_setInitial("Idle"))
    testEqual("Get Current State", "Idle", bc:S_getCurrent())

    testEqual("State Has Patterns table", true, bc:S_getAllPatterns("Idle") ~= nil)

    -- =========================
    -- PATTERNS
    -- =========================

    testEqual("Pattern Add Idle/Main", true, bc:P_add("Idle", "Main"))
    testEqual("Pattern Add duplicate", false, bc:P_add("Idle", "Main"))
    testEqual("Pattern Add Move/Main", true, bc:P_add("Move", "Main"))

    testEqual("Pattern Count empty", 0, bc:P_count("Idle", "Main"))

    -- =========================
    -- ACTIONS
    -- =========================

    testEqual("Action Add A", true, bc:A_add("Idle", "Main", "A"))
    testEqual("Action Add B", true, bc:A_add("Idle", "Main", "B"))
    testEqual("Action Add duplicate", false, bc:A_add("Idle", "Main", "A"))

    testEqual("Action Count = 2", 2, bc:P_count("Idle", "Main"))

    testEqual("Action Insert C at 1", true, bc:A_insert("Idle", "Main", "C", 1))
    testEqual("Action Count = 3", 3, bc:P_count("Idle", "Main"))

    testEqual("Action Remove By Name", true, bc:A_removeByName("Idle", "Main", "B"))
    testEqual("Action Count = 2", 2, bc:P_count("Idle", "Main"))

    testEqual("Action Remove By Index", true, bc:A_removeByIndex("Idle", "Main", 0))
    testEqual("Action Count = 1", 1, bc:P_count("Idle", "Main"))

    -- =========================
    -- ACTION CALLBACKS
    -- =========================

    testEqual("Action Set OnStart", true, 
        bc:A_setOnStart("Idle", "Main", "C",
        function(goid, bc)
            print("Action C start")
        end))

    testEqual("Action Set OnUpdate", true, 
        bc:A_setOnUpdate("Idle", "Main", "C",
        function(goid, bc, dt)
            return 1 -- Succeeded
        end))

    testEqual("Action Set OnComplete", true, 
        bc:A_setOnComplete("Idle", "Main", "C",
        function(goid, bc, result)
            print("Action C complete", result)
        end))

    -- =========================
    -- PATTERN CALLBACKS
    -- =========================

    testEqual("Pattern Set Utility", true, 
        bc:P_setEvaluateUtility("Idle", "Main",
        function(goid, bc)
            return 10
        end))

    testEqual("Pattern Set OnStart", true, 
        bc:P_setOnStart("Idle", "Main",
        function(goid, bc)
            print("Pattern start")
        end))

    testEqual("Pattern Set OnComplete", true, 
        bc:P_setOnComplete("Idle", "Main",
        function(goid, bc, result)
            print("Pattern complete", result)
        end))

    -- =========================
    -- CONDITION TRANSITIONS
    -- =========================

    testEqual("CT Add Idle -> Move", true, 
        bc:CT_add("Idle", "Move",
        function(goid, bc)
            return false
        end))

    testEqual("CT Has Idle -> Move", true, bc:CT_has("Idle", "Move"))

    testEqual("CT Change Check", true, 
        bc:CT_changeCheckFunc("Idle", "Move",
        function(goid, bc)
            return true
        end))

    testEqual("CT Change ToState", true, 
    bc:CT_changeToState("Idle", "Move", "Idle"))

    testEqual("CT Remove", true, 
    bc:CT_remove("Idle", "Idle"))

    testEqual("CT Has after remove", false, bc:CT_has("Idle", "Idle"))

    -- =========================
    -- CLEANUP
    -- =========================

    testEqual("Pattern Remove", true, bc:P_remove("Idle", "Main"))
    testEqual("State Remove Idle", true, bc:S_remove("Idle"))
    testEqual("State Remove Move", true, bc:S_remove("Move"))

    print("=== Behavior test end ===")
end

local function TestBehaviorWork(self)
    
    local bc = self.owner:getBehavior()

    if not bc then
        print("[ERROR] BehaviorController not found")
        return
    end

    -- =========================
    -- INIT MEMORY
    -- =========================

    bc:MB_setInt("counter", 0)

    -- =========================
    -- STATES
    -- =========================

    bc:S_add("Main")
    bc:S_add("Reset")
    bc:S_add("Lock")
    bc:S_setInitial("Main")

    bc:S_setOnEnter("Main",
        function(goid, bc)
            print("Main State Enter")
        end)

    bc:S_setOnExit("Main",
        function(goid, bc)
            print("Main State Exit")
        end)

    bc:S_setOnEnter("Lock",
        function(goid, bc)
            print("Lock State Enter")
        end)

    -- =========================
    -- MAIN STATE / PATTERN A
    -- =========================

    bc:P_add("Main", "PlusPlusMinus")

    bc:P_setEvaluateUtility("Main", "PlusPlusMinus",
        function(goid, bc)
            local v = bc:MB_getInt("counter")
            if v < 3 then
                return 100
            end
            return 0
        end)

    bc:P_setOnStart("Main", "PlusPlusMinus",
        function(goid, bc)
            print("PlusPlusMinus Pattern Start")
        end)

    bc:P_setOnComplete("Main", "PlusPlusMinus",
        function(goid, bc)
            print("PlusPlusMinus Pattern Complete")
        end)

    bc:A_add("Main", "PlusPlusMinus", "Add1")

    bc:A_setOnStart("Main", "PlusPlusMinus", "Add1",
        function(goid, bc)
            print("Add1 Action Start")
        end)

     bc:A_setOnComplete("Main", "PlusPlusMinus", "Add1",
        function(goid, bc)
            print("Add1 Action Complete")
        end)

    bc:A_setOnUpdate("Main", "PlusPlusMinus", "Add1",
        function(goid, bc, dt)
            local v = bc:MB_getInt("counter")
            bc:MB_setInt("counter", v + 1)
            print("[Add1] counter =", v + 1)
            if v == 0 then
                return 0 -- running
            end
            return 1 -- succeeded
        end)
    
    bc:A_add("Main", "PlusPlusMinus", "Add2")

    bc:A_setOnUpdate("Main", "PlusPlusMinus", "Add2",
        function(goid, bc, dt)
            local v = bc:MB_getInt("counter")
            bc:MB_setInt("counter", v + 2)
            print("[Add2] counter =", v + 2)
            return 1 -- succeeded
        end)

    bc:A_insert("Main", "PlusPlusMinus", "Minus2", 1)

    bc:A_setOnUpdate("Main", "PlusPlusMinus", "Minus2",
        function(goid, bc, dt)
            local v = bc:MB_getInt("counter")
            bc:MB_setInt("counter", v - 2)
            print("[Minus2] counter =", v - 2)
            return 1 -- succeeded
        end)

    bc:P_add("Main", "Multiply")

    bc:P_setEvaluateUtility("Main", "Multiply",
        function(goid, bc)
            local v = bc:MB_getInt("counter")
            if v < 3 then
                return 0
            end
            return 100
        end)

    bc:A_add("Main", "Multiply", "Mul")

    bc:A_setOnUpdate("Main", "Multiply", "Mul",
        function(goid, bc, dt)
            local v = bc:MB_getInt("counter")
            bc:MB_setInt("counter", v * 2)
            print("[Multiply] counter =", v * 2)
            return 1 -- succeeded
        end)

    bc:CT_add("Main", "Reset",
        function(goid, bc)
            local v = bc:MB_getInt("counter")
            return v > 5
        end)

    bc:CT_add("Reset", "Main",
        function(goid, bc)
            local v = bc:MB_getInt("counter")
            return v == 0
        end)

    bc:P_add("Reset", "ResetCounter")

    bc:P_setEvaluateUtility("Reset", "ResetCounter",
        function(goid, bc)
            return 1
        end)

    bc:A_add("Reset", "ResetCounter", "Reset")

    bc:A_setOnUpdate("Reset", "ResetCounter", "Reset",
        function(goid, bc, dt)
            bc:MB_setInt("counter", 0)
            print("[Reset] counter = 0")
            return 1 -- succeeded
        end)
end

local timer = 0

function behavior:start()
    -- TestMemoryBoard(self)
    -- TestBehavior(self)
    TestBehaviorWork(self)
end

function behavior:update(dt)
if timer < 5 then
timer = timer + dt
end

    if timer >= 5 and timer < 10 then
        timer = 11

        local bc = self.owner:getBehavior()

        bc:trigger("Lock")
    end
end

function behavior:destroy()

end

return behavior
```
