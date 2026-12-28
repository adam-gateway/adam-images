# Security policy

## Report a vulnerability privately

Use GitHub's private vulnerability reporting: open the repository's **Security** tab and choose
**Report a vulnerability**, or go to
<https://github.com/vymalo/another-agentic-images/security/advisories/new>.

**Do not open a public issue, a pull request or a discussion for a vulnerability.** A public report gives everyone the
details before there is a fix.

## What to include

- What is affected: the image (`workspace` or `agent-canvas`), its tag, and the file or layer.
- What an attacker can do, and what they need first (a process in the container, a mounted volume).
- Steps to reproduce, or a proof of concept. Building the image and running it locally is enough; see
  [Local testing](docs/local-testing.md).
- Anything you already know about a fix.

Please reproduce against your own machine. Do not test against a deployment you do not own.

## Scope

In scope: what this repository builds and how it builds it. These are of particular interest:

- a secret left in an image layer
- a download that is not pinned and verified
- a file or directory that gives a process more access than the layout contract in [`CLAUDE.md`](CLAUDE.md) says
- a way the images run as root where they should not

Report a vulnerability in a base image, or in a tool we bake in, to that project. Examples are Rust, Node, a
coding-agent CLI and the obscura browser. Tell us too if our pin or our configuration makes it worse.

## Known limitations need no report

Some limits are already written down. Reporting them privately adds nothing; a fix or a better idea is welcome as an
ordinary issue or pull request.

- The shared package cache at `/cache` is **one trust domain**: every run that mounts it trusts everything on it.
  It is described in [`docs/package-caches.md`](docs/package-caches.md). The effect on isolation between people is
  [adam ADR 0041, "Known limits, not built"](https://github.com/vymalo/another-adam-rs/blob/main/docs/decisions/0041-a-run-pod-sees-only-its-own-run.md#known-limits-not-built).
- The hardening work on the [roadmap](ROADMAP.md):
  the tickets labelled `security`.

## Supported versions

Fixes ship as a new image tag built from `main`. A published immutable tag is not patched, so move your pin to the new
tag.

## How we check this repository

GitHub CodeQL and OpenSSF Scorecard run once a week ([`security.yml`](.github/workflows/security.yml)). The "Security scan" badge
says that the last scan finished. It does not say that the scan found nothing.

We are preparing for ISO/IEC 27001 and have no certificate. That standard certifies how a company manages information
security, never a repository or a product.
