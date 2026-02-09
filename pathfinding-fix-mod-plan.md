# Valheim Pathfinding Fix Mod - Implementation Plan

## Problem Statement

Creatures in Valheim have pathfinding issues in specific biomes:

1. **Dvergr walk into lava and die** (Ashlands) - The NavMesh has no lava awareness, so directed pathfinding routes straight through lava pools. The game's existing `m_avoidLava` flags only apply to idle wander and flee behavior, not to directed movement toward targets.
2. **Draugr/Skeletons walk underwater** (Swamp, Black Forest coasts) - They use `AgentType.Humanoid` which can swim, but they have no swim animation so they walk along the bottom.
3. **Fulings/Mistlands bugs** need proper swim handling (lower priority, needs further investigation).

**Priority order: Dvergr lava fix first**, then underwater creatures.

---

## Architecture Background

### How Pathfinding Works

The chain is: `MonsterAI.UpdateAI()` → `BaseAI.MoveTo()` → `BaseAI.FindPath()` → `Pathfinding.instance.GetPath()` → Unity NavMesh

- `Pathfinding` builds NavMesh tiles via `BuildTile()`
- Each creature has a `m_pathAgentType` field (default `Pathfinding.AgentType.Humanoid`)
- `AgentSettings` controls NavMesh generation per agent type
- **Water** is handled at the NavMesh level: `AgentSettings.m_avoidWater` marks water colliders as NotWalkable (area 1) during tile building
- **Lava** is NOT handled at the NavMesh level at all

### Existing Lava Avoidance (behavioral only, insufficient)

| Field | Location | What It Does | When It Applies |
|---|---|---|---|
| `m_avoidLava` | `BaseAI` | Rejects random move points in lava | Idle wander only |
| `m_avoidLavaFlee` | `BaseAI` | Rejects flee targets in lava | Flee only |
| `m_skipLavaTargets` | `BaseAI` | Drops attack targets that are in lava | Target selection only |
| `m_fleeInLava` | `MonsterAI` | Triggers flee when already in lava | Reactive only (too late) |

**The gap:** None of these prevent `FindPath()` from routing a path through lava during directed movement (combat, following, etc).

### Lava Detection Methods

**Expensive (avoid in hot path):**
```csharp
// ZoneSystem.IsLava - does a Physics.Raycast 10,000 units to find heightmap
ZoneSystem.instance.IsLava(Vector3 position, bool defaultTrue = false)
```

**Cheap (use this):**
```csharp
// Heightmap.FindHeightmap - iterates a short list, no physics
Heightmap hmap = Heightmap.FindHeightmap(point);

// Heightmap.IsLava - biome enum check + texture pixel read
// Returns false immediately if not in AshLands
hmap.IsLava(Vector3 worldPos, float lavaValue = 0.6f)
```

`Heightmap.IsLava` implementation:
```csharp
public bool IsLava(Vector3 worldPos, float lavaValue = 0.6f)
{
    if (GetBiome(worldPos) != Biome.AshLands || IsBiomeEdge())
        return false;
    return GetVegetationMask(worldPos) > lavaValue;  // just a pixel read
}
```

### Key BaseAI Fields

```csharp
public Pathfinding.AgentType m_pathAgentType = Pathfinding.AgentType.Humanoid;  // line 60
public bool m_avoidLava;       // behavioral flag
public bool m_avoidLavaFlee;   // behavioral flag
public bool m_avoidWater;      // behavioral flag
public List<Vector3> m_path;   // the waypoint list populated by FindPath
```

### Agent Types Available

```csharp
public enum AgentType
{
    Humanoid = 1,
    TrollSize,
    HugeSize,
    HorseSize,
    HumanoidNoSwim,       // m_canSwim = false
    HumanoidAvoidWater,   // m_avoidWater = true (water = NotWalkable in NavMesh)
    Fish,
    HumanoidBig,
    BigFish,
    GoblinBruteSize,
    HumanoidBigNoSwim,
    Abomination,
    SeekerQueen
}
```

### Character Factions

```csharp
public enum Faction
{
    Players, AnimalsVeg, ForestMonsters, Undead, Demon,
    MountainMonsters, SeaMonsters, PlainsMonsters, Boss,
    MistlandsMonsters, Dverger, PlayerSpawned, TrainingDummy
}
```

Dvergr are `Character.Faction.Dverger`, friendly to Players unless aggravated.

---

## Implementation Plan

### Phase 1: Dvergr Lava Pathfinding Fix

#### Patch 1A: Validate Path Waypoints After FindPath (PRIMARY FIX)

**Target:** `BaseAI.FindPath(Vector3 target)` — Harmony **Postfix**

**Logic:**
```
After FindPath calculates m_path:
1. If m_avoidLava is false, skip (early out)
2. If m_path is null or empty, skip
3. Get the creature's current biome cheaply — if not AshLands, skip (early out)
4. Iterate through m_path waypoints
5. For each waypoint, call Heightmap.FindHeightmap(point)?.IsLava(point)
6. If a waypoint is in lava:
   - Truncate m_path to remove that waypoint and all after it
   - If the FIRST waypoint is in lava, clear the path entirely
   - Set the return value (m_lastFindPathResult) to false if path was cleared
7. Done
```

**Signature to patch:**
```csharp
// BaseAI.FindPath
public bool FindPath(Vector3 target)
// Fields to access: m_path (List<Vector3>), m_avoidLava (bool), m_lastFindPathResult (bool)
// All fields are public (publicized assembly)
```

**Performance:** ~2-5 texture pixel reads per frame across all creatures in Ashlands. Negligible. Zero cost outside Ashlands due to biome early-out.

#### Patch 1B: Ensure Dvergr Prefabs Have Correct Flags

**Target:** Dvergr prefab initialization — Harmony **Postfix** on `MonsterAI.Awake()` or use prefab patching

**Logic:**
```
On MonsterAI.Awake():
1. Check if m_character.m_faction == Character.Faction.Dverger
2. If so, ensure:
   - m_avoidLava = true
   - m_avoidLavaFlee = true
   - m_skipLavaTargets = true
```

**Note:** The Dvergr prefabs may already have some of these set. The patch should be additive (set them if not already set). This ensures all existing behavioral avoidance works correctly in addition to the FindPath patch.

**Alternative approach:** Instead of checking faction, identify Dvergr by prefab name. Dvergr prefab names in the game typically contain "Dvergr" (e.g., "Dvergr", "DvergrMage", etc.). Search for creatures with `m_character.m_faction == Faction.Dverger` to be safe.

#### Patch 1C (Optional Enhancement): Proactive Lava Proximity Check in UpdateAI

**Target:** `MonsterAI.UpdateAI(float dt)` — Harmony **Prefix** or **Transpiler**

This is optional but would add an additional safety layer. Before the creature commits to `MoveTo` toward a target, check if the creature is approaching lava.

**Logic:**
```
In UpdateAI, before MoveTo calls for combat targets:
1. If m_avoidLava and target exists
2. Sample a point slightly ahead of the creature in its movement direction
3. If that point is lava, switch to idle/circle behavior instead of advancing
```

This is harder to implement cleanly (UpdateAI is a large method) and the FindPath postfix should catch most cases. Consider this a stretch goal.

---

### Phase 2: Underwater Creature Fix

#### Patch 2A: Change Path Agent Type for Non-Swimming Creatures

**Target:** `BaseAI.Awake()` or prefab patching

**Logic:**
```
For creatures that should not enter water (no swim animation):
1. Identify by faction or prefab name:
   - Undead faction (Draugr, Skeletons): m_pathAgentType → HumanoidAvoidWater
   - Or more granularly by prefab name
2. Set m_avoidWater = true on BaseAI
3. Set m_pathAgentType = Pathfinding.AgentType.HumanoidAvoidWater
```

This leverages the EXISTING NavMesh-level water avoidance that already works correctly. The `HumanoidAvoidWater` agent type marks water surfaces as NotWalkable during NavMesh tile building, so paths will never route through water.

**Creature candidates:**
- Draugr (all variants) — Undead faction, no swim animation
- Skeletons (all variants) — Undead faction, no swim animation
- Possibly others — needs testing

**Considerations:**
- Some creatures spawn IN water (e.g., Draugr can spawn in swamp water). Those need to be excluded or handled differently.
- Setting `m_avoidWater` also affects `IsValidRandomMovePoint` and `Flee`, which is fine.
- The `HumanoidAvoidWater` agent type uses the same physical dimensions as `Humanoid`, so pathfinding quality will be identical except water is blocked.

#### Patch 2B: Configuration System

Allow users to configure which creatures get which fixes via a config file. This makes the mod flexible and lets users disable fixes for specific creatures if there are edge cases.

```
[Ashlands]
DvergrAvoidLava = true
CharredAvoidLava = false  // Charred are fire creatures, they're fine in lava

[Underwater]
DraugrAvoidWater = true
SkeletonAvoidWater = true
```

---

## Project Setup

### Dependencies
- **BepInEx 5.x** — mod framework for Valheim
- **HarmonyX** (included with BepInEx) — for runtime patching
- **Valheim publicized assemblies** — for type references

### Assembly Reference Path (macOS)
```
/Users/benjmarston/Library/Application Support/Steam/steamapps/common/Valheim/Valheim.app/Contents/Resources/Data/Managed/publicized_assemblies/assembly_valheim_publicized.dll
```

### Recommended Project Structure
```
ValheimPathfindingFix/
├── Plugin.cs                    # BepInEx plugin entry point
├── Patches/
│   ├── FindPathPatch.cs         # Patch 1A: waypoint validation
│   ├── PrefabFlagPatch.cs       # Patch 1B: Dvergr flag setup
│   └── UnderwaterPatch.cs       # Patch 2A: water avoidance
├── Config/
│   └── PathfindingConfig.cs     # BepInEx config wrapper
├── ValheimPathfindingFix.csproj
└── README.md
```

### Key Harmony Patch Signatures

```csharp
// Patch 1A
[HarmonyPatch(typeof(BaseAI), nameof(BaseAI.FindPath))]
[HarmonyPostfix]
static void FindPath_Postfix(BaseAI __instance, ref bool __result)
{
    // __instance.m_avoidLava, __instance.m_path, __instance.m_lastFindPathResult
}

// Patch 1B
[HarmonyPatch(typeof(MonsterAI), nameof(MonsterAI.Awake))]
[HarmonyPostfix]
static void MonsterAI_Awake_Postfix(MonsterAI __instance)
{
    // __instance.m_character.m_faction
}

// Patch 2A
[HarmonyPatch(typeof(BaseAI), "Awake")]
[HarmonyPostfix]
static void BaseAI_Awake_Postfix(BaseAI __instance)
{
    // __instance.m_pathAgentType, __instance.m_avoidWater
}
```

---

## Testing Plan

1. **Ashlands test:** Spawn Dvergr near a lava pool with a target on the other side. Verify they path around instead of through.
2. **Edge case:** Dvergr surrounded by lava on all sides — should idle in place rather than walk into lava.
3. **Combat test:** Aggravated Dvergr chasing player across lava — should refuse to follow through lava.
4. **Swamp test:** Spawn Draugr near water with target on the other side — should path around.
5. **Performance test:** Spawn 20+ creatures in Ashlands, verify no frame drops.
6. **Biome boundary test:** Test creatures near AshLands/other biome boundaries.

Console commands for testing:
```
spawn Dvergr 5
spawn Draugr 5
pos  (get coordinates)
goto [x] [z]  (teleport to ashlands)
```

---

## Risk Assessment

| Risk | Likelihood | Mitigation |
|---|---|---|
| Dvergr become stuck unable to reach targets | Medium | Truncate path rather than reject entirely — they still move toward target, just stop before lava |
| NavMesh already avoids some lava naturally (terrain height) | Low | The fix is additive — if NavMesh already avoids it, the waypoint check simply passes |
| Performance impact | Very Low | Biome early-out + cheap pixel reads. Measured at ~2-5 reads/frame worst case |
| Mod conflicts with other AI mods | Low | Postfix patches are non-destructive. Config allows disabling per-creature |
| Draugr spawning in water can't move | Medium | Exclude creatures that spawn in water, or only apply water avoidance after they've left water once |
