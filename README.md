# OverTheWire Bandit — Linux & Security Learning Notes

> A practical, level-by-level learning journal for the [OverTheWire Bandit wargame](https://overthewire.org/wargames/bandit/). This repository is a work in progress; no level completion is claimed.

[![GitHub repository](https://img.shields.io/badge/GitHub-overthewire--bandit--writeups-181717?logo=github)](https://github.com/yogendra-08/overthewire-bandit-writeups)
[![Documentation](https://img.shields.io/badge/docs-Markdown-blue)](./README.md)
[![Learning progress](https://img.shields.io/badge/learning-in%20progress-orange)](#learning-progress)

## About OverTheWire Bandit

[Bandit](https://overthewire.org/wargames/bandit/) is an introductory wargame by [OverTheWire](https://overthewire.org/) designed to teach command-line and security fundamentals. Players connect to a remote Linux host and solve successive challenges using observation, experimentation, and the tools available in a shell.

These notes are intended to record the reasoning and concepts behind the journey—not to claim completed challenges or distribute credentials.

## Project objectives

- Keep a clear, organized record of each level as it is studied.
- Explain the purpose of commands and the reasoning behind each step.
- Build confidence with Linux, shell workflows, and foundational security concepts.
- Maintain a reusable command reference alongside the level notes.
- Keep challenge solutions and credentials private and handle them responsibly.

## Learning roadmap

1. **Get oriented:** review the official game instructions and connect using the access details provided by OverTheWire.
2. **Explore carefully:** inspect the challenge and available files before choosing commands.
3. **Record the method:** document the objective, commands, explanations, and lessons learned in the matching level page.
4. **Review concepts:** use the [Linux command reference](Resources/linux-commands.md) to revisit unfamiliar syntax.
5. **Track honestly:** update a level's progress only after working through it yourself; this repository currently marks every level **Pending**.

## Level index

Each entry links to its notes template. Folder names are intentionally preserved as `Level-0` through `Level-34`.

| Level | Notes | Level | Notes | Level | Notes | Level | Notes | Level | Notes |
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|
| 00 | [Level 00](Level-0/README.md) | 07 | [Level 07](Level-7/README.md) | 14 | [Level 14](Level-14/README.md) | 21 | [Level 21](Level-21/README.md) | 28 | [Level 28](Level-28/README.md) |
| 01 | [Level 01](Level-1/README.md) | 08 | [Level 08](Level-8/README.md) | 15 | [Level 15](Level-15/README.md) | 22 | [Level 22](Level-22/README.md) | 29 | [Level 29](Level-29/README.md) |
| 02 | [Level 02](Level-2/README.md) | 09 | [Level 09](Level-9/README.md) | 16 | [Level 16](Level-16/README.md) | 23 | [Level 23](Level-23/README.md) | 30 | [Level 30](Level-30/README.md) |
| 03 | [Level 03](Level-3/README.md) | 10 | [Level 10](Level-10/README.md) | 17 | [Level 17](Level-17/README.md) | 24 | [Level 24](Level-24/README.md) | 31 | [Level 31](Level-31/README.md) |
| 04 | [Level 04](Level-4/README.md) | 11 | [Level 11](Level-11/README.md) | 18 | [Level 18](Level-18/README.md) | 25 | [Level 25](Level-25/README.md) | 32 | [Level 32](Level-32/README.md) |
| 05 | [Level 05](Level-5/README.md) | 12 | [Level 12](Level-12/README.md) | 19 | [Level 19](Level-19/README.md) | 26 | [Level 26](Level-26/README.md) | 33 | [Level 33](Level-33/README.md) |
| 06 | [Level 06](Level-6/README.md) | 13 | [Level 13](Level-13/README.md) | 20 | [Level 20](Level-20/README.md) | 27 | [Level 27](Level-27/README.md) | 34 | [Level 34](Level-34/README.md) |

## Topics covered

As the notes are filled in, they will cover topics such as:

- **Linux basics:** shell navigation, paths, files, directories, and command composition.
- **File permissions:** ownership, permission bits, and access checks.
- **SSH:** remote shell access and secure file transfer concepts.
- **File searching:** locating files by name, type, metadata, or content.
- **Text processing:** inspecting, filtering, sorting, and transforming text.
- **Encoding and decoding:** recognizing common representations and converting data.
- **Networking basics:** hosts, ports, clients, and simple network diagnostics.
- **Git and related concepts:** repository history, tracked files, and other concepts encountered along the way.

This list describes the learning scope, not completed work.

## Tools and technologies

The project uses Markdown for notes and GitHub for versioned documentation. The wargame itself is accessed with a terminal and SSH client; individual level pages will record the specific Linux commands and other tools used as they are learned.

## Repository structure

```text
.
├── README.md
├── Level-0/
│   └── README.md
├── Level-1/
│   └── README.md
├── ...
├── Level-34/
│   └── README.md
└── Resources/
    └── linux-commands.md
```

Level directory names match the existing repository (`Level-0`, not `Level-00`); the index displays levels with two digits for readability.

## How to use this repository

1. Start with the [official Bandit page](https://overthewire.org/wargames/bandit/) and follow its current connection instructions.
2. Open the corresponding level page from the [level index](#level-index).
3. Use its sections to record your own observations and reasoning as you work.
4. Consult [Resources/linux-commands.md](Resources/linux-commands.md) when you need a syntax refresher.
5. Update the [progress tracker](#learning-progress) only when your own progress changes.

The level pages are currently blank templates; they intentionally contain no challenge descriptions, solutions, or commands.

## Learning progress

All levels begin as **Pending**. Update this tracker as the project progresses; no levels are currently reported as completed.

<details>
<summary>Level-by-level status (00–34)</summary>

| Level | Status | Level | Status | Level | Status | Level | Status | Level | Status |
|:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|
| 00 | Pending | 07 | Pending | 14 | Pending | 21 | Pending | 28 | Pending |
| 01 | Pending | 08 | Pending | 15 | Pending | 22 | Pending | 29 | Pending |
| 02 | Pending | 09 | Pending | 16 | Pending | 23 | Pending | 30 | Pending |
| 03 | Pending | 10 | Pending | 17 | Pending | 24 | Pending | 31 | Pending |
| 04 | Pending | 11 | Pending | 18 | Pending | 25 | Pending | 32 | Pending |
| 05 | Pending | 12 | Pending | 19 | Pending | 26 | Pending | 33 | Pending |
| 06 | Pending | 13 | Pending | 20 | Pending | 27 | Pending | 34 | Pending |

</details>

## Security and responsible sharing

**Never publish actual Bandit level passwords, private keys, tokens, or other sensitive credentials.** Treat game credentials as secrets: do not add them to Markdown, commits, screenshots, issue reports, or examples. If a credential is accidentally exposed, follow OverTheWire's guidance and replace or invalidate it where possible.

## Useful resources

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) — official game page and connection instructions.
- [OverTheWire](https://overthewire.org/) — official wargames and project information.
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/) — documentation for many standard file and text utilities.
- [OpenSSH manual pages](https://www.openssh.com/manual.html) — official OpenSSH client and server documentation.
- [Linux command reference](Resources/linux-commands.md) — concise syntax and examples maintained in this repository.

## Author

Maintained by [@yogendra-08](https://github.com/yogendra-08) as an ongoing learning project.
