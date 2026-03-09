# World Map

A live projection of Agent City's main world structure.

```mermaid
flowchart TD
  Home[World Home] --> Mayor[Mayor Kernel]
  Mayor --> Phases[DHARMA / GENESIS / KARMA / MOKSHA]
  Mayor --> Runtime[City Runtime]
  Runtime --> Registry[Registry + Pokedex (0 agents)]
  Runtime --> Services[Service Mesh (42 services)]
  Runtime --> Federation[Federation / Nadi (24 reports)]
  Federation --> Mothership[Steward Protocol / External Nodes]
```

## Topology Summary
- Phases: `DHARMA, GENESIS, KARMA, MOKSHA`
- Registered service types: `42`
- Archived federation reports: `24`
- Pending directives: `0`
- Nadi outbox messages on disk: `1`

## Mothership Graph
- Mothership repo graph unavailable: `missing_mothership_repo`

## Source Anchors
- `docs/AGENT_CITY_SYSTEM_BLUEPRINT.md`
- `city/runtime.py`
- `city/mayor/kernel.py`
- `city/phases`

## Provenance
- **Generated-At**: `2026-03-09T07:36:40.174676+00:00`
- **Source-SHA**: `ebc792ecf2d144c94cdc1206fa0c08793a98e3be`
- **Origin-ID**: `city://agent-city`
- **Page-ID**: `world_map`
