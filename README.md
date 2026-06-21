# Config Backup for N19 Server

This is a backup of the configuration files from the **N19 Minecraft Server** on [WiseHosting](wisehosting.com). The directory structure here should be identical to that in the server's root docker container.

This repo primarily exists to provide a reliable backup and version history for changes to `server.properties`, `whitelist.json` and the files in `config/`, in particular those related to [Bluemap](https://bluemap.bluecolored.de/).

## How `.jar` files are handled

Jars in `mods/` and `config/` stay on disk in full (so the directories can be dragged over from the server wholesale), but **only their filenames are tracked — never their contents.** A git [`clean` filter](https://git-scm.com/book/en/v2/Customizing-Git-Git-Attributes#_keyword_expansion) (`*.jar filter=jarstrip` in `.gitattributes`) replaces every jar with the same tiny placeholder on `git add`, so the repo stays small and only adds, removals, and renames are recorded.

### Caveats

- **The filter is local-only.** Only `.gitattributes` is pushed, not the filter itself — fresh clones get unusable placeholder jars. Before adding or updating real jars from a clone, run:

  ```sh
  git config filter.jarstrip.clean 'cat >/dev/null; printf "jar stripped — real file lives only on a contributor disk\n"'
  ```

- **No `smudge` filter, by design.** Anything that rewrites the working tree (`git checkout`, `reset --hard`, branch switch, `stash pop`) overwrites your real jars with placeholders — just re-copy them from the server.

## Keeping secrets out

Minecraft regenerates `management-server-secret` in `server.properties` on startup, so a freshly-copied file will contain a live secret. Two local git hooks guard against committing it: a `pre-commit` hook blanks it automatically, and a `pre-push` hook blocks the push if any outgoing commit still contains it. Like the jar filter above, the hooks live in `.git/hooks` and are **not** pushed, so they only run on this machine.
