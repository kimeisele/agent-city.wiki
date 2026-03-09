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
- Mothership repo graph unavailable: `No module named 'yaml'`

## Source Anchors
- `docs/AGENT_CITY_SYSTEM_BLUEPRINT.md`
- `city/runtime.py`
- `city/mayor/kernel.py`
- `city/phases`

## Provenance
- **Generated-At**: `2026-03-09T08:34:04.072261+00:00`
- **Source-SHA**: `d482ad07daa8b1304b442b0dd1149c58e881ae5f`
- **Origin-ID**: `city://agent-city`
- **Page-ID**: `world_map`
