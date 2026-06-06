# CHANGELOG

All notable changes to CharcoalLedgr are documented here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-22

- Fixed a regression in the VCS monitoring report generator that was dropping batch entries when producers submitted via SMS with non-standard date formats (#1337). This was quietly breaking reports for three sites in Eastern Province and I didn't catch it until an offset buyer flagged the discrepancy.
- Improved kiln yield calculation to account for partial burns — previously any batch logged as "incomplete" just got zeroed out, which was wrong and was undercounting carbon sequestration estimates across the board (#1341)
- Minor fixes

---

## [2.4.0] - 2026-04-03

- Overhauled the chain-of-custody PDF export to produce output that actually passes Gold Standard's document intake checklist without manual editing. This took way longer than it should have because their schema changed sometime last year and I only found out when a producer's verification got rejected (#892)
- Added support for batch aggregation across multiple kiln operators under a single project ID, which is the main thing small cooperatives kept asking for
- Reworked the USSD session flow so feature phone submissions don't time out before the moisture content field — was a real problem on slower networks in rural areas (#901)
- Performance improvements

---

## [2.3.2] - 2026-01-14

- Patched the monitoring period boundary logic that was attributing some January batches to the previous reporting year. Dumb off-by-one, genuinely embarrassing (#441)
- Updated the biomass conversion factors to match the 2024 IPCC Tier 1 defaults for sub-Saharan hardwood species. The old values were from a spreadsheet I copied years ago and they were close but not quite right
- Minor fixes

---

## [2.3.0] - 2025-08-30

- Launched basic dashboard for aggregating per-producer yield rates and flagging batches that fall outside expected carbonization efficiency ranges. Rough around the edges but useful enough to ship
- Added webhook support so project developers can pipe batch confirmation events into their own systems without polling the API constantly (#388)
- Switched the report template engine after the old library stopped getting updates. Behavior should be identical but let me know if anything looks off in the formatted output