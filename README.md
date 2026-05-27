# github-human-code

A skill for writing GitHub-facing code and repo text that reads like it came from a working developer, not a content generator.

It is meant for README files, commit messages, PR descriptions, comments, docstrings, GitHub Actions files, issue templates, and other public repo content.

## What it does

The skill pushes Codex or another compatible agent toward direct, restrained output:

- no emoji headings or decoration
- no boilerplate enthusiasm
- no padded README sections
- no comments that narrate obvious code
- no commit messages that explain the file instead of the change
- no corporate phrasing for small projects

It does not make output casual for its own sake. The goal is to make repository content sound like someone who actually works in the codebase wrote it.

## Install

Clone the repo into your skills directory:

```bash
git clone https://github.com/moonpiesheldon1337/github-human-code.git ~/.codex/skills/github-human-code
```

For Claude-style skill upload, zip the repository contents with `SKILL.md` at the root.

## Usage

Trigger it when writing or editing anything that will land in a GitHub repo:

```text
Use github-human-code to write a README for this CLI.
```

```text
Use github-human-code to clean up these comments and commit messages.
```

The skill also describes implicit triggers, so compatible agents can apply it when a task involves public repo content even if the user does not name it directly.

## Files

```text
github-human-code/
├── README.md
└── SKILL.md
```

`SKILL.md` contains the actual agent instructions. The README is only for people browsing the repository.

Thanks to a smart coworker who gave me this idea. :)
