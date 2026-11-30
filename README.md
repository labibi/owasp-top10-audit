# owasp-top10-audit

A coding-agent skill that audits a project's security against the **OWASP Top 10 2025**.

It reviews **source code**, **configuration files** (Dockerfile, `.env`, framework config…), **dependencies** (`package.json`, `requirements.txt`, `composer.json`…) and the **CI/CD pipeline**, then produces a report with:

- a table of the ten categories A01 to A10 (issue / to confirm / nothing found / not verifiable);
- each finding with its file and line, severity and a code fix;
- 3 to 5 design questions (A06);
- next steps in priority order.

The skill proposes fixes without modifying the code unless explicitly asked. Before each audit, it checks that no newer edition of the Top 10 has been released.

## Files

| File | Purpose |
|---|---|
| `skills/owasp-top10-audit/SKILL.md` | The skill: the ten 2025 categories, audit workflow, per-category checks, severity scale and report format |

## Installation

Install the skill with the [Skills CLI](https://skills.sh), which works with most coding agents (Claude Code, Codex, Cursor, Cline, Amp…):

```bash
npx skills add https://github.com/labibi/owasp-top10-audit \
  --skill owasp-top10-audit
```

Use `--global` for a user-level installation instead of the current project:

```bash
npx skills add https://github.com/labibi/owasp-top10-audit \
  --skill owasp-top10-audit \
  --global
```

Run `npx skills --help` for agent-selection, non-interactive, update and removal options.

To update the skill later:

```bash
npx skills update owasp-top10-audit
```

### Claude app (web or desktop)

Download the `skills/owasp-top10-audit/` folder, zip it (the `owasp-top10-audit` folder must be at the root of the zip), then upload it in **Customize > Skills > + > Upload a skill**.

## Usage

Start your coding agent in (or pointed at) the project you want to audit, then ask:

```
check this project against the OWASP top 10
```

```
do a security review of my API before we go to production
```

```
security review of ./src, check config and dependencies too
```

The skill activates automatically when the request is about a security audit or review, flaws, vulnerabilities or OWASP. The report is written in the language of the request.

## Requirements

- A coding agent that can read the project's files.
- Optional: web access, to check that no newer edition of the Top 10 has been released, and dependency scanners (`npm audit`, `pip-audit`, `composer audit`, `osv-scanner`), which the skill runs when available.

## Limitations

This skill complements an automated static analysis tool (such as SonarQube) and a penetration test; it does not replace them. It only runs when asked and does not gate CI. "Nothing found" does not mean "secure".

## License

MIT — see [LICENSE](LICENSE).
