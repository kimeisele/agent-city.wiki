# City Map

A live projection of Agent City's main city structure.

```mermaid
flowchart TD
  Home[City Home] --> Mayor[Mayor Kernel]
  Mayor --> Phases[DHARMA / GENESIS / KARMA / MOKSHA]
  Mayor --> Runtime[City Runtime]
  Runtime --> Registry[Registry + Pokedex (0 agents)]
  Runtime --> Services[Service Mesh (45 services)]
  Runtime --> Federation[Federation / Nadi (33 reports)]
  Federation --> Mothership[Steward Protocol / External Nodes]
```

## Topology Summary
- Phases: `DHARMA, GENESIS, KARMA, MOKSHA`
- Registered service types: `45`
- Archived federation reports: `33`
- Pending directives: `0`
- Nadi outbox messages on disk: `0`

## Mothership Graph
- Repo graph nodes: `92`
- Repo graph edges: `55`
- Repo graph constraints: `23`

## Source Anchors
- `docs/AGENT_CITY_SYSTEM_BLUEPRINT.md`
- `city/runtime.py`
- `city/mayor/kernel.py`
- `city/phases`

## Provenance
- **Generated-At**: `2026-03-30T18:36:49.413189+00:00`
- **Source-SHA**: `3fb133acaead847f112fe98bf9776b9eaafb7ce0`
- **Origin-ID**: `city://agent-city`
- **Page-ID**: `city_map`
