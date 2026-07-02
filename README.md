# LoftLedger Pro
> Registry and race-result platform for competitive pigeon racing

LoftLedger Pro is an early-stage concept for a purpose-built registry platform aimed at competitive pigeon racing clubs and national federations. It targets the core pain points that spreadsheets and manual timing can't reliably solve: disputed finish times, pedigree record-keeping, and sanctioning compliance. This is a prototype — the ideas are solid, the code is not yet production-ready.

## Features
- **GPS clock arbitration** — ingests telemetry from electronic timing systems and resolves disputed finishes against registered trap coordinates
- **Velocity calculation** — computes race velocity per bird using release point, trap coordinates, and arbitrated clock data
- **Certified result output** — produces race results in a format designed to be authoritative and audit-friendly
- **Pedigree lineage tracking** — records bird ancestry across generations within the registry
- **Loft and licensing management** — tracks loft registration and basic sanctioning body compliance fields for federation use

## Integrations
None yet. The concept calls for ingestion from electronic timing hardware (e.g. BENZING, Bricon-style systems), but no external services are wired up in the current prototype.

## Architecture
The project is a single-codebase prototype exploring the core data model: birds, lofts, races, timing events, and pedigree links. There is no production database, message queue, or deployment infrastructure in place — the current focus is on validating the domain logic and calculation approach before layering in persistence and APIs.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT