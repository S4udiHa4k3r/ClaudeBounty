# Installing ClaudeBounty

The skill inside this repository is named **BountyForge** (a Claude skill cannot
be saved with a name containing "claude"). The repository is ClaudeBounty; the
installable skill is BountyForge. The content is the same.

A skill is a folder with a `SKILL.md` at its top level, plus its reference and
template files. There are two common ways to install it.

## Option A: Claude app (web or desktop)

Availability depends on your plan and your organization's settings. If custom
skills are enabled for you:

1. Download the packaged skill file (`BountyForge.skill`) or this repository as
   a folder.
2. In the Claude app, open Settings and find the Skills or Capabilities section.
3. Add or upload the skill. If you received the `.skill` file as a card in a
   chat, you can save it as a skill directly from that card.
4. Once added, the skill activates automatically when your request matches its
   description (bug bounty, CTF, scoping, report writing, remediation).

If you do not see a Skills option, your plan or organization may not have custom
skills enabled.

## Option B: Claude Code (manual folder)

1. Clone or download this repository.
2. Place the skill folder where Claude Code looks for skills, so the layout is:

   ```
   <skills directory>/BountyForge/SKILL.md
   <skills directory>/BountyForge/references/...
   <skills directory>/BountyForge/templates/...
   <skills directory>/BountyForge/walkthroughs/...
   ```

   A common location is a `skills` directory under your Claude configuration
   folder (for example `~/.claude/skills/`). Check your Claude Code
   documentation for the exact path on your system.
3. Start a new session. The skill is available and loads when a request matches
   its description.

## Verify it works

Ask something that matches the skill, for example:

- "Help me scope a HackerOne program and plan my testing."
- "I own example.com - run an authorized self-assessment of its security
  headers."
- "Turn this IDOR finding into a professional report."

Claude should open with the intake questions (mode, platform, authorization) and
then follow the workflow.

## Packaging it yourself

To rebuild the `.skill` file from the folder, zip the `BountyForge` folder so
that `SKILL.md` sits at the top level inside it, and give the archive the
extension `.skill`.

## A note on use

This skill works only on authorized targets: your own systems, labs, or a bug
bounty program you are enrolled in, within its rules. It is a methodology and
reporting companion, not an automated attack tool.
