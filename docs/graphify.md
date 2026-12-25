# Find code with fewer tokens (graphify)

[graphify](https://github.com/Graphify-Labs/graphify) (Apache-2.0) turns the code into a graph
the agent can query, so it finds files and their links without reading many of them. Code is
parsed locally: no model calls, nothing leaves your machine.

## Add it to a project

1. Install the CLI once per machine. It needs Python 3.11.5+ and
   [uv](https://docs.astral.sh/uv/) (or pipx). The package is `graphifyy`, with a double y;
   other `graphify*` packages are not affiliated.

   ```sh
   uv tool install graphifyy
   ```

2. graphify generates files that must not be committed. Before you run it, add the ones that
   are missing to the project's `.gitignore`:

   ```gitignore
   # the graph and its cache, rebuilt on each machine
   graphify-out/
   # the /graphify skill the installer copies in
   .claude/skills/graphify/
   # backups of files the installer edits
   *.graphify-bak
   ```

3. In the project root, build the graph and add the Claude Code hook:

   ```sh
   graphify update .
   graphify claude install --project
   ```

   Keep `--project`: without it the hook in `.claude/settings.json` gets the full path to
   graphify on your machine.

4. Tidy what the installer wrote:
   - In `CLAUDE.md`, replace the section it adds with one line for teammates (`AGENTS.md`
     already has the rule): ``Code graph: run `uv tool install graphifyy` once per machine,
then `graphify update .` after cloning.``
   - Delete `.claude/CLAUDE.md` if the installer created it; otherwise remove only its lines.
   - To keep the `/graphify` skill out of every prompt, add
     `"graphify": "user-invocable-only"` to `skillOverrides` in `.claude/settings.json`.
   - Run `pnpm format`.
5. Commit `.claude/settings.json`.

Everyone who works on the project installs the CLI and runs `graphify update .` once after
cloning. Without the CLI, Claude Code reports a hook error on each search, read and shell
command; nothing is blocked.

Cursor and Codex read the rule in `AGENTS.md`, so they only need steps 1 to 3 without the
`claude install` command.

## Use it

```sh
graphify query "how are users authenticated?"
graphify explain "UserService"
graphify path "LoginRoute" "UsersTable"
graphify affected "parseUser"
graphify update .
```

`graphify update .` refreshes the graph after code changes. Typing `/graphify .` in Claude Code
also reads docs and images, which costs model tokens; the code graph does not need it.
