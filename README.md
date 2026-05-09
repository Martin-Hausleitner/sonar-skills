# sonar-skills

Newsletter-style changelog of [Claude Code](https://claude.com/claude-code) skills built around the [Sonar](https://github.com/Martin-Hausleitner/Sonar) project — pairing diagnostics, audio plumbing, release flow.

Each release is one drop of new or updated skills with notes explaining what they do and why they exist.

## Subscribe

- **Email** — Watch this repo → **Custom** → check **Releases**.
- **RSS** — [`releases.atom`](https://github.com/Martin-Hausleitner/sonar-skills/releases.atom)

You will only get notified when a release ships, not for every commit.

## Skills

| Skill | What it does |
|-------|--------------|
| [`release-sidestore`](skills/release-sidestore/SKILL.md) | Walks through the validated SideStore release flow for Sonar (`make publish` + `apps.json`). |
| [`pairing-diagnose`](skills/pairing-diagnose/SKILL.md) | Decision tree for diagnosing Sonar pairing failures (QR scan-receive, Tailscale IP, distance ring). |

## Use a skill

Each `skills/<name>/` folder is a valid Claude Code skill. To use one in your own project:

```sh
cp -r skills/release-sidestore ~/your-project/.claude/skills/
```

Or browse the `SKILL.md` directly — it's just markdown.

## License

[MIT](LICENSE).
