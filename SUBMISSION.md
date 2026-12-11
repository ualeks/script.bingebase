# Submitting script.bingebase to the official Kodi repository

Prepared 11 Dec 2026. Nothing here has been submitted yet.

## Where things stand

- The official repository (xbmc/repo-scripts, branch `matrix`) serves **1.0.2**. PR xbmc/repo-scripts#2798 was titled "1.0.3" but its `addon.xml` says 1.0.2. mirrors.kodi.tv serves `script.bingebase-1.0.2.zip` for matrix, nexus, omega and piers.
- Never submitted: **1.0.3** and **1.0.4** (tags `v1.0.3`, `v1.0.4` on GitHub), **1.1.0** (commit 98fa0f7, local only, never pushed or released) and **1.1.1** (branch `fixes-1211`: the sync interval fix, the icon without an alpha channel, the `.pyc` files out of git and a `.gitignore`, the 1.1.0 changelog entry). `SUBMISSION.md` and `.gitignore` stay in this repository only: the steps below remove them from the submitted folder (the checker warns about `.gitignore`).
- The repository takes one version per pull request, and users get every change in between at once. So the submission is **1.1.1 only**; its `<news>` and `changelog.txt` already list 1.0.3 to 1.1.1.
- **Owner's decision before submitting:** 1.1.0 (commit 98fa0f7) was never released anywhere, not on GitHub and not in the Kodi repository. Submitting 1.1.1 ships everything in 1.1.0 to every official-repository user at once, including Now Playing, which is on by default ("Show what I'm watching in Bingebase"). Whether that ships, and whether Now Playing stays on by default, is Aleks's call. Note also that the server only uses Kodi's Now Playing events once Kodi is in `NOW_PLAYING_SOURCES`.
- `matrix` is the branch for the oldest Kodi the add-on supports (`xbmc.python` 3.0.0 = Kodi 19). Kodi 20 to 22 pick it up from there.

## Before the pull request

1. Merge `fixes-1211` into `main` and push `main` (it also carries the unpushed 1.1.0 commit).
2. Tag `v1.1.1` and publish a GitHub release with `script.bingebase-1.1.1.zip`, made the same way as below (the zip holds the `script.bingebase/` folder).
3. Set the release date in `changelog.txt` ("v1.1.1 (unreleased)") before tagging.

## The checks the Kodi repository runs

The repository's GitHub Action (`.github/workflows/addon-checker.yml` in xbmc/repo-scripts) runs:

```
kodi-addon-checker --branch=matrix --PR script.bingebase
```

Reviewers then read the code (and an automated review comments on the PR). Rules that bit before or could bite: no pre-compiled files (`.pyc`), no files outside the whitelist (`.gitignore`, `.github`, `.claude`, `.DS_Store` all fail or warn), the icon must be solid (no alpha channel), 512x512 (256 to 512 allowed), `<news>` at most 1500 characters (the schema check fails above that; 1.1.1 keeps 1.0.3 onwards there, `changelog.txt` has all), the version must be higher than the one in the branch, and a single squashed commit titled `[script.bingebase] x.y.z`.

Result on 11 Dec 2026, run from a copy of the tracked files of `fixes-1211` (kodi-addon-checker 0.0.37):

```
INFO: script.bingebase addon also exists in matrix branch but with update compatible version: 1.0.2
INFO: You might want to add a fanart
INFO: We found no problems and no warnings, please enjoy your day.
```

Fixed for this result: the icon had an alpha channel (error "icon should be solid"), six `__pycache__/*.pyc` files were tracked (warnings).

To run it yourself:

```
python3 -m venv /tmp/kac && /tmp/kac/bin/pip install kodi-addon-checker
mkdir -p /tmp/kac-run/script.bingebase
cd /path/to/script.bingebase
git archive v1.1.1 | tar -x -C /tmp/kac-run/script.bingebase
rm /tmp/kac-run/script.bingebase/SUBMISSION.md /tmp/kac-run/script.bingebase/.gitignore
cd /tmp/kac-run && /tmp/kac/bin/kodi-addon-checker --branch=matrix --PR script.bingebase
```

## The pull request

Use the fork clone at `~/Work/repo-scripts` (remotes `origin` = ualeks/repo-scripts, `upstream` = xbmc/repo-scripts). Its working tree has unrelated changes in `script.cu.lrclyrics` and a local `script.bingebase/.claude` folder: leave both out.

```
cd ~/Work/repo-scripts
git fetch upstream
git switch -c script.bingebase-1.1.1 upstream/matrix
git rm -r -q script.bingebase
mkdir script.bingebase
git -C ~/Work/script.bingebase archive v1.1.1 | tar -x -C script.bingebase
rm script.bingebase/SUBMISSION.md script.bingebase/.gitignore
git add script.bingebase
git commit -m "[script.bingebase] 1.1.1"
/tmp/kac/bin/kodi-addon-checker --branch=matrix --PR script.bingebase
git push origin script.bingebase-1.1.1
```

Open the pull request against **xbmc/repo-scripts `matrix`**, title `[script.bingebase] 1.1.1` (the repository has no PR template). In the description give:

- Add-on ID script.bingebase, version 1.1.1, branch matrix, source https://github.com/ualeks/script.bingebase, license GPL-2.0-or-later.
- What changed since 1.0.2: the `<news>` of 1.0.3 to 1.1.1 (incremental sync, retries and longer timeouts, the `lastplayed` timezone fix, Now Playing events, saved positions on an early stop, the sync interval fix).
- Which Kodi versions it was tested on.

If a reviewer asks for changes: fix them on `main` here, bump nothing unless asked, re-export, and force-push the one commit (`git commit --amend`, `git push -f origin script.bingebase-1.1.1`). The first submission took about 7 weeks (30 Jan to 21 Mar 2026).

## After the merge

- Check https://mirrors.kodi.tv/addons/matrix/script.bingebase/ serves `script.bingebase-1.1.1.zip`.
- Then Kodi can go on in `NOW_PLAYING_SOURCES` on the server (Now Playing needs 1.1.0 or newer), and the bingebase.com Kodi page can switch its install steps to the official repository first, with the GitHub zip as the fallback (its view keeps zip-first until then).
