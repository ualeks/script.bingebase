# Submitting script.bingebase to the official Kodi repository

Prepared 11 Dec 2026. Nothing here has been submitted yet.

## Where things stand

- The official repository (xbmc/repo-scripts, branch `matrix`) serves **1.0.2**. PR xbmc/repo-scripts#2798 was titled "1.0.3" but its `addon.xml` says 1.0.2. mirrors.kodi.tv serves `script.bingebase-1.0.2.zip` for matrix, nexus, omega and piers.
- Never submitted: **1.0.3** and **1.0.4** (tags `v1.0.3`, `v1.0.4` on GitHub), **1.1.0** (commit 98fa0f7, local only, never pushed or released) and **1.1.1** (branch `fixes-1211`). 1.1.1 holds:
  - the sync interval fix, synced play times in UTC, the icon without an alpha channel, the `.pyc` files out of git, a `.gitignore` and the 1.1.0 changelog entry;
  - the offline queue: finished plays are saved in the add-on's data folder (`scrobble_queue.json`) and retried with their original play time (`watchedAt`, UTC), for at most 30 days and 200 plays;
  - the setting "Skip plays from Plex, Jellyfin and Emby add-ons", off by default.
- Only the add-on is submitted. `.gitattributes` marks `SUBMISSION.md`, `.gitignore`, `.gitattributes`, `tools/` and `repository.bingebase/` as `export-ignore`, so `git archive` leaves them out. The repository add-on and its build script are for our own repository at bingebase.com/kodi (see `tools/README.md`). The official repository does not take repository add-ons.
- The repository takes one version per pull request, and users get every change in between at once. So the submission is **1.1.1 only**; its `<news>` and `changelog.txt` already list 1.0.3 to 1.1.1.
- **Owner's decision before submitting:** 1.1.0 (commit 98fa0f7) was never released anywhere, not on GitHub and not in the Kodi repository. Submitting 1.1.1 ships everything in 1.1.0 to every official-repository user at once, including Now Playing, which is on by default ("Show what I'm watching in Bingebase"). Whether that ships, and whether Now Playing stays on by default, is Aleks's call. Note also that the server only uses Kodi's Now Playing events once Kodi is in `NOW_PLAYING_SOURCES`.
- **Server change before 1.1.1 reaches users:** the server records a Kodi scrobble at the time it arrives (`Kodi::ScrobbleService` uses `Time.current`) and ignores the new `watchedAt` field. So a play sent late from the queue lands on its delivery time. Make the server read `watchedAt` first (see "Server side" below). The add-on works with the old server either way, because the extra field is ignored.
- **Reviewers may ask** about two things. The skip setting reads PlexKodiConnect's, Jellyfin's or Emby's own database read-only (`special://database/plex.db`, `jellyfin.db`, `emby_*.db`, `emby.db`), only when the setting is on and that add-on is enabled. And the add-on writes one file in its own `addon_data` folder.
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

Result on 11 Dec 2026 for 1.1.1 with the offline queue and the skip setting, run on `git archive` of `fixes-1211` (kodi-addon-checker 0.0.37):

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
cd /tmp/kac-run && /tmp/kac/bin/kodi-addon-checker --branch=matrix --PR script.bingebase
```

The export must hold only `addon.xml`, `changelog.txt`, `icon.png`, `LICENSE.txt`, `README.md`, `service.py`, `default.py` and `resources/`. If anything else shows up, `.gitattributes` is missing a line.

## Developer option: another server

The add-on talks to `https://bingebase.com` (`DEFAULT_BASE_URL` in `resources/lib/utils.py`). To test against a local server, start Kodi with `BINGEBASE_BASE_URL` in its environment, for example `BINGEBASE_BASE_URL=http://127.0.0.1:3005 /Applications/Kodi.app/Contents/MacOS/Kodi`. It is read only when set, and only an `http://` or `https://` address is taken. The service then logs `Using the server <url> (BINGEBASE_BASE_URL)` at start. Pairing, scrobbles, Now Playing, the queue and the sync all use it. No setting shows it, so users never meet it.

## Test on a real Kodi first

Run these on Kodi 19 (Python 3.8) and on Kodi 21, with the add-on installed from `script.bingebase-1.1.1.zip` (`python3 tools/build_repo.py <folder>`) and a debug log on. Each step names what to look for in `kodi.log` (lines start with `[script.bingebase]`) and in `addon_data/script.bingebase/scrobble_queue.json`.

1. **Normal play:** play a library movie to the end. Expect "Scrobbled: <title>" (notification and log), an empty queue file, and the play in Bingebase at the time it ended.
2. **Offline:** disconnect the network (or point bingebase.com at 127.0.0.1 in the hosts file), then play an episode to the end. Expect the "Saved, will send when Bingebase is reachable" notification and one entry with `watchedAt` in the file. Reconnect. At the next retry (2, 5, 10, 15, 30, then 60 minutes after each failure), or at once when another call to Bingebase succeeds (a Now Playing event, a sync), expect "Scrobbled: <title> (sent late, attempt N)" in the log and an empty file.
3. **Restart while offline:** as step 2, then quit Kodi before reconnecting. Reconnect, start Kodi, and expect the play sent at service start.
4. **Power cut:** finish a play offline and kill Kodi at once (`kill -9`, or pull the plug on a Pi). After restart, expect the file to be valid JSON with the play still in it.
5. **401:** disconnect Kodi on bingebase.com so the old webhook answers 401, then finish a play. Expect the warning "Bingebase connection expired...", the play kept, and no further tries in the log. Authorize again in the add-on settings. Expect the play sent and the queue empty.
6. **Now Playing not queued:** start a play offline, pause, resume, seek, stop below the threshold. Expect "Playback event failed" lines and nothing in the queue file.
7. **Skip off (default):** with PlexKodiConnect, Jellyfin for Kodi or Emby for Kodi installed, play one of its items to the end. Expect it scrobbled as before.
8. **Skip on:** turn on "Skip plays from Plex, Jellyfin and Emby add-ons" and repeat step 7 in add-on mode, then in native/direct paths mode, then from JellyCon or EmbyCon if available. Expect one log line `Skipping movie "<title>": it plays from <add-on> (<reason>)` and nothing sent. Then play a local file that the media-server add-on does not know. Expect it scrobbled.
9. **Settings dialog:** the new separator and switch show under Scrobbling, the switch greys out when scrobbling is off, and Kodi 21 converts the settings without errors in the log.
10. **Upgrade from 1.0.2:** install 1.0.2 from the official repository, then this zip over it. Expect settings kept and no errors at start.

## The pull request

Use the fork clone at `~/Work/repo-scripts` (remotes `origin` = ualeks/repo-scripts, `upstream` = xbmc/repo-scripts). Its working tree has unrelated changes in `script.cu.lrclyrics` and a local `script.bingebase/.claude` folder: leave both out.

```
cd ~/Work/repo-scripts
git fetch upstream
git switch -c script.bingebase-1.1.1 upstream/matrix
git rm -r -q script.bingebase
mkdir script.bingebase
git -C ~/Work/script.bingebase archive v1.1.1 | tar -x -C script.bingebase
git add script.bingebase
git commit -m "[script.bingebase] 1.1.1"
/tmp/kac/bin/kodi-addon-checker --branch=matrix --PR script.bingebase
git push origin script.bingebase-1.1.1
```

Open the pull request against **xbmc/repo-scripts `matrix`**, title `[script.bingebase] 1.1.1` (the repository has no PR template). In the description give:

- Add-on ID script.bingebase, version 1.1.1, branch matrix, source https://github.com/ualeks/script.bingebase, license GPL-2.0-or-later.
- What changed since 1.0.2: the `<news>` of 1.0.3 to 1.1.1 (incremental sync, retries and longer timeouts, the `lastplayed` timezone fix, Now Playing events, saved positions on an early stop, the sync interval fix, plays saved while offline and sent later, the opt-in skip for Plex, Jellyfin and Emby add-ons).
- Which Kodi versions it was tested on.

If a reviewer asks for changes: fix them on `main` here, bump nothing unless asked, re-export, and force-push the one commit (`git commit --amend`, `git push -f origin script.bingebase-1.1.1`). The first submission took about 7 weeks (30 Jan to 21 Mar 2026).

## Server side

`app/services/kodi/scrobble_service.rb` (Bingebase) should record a scrobble at `watchedAt` when it is given:

- Parse it with `Kodi::PlayTimes.parse(payload["watchedAt"], Kodi::PlayTimes.zone_for(@user))`. It carries a `Z`, so it is read as UTC, and the parser caps it at now.
- Use it only when it is no older than 31 days (the add-on keeps plays 30 days). Otherwise use `Time.current`.
- Pass it as `watched_at:` to `mark_movie_watched` and `mark_episode_watched`.
- Check `recently_scrobbled?` around that time, `(watched_at - 2.hours)..(watched_at + 2.hours)`, not around now. A retry of the same play then finds the first one.

The controller needs no change: it already passes the payload through to `KodiScrobbleJob` untouched.

A retry after an unknown outcome is already safe today. `recently_scrobbled?` skips the same title within 2 hours of now, whatever the source. `find_or_create_watch_on_date` then returns an existing watch of that title from the same day or within 7 days (`IMPORT_REWATCH_MIN_GAP`) instead of adding one. The repeat still counts once more in `KodiConnection#scrobble_count`.

## After the merge

- Check https://mirrors.kodi.tv/addons/matrix/script.bingebase/ serves `script.bingebase-1.1.1.zip`.
- Then Kodi can go on in `NOW_PLAYING_SOURCES` on the server (Now Playing needs 1.1.0 or newer), and the bingebase.com Kodi page can switch its install steps to the official repository first, with the GitHub zip as the fallback (its view keeps zip-first until then).
