# WebOS Test Lab

**Status — design plan.** This repository will automate repeatable tests on disposable virtual machines. The first suite will exercise actual QCodex installation, automatic updates and recovery on Windows 11 x86_64 and Ubuntu x86_64. No VMs have been provisioned or tests run as part of this plan.

The lab should let a second operator restore a known environment, run the same suite and verify the outcome from captured evidence. Keep machine lifecycle and reporting reusable across desktop products.

## Lab topology

| Logical machine | Role | Starting condition |
| --- | --- | --- |
| `qu-build` | Ubuntu builder and private staging host | Pinned build tools, isolated artifact storage, disposable signing authority and private update endpoint |
| `qu-win-build` | Windows builder | Native Windows build and packaging tools |
| `qu-linux` | Ubuntu consumer | Clean image, standard user and no developer setup required |
| `qu-win` | Windows 11 consumer | Clean image, standard user, no WSL and no developer setup required |

Use dedicated lab identities and disposable snapshots. Keep provider credentials and real inventory outside the repository. Restrict lifecycle operations to the selected lab machines. Route release traffic to `updates.lab.test` and inference to a deterministic local fixture. Use no production keys, services or personal machines.

## What to build

1. **Inventory and snapshots.** Record OS build, architecture, base image, snapshot, network and user privileges. Restore clean consumers and verify isolation before a run. Keep a separate snapshot of a working installation for independent failure cases.
2. **Build orchestration.** Pin product, launcher, publisher, lab and fixture revisions. Invoke native builds on the two builders. Collect artifact digests, tool versions and logs. The product repository owns packaging and fixture behavior.
3. **Private distribution.** Invoke [webos-update-server](https://github.com/CC-David-CC/webos-update-server) to publish and manipulate lab releases. Exercise [webos-updater](https://github.com/CC-David-CC/webos-updater) only through the installed application and documented interfaces during acceptance runs.
4. **Guest execution.** Run the actual installers as standard users. Open fresh terminals, locate the registered command and verify the launched process and version. Capture exit status, user-visible output and independent evidence of which files executed.
5. **Fault injection and reporting.** Control network availability, storage limits and VM resets. Export evidence outside the guests before restoring snapshots. Record failures, blocked cases and incomplete evidence separately from passes.

## Prove unattended updates

Run the following sequence independently on **both** clean consumers. A, B, C and D represent four distinct signed releases.

1. With only A published, install A once. Create a project, a saved conversation and an active goal using the fixture. Start at least two app-server processes and leave their sessions open.
2. Publish B on staging. Allow the installed automatic check to run. Use ordinary launches to observe B. Do not invoke a manual update, reinstall, edit client configuration, copy files into the guest or reset its clock.
3. Repeat for C and D without resetting the guest. For **A → B → C → D**, capture each publication, automatic download, verification, activation and observed process version.
4. Verify the original processes still serve their sessions. Resume a saved conversation in a new process, check goal state and confirm project data, settings and credential access remain intact. Verify that unrelated OpenAI Codex installations are unchanged.
5. Restore the clean snapshots and repeat the run from the saved manifest. Compare observed transitions and fixture outputs.

Use separate scenarios for explicit update commands and fault injection. A manual success cannot satisfy an automatic upgrade case.

## Regression matrix

Run every row on both platforms. Restore the appropriate baseline between independent cases.

| Case | Required observation |
| --- | --- |
| Fresh install and coexistence | Native command works without separately installed Python, Node.js, Rust or build tools. Existing app commands and user files still work. |
| Skipped releases | A client on A reaches D directly or follows the declared compatibility path without a manual install. |
| Stable → beta → stable | Channel choice persists. Only eligible releases activate. Include a stable track temporarily behind beta. |
| Manual commands and launcher replacement | Check-only leaves the runtime unchanged. Explicit update and launcher replacement complete without interrupting old processes. |
| Interrupted download and offline startup | The installed version starts offline. Reconnection permits a verified retry. |
| Corrupt artifact, invalid signature and expired metadata | Test each separately. Record the rejection reason and confirm the candidate never executes. |
| Disk exhaustion and reboot during installation | Exhaust space during staging and reset the VM during installation and activation in separate runs. Recover a complete prior install or retry a first install safely. |
| Defective startup | A signed but broken candidate fails readiness. The previous approved version starts without a retry loop or data loss. |
| Simultaneous launches and updates | Overlap foreground requests and automatic checks. Observe one committed transition, usable sessions and no premature deletion of busy files. |
| Conversation and goal continuity | Compare thread IDs, fixture responses, goal progress and resumed history across upgrades and recovery. Check concurrent app servers independently. |

## Evidence contract

Store each run outside Git. Each machine-readable case record should include the run ID, scenario, OS and snapshot, source revisions, artifact digests, before and after versions, expected and observed results, timestamps, outcome and evidence paths.

Collect redacted installer and process logs, publication records, request traces and screenshots where useful. Measure cold, warm and offline startup, download bytes and duration, activation and recovery time, peak storage, retained versions and disk use after cleanup. Keep secrets and conversation contents out of shared reports.

The final report must list unresolved failures and limitations by platform. A missing guest, mock installer, skipped case or unverified process is never a pass. A complete run needs both operating systems and an independently repeatable snapshot procedure.
