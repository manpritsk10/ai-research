# Kalsify Research

**Study design, fieldwork, evidence synthesis and decision support**  
By Manprit Kalsi · Kalsify

One [Research skill](.claude/skills/research/SKILL.md) with 8 workflows for Claude Code and Codex. Start with a short brief or choose a workflow below.

## Quick start

Run in a terminal with Git and Claude Code installed and configured.

```sh
git clone https://github.com/manpritsk10/ai-research.git
cd ai-research
claude
```

Review the project before accepting workspace trust. Inside Claude Code, try this fictional example.

```text
/research usability In one task, 12 people tried, 7 finished independently, 2 needed help, 2 failed and 1 session was invalid due to a prototype outage.
```

Independent success is 7/11, or 63.6%. Completion including help is 9/11, or 81.8%. Report the outage separately. Both valid failures remain in the base. These rates describe this study sample.

## Choose a workflow

| Command | Use it for | Example brief |
| --- | --- | --- |
| `/research plan` | Study design | Plan discovery for a low repeat-purchase rate. |
| `/research screen` | Recruitment and screening | Recruit recent buyers and people who abandoned checkout. |
| `/research interview` | Interview guides | Prepare a 30-minute cancellation interview. |
| `/research survey` | Questionnaires | Measure satisfaction after delivery. |
| `/research usability` | Task studies | Calculate independent task success with assisted attempts. |
| `/research code` | Qualitative coding | Code six anonymised transcripts for trust concerns. |
| `/research synthesise` | Evidence synthesis | Combine interview themes with support logs. |
| `/research readout` | Stakeholder readout | Create a one-page leadership brief from study notes. |

## Codex

From the fresh clone's root on macOS or Linux, run the following with Codex installed. The copy stops if this skill already exists.

```sh
mkdir -p .agents/skills && mkdir .agents/skills/research && cp .claude/skills/research/SKILL.md .agents/skills/research/ && codex
```

In Codex, use `$research help` to see the menu. To use the skill in an existing project, copy the `research` folder into that project's `.claude/skills/` or `.agents/skills/`. Refresh your copy when the source changes.

## Working with real projects

Define the decision, population, context and uncertainty first. Use only relevant anonymised notes with stable source IDs. Separate observation, interpretation and recommendation. Never create participant testimony. For planned research, leave evidence fields empty.

Use anonymised material. Keep briefs, customer data and credentials out of this public repository. External tools, live data and exports depend on the environment. The skill supplies instructions for an assistant and does not connect services on installation.

## Contribute

Fork this repository, clone your fork and create a branch. Edit `.claude/skills/research/SKILL.md`. Run the example above and one case with missing information. Review your changes before committing.

```sh
git diff -- .claude/skills/research/SKILL.md
git add .claude/skills/research/SKILL.md
git commit -m "Improve Research workflow"
git push -u origin HEAD
```

Open a pull request with the fictional input, expected result and what changed.

[Explore Kalsify Design](https://github.com/manpritsk10/ai-ux-design) · [Explore Kalsify Marketing](https://github.com/manpritsk10/ai-marketing)
