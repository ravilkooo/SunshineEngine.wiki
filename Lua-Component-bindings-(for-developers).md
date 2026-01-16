# How to expose a new Component to Lua

This guide explains the minimal steps to make a new C++ Component available in Lua using the auto-binding pipeline.

The flow is designed so you do not touch central files. Each component self-registers its usertype and adds a getter on GameObject.

## Overview
- You optionally declare field/method lists in the component header via APPLY macros.
- You add a one-liner macro in the component .cpp that registers:
  - The Lua usertype (fields and/or methods).
  - A GameObject getter (e.g., `go:getMyComp()`).

## Requirements
- Include these headers in your component .cpp where you register bindings:
  ```cpp
  #include <Scripting/AutoBindings.h>
  #include <Scripting/ComponentBindings.h>
  ```
- Fields you expose must be public.

## Step 1 — Define APPLY macros in your component header
APPLY macros expand entries by calling a provided functor macro.

- Fields (pairs: "name", &Class::member):
  ```cpp
  #ifndef MYCOMP_LUA_FIELDS_APPLY
  #define MYCOMP_LUA_FIELDS_APPLY(F) \
      F(someField) , \
      F(otherField)
  #endif
  ```

- Methods (pairs: "luaName", callable):
  ```cpp
  #ifndef MYCOMP_LUA_METHODS_APPLY
  #define MYCOMP_LUA_METHODS_APPLY(FM) \
      FM("doSomething", [](MyComp* self, int x){ self->DoSomething(x); })
  #endif
  ```

Rules:
- Separate entries with commas, no trailing comma.
- For methods that take strings, prefer `const char*` or `std::string` and convert as needed.

## Step 2 — Register in the component .cpp
Use one of the templates below depending on what you expose.

### A) Fields only
```cpp
#define ADD_FIELD(name) #name, &MyComp::name
#define MYCOMP_FIELD_PAIRS MYCOMP_LUA_FIELDS_APPLY(ADD_FIELD)
#undef  ADD_FIELD

#define MYCOMP_METHOD_PAIRS /* empty */

LUA_REGISTER_COMPONENT(
    MyComp,
    "MyComp",
    MYCOMP_FIELD_PAIRS,
    MYCOMP_METHOD_PAIRS,
    "getMyComp")
```

### B) Methods only
```cpp
#define ADD_METHOD(k, fn) k, fn

LUA_REGISTER_COMPONENT(
    MyComp,
    "MyComp",
    /* no fields */ ,
    MYCOMP_LUA_METHODS_APPLY(ADD_METHOD),
    "getMyComp")
#undef ADD_METHOD
```

### C) Fields + Methods
To reliably separate lists, start the methods with a leading comma:
```cpp
#define ADD_FIELD(name) #name, &MyComp::name
#define MYCOMP_FIELD_PAIRS MYCOMP_LUA_FIELDS_APPLY(ADD_FIELD)
#undef  ADD_FIELD

#define ADD_METHOD_WITH_LEAD(k, fn) , k, fn
#define MYCOMP_METHOD_PAIRS MYCOMP_LUA_METHODS_APPLY(ADD_METHOD_WITH_LEAD)
#undef  ADD_METHOD_WITH_LEAD

LUA_REGISTER_COMPONENT(
    MyComp,
    "MyComp",
    MYCOMP_FIELD_PAIRS
    MYCOMP_METHOD_PAIRS,
    "getMyComp")
```

Note:
- Always `#undef` temporary helper macros (like `ADD_FIELD`).

## Step 3 - Register all
3.1 - For register component
For get any component from GameObject need add his to this macros from ComponentBindings.h:
```cpp
// Macro list of GameObject getters to expose in Lua
#ifndef GAMEOBJECT_LUA_GETTERS_APPLY
#define GAMEOBJECT_LUA_GETTERS_APPLY(F) \
    F(TransformComponent, "getTransform") , \
    F(RenderComponent, "getRender") , \
    F(PerceptionComponent, "getPerception")
#endif
```
3.2 - For register singleton
For get any singleton class you need add his to RegisterAll from ComponentBindings.cpp. Example:
```cpp
    lua.set_function("PerceptionSystem", []() -> PerceptionSystem& {
        return PerceptionSystem::Get();
        });
```

## Using from Lua
```lua
local c = self.owner:getMyComp()
if c then
  -- Fields
  c.someField = 10

  -- Methods
  c:doSomething(42)
end
```

## How the system works internally
- `ComponentBindings.cpp` registers base types and a base `GameObject` usertype.
- `AutoBindings::RegisterAll(lua)` executes all component binders registered via `LUA_REGISTER_COMPONENT`.
- The macro also attaches a getter to `GameObject`: `lua["GameObject"]["getMyComp"] = &ScriptingBindings::GO_Get<MyComp>;`.

## Checklist
- [ ] Public fields listed in `MYCOMP_LUA_FIELDS_APPLY(F)` (if any).
- [ ] Methods listed in `MYCOMP_LUA_METHODS_APPLY(FM)` (if any).
- [ ] One `LUA_REGISTER_COMPONENT(...)` call in the component .cpp.
- [ ] No dangling commas when a list is empty.
- [ ] Temporary helper macros are undefined after use.
- [ ] Build and test from Lua.
