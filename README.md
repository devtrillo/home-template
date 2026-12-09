# home-template

One Git repo above every other repo that gives Claude Code the map, the rules
and the skills for all of them, plus a shell function that loads a work or
personal plugin depending on the folder you start in.

```
~/home
├── AGENTS.md          # shared rules + where everything else is
├── work.md            # one line per work repo
├── personal.md        # one line per personal repo
├── skills-lock.json   # which version of every shared skill
├── .agents/skills/    # every skill, in one place
└── plugins/
    ├── work/          # skills + MCP servers for work only
    └── personal/      # skills + MCP servers for personal only
```

Every example in here is made up. Replace it with your own.

## Install

The steps assume your repos live under `~/work` and `~/personal`. If yours live
elsewhere, change those paths in `AGENTS.md`, the steering files and the shell
function.

### 1. Create your copy

Click **Use this template** on GitHub, then clone your new repo to `~/home`:

```sh
git clone git@github.com:<you>/home.git ~/home
```

### 2. Import it from your global CLAUDE.md

Add this line to `~/.claude/CLAUDE.md` (create the file if it does not exist):

```
@~/home/AGENTS.md
```

Every Claude Code session, in any directory, now reads the home repo first.

### 3. Write your rules and your map

- `AGENTS.md`: the rules that hold in every repo. Keep it short.
- `work.md` and `personal.md`: one line per repo, saying where it lives, where
  to clone it from, and which file to read first.

The test for where a rule goes: would it still be true in a different repo?
Then it goes in `AGENTS.md`. If not, it goes in that repo's own `AGENTS.md`.

### 4. Install shared skills

Install a skill that more than one repo uses here, once:

```sh
cd ~/home
npx skills add <owner>/<repo>
git add .agents/skills skills-lock.json
git commit -m "feat(skills): add <skill>"
```

`skills-lock.json` pins each skill's commit and hash, so every repo sees the
same version. Update on purpose with `npx skills update` and read the lockfile
diff before committing. A skill only one repo needs stays in that repo.

### 5. Choose where each skill loads

Every skill lives in `.agents/skills/`. A symlink decides who sees it:

```sh
# Everywhere
ln -s ~/home/.agents/skills/<skill> ~/.claude/skills/<skill>
# Work sessions only
ln -s ../../../.agents/skills/<skill> ~/home/plugins/work/skills/<skill>
# Personal sessions only
ln -s ../../../.agents/skills/<skill> ~/home/plugins/personal/skills/<skill>
```

Put each side's MCP servers in `plugins/<side>/.mcp.json`. The example
`commit-message` skill is linked into the work plugin, and each `.mcp.json`
holds one example server; swap them for your own.

### 6. Add the shell function

Add this to `~/.bashrc` or `~/.zshrc`:

```sh
cw() { command claude --plugin-dir ~/home/plugins/work "$@"; }
cpe() { command claude --plugin-dir ~/home/plugins/personal "$@"; }
claude() {
  case $PWD in
    ~/work|~/work/*) cw "$@" ;;
    ~/personal|~/personal/*) cpe "$@" ;;
    *) command claude "$@" ;;
  esac
}
```

Under `~/work`, `claude` loads the work plugin; under `~/personal`, the
personal one; anywhere else, neither. `cw` and `cpe` pick a side by hand.

### 7. Verify

Open a new shell, then start a session in a repo on each side:

```sh
cd ~/work/<repo> && claude
cd ~/personal/<repo> && claude
```

In each, run `/mcp`: the work session lists `plugin:work:github` and the
personal one lists `plugin:personal:cloudflare-docs`, never both. Only the
work session offers the `/work:commit-message` skill.

## License

MIT
