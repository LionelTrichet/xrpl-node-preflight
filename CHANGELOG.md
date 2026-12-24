# Changelog

## [Unreleased]

### Fixed

- A command that leaves a background process holding its output no longer
  keeps the check waiting past its timeout.
- `limits.nofile` now judges the soft file-descriptor limit of
  `xrpld.service` (`LimitNOFILESoft`). A high hard limit with a low soft limit,
  such as the systemd default of soft 1024 and hard 524288, no longer passes.
- A trailing `# comment` on a configuration line is dropped the way `xrpld`
  drops it, and `\#` is read as a literal `#`. Before, `ip = 127.0.0.1 # admin`
  kept the comment in the address, so an admin-only listener was not
  recognized as loopback. `[node_size]` is the exception: `xrpld` reads it
  from the raw lines, so `huge # comment` still fails, now with a hint.
- `config.node_size` fails when `[node_size]` holds more than one value,
  including through a repeated section header. `xrpld` refuses to start in
  that case; the check used to judge only the first line.
- A numeric `node_size` is accepted the way `xrpld` accepts it: an unsigned
  integer, optionally with a leading `+`, clamped to 4, so `4` is judged as
  `huge` and `3` as `large`. Before, any number failed as an invalid value.
- `validator.credentials` fails when both `[validator_token]` and
  `[validation_seed]` exist, even if one of them only has a header above a
  commented-out value. `xrpld` logs "Cannot specify both" and does not start;
  the check used to pass on the token.
- A `protocol` in a port section is added to the `[server]` default instead of
  replacing it, as in `xrpld`. With `protocol = http` in `[server]`, a public
  `protocol = peer` port also serves the API; `validator.api_bind` used to
  pass on it, and `config.peer_port` missed an inherited second peer listener.
- `validator.api_bind` also reviews listeners that serve `ws2` or `wss2`, which
  `xrpld` treats as WebSocket protocols. They used to be ignored.
- `host.memory` accepts a `MemTotal` up to 5% below the installed amount. The
  kernel leaves reserved memory out of `MemTotal`, so a 64 GiB host used to
  fail the 64 GiB requirement. The 32 GiB limit for `node_size` `huge` on the
  minimum profile follows the same rule.
- `storage.media` resolves symlinks in the storage target before it looks up
  the mount. With the data directory linked to another disk, the check used to
  report the disk holding the link while the capacity came from the target.
- `TestUnreadableConfigCascades` is skipped instead of failing when the tests
  run as root, which can read a mode 0200 file.

### Security

- Built with Go 1.27.5. Go 1.27.1 carries standard library vulnerabilities
  that are fixed in 1.27.2 and 1.27.3, and Go 1.27.3 carries GO-2026-6859,
  fixed in 1.27.4; govulncheck found none of them reachable from this code.

## [0.1.0]

### Added

- Linux host readiness checks for `xrpld`
- production and minimum readiness profiles
- node and validator roles
- logical CPU and total memory checks
- storage capacity and non-rotational media detection
- network interface and link-speed checks
- local time-synchronization checks
- `xrpld.service` file-descriptor checks with a safe fallback
- local `xrpld` binary and version detection
- bounded, secret-aware `xrpld.cfg` extraction
- `[server]` listener-default inheritance
- `node_size` and NodeDB checks
- peer-listener validation
- validator credential checks
- legacy `validation_seed` warnings
- validator configuration-mode checks
- validator HTTP, WebSocket and gRPC bind review
- deterministic text and JSON reports
- network-free runtime operation
