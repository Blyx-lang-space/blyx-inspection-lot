# Inspection Lot

![Western capercaillie](vendor/inspection_lot/assets/logo.png)

Release, reject or rework a lot based on observed defects and its configured acceptance limit.

Logistics, utilities and production · framework · 0.1.3

Framework bird: Western capercaillie.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-inspection-lot](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-inspection-lot.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-inspection-lot)

## Drive the workflow

Start with `inspection_lot_start()`. For each event call `inspection_lot_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `inspection_lot_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `inspection_lot_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | limit | always | sampling | inspect_lot | x |
| sampling | defects | x<=r | approved | release_lot | r |
| sampling | defects | x>r | rework | segregate_lot | r |
| rework | retest | always | sampling | inspect_lot | r |
| rework | scrap | always | rejected | discard_lot | r |

Phase IDs in order from zero: idle, sampling, approved, rework, rejected.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- limit 2 defects 4 retest 0 defects 1
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo inspection_lot@0.1.2
blyxc native-run inspection_lot-demo/main.blyx
```

Install with `nest add inspection_lot@0.1.2` and import `vendor::inspection_lot::inspection_lot`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/inspection_lot/verify_install.blyx
```

On success it prints `inspection_lot: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 13 checks from your own Blyx test program, import `vendor::inspection_lot::verification` and call `inspection_lot_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `inspection_lot_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::inspection_lot::batch`. Pass the current state, an event list and a parallel numeric vector to `inspection_lot_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `inspection_lot_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/inspection_lot/batch_example.blyx` from an extracted Nest package. It accepts the `limit` event, stops at an unknown event and resumes from the checkpoint through `defects`. The final command is `release_lot`.

<!-- blyx-window-api -->
## Retry an overlapping event window

Import `vendor::inspection_lot::window`. Start with `inspection_lot_cursor()`, then pass the cursor, the first zero-based offset, the events and their values to `inspection_lot_replay_window`. Store the returned cursor with your application checkpoint. Resending all or part of the same immutable stream skips every already accepted offset. Give each independent stream its own cursor.

The result contains status, the next absolute offset and the three fields of the framework's state. Status 0 accepts the window, 1 points to the first rejected event, 2 reports a gap and 3 reports an invalid range or unequal input lengths. Offsets fit exactly through 9,007,199,254,740,991. An invalid checkpoint yields an empty vector. The example replays 4 events twice and ends at offset 4 both times.
