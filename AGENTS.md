# Working on WebOS Test Lab

Use the [lab plan and acceptance matrix](README.md) when adding scenarios.

- Keep VM provisioning, snapshot control, observation and reporting here. Invoke the product's builders and the publisher's release tools through documented interfaces.
- Scope disruptive operations to disposable lab guests and dedicated identities. Keep environment-specific credentials, VM disks, signing keys and raw evidence outside Git.
- Keep the unattended upgrade sequence separate from tests that intentionally modify guest state. Record any operator intervention.
- Verify real installs by launching the installed command and observing the running binary. A mocked success, a build artifact or an installer exit code alone is insufficient.
- Preserve evidence before reset. Mark tests that did not run as skipped or blocked, identify missing evidence and report failures separately for Windows and Linux.
