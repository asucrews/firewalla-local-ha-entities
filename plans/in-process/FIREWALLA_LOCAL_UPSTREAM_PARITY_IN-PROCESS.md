# Firewalla Local upstream parity (Direction 1, Attributes → Entities)

- Planned 2026-12-28 by Codex `gpt-6.3-astra` (high). Both Claude planning routes had exhausted their quotas.
- Status — All 5 checkpoints (CP1–CP5, T1–T11) APPROVED and Step 6a whole-branch pre-merge review READY TO MERGE on `fix/2-13-2-upstream-parity` (2026-12-28). Merge, push, release publication, and V5 live post-install verification await user authorization.
- Source — `ccpk1/firewalla-local-ha` main at `ba289e3bcecf8242e998c37faabe97eda735e3eb`.
- Target — `asucrews/firewalla-local-ha` at `8eb35741c4e04843655fa898c9c6838c69550a71` (tag `2.13.1`).
- Common ancestor — `057539578959f33138772cd35b1918714d3f36ff`. PR numbers below refer to upstream unless marked fork.

## Goal and scope

Port the remaining fixes through #85 into the fork while keeping AP and SSID telemetry as individual
Home Assistant entities. Preserve history, automations, dashboards and fork-only features. Work only
in the target repository. Read the source commits for intent and tests. Do not merge the upstream
tree, copy whole files, backport its release metadata or send changes in the reverse direction.

### Parity matrix

| Upstream | Verified against the fork | Disposition |
| --- | --- | --- |
| #68 `6fce788` | Both `07dd179` and `0575395` came through fork merge `c8f585e`. Monitoring, emergency access, their writes and host read fields exist. | Keep the interfaces. Apply only #77 follow-ups. |
| #77 `06f5d7e` | Client and optimistic manager parse policy separately. The service lacks the VPN check and the nested epoch result. `get_hosts` already publishes the epoch. | Port `4a94f15` in T4–T5. Add and test the dev pin from `9f946ba` in T1. |
| #78 `ad5cab4` / `b799a51` | All three prune sites in `managers/integration_manager.py` (tracked client, AP and automatic tracker cleanup) call `helpers/device_registry.py::async_remove_entry_device`. | Keep feature detection. Add missing removal assertions in T7. Unconditional deletion would endanger shared devices on older Core. |
| #79 `b0a6ddc` / `a207f49` | The fork sets a tracker MAC and uses `find_device_entry` and post-add linking. It has no tracker DeviceInfo declaration. | Adapt for selected and automatic trackers separately in T8. Preserve manager-owned lifecycle. |
| #80 `8deef22` / `6889e33` | The fork stores scope, but `_resolve_target_name` falls back to a literal target lookup after the tag lookup. The existing formatter needs a resolved name. | Port label resolution, consumers' tests and guidance in T6. Skip upstream plan bookkeeping `fadec5c`. |
| #81 `ac2a08c` | Fork merges `76b1bf6` and `57fb57d` carry AP radio/health, client and traffic entities, watched-device fallback, switch filtering and numbered redaction. The missing-station count fixes in `05d0635` are present. | Keep fork channel-utilization sensors. Upstream deferred them. Leave fork issue #10 and measurement semantics alone. Exercise existing tests. |
| #84 `bd019d4` / `c603a18` | Runtime already polls both `switchTopology` and `switchInfo`. Two missed polls are tolerated. Station data takes precedence. Per-band SSID bytes, live-band defaults and both retired aggregate IDs are handled. Shared `normalized_int` already rejects non-finite floats. Wireless parsing still uses stricter local helpers. | Port the missing wireless conversions in T3. Test existing behavior in T2. No new polling, migration or extra prune pass. |
| #84 `5672f05` | The fork dispatches each switch subtree to its own allowlist and masks unknown values and free-text errors. Unrelated errors take the ordinary redaction path. | Test scope and sensitive fields in T2. Retain the stricter allowlists and the fork's entity documentation. |
| #84 `61ef6a3`, `0ddfcff` | Upstream removed metric entities, narrowed reconciliation, changed status attributes, dropped live-band tracking and changed release files. | Exclude the fold, its pruning, tests, strings, icons and docs, and upstream's 2.6.0 version and plan renames. |
| #85 `ba289e3` / `49c76ab` | A runtime 412 currently enters the general API failure path indefinitely. The pairing flow already has its own short retry loop. | Port the per-entry 15-minute reauth behavior in T9. Preserve the fork's empty-inventory guard and reconciliation. |

The first-parent history contains no #82 or #83 merge in this range. The matrix describes behavior,
not whole-tree equality. The AP implementation pairs include `2f7f191`/`597e8a1`, `3e56545`/`189c5bb`,
`c5961cc`/`e9db4f0`, `96e9cdc`/`0780a43`, `20f4400`/`a90c65c` and `6e9539f`/`11be917`.
The fork has since added switch, wired topology, automatic presence, usage and security features.

## Decisions

### Planner decisions

1. **D1 — Preserve identity.** No new platform, entity, migration, registry sweep or dashboard change.
   Keep all existing status attributes alongside the separate metric sensors. In particular, the fork's
   AP health, channel utilization, SSID clients and six per-profile traffic sensors stay.
2. **D2 — Keep the existing split and pruning.** In `sensor.py`, the band and direction form the metric
   suffix. In `async_reconcile_ssid_entities`, the retired set covers both `tx_bytes` and `rx_bytes` on
   retained profiles. Existing tests reseed only TX. Extend them to RX. No split decision remains.
3. **D3 — Narrow the parser change.** Use shared value helpers at the wireless call sites corresponding to
   `c603a18`. Keep fork-specific port, switch, counter, configuration and boolean parsing stable.
   Accept upstream's numeric string support and finite float-to-int truncation where it applies.
4. **D4 — Preserve write boundaries.** Parse monitoring and emergency access once for reads and optimistic
   updates. Check pseudo-hosts after selector resolution and before any policy write. Keep commands,
   timeout units, required inputs and existing supported-host permissions intact.
5. **D5 — Change rule presentation only.** Preserve explicit names and resolved tags first. Fall back to
   host scope for MAC-type `TAG` rules, then use existing formatters. Never rewrite a rule, its scope,
   stored switch template, match key or unique ID to improve its label.
6. **D6 — Match #85's clock.** Remember the first 412 per config entry in HA memory across setup retries.
   Escalate only on a further 412 at or beyond 15 minutes. Other failures neither start the timer nor
   establish recovery. A valid refresh clears it. An HA process restart starts a new window.
7. **D7 — Keep existing disclosure limits.** Use synthetic test data. Avoid copying upstream examples,
   plan history or runtime identifiers. Keep new rejection logs free of hosts, response bodies, keys,
   request payloads and identifiers. Preserve diagnostic correlation without exposing sensitive values.

### Confirmed user decisions

1. **U1 — Release version.** **Confirmed by user (2026-12-28)**. Use `2.13.2` in both version
   files for this compatibility and correctness release. No new entity or service is planned.
2. **U2 — Automatic trackers.** **Confirmed by user (2026-12-28)**. Adopt #79's DeviceInfo fix
   while preserving existing associations and keeping standalone trackers standalone. Reserve the
   selected-client declaration for picked trackers. Use an empty DeviceInfo for standalone automatic
   trackers and preserve MAC-only and legacy shared links. Stop if Core cannot preserve this contract.
3. **U3 — Development dependency.** **Confirmed by user (2026-12-28)**. Add `habluetooth==7.1.2`
   to the dev extra, subject to compatibility testing. Upstream `9f946ba` reports a missing
   `recover_adapter` in newer releases with the 2026.10.4 harness. Stop and report any conflict.
   Keep runtime requirements and the floor job unchanged.
4. **U4 — Prior plan archive.** **Confirmed by user (2026-12-28)**. Archive the released 2.13.1
   cleanup plan in T11 as a separate commit. Preserve its review history and distinguish the
   verified release from any post-install checks without recorded results.

## Allowed visible changes

- **Entities and attributes.** Existing wireless readings can populate from valid numeric strings or
  finite numeric inputs under D3. A matching host-scoped rule's display text may improve in choices,
  rule switch names, inventory, service and tool results. Preserve user-assigned names. No entity
  additions, removals, ID changes, new status attributes, device classes, units, state classes, icons,
  visibility or enablement changes. No AP-only sensors on switches.
- **Services and tools.** Add only `emergency_access.until_timestamp` to the result of
  `set_host_emergency_access` (epoch seconds matching `until`, otherwise null). Reject VPN peers in
  `set_host_monitoring`, `set_host_notify_when_next_online`, `set_host_notify_when_next_offline` and
  `set_host_emergency_access` with `exceptions.host_policy_not_supported.message` in English.
  Keep `get_hosts` fields, schemas and service registrations. Clarify the read tool description.
  For `get_rules`, keep `target` null for the sentinel, original `scope`, and existing tag fields.
- **Registry.** Adopt #79's DeviceInfo declaration and allow a non-conflicting formatted MAC connection
  on the same selected device. Preserve automatic tracker associations and keep standalone trackers
  standalone. Keep router parentage, entry ownership, names, areas, hidden states,
  restore data, selection, deduplication and legacy shared-device behavior. No forced merges, new
  automatic devices, adoption of foreign devices or changes to the prune rules.
- **Diagnostics.** In `entry_options.selected_rule_templates`, non-empty `name`, `target`, `scope`
  and `tag_refs` are redacted with the runtime snapshot's policy-rule key policy (T6 fixup P1b).
  Rule IDs, `alarm_id`, `action`, `target_type`, flags and counts survive. No other diagnostics
  change.
- **Stored options.** Re-saving the rule selection keeps an already-stored template's `name` and
  still refreshes its other fields from the live rule. New selections store the live label. No
  migration or rewrite of existing entries.
- **Failures.** An established entry can request reauthentication after sustained rejection. Allow
  neutral HTTP 412 wording and bounded warning/recovery logs. No new credential storage or pairing UI.
- **Documentation and metadata.** Limit changes to the named documentation sections, the compatibility-tested
  `habluetooth==7.1.2` dev pin, both `2.13.2` version fields and the 2.13.1 plan archive and index entry.
  Preserve fork links, codeowners, domain, HACS floor,
  Python floor, release workflow and runtime dependencies.
- **Consumer contract.** Preserve AP/SSID status, WAN failover and ISP status, system status, LAN
  status, alarms, ping and speed-test sensors. Preserve `active_wan`, `primary`, `hosts_online`,
  `cpu_usage_1m`, `memory_usage_percent`, `disk_usage_percent_by_mount`, `uptime`, `cloud_connected`,
  `channel_2g`, `channel_5g`, `ssid_name`, `band`, `top_talkers` and `network_usage` including types
  and nesting. Keep other existing AP/SSID, switch, topology and tracker attributes intact.

## Verification

- **V1 — Baseline and scope.** Verify both pinned commits, target tag, clean target or explicitly
  accounted-for planning changes, and the authorized implementation branch before editing. Compare
  the actual source changes with `git diff <merge>^1 <merge>` in the source repository. For #84 inspect
  each child separately. Search the target for callers, serialized keys, tests, docs and translations.
  Have the coordinator refresh the private consumer inventory before implementation and before deploy.
  At each stop report `git diff --check 8eb3574..HEAD`, `git diff --name-status 8eb3574..HEAD`,
  `git log --oneline 8eb3574..HEAD` and `git status --short`. Separate planning commits from code.
- **V2 — Test environments.** Use isolated environments in the assigned scratch area. Record Python,
  Home Assistant, test harness and Bluetooth dependency versions plus before/after results. Mirror
  `.github/workflows/lint-validation.yaml` on Python 3.14 with `python -m pip install -e ".[dev]"`
  and Python 3.13 with its exact floor install (harness `0.13.285`, including the workflow's pins).
  Confirm the actual Core version in each. Recheck the fork's previous 2026.2 and 2026.10.4 lanes
  and a Core with the new ScannerEntity contract (2026.11+ per upstream, preferably 2026.12).
  Reuse matching lanes. Run `python -m pip check`. Report missing coverage explicitly. Do not infer
  compatibility from a mocked registry or an older Core that ignores the declaration.
- **V3 — Automated checks.** From the target root, run the relevant test files named in each task with
  `python -m pytest -q tests/components/firewalla_local/test_NAME.py` (substitute actual filenames).
  Show failure on the prior behavior and success after each fix in scratch where feasible. Existing
  parity tests should pass at baseline. At each checkpoint run the checks below, with the full suite
  on the primary lane. Run the full suite on all lanes before final approval and the registry tests
  across models at CP3. Report counts, collection exclusions, skips, warnings and baseline failures.
  Older Core intentionally excludes newer LLM tests via `tests/conftest.py`.

  ```bash
  python -m ruff check .
  python -m ruff format --check .
  python -m mypy custom_components/firewalla_local
  python -m pytest tests/ -v
  ```

- **V4 — Compatibility and privacy.** Compare the same synthetic inventory before and after, including
  disabled entries, selected and automatic trackers, APs, switches, WAN/LAN, SSID, alarm and rule
  fixtures. Diff sorted unique IDs, entity IDs, parent/connection sets, enablement, units, state
  classes and attribute keys. Explain only allowlisted differences. Run `test_binary_sensor.py`,
  `test_sensor.py`, `test_device_tracker.py`, `test_switch.py`, `test_switch_entities.py`,
  `test_switch_live.py`, `test_diagnostics.py` and `test_init_payload_redaction.py`. Check both
  runtime snapshot and init payload outputs for synthetic identity markers. Never publish raw outputs.
- **V5 — Release and private post-install verification.** After whole-branch approval and separate
  user authorization, check the release tag exactly matches the manifest version and the release
  workflow produces `firewalla_local.zip`. Before installation confirm a recent full backup with
  off-box location and a recoverable 2.13.1 package. The user installs and runs `ha core check`
  before any reload or restart. Use the affected entry reload only if sufficient to load the change.
  The user handles any required restart. No service calls or induced authentication failures.
  - Use the workspace's read-only lookup role and allowlisted wrappers to compare the fresh baseline
    with registry, states, errors, Repairs and dashboard references after several polls and a reload
    if performed. Check deploy drift against the private config repository and blueprint main.
  - Check device and per-domain totals, stable identity and attachment, missing or duplicate entities,
    availability, automatic tracker visibility, wired restoration, Wi-Fi priority, switch CPU retention,
    individual AP/SSID history and bounded attributes. Explain natural inventory churn privately.
  - Verify the listed consumers on a phone-width dashboard and render dependent failover, LAN and
    WAN templates read-only. Check for unexpected reauth or registry warnings. For unconfigured rules
    or absent 412 events rely on synthetic evidence and label live coverage as unavailable.
  - On regression stop rollout. Have the user restore the previous integration and check config again
    before restart. Use the confirmed backup for registry recovery if needed. Recheck the baseline.
    Never hand-edit HA storage. Record only anonymized outcomes here.

## Tasks in order

Each of the 11 tasks is one atomic commit, including its tests.
Paths beginning with `C/` expand to `custom_components/firewalla_local/`, and `T/`
to `tests/components/firewalla_local/`. Other paths are relative to the fork root. Files listed per
task are the edit allowlist. A failing test does not authorize widening it.

### Phase 1 — Wireless and existing parity

- **T1 (U3) — Dev dependencies.** Edit only `pyproject.toml` under `project.optional-dependencies.dev`.
  Add `habluetooth==7.1.2` with a short reason. Compare against a clean baseline. Confirm fixture startup, clean
  dependency resolution on the dev lane and unchanged floor install. Stop on conflicts. Keep version
  changes for T10.
- **T2 — Prove #81/#84 behavior.** Tests only in `T/test_sensor.py`, `T/test_wireless_manager.py`,
  `T/test_init_payload_redaction.py` and `T/test_values.py`. Reuse existing assertions. Extend
  `test_ssid_sensors_disabled_by_default_summed_and_reconciled` to seed both retired directions
  for a retained profile. Keep clients, status, switch and all band IDs, including disabled bands.
  A removed profile still disappears. Verify sums by band across APs, zero versus unavailable,
  no station data, station precedence, malformed children, two retained polls and drop on the third.
  Test non-finite integer rejection. Prove mixed-case sensitive switch fields, nested nodes and
  free-text errors are masked, counts and safe metrics survive, and unrelated `errors` get ordinary
  pattern redaction. Keep numbered tokens for repeated identities. No production redactor changes.
- **T3 — Port wireless coercion.** Edit `C/managers/wireless_manager.py` and `T/test_wireless_manager.py`.
  Reuse `normalized_string`, `normalized_int`, `normalized_float` and `normalized_number` from
  `C/utils/values.py`. Retain finite checks for floats and numbers, range checks and bool rejection.
  Apply to the shared AP fields from `c603a18` (per-band power, interface traffic, channel/width,
  radio temperature, health time, CPU, memory, uptime inputs, latency, upstream arrays, uplink speed)
  and station channel, rates, RSSI and SNR. Keep strict local paths for fork-only inputs such as
  switch counters, port configuration and channel utilization. Prove that string width `"80"`
  now yields 80 and use a genuinely invalid width in the malformed case. Cover numeric strings,
  fractions, zero, negatives, bad arrays, infinities and NaN. Run switch tests for unchanged results.
  **Stop at CP1.**

### Phase 2 — Host policy and rule presentation

- **T4 — Share #77 parsing.** Add `C/utils/host_policy.py` and `T/test_host_policy.py`. Update
  `C/api/client.py`, `C/managers/integration_manager.py`, `T/test_client.py` and
  `T/test_integration_manager.py`. Share monitor, ACL and timer keys and the two pure resolvers
  using `normalized_bool`. Absent policy/key gives monitoring on and emergency access off.
  Present unreadable toggles remain unknown. ACL false means emergency access on. Only a valid
  active timer with a positive finite numeric epoch supplies an expiry. Exclude booleans.
  Test normalized and optimistic state equivalence, partial updates, timer clearing, missing hosts,
  VPN nulls and failed writes. Change only keys supplied after a successful write. Keep the raw cache.
- **T5 — Complete #77 service and read contracts.** Edit `C/services.py`, `C/const.py`,
  `C/translations/en.json`, `C/llm_tools_read.py`, `T/test_services.py`, `T/test_llm_tools.py`,
  `docs/USER_GUIDE.md` and `docs/MCP_TOOL_REFERENCE.md`. Apply `is_vpn_peer` in the shared toggle
  and separate emergency handler. Assert translated validation and zero policy writes or optimistic
  updates for all four services. Exercise timed, indefinite and disabled results, invalid minutes,
  unchanged normal commands, HA clock basis and immediate `get_hosts` agreement without a poll.
  Document existing read fields, peer nulls and the new result. No service YAML change.
- **T6 — Port #80 labels.** Edit `C/api/client.py` and the serialization comment in `C/services.py`.
  Update `T/test_client.py`, `T/test_config_flow.py`, `T/test_models.py`, `T/test_rule_manager.py`,
  `T/test_runtime_inventory.py`, `T/test_services.py`, `docs/ARCHITECTURE.md`, `docs/RULE_MODEL.md`,
  `docs/USER_GUIDE.md` and `docs/MCP_TOOL_REFERENCE.md`. Normalize host lookup keys, direct MAC
  targets and scope lookups consistently. Use `<host_name> [<MAC>]` or the MAC alone for unknown
  or self-named hosts. Preserve first-seen order and deduplicate labels. Skip empty and non-string
  scope items. Test mixed case, multiple hosts, no usable scope, explicit names, tag precedence,
  direct targets, existing custom names and unchanged matching. Verify choices, formatted names,
  inventory and `get_rules` with no sentinel leakage. Explain durable versus expiring rule IDs.
  **Stop at CP2.**
  - **T6 fixup (CP2 R1, amended 2026-12-28 by the planner).** One extra commit on top of `3bc5f36`,
    subject ending `(T6 fixup)`. The file allowlist for this commit is exactly `C/config_flow.py`,
    `C/diagnostics.py`, `T/test_config_flow.py`, `T/test_diagnostics.py`, `T/test_client.py`,
    `T/test_models.py`, `T/test_rule_manager.py`, `T/test_runtime_inventory.py` and
    `T/test_services.py`. No change to `C/api/client.py`, `C/models.py`, `C/helpers/`, the rule
    manager, docs or translations.
  - **P1a — Stored template label (D5).** In the submit branch of `async_step_edit_rule_selection`,
    build each selected template from the live candidate as today, but when the rule ID already has
    a stored template (`_get_stored_rule_templates()`), carry over the stored `name` with
    `dataclasses.replace(live_template, name=stored_template.name)`. All other fields keep today's
    refresh from the live rule. Newly selected rules take the live template unchanged. Leave
    `FirewallaRuleTemplate.from_rule`, the formatter, `load_selected_templates` and the
    system-settings path alone. Live display names still come from `load_selected_templates`, which
    already replaces `name` in memory, so improved switch labels need no persisted rewrite.
  - **P1b — Diagnostics (D7).** In `async_get_config_entry_diagnostics`, after the existing
    `TO_REDACT_OPTIONS` pass, run the `selected_rule_templates` list through the existing
    `redact_runtime_snapshot` key policy, the one that already covers `policy_rules` in
    `runtime_snapshot`. Do not add a new key list or edit `helpers/snapshot_redaction.py`. Result:
    non-empty `name`, `target`, `scope` and `tag_refs` become `**REDACTED**`. `source_rule_id`,
    `alarm_id`, `action`, `target_type`, `dnsmasq_only`, `use_bf`, `None` and empty lists survive.
    Every other options key and `entry_data` stay byte-identical. This covers templates saved before
    and after this branch and newly selected host-scoped rules.
  - **P1 regression tests.**
    - `T/test_config_flow.py`: an entry with a stored host-scoped template whose `name` is the
      pre-T6 label, plus a live snapshot whose host lookup now resolves that rule. Re-save the
      unchanged selection. Assert the stored `name` is identical, and the other fields equal the live
      rule. In the same save, a newly selected rule's template carries the live label. Assert the
      system-settings save leaves both templates unchanged.
    - `T/test_diagnostics.py`: update the expected `entry_options` in
      `test_get_config_entry_diagnostics_redacts_entry_data` to the redacted shape above. Add a case,
      or extend `test_get_config_entry_diagnostics_leaks_no_identifying_value` (it uses
      `options={}` today), with stored templates for a host-scoped TAG-sentinel rule and a direct-MAC
      rule. Assert that no synthetic host name or MAC, in any case or delimiter form, appears anywhere
      in the serialized payload. Assert that the surviving fields and the template count are intact.
    - Show each new test failing at `3bc5f36` and passing after the fix (scratch).
  - **P2 — Synthetic test data (D7).** Replace every host name, MAC and rule ID that the T6 tests took
    from upstream `6889e33` in the six test files, including the expected labels, choices and
    `get_rules` payloads that embed them. Use obviously synthetic values: host names such as
    `test-host-a` / `Test Host B`, locally administered MACs in `02:00:00:00:00:xx` (with a
    lower-case and a mixed-delimiter variant where the case test needs them), and rule IDs that are
    not in upstream's tests and don't collide with other fixtures in the same file. Keep the test
    intent and assertions otherwise unchanged. Pre-existing fork fixtures outside the T6 hunks are
    out of scope.
  - **P2 check.** In scratch, extract the host name, MAC and rule-ID tokens from the upstream
    `6889e33` test changes in the source repository. Count their occurrences, case-insensitively, in
    `git diff 8eb3574..HEAD`. Report counts only, which must be zero. Never paste the tokens into
    reports, commits or this plan.
  - **Fixup checks.** V3 on the primary lane (full suite), plus `test_diagnostics.py`,
    `test_init_payload_redaction.py` and `test_config_flow.py` on the floor lane. Report the
    `git diff --name-status 3bc5f36..HEAD` against the allowlist above. Then **stop at CP2** for
    a fresh pre-review and review round (R2).

### Phase 3 — Device registry compatibility

- **T7 — Verify #78 cleanup.** Tests only in `T/test_binary_sensor.py` and `T/test_device_tracker.py`.
  Extend lifecycle assertions through setup and reload for a removed AP and a deselected client
  with auto discovery disabled. Check both their device and entity records, router survival and
  unrelated entries. Prove single-owner deletion, legacy shared unlink, disabled siblings, missing
  inventory guards, no pruning on ordinary refresh and no deprecation reports. Keep the compatibility
  helper untouched.
- **T8 — Adapt #79.** Edit `C/managers/integration_manager.py`, `C/device_tracker.py`,
  `T/test_device_tracker.py` and the presence section of `docs/ARCHITECTURE.md`. Build selected
  DeviceInfo in the manager from its existing identifier, formatted MAC connection, manufacturer,
  model, name fallback and serial. Set the declaration during construction. Preserve manager-created
  router parentage, `find_device_entry`, manual attachment on older Core and user overrides. Preserve
  automatic tracker links and use empty DeviceInfo for standalone trackers, including restored
  and dynamically discovered ones. Test
  selected/missing hosts, standalone and attached auto, picked ↔ auto transitions, simultaneous
  Wi-Fi/wired matches, same MAC in two entries, conflicts with owned and foreign devices, customized
  IDs and restore data across reload. Check actual registry results in addition to the declaration.
  Use a narrowly scoped typing suppression only if the older stub requires it. No forced connection
  takeover or fallback that creates new devices. **Stop at CP3.**

### Phase 4 — Runtime authentication

- **T9 — Port #85.** Edit `C/api/client.py`, `C/api/exceptions.py`, `C/coordinator.py`,
  `T/test_client.py`, `T/test_config_flow.py`, `T/test_init.py` and the authentication guidance in
  `docs/USER_GUIDE.md`. Catch `FirewallaLocalRuntimeNotReadyError` before the broad API exception.
  Store the first UTC rejection under `hass.data[DOMAIN]["runtime_rejection_since"][entry_id]`.
  Raise `UpdateFailed` before the threshold, then `ConfigEntryAuthFailed` on qualifying rejection.
  Let HA start the existing reauth flow. Clear only the recovered entry after a valid snapshot with
  hosts, including a validated cached pairing payload. Remove an empty map without disturbing sibling
  domain data. Preserve auth errors, availability and reconciliation logging and the pairing deadline.
  - Use a controlled clock. Test first failure, just below 15 minutes, exactly 15, later retries,
    successful recovery and a fresh window, setup retry with a new coordinator, two independent
    entries, intervening transport errors, empty inventory and the existing 401 retry path. Assert one
    reauth flow per affected entry and no false escalation on ordinary outages or initial pairing.
  - Verify neutral 412 text, no body or credentials in new messages, one initial warning, escalation
    and recovery. No extra calls, background timer, forced pairing or persistent config changes.
    **Stop at CP4.**

### Phase 5 — Release preparation

- **T10 — Align versions.** Only `C/manifest.json` and the project version in `pyproject.toml`.
  Set both to `2.13.2`, parse both and verify equality. Compare against baseline for unchanged fork links, platform
  metadata and dependencies except U3. Check the complete branch against V1–V4.
- **T11 (U4) — Prior plan housekeeping.** Rename
  `plans/in-process/FIREWALLA_LOCAL_2_13_1_CLEANUPS_24_IN-PROCESS.md` to
  `plans/completed/FIREWALLA_LOCAL_2_13_1_CLEANUPS_24_COMPLETED.md`.
  Preserve the review log. Add a short factual completion entry to `plans/in-process/README.md`.
  No other backlog cleanup. **Stop at CP5 after T11.**

## Checkpoints

| Stop | Risk | Required evidence for approval |
| --- | --- | --- |
| CP1 after T3 | **standard** | Show clean dev resolution and fixture startup with `habluetooth==7.1.2`, existing parity proofs and numeric fixture results. Verify no sensor inventory, switch, polling or redaction regression. Only one runtime parser changes. |
| CP2 after T6 | **high risk** | Multi-file policy refactor and write guard. Prove zero rejected writes, exact supported commands and results, stable rule matching and translations. |
| CP3 after T8 | **high risk** | Registry attachment and deletion risk. Compare before/after records on both device models and exercise a Core reading the declaration. Block unintended creation, unlinking, merging or reassignment. |
| CP4 after T9 | **high risk** | Cross-file authentication and setup lifecycle. Show clock, isolation, recovery, privacy and no-empty-inventory regression tests. |
| CP5 after T11 | **standard** | Show matching `2.13.2` versions, archived 2.13.1 plan and index entry, final file list, complete environment matrix, V4 and any outstanding live verification. No release action. |

At every stop provide the commits, diff, test results, config-check status, allowed visible changes,
limitations and outstanding findings. Stop on unexpected failures or a need to
expand scope. The coordinator routes standard work through Muse Ember pre-review and Gemini review,
and high-risk work through Gemini pre-review and independent Codex review with Muse Wonder alongside.
Add a second Gemini review only if eligible under workspace separation rules. Apply the workspace
fallbacks and record missing coverage. The planner and implementer cannot judge their own work.

Use fresh review tasks each round. A finding blocks if it can occur with live data or cause a wrong
write. Record synthetic-only follow-ups here. After two rounds bring unresolved items to the user.
Resume only after the reviewer's approval and coordinator instruction. After CP5 require a separate
whole-branch pre-merge review from Gemini (independent Codex if Gemini implemented any part).
Merge, publication, install and V5 are separate gates. The coordinator records verified outcomes,
tracks deferred checks and closes the authorized issue and this plan only when complete.

## Gotchas

- The final source tree already includes `61ef6a3`. Its expected-ID reconciliation would remove
  valid fork sensors. Inspect `c603a18` directly. Do not remove `healthy_since`, live-band tracking,
  metric translations or AP/SSID sensor setup.
- `switchInfo` is runtime input for fork switch telemetry. Replacing the runtime operation tuple with
  upstream's topology-only tuple would silently lose it. Keep the two-miss cache, third-miss expiry
  and held CPU percentage. A missing station inventory differs from a measured zero.
- Switch diagnostics must mask `macAddress`, `deviceName`, `wgPubKey`, `sys_name`, `remote_id`,
  `sys_description`, `lastConfigHash` and `snosMd5` even under nested records. Broadly masking every
  `errors` field would discard unrelated diagnostics. Avoid both global special cases and weaker
  denylists.
- `normalized_number` and `normalized_float` can return non-finite values. `_as_int` and `_as_number`
  also serve fork-only switch parsing. A global replacement changes more than AP inputs.
- `normalize_mac_address` strips and uppercases. It does not validate syntax or rewrite delimiters.
  Keep scope data intact. Never confuse a sentinel with a literal host name or promote scope to tags.
- An automatic tracker can have no device, a MAC-only link or a legacy shared association.
  `via_device_kwargs` handles creation signature differences. `async_remove_entry_device` handles
  ownership differences. Neither should be replaced by a check against a guessed version number.
- Setup can recreate the coordinator. A coordinator-local timestamp loses the 412 window. The
  pending pairing cache is keyed by license and serves a different purpose. A 412 is a subclass
  path through the protocol/API errors, so catch ordering matters.

## Implementer Hand-Off Prompt

> Implement Direction 1 in `asucrews/firewalla-local-ha` from `8eb3574` on the coordinator-authorized
> branch. Read the workspace and repository AGENTS instructions, the workspace implementer rules
> (`.claude/agents/implementer.md`, supplied by the coordinator), and this entire plan at
> `plans/in-process/FIREWALLA_LOCAL_UPSTREAM_PARITY_IN-PROCESS.md`. Apply the confirmed U1–U4 decisions.
> Target `2.13.2`, preserve automatic tracker associations and standalone trackers when adopting #79,
> add and compatibility-test `habluetooth==7.1.2` in the dev extra only, and archive the 2.13.1
> cleanup plan in T11. Stop and report any dependency conflict. Check the planner's responses to
> independent plan review, the authorized issue checklist, branch, attribution
> and private scratch location before editing. Treat `ccpk1/firewalla-local-ha` at `ba289e3` as
> read-only evidence. No upstream merge or attribute fold. Keep every separate AP/SSID metric.
>
> Begin with V1 and Phase 1 only, or the next phase explicitly released by the coordinator with prior
> reports and findings. Work in task order. Edit only the named files, one commit per approved task
> with the supplied attribution. Use the assigned scratch area for experiments, environments and
> temporary output. Keep all private identifiers, data, paths and logs out of public artifacts.
> Use mocks for writes, registry scenarios and authentication failures. No HA or appliance changes,
> service calls, upgrades, restart, storage, database or secrets access. No push, PR, tag, merge,
> release or deployment is authorized by this prompt.
>
> Run V1–V4 as scheduled. Stop at the first applicable checkpoint and report commit IDs and subjects,
> skipped tasks, exact checks and counts by environment, references checked, config-check status,
> visible differences against the allowlist, corrections, gaps and decisions. Report live verification
> as pending. Stop sooner on a mismatch, unexpected failure or scope question. Never weaken checks.
> Wait for the coordinator to relay independent approval before continuing.

## Review log

- 2026-12-28 — Planning only. Source and fork inspected at the pinned revisions. Private consumer
  evidence was supplied separately.
- 2026-12-28 — User confirmed U1–U4.
- 2026-12-28 — Step 3a plan review (`Antigravity Gemini 4 Hydrogen`, high): **APPROVED** (0 blocking findings). Non-blocking notes carried into implementation:
  1. **T9 (`D7` logger hygiene):** Omit `self.client.host` (and any raw `err` / `response_text` / `entry_id`) from new HTTP 412 warning/recovery logs in `coordinator.py`, matching the existing host-free `"The Firewalla box is back online"` style.
  2. **T11 (`U4` archive note):** Include a brief factual completion note inside the archived `FIREWALLA_LOCAL_2_13_1_CLEANUPS_24_COMPLETED.md` distinguishing the verified `2.13.1` release from unrecorded post-install checks, alongside the `plans/in-process/README.md` index entry.
  3. **T8 (`mypy` `warn_unused_ignores`):** Verify `# type: ignore[assignment, unused-ignore]` (if used on `self._attr_device_info` in `device_tracker.py`) passes `mypy` cleanly across both `<=2026.10` and `2026.11+`/`2026.12` lanes at `CP3`.
- 2026-12-28 — **CP1 (T1–T3, `a4458b6`..`9006a25`): APPROVED** (pre-review: Muse Ember 1.1 medium,
  ready for reviewer; verdict: Antigravity Gemini 4 Hydrogen high, 0 blocking findings). Phase 2
  released.
- 2026-12-28 — **CP2 R1 (T4–T6, `325022a`..`3bc5f36`): CHANGES REQUESTED.** Pre-review by Gemini 4
  Hydrogen: ready for reviewer. Second review by Muse Wonder 1.0: concur, no blocking findings.
  Primary review by Codex `gpt-6.3-astra` (high), which also authored this plan: T4 and T5 pass,
  with two blocking findings in T6.
  1. **P1 (D5, D7).** Re-saving an unchanged rule selection rewrote a stored template's `name` to
     the new host-identity label. Diagnostics then exposed it through
     `entry_options.selected_rule_templates[].name`. The same probe at `d1302c4` did not. The planner
     traced the cause to the options-flow submit path rebuilding stored templates from
     `FirewallaRuleTemplate.from_rule`, and diagnostics passing templates through unredacted. The
     existing whole-payload leak test uses empty options, so it missed this.
  2. **P2 (D7).** The six T6 test files reuse upstream example identifiers (host name, MAC, rule ID).
     T6 docs and production hunks were checked and are clean.
  - Planner amendment (Opus 5.5, medium): T6 fixup added under Phase 2 with its own file allowlist,
    plus two new Allowed visible changes bullets (Diagnostics, Stored options). This only enforces
    D5 and D7, so no new user decision is needed. Planner call: the fixup preserves only the stored
    `name`. Freezing whole templates would stop re-save from refreshing match fields, which T6 did
    not set out to change. Diagnostics masks `name`, `target`, `scope` and `tag_refs`. That also
    closes the pre-existing exposure of direct-MAC targets and scope MACs at `8eb3574`, using the
    snapshot's existing policy rather than a new list. Next: implementer fixup, then a fresh CP2 R2
    (Gemini pre-review, Codex review, Muse Wonder second review).
- 2026-12-28 — **CP2 R2 (`f92f9f5`): APPROVED.** Pre-review R2 (Antigravity Gemini 4 Hydrogen, high):
  ready for reviewer. Primary review R2 (Codex `gpt-6.3-astra`, high): APPROVED (0 blocking; P1 & P2
  verified resolved). Second review R2 (Muse Wonder 1.0, high): CONCUR (0 blocking). Phase 3 released.
- 2026-12-28 — **CP3 R1 (`7ecd14b`, `f1c3b39`, `e15c1ad`, `9063949`): CHANGES REQUESTED** → **CP3 R2
  (`b7cdcea`, `b9f2280`): APPROVED.** Pre-review R1 (Gemini 4 Hydrogen, high) caught T7 floor-lane
  assertions, HA 2026.12.4 attached-auto `device_id` loss, and HA 2026.12.4 same-entry MAC collision;
  fixed in `e15c1ad` + `9063949` and passed Pre-review R2. Primary review R1 (Codex, high) & Second
  review R1 (Muse Wonder 1.0, high) flagged HA 2026.12.4 `DeviceInfo` subscript deprecation and
  post-reload T7 assertions; fixed in `b7cdcea` (constructor-passed `connections`) + `b9f2280`
  (reload-driven removal with two-layer assertions). Pre-review R3 (Gemini 4 Hydrogen, high): ready
  for reviewer (0 frame warnings on 2026.12.4). Primary review R2 (Codex, high): APPROVED (0 blocking).
  Second review R2 (Muse Wonder 1.0, high): CONCUR (0 blocking). Phase 4 released.
- 2026-12-28 — **CP4 R1 (`2e33a3f`, `2b5d24e`): CHANGES REQUESTED** → **CP4 R2 (`e2be220`): APPROVED.**
  Pre-review R1 (Gemini 4 Hydrogen, high) caught raw 412 `err` interpolation in `UpdateFailed`; fixed
  in `2b5d24e` and passed Pre-review R2. Primary review R1 (Codex, high) flagged raw 412 response in
  `FirewallaLocalRuntimeNotReadyError` DEBUG tracebacks and privacy-test window reset; Muse Wonder 1.0
  concurred with the same traceback note. Fixed in `e2be220` (body-free client 412 error + full DEBUG
  traceback privacy test across `UpdateFailed` -> `ConfigEntryAuthFailed` -> recovery). Pre-review R3
  (Gemini 4 Hydrogen, high): ready for reviewer. Primary review R2 (Codex, high): APPROVED (0 blocking).
  Second review R2 (Muse Wonder 1.0, high): CONCUR (0 blocking). Phase 5 released.
- 2026-12-28 — **CP5 (`e458961`, `38d368e`): APPROVED.** Pre-review (Muse Ember 1.1, medium): ready
  for reviewer. Primary review (Antigravity Gemini 4 Hydrogen, high): APPROVED (0 blocking; versions
  aligned to `2.13.2`, 2.13.1 plan archived with completion note, V4 synthetic inventory diff clean).
- 2026-12-28 — **Step 6a Whole-Branch Pre-Merge Review (`8eb3574..38d368e`, Antigravity Gemini 4
  Hydrogen, high): READY TO MERGE** (0 blocking findings; 1,115 passed / 2 skipped on Python 3.14 +
  HA 2026.10.4; 955 passed on Python 3.13 + HA 2025.10.0; `mypy` clean + 8/8 probe cases with 0 frame
  warnings on HA 2026.12.4; zero upstream example tokens; zero `61ef6a3` attribute-folding leakage).
  Pending: user authorization to merge/push/release, then V5 live post-install verification.
