# Rust Patterns and Architecture Skill

Installable Codex skill for Rust architecture, design review, idioms, API ergonomics, and boundary-safety guidance.

## Contents

- `SKILL.md` contains the skill definition and workflow.
- `agents/openai.yaml` provides UI metadata for Codex skill pickers.
- `references/` contains topic-specific guidance loaded on demand.

## Install

### Option 1: Copy into your local Codex skills directory

Copy this repository into your Codex skills directory using the skill name from `SKILL.md`:

```bash
mkdir -p ~/.codex/skills
cp -R /path/to/Rust-Skill ~/.codex/skills/rust-patterns-architecture
```

Restart Codex after installing so it reloads the available skills.

### Option 2: Install from a GitHub repo

If this repository is hosted on GitHub, install the folder containing `SKILL.md` into `$CODEX_HOME/skills`. If you use Codex's `skill-installer` workflow, point it at this repository path and use the skill name `rust-patterns-architecture`.

## Use

Invoke the skill explicitly with:

```text
$rust-patterns-architecture
```

Use it for Rust system design, API shape decisions, architecture reviews, unsafe boundary checks, and idiomatic pattern selection.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
