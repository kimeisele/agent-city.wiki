# Mothership Agent Constellation

## Mothership Agent Constellation
The highest-signal agent nodes currently exposed by the steward-protocol repo graph.

| Agent Node | Domain | Critical | Varsha | Description |
| :--- | :--- | :--- | :--- | :--- |
| `civic` | `governance` | yes | `ilavrta` | Central authority, licensing, registry. Mount Meru. |
| `herald` | `media` | yes | `bhadrashva` | Content generation, broadcasting. Sacred voice. |
| `science` | `science` | no | `hari_varsha` | Research, external knowledge. Fact verification. |
| `artisan` | `infrastructure` | no | `kimpurasha` | Media operations, creation. |
| `lens` | `science` | no | `hari_varsha` | Analytics, data visualization, observation. |
| `auditor` | `enforcement` | yes | `krauncha` | GAD-000 compliance, invariant checking. |
| `watchman` | `enforcement` | yes | `krauncha` | Firewall, violation detection. |
| `agora` | `infrastructure` | yes | `loka_loka` | Broadcast channel, API gateway. Firewall to external world. |
| `engineer` | `infrastructure` | no | `kimpurasha` | Meta-building, system improvement. |
| `forum` | `governance` | no | `nishada` | Proposals, voting, execution. |

## Constellation Links
### `civic`
- `civic` -[overrides]-> `herald`
- `civic` -[overrides]-> `temple`
- `civic` -[overrides]-> `artisan`
- `civic` -[overrides]-> `engineer`
- `civic` -[overrides]-> `science`
- `civic` -[overrides]-> `lens`

### `herald`
- `herald` -[handles]-> `moltbook_platform`
- `herald` -[overrides]-> `artisan`
- `herald` -[overrides]-> `engineer`
- `herald` -[overrides]-> `science`
- `herald` -[overrides]-> `lens`
- `herald` -[overrides]-> `forum`

### `science`
- `science` -[handles]-> `concept_research`
- `science` -[depends_on]-> `civic`
- `science` -[depends_on]-> `agora`
- `science` -[implies]-> `lens`

### `artisan`
- `artisan` -[handles]-> `concept_infrastructure`
- `artisan` -[implies]-> `herald`


## Provenance
- **Generated-At**: `2026-10-20T19:17:05.849074+00:00`
- **Source-SHA**: `2120e2a6b61e8c520bbb44cc364a17fccf6635cb`
- **Origin-ID**: `city://agent-city`
- **Page-ID**: `protocol_mothership_agent_constellation`
