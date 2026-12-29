# Australian HPT Timing Benchmark & 5-State Rules Reference

Open-source specification and official state rules dataset for Australian **Hazard Perception Test (HPT)** single-decision reaction timing across **New South Wales (NSW)**, **Victoria (VIC)**, **Queensland (QLD)**, **Western Australia (WA)**, and **South Australia (SA)**.

Maintained by [HazardPerceptionMock](https://hazardperceptionmock.com/) — an ad-free Australian HPT blind video simulator using frame-accurate HTML5 `video.currentTime` timestamps.

## Official 5-State Australian HPT Comparison (Verified Against `.gov.au`)

| State & Authority | Scored Scenarios | Official Pass Mark | Learner Eligibility | Official Fee & Retest Policy | Dedicated Simulator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NSW (Service NSW)** | 15 scored clips (+2 warm-ups) | Safe single-decision timing | Under 25: 10 months on L · 25+: no wait | A$58 per attempt (valid 15 months; no lock-out) | [NSW HPT Practice](https://hazardperceptionmock.com/au/nsw-hpt-practice) |
| **VIC (VicRoads)** | 25 video scenarios (up to 45 min) | 54% minimum (14/25) | Aged 17 years 11 months+ (21+ direct to Green P2) | First online attempt free on myVicRoads (valid 12 months) | [VIC HPT Practice](https://hazardperceptionmock.com/au/vic-hpt-practice) |
| **QLD (TMR)** | 25 CGI clips online | 52% minimum (13/25) | 6 months on Class C L (25+ direct to Green P2) | A$42.70 non-refundable enrolment (unlimited online retries for 12 months) | [QLD HPT Practice](https://hazardperceptionmock.com/au/qld-hpt-practice) |
| **WA (Transport WA)** | Computer HPT + Safe No-Action | Safe braking & restraint | Aged 16y 6m+ & 6 months on L (valid 5 years) | Initial ~A$29.90 / resit ~A$24.10 (metro DVS walk-in) | [WA HPT Practice](https://hazardperceptionmock.com/au/wa-hpt-practice) |
| **SA (mySAGOV)** | 25 video scenarios online | 52% minimum (13/25) | Under 25: 12m on L · 25+: 6m on L (L→P1 since 2014) | A$37 12-month mySAGOV subscription (unlimited online retries) | [SA HPT Practice](https://hazardperceptionmock.com/au/sa-hpt-practice) |

For Red P1 to Green P2 progression rules across all five states (including VIC 21+, QLD 25+, and legacy pre-29 March 2021 QLD P1 pathways), see the [Green P Plate Practice Test Australia](https://hazardperceptionmock.com/au/green-p-plate-practice-test) guide.

## Why Frame-Accurate `video.currentTime` Matters

Browser `setInterval` timers drift by 100–350 ms under main-thread load, which can turn a genuine on-time braking response into a false "too early" or "too late" verdict. Reading `HTMLMediaElement.currentTime` synchronously on `pointerdown` / `keydown` keeps reaction-window evaluation aligned to the rendered video frame.

## Dataset

See [`data/au-state-hpt-benchmarks.json`](./data/au-state-hpt-benchmarks.json) for machine-readable JSON rules and timing bounds.

## License

MIT
