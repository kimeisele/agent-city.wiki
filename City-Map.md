# City Map

A live projection of Agent City's main city structure.

```mermaid
flowchart TD
  Home[City Home] --> Mayor[Mayor Kernel]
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
- Repo graph nodes: `92`
- Repo graph edges: `55`
- Repo graph constraints: `23`

## Source Anchors
- `docs/AGENT_CITY_SYSTEM_BLUEPRINT.md`
- `city/runtime.py`
- `city/mayor/kernel.py`
- `city/phases`

## Provenance
- **Generated-At**: `2026-03-12T20:28:03.986866+00:00`
- **Source-SHA**: `42a4598aaf4cf4c9582463a7da059b003d05e178`
- **Origin-ID**: `city://agent-city`
- **Page-ID**: `city_map`
