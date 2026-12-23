# claude-setup

Personal setup notes for working with [Claude Code](https://code.claude.com/docs/en/setup#install-claude-code) in the terminal.

## Once per machine

### Configure the status line

At the Claude Code prompt, run this command to configure a persistent status line showing the model name, effort level, and context size in thousands of tokens. It will be available in future Claude Code sessions:

```text
/statusline show model name, effort and context size in k
```

### Install my preferred Agent Engineering skills

Matt Pocock's skills are my preferred skill set for Agent Engineering.

Install them from Matt Pocock's own marketplace, not from Anthropic's (`claude-plugins-official`). Anthropic's marketplace pins a fixed commit of the same repository, so its version lags behind.

1. Run these commands in your terminal, not at the Claude Code prompt:

   ```bash
   claude plugin marketplace add https://github.com/mattpocock/skills.git
   claude plugin install mattpocock-skills@mattpocock
   ```

2. Turn on auto-update, which is off by default for third-party marketplaces. At the Claude Code prompt, run `/plugin`, then select **Marketplaces** → **mattpocock** → **Enable auto-update**.

3. Restart Claude Code.

4. In your terminal, check that the plugin is listed exactly once, as `mattpocock-skills@mattpocock`:

   ```bash
   claude plugin list
   ```

If the copy from Anthropic's marketplace is listed as well, remove it, otherwise the plugin is installed twice:

```bash
claude plugin uninstall mattpocock-skills@claude-plugins-official
```

#### Update the skills by hand

Auto-update normally takes care of this. To get the latest version right away, run these commands in your terminal, then restart Claude Code:

```bash
claude plugin marketplace update mattpocock
claude plugin update mattpocock-skills@mattpocock
```

### Install my preferred dictation tool

[Handy](https://github.com/cjpais/Handy) transcribes speech into text, so I can interact with my agents without typing. I prefer `Right CTRL` as the shortcut because it works through my remote desktop connection. I set **Shortcut Behaviour** to **Toggle** rather than **Hold**, so I can speak for several minutes without keeping the button pressed. I also limit the transcription language to English to improve accuracy and select a model that is optimized for English.

## For every new project

### Add `CLAUDE.md`, the coding standards, and `.claude/`

Copy these into the root of the project:

- `CLAUDE.md`: a template for the project description, repository layout, and any project conventions that override the standards.
- `CODING_STANDARDS.md`: the R coding standards, loaded automatically through the `@CODING_STANDARDS.md` reference in `CLAUDE.md`.
- `.lintr`: the lintr configuration that encodes the standards' checkable rules (needs lintr >= 3.2).
- `.claude/`: the project settings with the hard rules, which Claude Code enforces regardless of what Claude decides. Currently it makes Claude ask before every web fetch or web search.

`CODING_STANDARDS.md` is also what Matt Pocock's `/code-review` skill checks code against: its Standards review always includes a file with exactly this name. Keep the file name as it is so the review finds it. Every Standards finding cites the rule it breaks, so rules that can be checked against a diff produce the most useful reviews. See [The /code-review Skill](https://www.aihero.dev/skills-code-review) for how the review works.

You don't have to fill in `CLAUDE.md` by hand. Start Claude Code in the project and ask it to fill in the template with you, for example:

```text
Fill in CLAUDE.md with me: look at the repo, then ask me what you can't find out yourself.
```

### Configure project workflows for Matt Pocock's skills

From the project, run this command at the Claude Code prompt. It will configure project workflows such as issue tracking and triage labels:

```text
/setup-matt-pocock-skills
```

## Learn more about Matt Pocock's skills

- [AI Hero: Skills](https://www.aihero.dev/skills)
- [Matt Pocock's skills repository](https://github.com/mattpocock/skills)

### See the skills in action

- [Video walkthrough](https://www.youtube.com/watch?v=jVBlkOF8sHk)

## Additional Agent Engineering resources

### Understand tokens, context windows, and agents

- [Keep context down](https://code.claude.com/docs/en/best-practices#keep-cost-and-context-down)
- [Reduce token usage](https://code.claude.com/docs/en/costs#reduce-token-usage)
- [Video: tokens, context windows, and agents](https://www.youtube.com/watch?v=-uW5-TaVXu4)

### Work in parallel with Git worktrees

- [Git worktrees tutorial](https://www.datacamp.com/tutorial/git-worktree-tutorial)
- [Video: Claude worktrees](https://www.youtube.com/watch?v=yv8VZpov8bk)