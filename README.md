# gitpriv

gitpriv copies the git-ignored private files of a repository (`.env` files, keys, local databases) into a separate private git repository, the store, so they can be restored on another machine.


## Layout

- `main.go`: The command line: `init`, `classify`, `scan`, `status`, `push` and `pull`.
- `config.go`: The config file, the default include and skip patterns, and the size limit.
- `rules.go`, `classify.go`: The pattern matching, the `.gitpriv` file and the junk markers.
- `scan.go`, `status.go`, `sync.go`: The file walk, the status of each file, and the copy into and out of the store.
- `repo.go`: The store key of a repository, read from its origin URL.
- `*_test.go`: The tests.


## Status

| Check                | Linux | macOS | Windows |
|----------------------|-------|-------|---------|
| `go vet ./...`       | Y     | N     | N       |
| `go test ./...`      | Y     | N     | N       |

N: not run there.


## Build

```sh
go build -o gitpriv .
```

It needs Go 1.24 or newer and `git` on `PATH`. It uses only the standard library.


## Use

Once, with a store on a private host:

```sh
git clone ssh://git@forgejo.example/you/private-store.git ~/private-store
gitpriv init --store ~/private-store
```

In a repository:

```sh
cd ~/src/myapp
gitpriv scan          # what would be synced, and what is skipped and why
gitpriv push -n       # dry run: what push would add or update
gitpriv push          # copy into the store and commit there
git -C ~/private-store push
```

On another machine:

```sh
git -C ~/private-store pull
cd ~/src/myapp
gitpriv status        # in-sync, local-only, store-only, differs or skipped
gitpriv pull -n       # dry run
gitpriv pull          # restore missing files, never overwrites
```

gitpriv commits to the store but never pushes or pulls it. Move the store with plain `git`.

| Command | Does |
|---------|------|
| `gitpriv init --store PATH` | Writes the config with the store path. The store must be a git work tree. |
| `gitpriv scan [REPO...]` | Lists the files that would be synced and the files skipped, with the reason. Works without a config. |
| `gitpriv classify [--json] PATH` | Lists the junk and the private files under PATH. Works without a config. |
| `gitpriv status [REPO...]` | Classifies each private file: `in-sync`, `local-only`, `store-only`, `differs` or `skipped`. |
| `gitpriv push [-n] [--force] [REPO...]` | Copies added or changed files into the store and commits that repository's directory there. |
| `gitpriv pull [-n] [REPO...]` | Restores store files that are missing locally. |

`REPO` defaults to the current directory; any path inside a repository is resolved to its root. `-n` (`--dry-run`) prints what would change and changes nothing. The exit status is non-zero when a scan or walk fails, a push conflicts, or pull refuses a file.


## What gets synced

A file is synced only when all of these hold:

1. Git ignores it in its repository.
2. It matches an include pattern.
3. It matches no skip pattern.
4. It is a regular file. Symbolic links are never followed.
5. It is no larger than `max_file_bytes` (default 5 MiB).

Default include patterns:

```
**/.env*  **/*.pem  **/*.key  **/*.p12  **/*.p8  **/*.jks  **/*.keystore
**/*.private.*  **/secrets/**  **/.secrets/**  **/pb_data/**
**/*.sqlite  **/*.sqlite3  **/*.db
```

Default skip patterns are rebuildable junk, such as `**/.git/**`, `**/node_modules/**`, `**/__pycache__/**`, `**/.venv*/**` and `**/DerivedData/**`. Folders named `out`, `dist`, `build`, `target` or `coverage` are skipped only where git ignores them. A folder with a `CACHEDIR.TAG` file or a `pyvenv.cfg` file is skipped too.

Pattern syntax: `*`, `?` and `[...]` match within one path segment; `**` matches any number of segments. A pattern without `/` matches at any depth; a leading `/` anchors it at the repository root.


## The `.gitpriv` file

A repository can list its own rules in a `.gitpriv` file at its root. Commit it, so every machine judges the repository the same way:

```
# rebuilt by `make fixtures`
skip fixtures/
# my own notes, kept out of git, synced through the store
include NOTES.local.md
```

Each line is `skip PATTERN` or `include PATTERN`. Blank lines and `#` comments are ignored. Any other line is an error, and it names its line number. The file adds to the defaults and never removes one; a skip wins over an include.

`gitpriv classify --json PATH` prints the junk and private entries under a path as one JSON object (schema `gitpriv.classify.v1`), for other tools that copy or back up folders.


## Config

The config is `~/.config/gitpriv/config.json`. Set `GITPRIV_CONFIG` to use another path.

```json
{
  "store": "~/private-store",
  "include": ["/LOCAL_NOTES.md", "**/.claude/settings.local.json"],
  "skip": ["**/fixtures/**"],
  "max_file_bytes": 10485760
}
```

- `store` is required for `status`, `push` and `pull`. `~` is expanded.
- `include` and `skip` add to the defaults.
- `max_file_bytes` is the size limit per file.


## Store layout

```
private-store/
  Owner/name/.env.local            from git@host:Owner/name.git
  Owner/name/apps/mobile/.env.local
  local-scratch/.env               a repository without a remote
```

The key is `<owner>/<name>` from the origin URL, whatever its host, protocol or port. Moving a repository to another host keeps its entries.


## Safety

- Only git-ignored files are read, so tracked files never enter the store.
- `pull` never overwrites a file. A local file that differs from the store copy is reported as `differs`.
- `pull` refuses to restore a file that the target repository does not ignore.
- `push` commits only the repository's own directory, and does not overwrite a newer store copy without `--force`.
- Store files are written with mode `0600`.


## Security

Files are stored in plain text, and every version stays in the store's git history. Keep the store on a private host you control, not on a public service.


## TODO

- Sync deletions: a file removed locally is removed from the store.
- Encryption at rest, for example with age.


## License

MIT, see [LICENSE](LICENSE).
