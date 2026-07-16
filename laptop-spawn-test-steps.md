# Minimal Test: Terminal Command → Object Spawns in Figmin XR

Step-by-step instructions for the smallest possible end-to-end test of the
laptop-to-headset spawning plan (see `spawning_objects_from_laptop.txt` for
the research behind these decisions).

**Goal**: type one command in the laptop terminal → a 3D duck appears in the
headset scene a second or two later.

**Constraint**: the laptop and headset never talk to each other directly.
Both only talk to Firebase over normal HTTPS. This is what makes it work on
eduroam, which blocks device-to-device connections on the same network.

## How the pieces fit together

```
 LAPTOP                      FIREBASE (cloud)                 HEADSET
┌────────────┐   HTTPS PUT  ┌──────────────────┐  HTTPS GET ┌──────────────────┐
│ ./spawn.sh ├─────────────►│ Realtime Database│◄──────────┤ Spatial app polls│
│ (curl)     │              │  /spawn-x7k2f    │  every 1.5s│ then spawns GLB  │
└────────────┘              │  {url, ts}       │            └──────────────────┘
                            ├──────────────────┤                    ▲
                            │ Hosting          │  serves the app    │
                            │ <id>.web.app     ├────────────────────┘
                            └──────────────────┘  (loaded once, in Figmin's browser)
```

Three parts, all tiny:

1. **The relay** — one JSON path in a Firebase Realtime Database. The laptop
   writes `{url, ts}` to it; the headset reads it. Firebase's REST mode means
   every database path is just a URL you can `curl` — no SDK, no server code.
2. **The terminal command** — a 5-line shell script that does an HTTPS PUT of
   a model URL plus a timestamp to that path.
3. **The spatial app** — one HTML page, hosted on Firebase Hosting, that the
   headset loads in Figmin's browser and deploys into the scene. It polls the
   database path every 1.5 seconds and calls `figmin.createObject(MODEL3D)`
   whenever the timestamp changes.

## Roadmap — what each step does

**Every step ends with a ✓ Check** — a concrete thing you can run or look at
to confirm that step worked before moving to the next. If a check fails,
stop and fix it there; every later step assumes the earlier checks passed,
which is what makes failures easy to localize.

| Step | Task | Where | Time |
|------|------|-------|------|
| 1 | Create the Firebase project and its Realtime Database | Browser (Firebase console) | ~10 min |
| 2 | Note your database URL — and prove it's reachable with curl | Browser + laptop terminal | 2 min |
| 3 | Install the Firebase CLI and log in | Laptop terminal | ~5 min |
| 4 | Create the five project files, then lint/validate them | Laptop editor + terminal | ~15 min |
| 5 | Deploy rules + hosted page, verify both took effect | Laptop terminal | 3 min |
| 6 | Dry-run the full pipeline on the laptop alone (no headset) | Laptop terminal + browser | 5 min |
| 7 | Load and deploy the spatial app in the headset | Headset | 5 min |
| 8 | The actual test: terminal command → duck appears | Laptop + headset | 1 min |

Steps 1–3 are one-time setup you'll never repeat. Step 6 is a complete
dry-run of everything except Figmin itself — by the time you put the headset
on in step 7, the only untested thing left is Figmin.

---

## Step 1 — Create the Firebase project and Realtime Database

**What you're doing**: making a free Firebase project. The project gives you
two things at once: a Realtime Database (the relay channel) and a Hosting
site (which will serve the spatial app page to the headset). Both are needed;
one project provides both.

**Why Firebase**: per the plan doc — it's always-on (no free-tier
cold-starts), it's plain HTTPS/JSON so both `curl` and the Figmin browser can
use it without any SDK, and it stores *state* rather than streaming messages,
so a sleeping headset simply catches up on its next poll instead of missing
anything.

1. Go to https://console.firebase.google.com and sign in with a Google
   account (finneganlbuck@gmail.com is fine — this is all free tier).
2. Click **Add project** (may be labelled **Create a project**).
   - Name it e.g. `figmin-spawn`. Firebase turns this into a globally unique
     **project ID**, usually by appending a random suffix (e.g.
     `figmin-spawn-4f8a2`). **Write down the exact project ID** — you'll
     substitute it into files in step 4. [project ID: figmin-spawn] (no extra suffix was added)
   - When asked about **Google Analytics**, turn it **off**. It's not needed
     and only adds setup questions.
   - Click through until the project is created (takes ~30 seconds).
3. Create the database: in the left sidebar choose **Build → Realtime
   Database**, then click **Create Database**.
   - **Location**: pick `europe-west1` (Belgium) — closest to eduroam
     territory, so slightly lower latency. `us-central1` works too. Remember
     which one you picked; it determines your database URL format in step 2. 
     [location: europe-west1]
   - **Security rules**: choose **Start in locked mode**. Locked means nobody
     can read or write anything yet — correct for now; step 4 adds a rules
     file that opens exactly one path, and step 5 deploys it.

**✓ Check**: the Realtime Database page in the console shows an empty
database (`null`) with a URL at the top, and under the **Rules** tab both
`.read` and `.write` are `false` (locked). The project appears on
https://console.firebase.google.com's project list.

## Step 2 — Note your database URL and prove it's reachable

**What you're doing**: writing down the one URL that the laptop script and
the headset app will both talk to — then immediately curl-ing it, because the
format *differs by region* and a typo here would surface as a confusing
failure three steps later.

- If you picked `us-central1`:
  `https://<PROJECT_ID>-default-rtdb.firebaseio.com`
- If you picked `europe-west1`:
  `https://<PROJECT_ID>-default-rtdb.europe-west1.firebasedatabase.app`
  
The actual `<DATABASE_URL>` is:
[https://figmin-spawn-default-rtdb.europe-west1.firebasedatabase.app]

Don't reconstruct it from memory — **copy it verbatim from the top of the
Realtime Database page** in the console. This document calls it
`<DATABASE_URL>` from here on.

**The channel path**: within that database we use a single obscurely-named
path as the relay channel: `/spawn-bluedog`. Rename the suffix to your own
random string (this is the "security by obscure path" tradeoff accepted in
the plan doc: rules will make this path world read/writable, so the obscure
name is the only thing preventing a stranger from spawning ducks in your
room — an acceptable worst case for a personal test). Whatever you choose,
it must match in **three places**: `database.rules.json`, `spawn.sh`, and
`public/index.html`.

Firebase's REST convention: appending `.json` to any database path makes it a
REST endpoint. So the full relay endpoint is:

    <DATABASE_URL>/spawn-bluedog.json

**✓ Check** — curl the endpoint right now, *before* any rules are deployed:

```bash
curl -s "<DATABASE_URL>/spawn-bluedog.json"

curl -s "https://figmin-spawn-default-rtdb.europe-west1.firebasedatabase.app/spawn-bluedog.json"
```

Expected output:

```json
{"error":"Permission denied"}
```

That "error" is a **pass**: it proves the URL is correct, the database
exists, and it's reachable from your machine — the denial is just the locked
rules doing their job (step 5 opens this path). A *wrong* URL fails
differently: `Could not resolve host` means a typo in the domain, and a
`404` page means the project ID or region part is wrong.

## Step 3 — Install the Firebase CLI and log in

**What you're doing**: installing the one tool needed to deploy. The database
and hosting site were created in the browser, but *deploying files to
Hosting* (and deploying database rules) can only be done with the `firebase`
command-line tool. This is a one-time setup.

```bash
npm install -g firebase-tools
```

If the global install hits a permissions error, install it into the project
instead and prefix later commands with `npx`:

```bash
npm install -D firebase-tools   # then use: npx firebase <command>
```

Then authenticate the CLI with the same Google account from step 1:

```bash
firebase login
```

This opens a browser window for Google sign-in and stores a token locally.
(If running inside a Claude Code session, type it as `! firebase login` so
the interactive browser flow runs in your own terminal.)

**✓ Check** — two commands:

```bash
firebase --version        # prints a version number → CLI installed
firebase projects:list    # prints a table → login worked
```

The table from the second command must include your **project ID** from
step 1. If it errors with "not logged in", rerun `firebase login`; if the
project is missing from the list, you logged in with a different Google
account than the one that created the project.

## Step 4 — Create the project files

**What you're doing**: writing the five files that make up the entire
project. Two are Firebase configuration (`.firebaserc`, `firebase.json`), one
is the security rules (`database.rules.json`), one is the terminal command
(`spawn.sh`), and one is the spatial app itself (`public/index.html`).

Create this folder layout inside `Figmin-Experiments`:

```
laptop-spawn/
├── .firebaserc            # tells the CLI which Firebase project this folder belongs to
├── firebase.json          # tells the CLI what to deploy (rules + the public/ folder)
├── database.rules.json    # who may read/write which database paths
├── spawn.sh               # the laptop terminal command
└── public/
    └── index.html         # the spatial app — everything the headset runs
```

In the file contents below, replace two placeholders everywhere they appear:
- `<PROJECT_ID>` — from step 1
- `<DATABASE_URL>` — from step 2

### 4a. `.firebaserc`

Links this folder to your Firebase project so `firebase deploy` knows where
to deploy without asking:

```json
{
  "projects": { "default": "<PROJECT_ID>" }
}
```

### 4b. `firebase.json`

Declares what a deploy consists of: push `database.rules.json` as the
database rules, and publish the `public/` folder as the Hosting site:

```json
{
  "database": { "rules": "database.rules.json" },
  "hosting": {
    "public": "public",
    "ignore": ["firebase.json", "**/.*"]
  }
}
```

### 4c. `database.rules.json`

The security rules. The two top-level `false` lines keep the entire database
locked (as it is now); the `spawn-x7k2f` block then opens read and write on
that single path only. This is the pragmatic tradeoff from the plan doc:
anyone who somehow learns the path could write to it, and the worst they can
achieve is making a model appear in your scene.

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "spawn-bluedog": {
      ".read": true,
      ".write": true
    }
  }
}
```

(If you renamed the path in step 2, rename it here too.)

### 4d. `spawn.sh` — the terminal command

The laptop side, complete. It PUTs a JSON object `{url, ts}` to the relay
path. `PUT` (rather than POST) *replaces* the value at the path, so the
database always holds exactly one "current selection" — state, not a queue.

The `ts` (millisecond timestamp) is the trick that makes repeat spawns work:
the headset spawns whenever `ts` *changes*, so running the script twice with
the same model gives you two ducks instead of being deduplicated.

The script also prints what Firebase stored — a PUT to the REST API echoes
back the value it saved, so every run of `spawn.sh` is its own little check.

```bash
#!/usr/bin/env bash
# Usage: ./spawn.sh [glb-url]
# With no argument, spawns the Khronos sample duck (a small, reliable test model).
set -e

DB="<DATABASE_URL>"        # no trailing slash
PATH_KEY="spawn-x7k2f"     # must match database.rules.json and index.html
URL="${1:-https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/d7a3cc8e51d7c573771ae77a57f16b0662a905c6/2.0/Duck/glTF-Binary/Duck.glb}"
TS=$(date +%s%3N)          # milliseconds since epoch — the "spawn again" nonce

echo "Sending ts=$TS"
RESPONSE=$(curl -sS -X PUT "$DB/$PATH_KEY.json" \
  -H 'Content-Type: application/json' \
  -d "{\"url\":\"$URL\",\"ts\":$TS}")
echo "Firebase stored: $RESPONSE"
```

Make it executable:

```bash
chmod +x spawn.sh
```

Why the duck as default: the test model must be a **direct URL to a `.glb`
file** (Figmin loads GLB only — not GLTF, and not a Sketchfab page link), on
an HTTPS host that allows cross-origin downloads. The Khronos glTF sample
models on `raw.githubusercontent.com` satisfy all of that, and the duck is
~100 KB so download time won't blur the latency measurement.

### 4e. `public/index.html` — the spatial app

The headset side, complete. What it does, in order:

1. Waits for the `FigminReady` event (fires when the Figmin API is available).
2. Calls `figmin.requireSpatialApp()` — when the page is first opened in
   Figmin's browser it runs in "browser mode", where `createObject` is not
   available; this call prompts the user to **deploy** it as a spatial app.
3. Once deployed (and if it's the master client — only the master may create
   objects), starts polling the relay endpoint every 1.5 seconds with a plain
   `fetch()`.
4. On the **first** successful poll it just records the current `ts` without
   spawning. This means whatever selection was already sitting in the
   database from before doesn't spawn a stale object the moment the app
   starts — only commands sent *after* the app is running cause spawns.
5. On every later poll, if `ts` is newer than the last one handled, it spawns
   the model: `createObject(MODEL3D)` half a metre in front of the app
   window, scaled to 40 cm.
6. Shows its status on the page: a status line that always says **which mode
   it's in and when it last polled**, plus a running log. This isn't
   cosmetic — the green line is the proof for **pitfall #1 in the plan doc**,
   the one unverified assumption in the whole architecture: *does `fetch()`
   to an external URL actually work from a deployed spatial app?* This test
   is designed to answer that question visibly, within seconds, in step 7.
7. Registers `onStart` **and** `onError` on every spawned object, because
   model loads can fail silently (pitfall #6) — a bad URL shows up in the
   on-page log instead of as mysterious nothing.

**Built-in laptop check — "browser test mode"**: if the page is opened in a
normal laptop browser (no Figmin), `FigminReady` never fires. After 3 seconds
the page notices and starts polling anyway, labelled **BROWSER TEST**. It
can't spawn objects there, so when a new `ts` arrives it logs
`Would spawn: <url>` instead. This lets you dry-run the *exact* fetch-and-
detect code path from your laptop in step 6, before the headset is involved.
The status line always shows the mode, so you can never mistake one for the
other:

- `BROWSER TEST — Poll OK 14:03:22` → laptop dry-run, spawning simulated
- `SPATIAL — Poll OK 14:03:22` → deployed in the headset, spawning real

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="figmin">
    <title>Laptop Spawn Test</title>
    <style>
        body { background:#1a1a2e; color:#eee; font-family:sans-serif;
               font-size:20px; padding:24px; }
        #status { font-size:24px; margin:16px 0; }
        .ok { color:#7CFC00; } .err { color:#FF6B6B; }
    </style>
</head>
<body>
    <h1>Laptop Spawn Test</h1>
    <div id="status">Waiting for Figmin...</div>
    <div id="log"></div>
    <script>
        var DB_URL = "<DATABASE_URL>/spawn-bluedog.json";
        var POLL_MS = 1500;
        var lastTs = null;      // null = haven't seen the initial value yet
        var spatialMode = false; // true only when deployed as a spatial app
        var started = false;    // polling loop running?

        document.addEventListener("FigminReady", init);

        // Browser test mode: if Figmin never announces itself (page opened
        // in a normal laptop browser), start polling anyway so the fetch
        // loop can be verified without a headset. No objects can spawn here.
        setTimeout(function () {
            if (!started && typeof figmin === "undefined") {
                startPolling();
                log("BROWSER TEST mode: no Figmin found, polling anyway. " +
                    "Spawns will be simulated as 'Would spawn' log lines.");
            }
        }, 3000);

        function init() {
            if (!figmin.isSpatialApp()) {
                figmin.requireSpatialApp();
                setStatus("Viewed in Figmin browser mode - accept the deploy prompt.", false);
                return;
            }
            if (!figmin.isMasterClient()) return;
            spatialMode = true;
            log("SPATIAL mode: deployed, polling Firebase.");
            if (!started) startPolling();
        }

        function startPolling() {
            started = true;
            poll();
            setInterval(poll, POLL_MS);
        }

        function poll() {
            fetch(DB_URL)
                .then(function (r) { return r.json(); })
                .then(function (data) {
                    var mode = spatialMode ? "SPATIAL" : "BROWSER TEST";
                    setStatus(mode + " - Poll OK " + new Date().toLocaleTimeString(), true);
                    if (!data || !data.ts) return;        // path is empty
                    if (lastTs === null) {                // first poll: record, don't spawn
                        lastTs = data.ts;
                        log("Startup: ignoring existing ts=" + data.ts);
                        return;
                    }
                    if (data.ts > lastTs) {               // new command from the laptop
                        lastTs = data.ts;
                        if (spatialMode) {
                            spawnModel(data.url);
                        } else {
                            log("Would spawn: " + data.url);
                        }
                    }
                })
                .catch(function (e) {
                    setStatus("Fetch FAILED: " + e, false);
                });
        }

        function spawnModel(url) {
            log("Spawning: " + url);
            var obj = figmin.createObject(figmin.ObjectType.MODEL3D, {
                position: figmin.getWindowSpawnPosition(0.5, "front"),
                url: url,
                targetSize: 0.4,
                colliderType: figmin.ColliderType.APPROXIMATE
            });
            obj.onStart(function () {
                log("Ready: " + obj.name);
                figmin.print("Spawned!");
            });
            obj.onError(function () {
                log("FAILED to load: " + url);
                figmin.print("Model failed to load");
            });
        }

        function setStatus(msg, ok) {
            var el = document.getElementById("status");
            el.textContent = msg;
            el.className = ok ? "ok" : "err";
        }

        function log(msg) {
            var d = document.createElement("div");
            d.textContent = new Date().toLocaleTimeString() + "  " + msg;
            document.getElementById("log").prepend(d);
        }
    </script>
</body>
</html>
```

**✓ Check** — validate all five files from the terminal before deploying:

```bash
cd laptop-spawn

# 1. All three JSON files parse (a stray comma here breaks the deploy):
python3 -m json.tool < .firebaserc          > /dev/null && echo ".firebaserc OK"
python3 -m json.tool < firebase.json        > /dev/null && echo "firebase.json OK"
python3 -m json.tool < database.rules.json  > /dev/null && echo "rules OK"

# 2. The shell script has no syntax errors:
bash -n spawn.sh && echo "spawn.sh OK"

# 3. No placeholders left unreplaced (should print NOTHING):
grep -rn "<PROJECT_ID>\|<DATABASE_URL>" . --include="*" 

# 4. The path key matches in all three places (should print 3 matching lines):
grep -rn "spawn-x7k2f" database.rules.json spawn.sh public/index.html
```

All four must pass: three "OK" lines each, silence from the placeholder
grep, and the path key appearing once in each of the three files (with your
own suffix if you renamed it).

## Step 5 — Deploy

**What you're doing**: pushing two things to Firebase in one command — the
security rules (opening the relay path) and the `public/` folder (making the
spatial app page reachable at a public HTTPS URL the headset can load over
eduroam).

From inside the `laptop-spawn/` folder:

```bash
firebase deploy
```

The output should mention **both** products — a `database: rules ready` /
released line and a `hosting: release complete` line — and end with
`Deploy complete!` plus a **Hosting URL** of the form:

    https://<PROJECT_ID>.web.app

Write it down [Hosting URL: https://figmin-spawn.web.app] — that's what you'll type into the headset browser in step 7.
(Any time you edit `index.html` later, rerun `firebase deploy` — the headset
gets the new version on next load.)

**✓ Check** — three quick probes that the deploy actually took effect:

```bash
# 1. The relay path is now readable (was "Permission denied" in step 2):
curl -s "<DATABASE_URL>/spawn-x7k2f.json"
# expected:  null          (readable, just empty — the rules are live)

# 2. The rest of the database is still locked (the rules aren't wide open):
curl -s "<DATABASE_URL>/anything-else.json"
# expected:  {"error":"Permission denied"}

# 3. The hosted page is being served:
curl -sI "https://<PROJECT_ID>.web.app" | head -1
# expected:  HTTP/2 200
```

Note the before/after of check 1 vs step 2's check: the same curl that was
denied is now allowed — that *is* the rules deployment, observed directly.

## Step 6 — Dry-run the full pipeline on the laptop (no headset)

**What you're doing**: running the complete send-poll-detect loop with the
laptop playing both roles, so that when you put the headset on, the *only*
untested component is Figmin itself. Three checks, in order of increasing
completeness:

**Check 1 — the relay round-trip (curl both directions).** Write with the
script, read back with curl:

```bash
./spawn.sh
curl -s "<DATABASE_URL>/spawn-x7k2f.json"
```

`spawn.sh` itself prints `Firebase stored: {...}` (the PUT echoes back what
was saved), and the second command must return the same value:

```json
{"ts":1720440000000,"url":"https://raw.githubusercontent.com/.../Duck.glb"}
```

If you get `{"error":"Permission denied"}`, step 5's rules deploy didn't
take, or the path in `spawn.sh` doesn't match the rules file. Also glance at
the `ts` value: it should be a **13-digit** number (milliseconds). If it's
10 digits or contains a literal `%3N`, your shell's `date` doesn't support
milliseconds — see Troubleshooting.

**Check 2 — watch the write land in the console (optional but satisfying).**
Open the **Realtime Database → Data** tab in the Firebase console and leave
it visible while you run `./spawn.sh` again. The `spawn-x7k2f` node updates
live in the browser the moment the script runs — you're watching the relay
work in real time, with zero code of yours on the reading side.

**Check 3 — the hosted page's own polling loop (browser test mode).** Open
`https://<PROJECT_ID>.web.app` in a normal laptop browser. Since there's no
Figmin there, after ~3 seconds the page drops into **BROWSER TEST** mode and
starts really polling:

1. The status line turns green: `BROWSER TEST — Poll OK <time>`, refreshing
   every 1.5 s. This is the page's actual `fetch()` loop running against
   your actual database.
2. The log shows `Startup: ignoring existing ts=...` — the stale-value guard
   doing its job on the value you wrote in check 1.
3. Now run `./spawn.sh` in the terminal **while watching the page**. Within
   ~1.5 s the log prints: `Would spawn: https://.../Duck.glb`.

That third line is the entire product working end to end — terminal command
→ Firebase → polling page detects it — with only the final
`createObject()` call simulated. Also view the page source (Ctrl+U) and
confirm your real database URL is in it, not the `<DATABASE_URL>`
placeholder.

**✓ Check (summary)**: `spawn.sh` echoes what Firebase stored; the console
Data tab updates live; and the hosted page in BROWSER TEST mode logs
`Would spawn: ...` within ~1.5 s of running `./spawn.sh`. If all three hold,
everything except Figmin is proven working.

## Step 7 — Deploy the spatial app in the headset

**What you're doing**: getting the page from step 5 running *inside* the
scene. Two distinct things happen here: first the page is merely *viewed* in
Figmin's browser (browser mode — limited API), then it's *deployed* as a
spatial app (full API, keeps running in the scene).

1. Put on the headset, make sure it's on eduroam (or any internet), and open
   **Figmin XR**.
2. Open Figmin's **built-in browser** and navigate to
   `https://figmin-spawn.web.app`.
3. The page immediately calls `figmin.requireSpatialApp()`, which makes
   Figmin prompt you to deploy the page as a spatial app. **Accept.**
   (If instead you see the page politely say "Viewed in Figmin browser
   mode - accept the deploy prompt", the prompt is waiting somewhere in
   your view.)
4. Look at the app panel now floating in the scene.

**✓ Check** — the status line on the floating panel must read, in green:

    SPATIAL — Poll OK <time>

updating every 1.5 s, with `SPATIAL mode: deployed, polling Firebase.` in
the log. Read the mode word carefully:

- **`SPATIAL — Poll OK`** (green) → fully working; go to step 8.
- **`BROWSER TEST — Poll OK`** (green) → fetch works but the page is NOT
  deployed as a spatial app — it can't spawn anything. Reload and accept
  the deploy prompt this time.
- **`Fetch FAILED: ...`** (red) → **the decision point.** This confirms the
  one assumption the whole architecture rests on has failed (plan doc
  pitfall #1: outbound `fetch()` from a deployed spatial app). Everything
  laptop-side was already proven in step 6, so this is a Figmin/webview
  restriction — stop and record it in the plan doc; the architecture needs
  a rethink.
- Stuck on **"Waiting for Figmin..."** → `FigminReady` never fired; make
  sure the page was opened inside Figmin's own browser, not the Quest
  system browser.

## Step 8 — The actual test

**What you're doing**: the thing this whole document exists for.

With the headset on and the panel showing green `SPATIAL — Poll OK`, run on
the laptop:

```bash
./spawn.sh
```

**✓ Check** — you should be able to follow the spawn through every stage:

1. Laptop terminal prints `Sending ts=...` then `Firebase stored: {...}`.
2. Within ~1.5 s, the headset panel logs `Spawning: https://.../Duck.glb`.
3. A moment later (download + parse) it logs `Ready: <object name>`, a
   toast saying "Spawned!" appears, and **a small duck is floating half a
   metre in front of the app window**.

If the panel logs `Spawning` but then `FAILED to load`, the relay pipeline
is fine and only the model URL is bad — see Troubleshooting.

Then confirm the repeat-spawn behavior — run it again:

```bash
./spawn.sh
```

**✓ Check**: a *second* duck appears (same URL, new `ts` — this is the
timestamp-as-nonce design doing its job; a naive "spawn if value changed"
would have deduplicated it).

And try a different model:

```bash
./spawn.sh "https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/Avocado/glTF-Binary/Avocado.glb"
```

**✓ Check**: an avocado appears. If all three spawns worked, the end-to-end
pipeline is proven and the real project (curated catalog page, nicer
placement, persistence) is just elaboration on top of this skeleton.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Red "Fetch FAILED" in headset, but step 6 checks all passed | `fetch()` blocked in the deployed-app context — the plan's pitfall #1 turned out false. Record it; architecture needs rethinking. |
| `Permission denied` from curl after step 5 | Rules not deployed (`firebase deploy`), or path key mismatch between `database.rules.json` and `spawn.sh`. Compare with step 4's check 4. |
| Green "Poll OK" but nothing spawns, log silent | `ts` isn't increasing. Check `spawn.sh`'s `Sending ts=` output: it must be 13 digits and grow each run. On macOS's default bash, `date +%s%3N` prints a literal `%3N` — use `TS=$(($(date +%s) * 1000))` instead. Or the path key in `index.html` differs from `spawn.sh` (step 4, check 4). |
| Panel logs "Spawning" then "FAILED to load" | Bad model URL: must be a direct link to a `.glb` file (not GLTF, not a Sketchfab page), on an HTTPS host that permits the download. Test the URL with `curl -sI <url> \| head -1` — expect `HTTP/2 200`. |
| Status stuck on "Waiting for Figmin..." in the headset | Page opened outside Figmin's built-in browser, or Figmin's API never initialized. (On a laptop this same state resolves into BROWSER TEST mode after 3 s — in the headset it should never persist.) |
| Panel shows BROWSER TEST mode in the headset | The page runs but was never deployed as a spatial app — reload and accept the deploy prompt. |
| Worked, then stopped after headset idled | Headset slept, so the app stopped polling. Wake it; the next poll self-heals (Firebase holds state, nothing is lost — but commands sent while asleep only spawn if their `ts` is still the latest). |

## Notes for after the test

- Spawned objects are **not** `scenePersistent` in this test, so they vanish
  when the spatial app stops. That's tidy for a smoke test; the real
  decorate-the-room tool will want `scenePersistent: true` (pitfall #7).
- Cost: zero. Polling every 1.5 s is ~57k reads/day of a ~100-byte payload —
  far below the free Spark tier's 10 GB/month download limit.
- Latency upgrade path (unchanged from the plan doc): replace the polling
  loop with the Firebase SDK's `on('value')` listener (two CDN script tags,
  ~5 lines) for ~100–300 ms push latency. Same database, no migration.
- Next milestone after this test: the controller page — a hosted catalog page
  with model thumbnails whose clicks do exactly what `spawn.sh` does.
