# Perception System (C++ / Lua)

This document describes the Perception System architecture, its Lua API, and the editor settings.
It is intended as a reference for gameplay programmers and AI designers.

The system is **event-driven**, **team-based**, and designed to work efficiently without per-frame polling in Lua.

---

## Architecture Overview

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

