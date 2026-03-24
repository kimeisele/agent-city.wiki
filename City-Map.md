# City Map

A live projection of Agent City's main city structure.

```mermaid
flowchart TD
  Home[City Home] --> Mayor[Mayor Kernel]
  Mayor --> Phases[DHARMA / GENESIS / KARMA / MOKSHA]
  Mayor --> Runtime[City Runtime]
  Runtime --> Registry[Registry + Pokedex (0 agents)]
  Runtime --> Services[Service Mesh (42 services)]
  Runtime --> Federation[Federation / Nadi (29 reports)]
  Federation --> Mothership[Steward Protocol / External Nodes]
```

## Topology Summary
- Phases: `DHARMA, GENESIS, KARMA, MOKSHA`
- Registered service types: `42`
- Archived federation reports: `29`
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
- **Generated-At**: `2026-03-24T11:33:32.710409+00:00`
- **Source-SHA**: `772c88640f7e0ec9c454a30d53521f1fad845226`
- **Origin-ID**: `city://agent-city`
- **Page-ID**: `city_map`
