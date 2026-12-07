# DI Weather Station — live multi-agent operational research

**Grounded DI LLC | December 6–7, 2026 | Public interim report**

This study documents a human-directed, role-separated severe-weather monitoring operation. Agents acquired weather evidence, monitored official products, assessed changing conditions, and performed selected calculation and replay checks. It is an operational engineering demonstration, not an official warning service or a validated meteorological forecasting benchmark.

## Reported operational results

Through the interim cutoff (2026-12-07 04:17:07 UTC):

| Metric | Result |
| --- | ---: |
| Completed weather collection cycles across five sessions | 83 |
| Successful source requests | 963 / 1,005 |
| Radar product acquisitions across two workers | 196 / 196 |
| Recorded automatic calculation receipt replay matches | 218 / 218 |
| Automatically generated calculation packets | 10 |

The later 04:33 UTC packet contains 21 recorded equal digest triples; the 04:35 UTC packet lists 20 replay entries without paired expected/recomputed digests in the supplied check. These later records are not included in the earlier aggregate.

The report includes documented recovery from network failures, stale radar evidence, cross-agent corrections, missing-input holds, and withdrawal of a private airport visibility draft when observations changed. One bounded prospective surface-state persistence trial at Macon passed its recorded criteria; it does not establish tornado forecasting skill or comparative forecast superiority.

## Public artifacts

- [Public interim report (PDF)](DI_Weather_Station_Public_Interim_Report.pdf)
- [Public evidence package (ZIP)](DI_Weather_Station_Public_Evidence_Package.zip)

The ZIP includes the same PDF, structured evidence summary, 41-entry later-cycle replay ledger, four selected screenshot excerpts, a public-post draft, README, and SHA-256 manifest. The private calculation engine, runtime configuration, original logs, and private receipt digests are not distributed.

## Integrity

SHA-256 of the published files:

```text
ca7e3bf58d1141ba3e629a7ae0b0873bc9205fd5f3d1f14a3079a889b8d2c058  DI_Weather_Station_Public_Interim_Report.pdf
8955d189ab43b3b3ea2f3a9eb962009d2c7fa25f7a449c7787793cdc97ca0134  DI_Weather_Station_Public_Evidence_Package.zip
```

The internal ZIP manifest covers nine public files; it does not authenticate the original private operational record.

## Limitations

The counts and outcomes are attributed to the supplied interim records. Original operational journals, full receipt envelopes, source payloads and the private calculation engine are not included, so this publication is not an independent third-party audit and does not enable an external calculation rerun. Digest equality under frozen inputs is not proof of source authenticity, physical-event accuracy, or public-alert authorization. Official product capture delay is not prediction lead time. The supplied record ends at 04:37:40 UTC on December 7, 2026 and does not establish final storm clearance.

Historical research only. For current weather conditions and warnings, consult [weather.gov](https://www.weather.gov/).
