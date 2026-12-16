# ChatGPT Custom Instructions

Public, versioned baseline of Jared's general ChatGPT custom instructions. The saved ChatGPT custom instructions are the active configuration and may include separately authorized private additions. This repository records only the reviewed public-safe baseline and its history. Keep private repository identities, URLs, instructions, credentials and other sensitive values out of all public files, comments and commits.

## ChatGPT MCP access to home machines

**Why Rotom:** Rotom already hosts the connected Remote Desktop Commander agent. One ChatGPT device can reach Rotom locally and Gateway, NAS, and PVE through three separate, direct, restricted SSH paths. This keeps the ChatGPT setup and maintenance focused on one agent while preserving an independent administration path outside it. The connection depends on Rotom being online; it cannot recover a Rotom outage.

**What it can do:** For an authorized read-only diagnostic, ChatGPT can check Rotom's identity, uptime, memory, and agent-workspace disk usage with the scoped local checks in the [RS ChatGPT Desktop Commander guide](https://github.com/jaredwines/rotom-support/blob/main/guide/ChatGPT-Desktop-Commander.md). On Gateway, NAS, and PVE, each restricted connection accepts only `identity`, `health`, or `resources`. These are basic host diagnostics, not proof that applications, backups, or every service are healthy. This path does not grant an arbitrary remote shell, sudo, repair, or infrastructure changes.

**How to use it:** In an authorized ChatGPT conversation, select the online Rotom Remote Desktop Commander device. Follow the guide: confirm Rotom's local identity before its scoped checks, or run the destination's exact `identity` command before `health` or `resources` on the same alias. Stop and report a wrong identity, changed host key, failed access, or unavailable device. The [RS access contract](https://github.com/jaredwines/rotom-support/blob/main/runbook/07-Users-and-Permissions.md#remote-desktop-commander-restricted-ssh-diagnostics) governs restrictions, rechecks, and repair. The native Codex CLI is not required for this path, though an ordinary ChatGPT session with the CLI stopped has not been independently verified. These repository instructions do not connect or activate the device.

## One-time ChatGPT onboarding check

Paste this prompt into a **new ChatGPT conversation** when you want to verify the connection. It authorizes only the listed read-only checks. Keep it in this README rather than the space-limited Custom Instructions field.

```text
Verify my ChatGPT diagnostic path to Rotom, Gateway, NAS, and PVE using the connected Rotom Remote Desktop Commander device. I authorize only the read-only checks in the current Rotom Support ChatGPT Desktop Commander guide for this verification.

First, retrieve the current public HIS project system at https://github.com/jaredwines/home-infrastructure-support/blob/main/project-system.md and any required authorized private governing sources configured for this task (if required sources are not identified or available, stop), the Rotom Support guide at https://github.com/jaredwines/rotom-support/blob/main/guide/ChatGPT-Desktop-Commander.md, and its governing document 07 access section through authorized GitHub access. Identify the revisions used. If a required source is unavailable, stop and report that limitation. Do not use browser control or automation to retrieve it.

Confirm the Rotom device is online. Run the guide's local identity checks first; proceed only if they identify rotom and desktopcmd. Then run its remaining scoped local checks. For Gateway, NAS, and PVE separately, run the guide's exact identity command first. Confirm the expected destination before running health and resources on that same alias, with each command in a separate terminal call. Stop the affected target if identity, access, or host trust is wrong or unverified.

Report what you actually verified for each machine, including any failures or gaps. Distinguish source access, device availability, diagnostic output, saved Custom Instructions, and untested persistence. Do not infer that applications or backups are healthy. Do not install, change, repair, use sudo or personal credentials, loosen host trust, use proxies, run broader commands, or probe denied commands.
```

## Repository structure

| File | Purpose |
| --- | --- |
| [`custom-instructions.md`](custom-instructions.md) | Public-safe baseline for general ChatGPT custom instructions; preserve separately authorized private additions. |
| `README.md` | Purpose, update steps, and verification status. |

## Update and use

1. Compare the public-safe portions of the current saved ChatGPT instructions with `custom-instructions.md`. Identify authorized private additions separately and resolve unintended differences; do not overwrite newer instructions silently.
2. Edit only the intended public-safe text in `custom-instructions.md`. Review the diff before publication and never copy private additions or sensitive information into the repository.
3. Commit reviewed public-safe changes when necessary. Merge the intended changes into the active ChatGPT settings, preserving authorized private additions and existing safeguards. Verify the saved result against the intended combined configuration; do not require exact equality with the public file or publish the private configuration.
4. In a fresh ChatGPT conversation, check relevant routing behavior and any affected private integration within its authorized audience; use the [one-time onboarding prompt](#one-time-chatgpt-onboarding-check) when verifying MCP access. A repository commit alone does not activate ChatGPT settings or prove MCP access.

The linked Optimon, AI Project Registry, Cross-Repository Impact Framework, Home Infrastructure Support (HIS) and Rotom Support projects, and any separately authorized private governing sources, retain their own authority. This copy grants no tool access or execution permission and does not replace the public AI Project Registry or the active private configuration. Use [CRIF](https://github.com/jaredwines/cross-repository-impact-framework) only for applicable maintenance-time impact assessment; report findings privately and obtain separate approval for downstream writes.

## Validation status

Repository file read-back, saved-setting comparison, and fresh-session behavior must be reported separately. Verify the public-safe baseline and any authorized private additions independently; keep private evidence out of public records. Do not treat a repository copy as proof of the current active settings.
