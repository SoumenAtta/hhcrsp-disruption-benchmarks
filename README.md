# Disruption benchmarks for home health care routing and scheduling

These synthetic scenarios accompany Soumen Atta's *Bayesian Preference Elicitation for Disruption Recovery in Home Health Care Routing and Scheduling*. They extend 20 static instances with initial plans, synthetic care histories and disruption events. All times are in minutes.

## Files

| File | Contents |
| --- | --- |
| [manifest.json](manifest.json) | UHHC source, SHA-256 checksums for the 20 base files, simulation settings and the mapping from states S1–S12 in the paper to full-day scenarios and event numbers |
| [full-day.json](full-day.json) | 20 original scenarios (F001–F020) and 60 additional scenarios (F021–F080), each with three ordered events |
| [targeted.json](targeted.json) | 50 single-event scenarios (T001–T050) comprising 20 new requests, 20 travel delays and 10 caregiver absences |

## Static inputs

Obtain the [UHHC dataset and toolbox](https://doi.org/10.5281/zenodo.17713764) from Ceschia et al. (2025). The `base_instance` paths are relative to the UHHC `instances/` directory. Match each file to its entry in `base_sha256` before use. The original static files remain available from the authors under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Full-day scenarios

1. Load the base instance. Start with `initial_patients`. Patients in `held_out_patients` enter only if a request reveals them. Retain each patient's mandatory or optional status from UHHC.
2. Use `previous_caregivers` as the synthetic history for patient–service pairs. An omitted pair has no recorded previous caregiver. The history seed and sampling probability are in the manifest.
3. Start from the communicated `reference_schedule`. Each caregiver's route lists stops in order. Single-service visits use patient IDs. The suffixes `__s1` and `__s2` indicate the first and second required services in the base instance. A `lunch__` prefix identifies a break. Window indices start at zero. The `skipped` list records omitted visits.
4. Process `events` in order. Each `time` is the requested event time. Start at the later of that time and the current clock. If a stop is in progress, advance to the latest completion among ongoing stops and repeat until none is in progress. The resulting decision time depends on the adopted schedule. The communication horizon applies to planned starts from that time through the end of the horizon, inclusive.

A `request` reveals the named patient. An `absence` removes the named caregiver for the rest of the day. A `travel_service` event multiplies travel times on ordered location pairs by `arc_factor` and durations on patient–service pairs by `service_factor`. Successive factors accumulate.

The original recovery study used the 15 cases marked `used_in_original_recovery`. The paired study used three further scenarios per base instance. The manifest numbers events from one. Scenario seeds are decimal strings to preserve all digits.

## Targeted scenarios

Use `reference_id` to retrieve the base instance, initial patients, held-out patients, history and reference schedule from the matching full-day record. Replace its entire event list with the single targeted event. Advance the reference plan to the specified event time and carry ongoing work forward. Apply each listed communication horizon independently at that time. The four horizons give 200 test conditions across the 50 scenarios.

For example, T001 starts from F021. At minute 30 the travel time from p8 to p9 increases by 50%. The reverse direction is unchanged.
