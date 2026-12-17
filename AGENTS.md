# Drycc go-dev — Agent Instructions

> Component of the Drycc Workflow platform. `../workflow/AGENTS.md` defines
> the platform-wide rules — Language, commit format, design and test
> discipline, the Controller API contract, CI-injected build variables
> (DEV_REGISTRY/CODENAME), and the integration architecture — and they
> apply in full here. This file adds only the rules specific to this
> repository; update it in the same commit that changes them.

## Project

A Go language development toolbox Container image. Many Drycc Workflow
components use it as a standard build and test environment; it is also
intended to be useful to any Go developer.

## Build and Test

Makefile targets: `build` (podman build from `rootfs`), `push`, `test`
(build, then shellcheck scripts inside the image), and `info`.
