<p align="center"><img src="assets/banner.svg" alt="Shell: The Friday Deploy Script" width="100%"></p>

| | |
|-|-|
| **Time** | 75-90 min |
| **Cost** | free |
| **You need** | Bash and Python 3 in your Ubuntu environment |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** deploying the app by hand from a 14-step wiki page went wrong. You complete one script, `deploy.sh`, that deploys a version safely, checks the app is healthy, and puts the old version back by itself if the new one is broken.

| You start with | You finish with |
|----------------|-----------------|
| a few app versions waiting in `incoming/` and a manual process that failed | a `deploy.sh` that switches versions in one step, rolls back on failure, keeps the last three releases, and a green `verify.sh` |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=71e4b4a7" width="300" alt="A new release going live, failing a check and rolling back"></p>

Last Friday at 17:40, someone skipped step 9 of the wiki deploy page ("restart the app"), and the site served the old version all weekend. Your lead's requirement fits in three lines: *"One command, no thinking. It must never break the live site. It must notice a bad release and put things back by itself."*

> [!IMPORTANT]
> **Your mission**
> - Complete `deploy.sh`: one command that deploys a version
> - Make the switch **atomic**, so nobody ever sees a half-copied release
> - Check health after the switch and **roll back automatically** if the new version is sick
> - Keep the last three releases, log everything, and be safe to run twice

**Time:** 75-90 min | **Cost:** free | **You need:** Bash, Python 3 and `curl` in your Ubuntu environment

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

Fork this repository, clone your fork, and run:

```bash
./setup.sh
```

Run it **without** `sudo`.

It prepares `~/deploy-lab` with:

- `incoming/` : six built releases `v1.0.0` ... `v1.5.0`. **One of them is broken.**
- `releases/` : where deployed releases will live (empty)
- `app-ctl.sh` : starts, stops and restarts the app that runs from the symlink `~/deploy-lab/current`

Your script, `deploy.sh`, is already in this repository with the plumbing done; you complete it in Part 2.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: understand the pieces by hand

<p align="center"><img src="assets/gifs/recon.gif?v=68d2049e" width="640" alt="Terminal recording: deploying v1.2.0 by hand and getting HTTP 500 from the health check"></p>

Do one deploy completely by hand before you automate it:

```bash
cd ~/deploy-lab
cp -r incoming/v1.0.0 releases/v1.0.0
ln -s ~/deploy-lab/releases/v1.0.0 current
./app-ctl.sh restart
curl http://127.0.0.1:8090/healthz
```

**You should see** something like `{"status":"ok","version":"1.0.0"}`: the app saying "I am fine, and I am version 1.0.0".

1. Where does the `version` in that answer come from? (Look inside `releases/v1.0.0` with `ls` and `cat`.)
2. Now repeat with `v1.2.0` instead: `cp -r incoming/v1.2.0 releases/`, point `current` at it, restart, and call `/healthz` again. What do you get? (`curl -i` shows the status code.) What did you just do to your "production"?
3. Point `current` back at `v1.0.0`. How many commands did you need to recover, and how fast could you do it at 17:40 on a Friday?

<details>
<summary>Show what happens</summary>

1. The version comes from a file inside the release folder, which the app reads when it starts: that is why it must be restarted after the switch.
2. `v1.2.0` is the broken release. `curl -i` shows `HTTP/1.0 500 Internal Server Error` and a body with `"status":"error"`: you just put a sick version into "production" by hand, and nothing noticed.
3. Recovering needs `ln -sfn ...`, then `./app-ctl.sh restart`, then a `curl` to check: three commands, and you must remember them under stress. That is exactly what the script will do for you.

</details>

> [!NOTE]
> **Predict** If a deploy takes five seconds to copy files and someone requests the site in the middle, what do they see when you copy straight into the live directory? What do they see if you build the new release **next to** it and then change one symlink?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Build deploy.sh

`deploy.sh` is already in the repository, with the plumbing done. Open it with `nano deploy.sh` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes) and read it from top to bottom before you change anything. It already has:

- `set -euo pipefail`, the settings, and a `log` helper that prints each step with the time, to the screen and to `deploy.log`
- the usage message, a `trap` that removes temporary files when the script ends, and **block 1**, written as an example: refuse a version that is not in `incoming/`
- two helpers you will call: `healthy` (asks the app for up to 10 seconds) and `switch_to VERSION` (moves the `current` link in one step and restarts the app)

This is what the finished script must do:

| Situation | Behaviour |
|-----------|-----------|
| No argument | Print a usage message, exit code **2** (done for you) |
| Version not in `incoming/` | Print an error, exit code **2**, change **nothing** (block 1, done for you) |
| New healthy version | Exit code **0**, `current` points at it, the app is running it |
| New version fails its health check | **Roll back** to the previous version, restart, exit code **1** |
| Same version as the current one | Do nothing harmful, exit code **0** |
| After a successful deploy | Keep only the **3 newest** releases, never delete `current` |

Your job is **blocks 2 to 6**. Each one is described in the file, with the commands to use. Do them **one at a time**, and run the script after each block:

```bash
./deploy.sh v1.0.0; echo "exit code: $?"
ls -l ~/deploy-lab/ ~/deploy-lab/releases/
```

| Block | What it does | You know it works when |
|-------|--------------|------------------------|
| 2 | remembers which version is live | the first log line says `(previous: none)`, the second deploy says `(previous: v1.0.0)` |
| 3 | copies the version under a temporary name, then renames it | `releases/v1.0.0` appears, and no `.tmp-` folder stays behind |
| 4 | switches `current` and restarts the app | `curl -s http://127.0.0.1:8090/healthz` shows the new version |
| 5 | rolls back if the new version is sick | `./deploy.sh v1.2.0` (the broken one) exits 1 and the site still shows the previous version |
| 6 | deletes old releases, keeps 3 | after five deploys, `ls ~/deploy-lab/releases` shows 3 folders |

<details>
<summary>Stuck on a block? Show the key commands</summary>

Only open the block you are stuck on. These are the core lines; the file's comments tell you where they go.

**Block 2.** Ask where `current` points, keep only the last part, and log it:

```bash
if [ -L "$DEPLOY_HOME/current" ]; then
  previous=$(basename "$(readlink "$DEPLOY_HOME/current")")
fi
log "deploy $VERSION (previous: ${previous:-none})"
```

For "same version again", add: `if [ "$previous" = "$VERSION" ] && healthy; then log "$VERSION is already live"; exit 0; fi`.

**Block 3.** Copy under the temporary name, then rename:

```bash
if [ ! -d "$DEST" ]; then
  log "copying $VERSION"
  cp -r "$SRC" "$TMP"
  mv "$TMP" "$DEST"
fi
```

**Block 4.** `log "switching current -> $VERSION"` and then `switch_to "$VERSION"`.

**Block 5.** `if healthy; then ... else ... fi`: in the `else`, log the failure with the word "rolling back", run `switch_to "$previous"` when `previous` is not empty (`[ -n "$previous" ]`), and `exit 1`.

**Block 6.** Take everything after the newest three, and skip the live one:

```bash
current=$(basename "$(readlink "$DEPLOY_HOME/current")")
ls -1t "$DEPLOY_HOME/releases" | tail -n +$((KEEP + 1)) | while read -r old; do
  [ "$old" = "$current" ] && continue
  log "pruning old release $old"
  rm -rf "$DEPLOY_HOME/releases/$old"
done
log "deploy of $VERSION finished"
```

</details>

> [!TIP]
> **Checkpoint** `./deploy.sh v1.0.0` then `./deploy.sh v1.1.0` leaves `current -> releases/v1.1.0`, `curl -s http://127.0.0.1:8090/healthz` reports `1.1.0`, and `cat ~/deploy-lab/deploy.log` tells the whole story.

> [!NOTE]
> **Think** Why copy to a temporary name and then rename, instead of copying straight into `releases/`? And why does `switch_to` build the new link under another name first?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Break it on purpose

1. **The bad release.** Run `./deploy.sh v1.2.0`. Watch the terminal. Your script should detect the failure, say so clearly, restore `v1.1.0` (the version you deployed in the Checkpoint), and exit with 1. Check with `curl` that the site is still up and serving `1.1.0`.

> [!WARNING]
> **Break it** Temporarily comment out your rollback and run the broken deploy again. Count how many seconds the site was serving errors. That is the downtime your rollback code prevents. Put it back.

2. **The impatient engineer.** Hit `Ctrl-C` in the middle of a deploy (add a `sleep 5` after the copy to have time). What does your `trap` clean up? Is there a half-copied directory left in `releases/`?
3. **The typo.** `./deploy.sh v9.9.9` and `./deploy.sh` with no argument. Check the exit codes with `echo $?`.
4. **Deploy the same version twice.** What happens to the running app? Is that the behaviour you want?

> [!NOTE]
> **Think** What if two engineers run the script at the same moment? Which step could they both be in at once? How would a lock (for example `flock`) fix that?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=5038e382" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 21 of 21"></p>

```bash
./verify.sh
```

It runs your script against all six releases in a private temporary directory (your own `~/deploy-lab` is not touched), including the broken one.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=6b9dec02" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 3 of 3"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It stops the app and deletes `~/deploy-lab`.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `deploy.sh`: your deployment script, committed to the repo

**Questions to answer**

1. Walk through your script step by step. Which part guarantees the site never serves a half-copied release, and why does swapping a symlink do that?
2. Paste what your script printed when it deployed the broken version v1.2.0. How did it detect the problem and what exactly did it do to recover?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
