# Changelog

## 1.0.43

- No more two log lines every 30 seconds for the tunnel check of 1.0.42.
- Update connector image to `sha256:51b55e219d4eef2ec720b59f81987ecfa167b90b7c2376e677c5c267c17a453c`.

## 1.0.42

- The connector tells Airlock whether its tunnel is up, so Airlock warns when the tunnel
  is down while the add-on still runs.
- A route that Airlock's tunnel server refuses shows as down with the reason.
- Update connector image to `sha256:62f52fb7703868a47ec80f8e130cc5f3975be150fdad172f72047ec11f383a4c`.

## 1.0.41

- Update connector image to `sha256:31e175bace2f9bf0b8cd974c637aeb0c3ed0fea79ec3f90ef1a9e00e7e44ca6b`.

## 1.0.40

- HTTPS targets: a route can go to its target over HTTPS. List such a target in
  `allowed_targets` as `https://host:port`; entries without it still mean plain HTTP.
- A certificate renewal whose answer gets lost (broken line, power cut) no longer locks the
  connector out.
- The connector stops cleanly.
- Update connector image to `sha256:437c441d8a720ef706f9ad7526eae33a32a1013b60ad246aab93ebf7e61a7b4e`.

## 1.0.39

- Update the base image to 22.0.0 (Alpine 3.25).

## 1.0.38

- Build on the pinned community base image 21.1.1. The pin in `build.yaml` had no effect:
  the Supervisor does not accept a digest there and used its own default base image.

## 1.0.37

- Update connector image to `sha256:805b5ca515b0bf486348cb198c2bbab688ff5b3c9b1aee46382423869e748677`.

## 1.0.36

- Update connector image to `sha256:2c002230d9c6229443fdaa99650854a7e8cd2509b07cad13845a26ba676b217b`.

## 1.0.35

- Update connector image to `sha256:1182a4843f64ef51919ff1b544cba48a3433bd3793bd24fac1b060e6b5d57e20`.

## 1.0.34

- Update connector image to `sha256:eba7614136ba489deaf7c8ef3dfa0edc6418c5b5a14d9f5ce16d54a861df3988`.

## 1.0.33

- Update connector image to `sha256:742f4742593ab3998dc2ec5d43f9b556e9be4313eac459a66b2340063cf8b51f`.

## 1.0.32

- Update connector image to `sha256:aeba68ef499d8cfc7f1a5045fe27e6bbc1505e740da1b08fcbcf9fea0610e708`.

## 1.0.31

- Update connector image to `sha256:3abed4417927620d554511616fe9e2eaa7bd18b535cc5433bb14e1732d543c1f`.

## 1.0.30

- Update connector image to `sha256:4ca53f649f21539acd561678918adc712b85e8e61e729b6545e8b2e8c9c2f1e1`.

## 1.0.29

- Update connector image to `sha256:2293bb5fe2249f0804b01b831811378eb53d5660adca59008b4aacc91c9d07c9`.

## 1.0.28

- Update connector image to `sha256:248fa86cf826e1a7a30a35a4b1e9d08ae243940e2a3fc98fba6fa5ffdaeb0f69`.

## 1.0.27

- Update connector image to `sha256:a77d8d0b855dd3d3e212509188c2176b9843a8908f75ac51541b8c6277934da2`.

## 1.0.26

- Update connector image to `sha256:1a3ec0c84e406dc3738dd874fb48d5c91e738c5e4b34454035320096c91a18cb`.

## 1.0.25

- Update connector image to `sha256:b133d7ef344b32295e7d01a9101c8d4ce8c1e46606bfc312d454c5e02bea3edc`.

## 1.0.24

- Update connector image to `sha256:0678f724aa1d21142e63085480ca66432201eb54dd0b4b9b77a99fdcab063658`.

## 1.0.23

- Update connector image to `sha256:e45225f1161fc3d4aa4050f6fd52bc79dd80e3560e9f42345aace372c312d02c`.

## 1.0.22

- Update connector image to `sha256:134147e4efe2ae01d0eb2991f005f800f59222c2a0ee4569d9b00eb59c8cdd37`.

## 1.0.21

- Update connector image to `sha256:ec78cfe1c4cb41cce309dbfc32b7b0e03d34421f978a74d8aa072d79556f1714`.

## 1.0.20

- Update connector image to `sha256:ad058e2f9ca26d51c2bb563eb26ba9c0f54f00019f0c70504f076a409b04057d`.

## 1.0.19

- Update connector image to `sha256:10e18a51cb8b8126ff2f4f6bab71af42f2f10aa93cca96a055bca1a08a48c546`.

## 1.0.18

- Update connector image to `sha256:30de9d966751ca5f9ca4f6ae573519bd746868d96d5e3e0c0d98165f7a26af88`.

## 1.0.17

- Update connector image to `sha256:8968137ea3157d20999e6c17db565f6fc015570dac90acda9af8e81556bc3530`.

## 1.0.16

- Update connector image to `sha256:7b9bd3ba83b36bc1e3b5f8c3b97eca4e8cb6f919323cd3e398071c99b269583b`.

## 1.0.15

- Update connector image to `sha256:71b0ce459d97a416feda35a59502f8f45f542e47ec4c52b309ad7c0eb9e8fe3d`.

## 1.0.14

- Update connector image to `sha256:6dab808fcec193a2f8e5c3d253ac1b155bde8ca00dc4372041fc9399eba57ac2`.

## 1.0.13

- Update connector image to `sha256:0ecd22da519b57b47cb89c59df98f44b31697413f0930607bf4ccac7dfacbcdc`.

## 1.0.12

- Update connector image to `sha256:247a6dfd857b83236face283d28835465b18104b85a3b7fb97581f4bf5efd983`.

## 1.0.11

- Drop the custom AppArmor profile (kept as `apparmor.txt.disabled`); the
  Supervisor's auto-generated default profile applies instead. Enforce mode
  SIGSEGV-crashed the connector with no logged denial anywhere (a silent `deny`
  rule or the cx exec-transition into the child profile), and this add-on is
  already low-privilege (no privileged/host-network/caps/socket), so the default
  profile is the right trade. Revivable later by catching a fresh denial.

## 1.0.10

- **Revert AppArmor to complain mode** — enforce (v1.0.9) crashed the connector
  with SIGSEGV (exit 139); the profile blocks something it needs at startup.
  Complain restores a working tunnel (same connector image, proven in v1.0.8)
  while the denials are collected from the Host log to fix the rules before
  re-enforcing.

## 1.0.9

- Switch the AppArmor profile from complain to **enforce**: it now actively
  confines the connector + frpc (deny mount/ptrace/raw caps; writes limited to
  `/data`). If the add-on won't start, read the Host log (Settings → System → Logs
  → Source: Host, or `ha host logs`) for `apparmor="DENIED"` and add a rule — or
  re-add `complain` to both profiles while iterating.

## 1.0.8

- Roll to connector `sha256:2b4a5f49…`, which stamps its build (git sha) into
  the binary and reports it to the control plane. The Airlock admin dashboard
  now shows each tunnel's running version next to its status, with an
  up-to-date / out-of-date badge.

## 1.0.7

- Re-introduce the custom AppArmor profile in **complain mode**: it loads and
  logs what it would block but enforces nothing, so it can't break the add-on.
  Watch `journalctl -k | grep apparmor` (audit `ALLOWED`/`AVC`) during normal
  use; once nothing you rely on is flagged, drop `complain` from both profiles
  in `apparmor.txt` to enforce. (The earlier crash was the connector binary, not
  this profile — confirmed by the CI smoke test.)

## 1.0.6

- Roll forward to the rebuilt connector `sha256:33ccb7b7…`: built from a
  pinned Go toolchain with bounded deps (no `-u` churn), CVE-patched
  (x/crypto, x/net, go-jose) and CI smoke-tested on amd64 + arm64 — the
  build pipeline that auto-shipped the segfaulting `51671a99` is fixed.
- AppArmor profile stays disabled (`apparmor.txt.disabled`) — re-introduced
  separately once validated on a real install.

## 1.0.5

- Revert the connector image to the known-good `sha256:32ae0321…` build:
  the v1.0.3 auto-bump to `sha256:51671a99…` segfaulted on connect in
  production.
- Disable the custom AppArmor profile (renamed to `apparmor.txt.disabled`)
  until it's validated on a real install, and disable the daily auto-bump
  cron until the bump workflow smoke-tests the image, not just its signature.

## 1.0.4

- Add a custom AppArmor profile: confines the connector + frpc to `/data`
  and outbound TLS, denying mount/ptrace/raw capabilities.
- Mask the one-time enroll token in the add-on UI (schema `password`).
- connector-bump: cosign-verify the connector signature before repinning,
  so a repointed `:latest` can't be auto-released.

## 1.0.3

- Update connector image to `sha256:51671a99f4320e557848f60dd12b509dc169682847cc4b5105c8d8d51e895c01`.

## 1.0.2

- Pin the connector image by digest (reproducible builds).
- Add a `connector-bump` workflow that repins and cuts a new release when the connector
  image changes, so HA flags an update for installed add-ons.

## 1.0.1

- Drop host networking: the connector reaches Home Assistant (`homeassistant:8123`),
  other add-ons, and LAN devices over the Supervisor's internal network instead. More
  isolated, no host-port conflicts.

## 1.0.0

- Initial release: packages the Airlock connector as a Home Assistant add-on.
- Enrollment, control-plane URL and renewal/poll tuning exposed as add-on options.
- Persists the issued key/cert in the add-on's `/data` (one-time token).
- Host networking; `amd64` + `aarch64`.
