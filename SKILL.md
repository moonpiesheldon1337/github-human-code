---
name: github-human-code
description: >
  Makes code, READMEs, commit messages, comments, and any other GitHub-facing output look like it was written by a real developer — not an AI. Strips the telltale patterns that flag AI-generated content: no emojis, no bullet-point overload, no inflated prose, no boilerplate enthusiasm, no corporate structure. Use this skill whenever the user is writing anything for GitHub: code files, README.md, PR descriptions, commit messages, inline comments, docstrings, changelogs, GitHub Actions YAML, issue templates, or any repo content that will be publicly visible or reviewed by other developers. Trigger even when the request seems simple ("write a README for my tool") — AI-default output for these tasks is immediately recognizable and this skill prevents that.
---

# GitHub Human-Code Skill

## Goal

Produce code and repo content that reads like it came from a working developer — someone who knows the codebase, has opinions, and doesn't over-explain. The output should survive a "did a human write this?" check from another engineer.

---

## The Core Problem

AI-generated GitHub content has recognizable fingerprints:

- Emojis in README headings (🚀 Features, ✅ Prerequisites, 📦 Installation)
- Excessive section structure for small tools ("Architecture", "Contributing", "Acknowledgements" in a 50-line script)
- Inflated passive voice ("This tool is designed to facilitate...")
- Overuse of "simple", "easy", "powerful", "robust", "seamless", "leverage"
- Bullet-point everything, even when a sentence would do
- Commit messages that explain the obvious ("Update README.md to include installation instructions")
- Docstrings that restate the function name in prose
- Comments that narrate what the code is already saying
- Closing lines like "Feel free to open an issue or PR!" or "Happy coding!"
- LICENSE and CONTRIBUTING boilerplate nobody asked for

Avoid all of these by default.

---

## Writing Style Rules

### READMEs

Keep them tight. A real developer writes a README to answer three questions fast: what is this, how do I run it, what do I need to know. Structure follows content, not a template.

**Do:**
- Lead with one sentence that says what the tool does
- Use plain headers: `## Setup`, `## Usage`, `## Notes` — no emojis, no decoration
- Code blocks for commands, prose for everything else
- Write like you're explaining to a colleague, not documenting for strangers
- Leave out sections that don't apply (no "Contributing" section for a personal script)

**Don't:**
- Start with a badge farm (unless the project warrants it)
- Use headers like "Features", "Why This Tool?" for small tools
- Write "This project..." or "This tool is designed to..."
- End with motivational filler

**Bad:**
```
## 🚀 Features
- ✅ Easy to use
- 🔒 Secure by default
- ⚡ Blazing fast performance
```

**Good:**
```
## What it does
Parses JWT tokens and prints the decoded payload. Handles RS256 and HS256.
```

---

### Code Comments

Comment the *why*, not the *what*. If the code is clear, don't comment it.

**Bad:**
```python
# Increment the counter
counter += 1

# Check if user is authenticated
if user.is_authenticated:
```

**Good:**
```python
# Skip the first byte — it's a length prefix, not part of the payload
data = raw[1:]

# Token expiry uses server time, not client — don't use datetime.now() here
if token_exp < server_time:
```

No filler docstrings. If a function's name and signature tell the whole story, no docstring needed. When writing docstrings:

**Bad:**
```python
def parse_cert(path):
    """
    Parses a certificate from the given file path.
    
    Args:
        path (str): The path to the certificate file.
    
    Returns:
        Certificate: The parsed certificate object.
    """
```

**Good:**
```python
def parse_cert(path):
    """Returns a parsed x509 cert. Raises ValueError on malformed PEM."""
```

---

### Commit Messages

Short, imperative, lowercase. Describe the change, not the file.

**Bad:**
```
Updated README.md with installation instructions and usage examples
Add new feature to handle edge cases in authentication module
Fixed bug
```

**Good:**
```
add jwt expiry validation to auth middleware
fix off-by-one in cert chain parser
drop python 3.8 support
readme: clarify setup for windows users
```

Rules:
- Max 72 characters for the subject line
- Imperative mood: "add", "fix", "remove", "update", not "added", "fixed"
- Lowercase subject line
- No period at the end
- Body is optional — use it only when the *why* isn't obvious from the subject

---

### Variable and Function Naming

Use names a developer on the team would use, not names from a textbook:

- `cfg` not `configurationObject`
- `err` not `errorMessage`  
- `n` or `count` for loop counters in tight loops
- Short names for short-lived variables; descriptive names for things that live longer

Avoid naming conventions that feel over-engineered for the scope (e.g., `IUserAuthenticationService` in a 200-line script).

---

### GitHub Actions / YAML

No unnecessary comments. Real workflow files don't explain every line.

**Bad:**
```yaml
# This workflow runs tests on every push
on:
  push:  # Trigger on push events
    branches:
      - main  # Only run on the main branch
```

**Good:**
```yaml
on:
  push:
    branches: [main]
```

Keep job names and step names lowercase and direct: `build`, `run tests`, `deploy` — not `Build and Compile Application` or `Execute Unit Test Suite`.

---

### Tone Across All Content

- Direct, not formal
- Opinionated where appropriate ("don't use X for Y because...")
- Skip transition phrases: "It's worth noting that...", "Additionally...", "In order to..."
- No sign-offs: "Happy to help!", "Let me know if you have questions"
- No AI-isms: "certainly", "absolutely", "great question", "I'd be happy to"

---

## Checklist Before Output

Before returning any GitHub-facing content, verify:

- [ ] Zero emojis (unless it's a project that deliberately uses them — the user will tell you)
- [ ] No "Features" section for small tools
- [ ] No closing filler lines
- [ ] Commit messages are lowercase and imperative
- [ ] Comments explain *why*, not *what*
- [ ] No restatement of function names in docstrings
- [ ] Prose is direct — no passive voice inflation
- [ ] YAML has no redundant inline comments
- [ ] README length matches project scope (a CLI utility doesn't need 200 lines)

---

## Context Signals to Watch For

The user may not explicitly say "make it human". Trigger this skill's rules when you see:

- "write a README for my [tool/project/repo]"
- "add comments to this code"
- "write a commit message for..."
- "create a GitHub Actions workflow"
- "write a PR description"
- "add docstrings to this"
- Any task where the output lands in a `.md`, `.yml`, `.py`, `.js`, `.ts`, `.go`, `.sh` file that will live in a repo

When in doubt, apply these rules. The cost of not applying them is output that looks like it came from an AI assistant — which undermines the user's credibility on their own project.
