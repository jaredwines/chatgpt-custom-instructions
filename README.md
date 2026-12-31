# ChatGPT Custom Instructions

Public, versioned baseline of Jared's general ChatGPT custom instructions. The saved ChatGPT custom instructions are the active configuration and may include separately authorized private additions. This repository records only the reviewed public-safe baseline and its history. Keep private repository identities, URLs, instructions, credentials and other sensitive values out of all public files, comments and commits.

## Home infrastructure access status

The four server accounts on Rotom, Gateway, NAS and PVE are now `ai`. Rotom is administered locally as `ai`; Wartortle and Blastoise use `ai-rotom`, `ai-gateway`, `ai-nas`, and `ai-pve`; Rotom uses its three direct outbound aliases. RS records the account rename and key-only login checks on 2026-12-24. Use these aliases only from a client whose effective settings, target identity, key-only login and host trust have been independently verified.

The Rotom Remote Desktop Commander integration was retired on 2026-12-17. RS records removal of the service, device registration and dedicated restricted SSH access. This repository does not describe an active ChatGPT diagnostic integration. Do not select or reconstruct the retired device, and do not infer SSH access from repository instructions. Any future ChatGPT connection requires a separately authorized and verified capability. For routine support on Rotom, Gateway, NAS, PVE, and Steam Deck, follow the [current HIS project system](https://github.com/jaredwines/home-infrastructure-support/blob/main/project-system.md) and applicable procedures. RS is archived and its recovery content is unverified historical source, not current recovery or rollback guidance. SS procedures were transferred to HIS; SS is archived and retained as historical provenance. The Steam Deck alias remains deferred and unprovisioned.

## Repository structure

| File | Purpose |
| --- | --- |
| [`custom-instructions.md`](custom-instructions.md) | Public-safe baseline for general ChatGPT custom instructions; preserve separately authorized private additions. |
| `README.md` | Purpose, update steps, and verification status. |

## Update and use

1. Compare the public-safe portions of the current saved ChatGPT instructions with `custom-instructions.md`. Identify authorized private additions separately and resolve unintended differences; do not overwrite newer instructions silently.
2. Edit only the intended public-safe text in `custom-instructions.md`. Review the diff before publication and never copy private additions or sensitive information into the repository.
3. Commit reviewed public-safe changes when necessary. Merge the intended changes into the active ChatGPT settings, preserving authorized private additions and existing safeguards. Verify the saved result against the intended combined configuration; do not require exact equality with the public file or publish the private configuration.
4. In a fresh ChatGPT conversation, compare the public-safe baseline with the saved settings and preserve separately authorized private additions. Test only tools actually available in that session; do not use the retired Desktop Commander onboarding prompt. A repository commit alone does not update ChatGPT settings or prove live access.

The linked Optimon, AI Project Registry, Cross-Repository Impact Framework, Home Infrastructure Support (HIS) and Rotom Support projects, and any separately authorized private governing sources, retain their own authority. This copy grants no tool access or execution permission and does not replace the public AI Project Registry or the active private configuration. Use [CRIF](https://github.com/jaredwines/cross-repository-impact-framework) only for applicable maintenance-time impact assessment; report findings privately and obtain separate approval for downstream writes.

## Validation status

Repository file read-back, saved-setting comparison, and fresh-session behavior must be reported separately. Verify the public-safe baseline and any authorized private additions independently; keep private evidence out of public records. Do not treat a repository copy as proof of the current active settings.
