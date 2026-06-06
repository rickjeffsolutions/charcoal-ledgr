# CharcoalLedgr
> Turning artisanal kiln batches into verified carbon credits — because spreadsheets don't count as MRV.

CharcoalLedgr is the infrastructure layer that connects small-scale charcoal producers to voluntary carbon markets. It ingests batch data via SMS and feature phone, aggregates chain-of-custody records across the full wood-to-carbon pipeline, and outputs monitoring reports that VCS and Gold Standard auditors actually accept. This is the software that turns a mud kiln in Zambia into a $15-per-ton deal.

## Features
- Full batch lifecycle tracking from wood sourcing through kiln yield and final inventory
- Automated MRV report generation across 14 configurable carbon accounting methodologies
- Two-way SMS sync via Africa's Talking gateway for producers with no smartphone or data plan
- VCS- and Gold Standard-compatible export formats. Out of the box. No post-processing.
- Tamper-evident chain-of-custody ledger with cryptographic batch fingerprinting

## Supported Integrations
Africa's Talking, Verra Registry API, Gold Standard Impact Registry, Twilio, CarbonChain, OpenMRV, KoboToolbox, ApexCarbon, FieldStack, ClimateTRACE, Salesforce Net Zero Cloud, CarbonBright

## Architecture
CharcoalLedgr is built as a set of loosely coupled microservices — ingestion, aggregation, report rendering, and registry sync — communicating over an internal message bus. Batch records are persisted in MongoDB, chosen because the document model maps cleanly onto the variable structure of producer-submitted field data. The SMS gateway layer runs as a stateless worker fleet that normalizes inputs before they ever touch the core ledger. Report templates are compiled server-side using a custom DSL I wrote specifically for carbon accounting schemas, because nothing off the shelf came close.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.