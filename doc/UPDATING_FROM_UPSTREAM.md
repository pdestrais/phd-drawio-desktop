# Updating this fork to a new official draw.io release

## Setup

| Repo | Local path | `origin` | `upstream` |
|------|-----------|----------|------------|
| Desktop app (Electron shell) | `phd-drawio-desktop/` | `pdestrais/phd-drawio-desktop` (branch `dev`) | `jgraph/drawio-desktop` |
| Editor (git submodule) | `phd-drawio-desktop/drawio/` | `pdestrais/drawio` (branch `my-shapes`) | `jgraph/drawio` |

My customisations:

- **Editor (`drawio/`, branch `my-shapes`)**: one commit adding
  `src/main/webapp/plugins/mxMyContainerShape.js` and two lines at the end of
  `src/main/webapp/js/PostConfig.js`.
- **Desktop**: the `[PHD build]` window-title suffix in `src/main/electron.js`,
  and `.gitmodules` pointing the submodule to my `drawio` fork.

Official desktop releases are a single commit each on `jgraph/drawio-desktop` `dev`.
That commit moves the `drawio` submodule pointer to the editor commit of the release.
The goal is to merge it and replay my editor commit on top of that official editor commit.

## Procedure

Run everything from the desktop repo root unless stated otherwise.

### 1. Prepare

```bash
git status                                   # must be clean (ignore .bob/)
git checkout -- package.json src/main/disableUpdate.js   # files rewritten by `npm run sync`
git -C drawio status                         # must be clean
```

Commit or stash anything pending first.

### 2. Merge the official desktop release

```bash
git fetch upstream
git merge upstream/dev
```

Expected result: a conflict on `drawio` (my pointer vs. the official one). Other
conflicts are possible (see "Conflicts" below).

### 3. Rebase my editor commit onto the official editor commit

```bash
SHA=$(git ls-tree upstream/dev drawio | awk '{print $3}')   # official editor commit
echo $SHA

cd drawio
git fetch upstream --tags
git checkout my-shapes
git rebase $SHA
git push --force-with-lease origin my-shapes
cd ..
```

If the rebase stops with a conflict (most likely in `PostConfig.js`), fix the file, then
`git add <file> && git rebase --continue`.

### 4. Finish the merge

```bash
git add drawio
git commit --no-edit
git submodule status                         # the drawio line should show the rebased commit
git push origin dev
```

### 5. Test and rebuild

```bash
# quit any running official draw.io first (only one instance per user is allowed)
npm install
npm run sync -- disableUpdate
npm start                                    # check the custom shape + "[PHD build]" title
```

To build Linux packages, see section 4 of `BUILDING_FOR_PERSONAL_USE.md`.
For a GitHub Actions build, run the "Personal Unsigned Build" workflow on the `dev`
branch of the fork.

`npm run sync` rewrites `package.json` and `src/main/disableUpdate.js`. Discard
those changes (step 1) before the next update; do not commit them.

## Conflicts

- **`package-lock.json` / `package.json`**: take the official version
  (`git checkout --theirs <file>`), then run `npm install` and commit.
- **`src/main/electron.js`**: keep both the official change and my
  `page-title-updated` block (right after `windowsRegistry.push(mainWindow)`).
- **`.gitmodules`**: keep my fork URL (`pdestrais/drawio`) and `branch = my-shapes`.

## Abort / recover

```bash
git merge --abort                            # cancel the desktop merge
cd drawio && git rebase --abort              # cancel the editor rebase
```

My editor commit is always safe on `origin/my-shapes`
(https://github.com/pdestrais/drawio/tree/my-shapes), even if the rebase went wrong.
The old pointer can be restored with `git reflog`.

## Notes

- Updating is always: merge, rebase, rebuild, reinstall (auto-update is disabled on purpose).
- The version of the build comes from `drawio/VERSION`; it can lag slightly behind the
  official desktop release.
- Official guide: https://github.com/jgraph/drawio-desktop/blob/dev/doc/BUILDING_FOR_PERSONAL_USE.md
  (section 6 "Keeping your fork up to date", section 7 "Changing the editor").
