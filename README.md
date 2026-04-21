# DOSBox-X snap

This repository contains the community-maintained snap packaging for
[DOSBox-X](https://dosbox-x.com/), a DOS emulator based on DOSBox with extended
hardware and platform support.

The snap is maintained by the Snapcrafters community and is not necessarily
endorsed or officially maintained by the upstream DOSBox-X developers.

## Install

```bash
sudo snap install dosbox-x
```

The snap publishes from the Snap Store as `dosbox-x`:

- `latest/stable` is the version most users should install.
- `latest/edge` tracks the most recent automated build and should be validated
  before promotion.

## Local Development

Build the snap locally with Snapcraft:

```bash
snapcraft
```

Install the locally built snap for testing:

```bash
sudo snap install --dangerous ./dosbox-x_*.snap
dosbox-x
```

## Continuous Integration

The GitHub Actions workflow builds the snap on branch pushes, pull requests, and
manual dispatch. It also runs `review-tools`, uploads the generated snap as an
artifact, installs it in an Ubuntu VM, launches `dosbox-x`, captures screenshots,
and uploads the launch log and screenshots as artifacts.

That smoke test is intended to catch packaging regressions before publishing or
promoting a candidate build.

## Release Notes

At the time this README was added, the Snap Store had `2026.01.02` in
`latest/stable` and `2026.03.29` in `latest/edge`. That means the edge build is
newer than stable and likely needs validation plus normal Snapcrafters promotion
review rather than a version bump.
