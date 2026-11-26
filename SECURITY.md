<!--
Copyright (c) 2021 Microchip Technology Inc. and its subsidiaries.
SPDX-License-Identifier: MIT
-->

# Security Policy

## What `dr` is

`dr` is a single bash script that runs a command inside a Docker container,
with the project directory mounted and the working directory preserved. It is
an **engineering tool** for developers and build/CI environments.

## Intended use and security environment

`dr` is intended to be used by **trusted people in trusted environments**:

- The host, the user running `dr` and the directory tree above the current
  directory are trusted.
- The `.docker.env` file is **trusted code**. `dr` sources it as a bash script,
  and its options are passed to `docker run`. `dr` searches for it in the
  current directory and every parent directory, so anyone who can write a
  `.docker.env` in one of those directories can execute code as the user.
- The Docker images named in `.docker.env` are trusted. `dr` pins an image by
  digest if asked to, but it does not verify image signatures or provenance.
- `dr` downloads images lazily. If the image named in `.docker.env` is not in
  the local Docker cache, `dr` runs `docker pull` automatically, without asking,
  and the host needs network access to the container registry. With
  `MCHP_DOCKER_DIGEST` set, the pull is still done by `name:tag`, and the
  digest is only checked after the download. The `-p` option forces a pull
  even if the image is present. Use a registry you trust, and pre-load the
  images (`docker pull`/`docker load`) on hosts that must not reach the network.
- The container is not a security boundary provided by `dr`. It gets the
  project tree mounted read-write, and `dr` adds no hardening beyond the
  options given in `MCHP_DOCKER_OPTIONS`.

`dr` is **not** intended for:

- Shared or multi-tenant hosts where other users can write to parent
  directories of the working directory (e.g. `/tmp`).
- Running with untrusted `.docker.env` files, untrusted images or untrusted
  command-line input.
- Use as a sandbox for untrusted code.

Users who need a stricter setup should pin images by digest, restrict write
access to the directories containing `.docker.env`, and add hardening options
(`--user`, `--cap-drop`, `--read-only`) via `MCHP_DOCKER_OPTIONS`.

## SBOM

`dr` is a standalone script. It bundles no third-party components, so
[`dr.spdx.json`](dr.spdx.json) lists only `dr` itself.

At run time `dr` requires `bash`, `docker` and standard coreutils (`grep`,
`cut`, `seq`, `readlink`, `hostname`). These are provided by the host and are
not part of this repository.

## Reporting a vulnerability

Please do not report security vulnerabilities through public issues or pull
requests. Report suspected vulnerabilities to Microchip's Product Security
Incident Response Team (PSIRT):

- <https://www.microchip.com/psirt>
