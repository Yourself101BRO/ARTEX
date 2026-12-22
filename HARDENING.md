# Security hardening status

This is an **experimental defensive hardening branch** of the public BaaRai/ARTEX project, based on upstream commit `1a42d611f2415dbcf42896abe0bd2aab6a1568f2`. The original AGPL-3.0 license and notices are retained. It does not add offensive features or relax authorization boundaries.

## Supported security posture

- Use only in a disposable, dedicated Linux virtual machine for explicitly authorised testing. Do not share host directories, personal credentials, clipboard contents, or access to your personal network with that VM.
- Prefer a reviewed source build using the fork's primary Compose configuration. The GHCR configuration references **upstream** 0.7.2 images, not this fork's rebuilt code; those images have not been independently verified and would not contain any local Dockerfile dependency changes.
- The panel and recording proxy are bound to loopback only. The worker sandbox and Landlock are required. If the environment cannot provide those protections, stop rather than disabling them.
- The Compose configuration fixes the runner URL, prevents custom worker images in the source-build deployment, refuses extra host bind roots/mounts, and disables KVM passthrough. In the source deployment, the stateful guard remains enabled and the interactive PTY path is disabled. OpenTelemetry is disabled in the main Compose files.
- The runner still has access to the Docker API socket to create isolated workers; this is a high-trust capability with potentially host-wide consequences. Containers are not a substitute for a VM.
- Keep the .env and authentication material private. The installer generates a database password and does not solicit a model API key in a terminal; configure only dedicated, minimally privileged credentials through the authenticated local console if needed. Review model providers' handling of submitted data; task content may leave the VM when a hosted model is used.
- The installer no longer automatically installs Docker, changes group membership or executes a remote installation script. Native installation/update menu options are disabled on this branch. Updates default to no automatic pull; review diffs and dependency changes before accepting any upstream code.

## Pending dependency changes

The Dockerfile update was blocked during review; **the original vulnerable pins remain in the branch**. Do not treat this branch as ready to run. Proposed narrow changes are requests 2.32.3 to 2.32.5 (addresses CVE-2024-47081), urllib3 2.2.3 to 2.6.3 (addresses CVE-2025-66418), and Jinja2 3.1.4 to 3.1.6 (addresses CVE-2025-27516 and CVE-2024-56201). The full dependency graph would still need auditing.

Advisories: https://github.com/advisories/GHSA-9hjg-9r4m-mvj7, https://github.com/advisories/GHSA-gm62-xv2j-4w53, https://github.com/advisories/GHSA-cpwx-vrp4-4pq7.

## Compatibility and verification

The Go agent, web interface and core testing/reporting logic are unchanged. The deliberate isolation restrictions mean deployments needing native mode, missing kernel isolation primitives, external console exposure, interactive PTYs, arbitrary image overrides, extra host binds or KVM passthrough will not be equivalent. Do not turn off isolation to work around a failed check.

Static validation: Bash syntax checked for install.sh and update.sh; the three edited Compose files were parsed with PyYAML and the key security policy invariants were checked. No application, installer, container, unreviewed binary, or network task was run. Docker is not available in the review environment; build, runtime, dependency resolution and functional tests remain required in a separately authorised disposable lab. The full dependency graph and upstream history have not been audited. No malware-free claim is made.

Review security notices regularly: https://github.com/BaaRai/ARTEX/security/advisories.
