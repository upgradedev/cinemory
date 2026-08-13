# Cinemory — submission state

_Last updated: 2026-08-13. Submitted 2026-08-03; judging closed 2026-08-11._
_Result: **Winner, Feedback prize.**_

> **How to read this file.** It is an append-log, newest entry first. Only the
> top entry describes the project as it stands; every entry below it is dated
> history kept for the reasoning, and its numbers, checklists and open blockers
> were true on that date and are very likely superseded. If two entries
> disagree, the higher one wins.

## 2026-08-13: won the Feedback prize, live generation retired (canonical)

Judging closed 2026-08-11. **Cinemory won the Feedback prize**
(<https://devpost.com/software/cinemory>). ClaimScene, the sibling entry, did
not place.

Closed the infrastructure out the same day. What was actually costing money was
not the storage, which is worth checking before anyone tears anything down
again: the two B2 buckets hold 0.86 GB between them, about half a cent a month,
inside Backblaze's 10 GB free tier. The bill was 62 old container images in
Artifact Registry, 15 GB, roughly $1.40 a month, while exactly two were in use.

So the teardown was narrow and the live surfaces stayed up:

- **Old container images deleted**, keeping the serving image and one rollback
  target per service.
- **Live generation unwired**, in `deploy/deploy-cloudrun.sh` rather than by
  hand in the console. The CD workflow redeploys on every green build, so an
  env-var change made by hand would have been silently undone by the next
  merge. `DEPLOY_WITH_GENERATION=1` re-arms it.
- **Kept**: Cloud Run, the Firebase mirror, and every sealed object in B2. The
  Devpost entry is public permanently and links to the live app, and the sealed
  reels are what every "verify this yourself" claim rests on.

`/health` now reports `mode:"live"`, `provider:"fake-genblaze"`,
`storage:"B2Storage"`. That is the existing honest-degrade path, not a
breakage: reels still build, stitch and seal with real SHA-256, with clips from
the deterministic provider.

Rollback anchors as at retirement: `cinemory-00033-j62` was serving,
`cinemory-00032-vjr` kept behind it.

## 2026-08-03: the soundtrack is generated, not licensed (canonical)

> The film had no music because an unlicensed track is a copyright problem we
> will not hand a judge. Generating it removes the question instead of dodging
> it: the bed is as clearly ours as the footage. `minimax-music-2.5` through the
> same Genblaze path every other asset uses, prompted from the occasion the reel
> in the video actually picks (anniversary: warm romantic strings, 96 bpm),
> which is exactly what `Occasion.music_style` has always documented itself as
> being for. Prompt, model and SHA-256 are recorded in
> `demo/cinemory-demo.beats.json` like every other generated artifact.
>
> Two things had to be solved. The model gives **no duration control**, so the
> bed came back 90.26s against a 169.74s film; `demo/mix-music.py` loops it by
> crossfading it into a second copy of itself with a constant-power (`qsin`)
> seam, which on a sustained strings pad is not something you can point at.
> And the **narration stays dominant**: both tracks are measured with EBU R128
> and the bed is attenuated to sit exactly **20.1 LU** under the voice, with
> `amix normalize=0` so the mixer cannot quietly undo the measurement. The
> film's integrated loudness is **-25.9 LUFS before and after**, so the voice is
> not one decibel quieter than the cut that was already approved.
>
> The picture is **stream copied**, never re-encoded, so every footage beat,
> caption window and cut survives byte for byte. 169.74s, still under the 180s
> cap, still ten beats and ten cues.
>
> `scripts/check_video.py` gained a `music:` section. The mix is one AAC track,
> so "exactly one audio stream" still guards against a stray stream but can no
> longer tell narration-only from narration-plus-music. Two new bounds do, and
> they are two-sided on purpose: a **floor** (narration-only leaves 44 windows
> of true dead air between padded lines; with the bed under it that count is 1,
> so a rebuild that skips the music step fails) and a **ceiling** (the mixed
> film must still measure within 1.0 LU of the narration it was built from, so a
> bed mixed anywhere near the voice fails). The bed is also pinned by content
> hash.
>
> Owner action: re-upload `demo/cinemory-demo.mp4` to YouTube and repoint the
> Devpost video link.

## 2026-08-03: video published, project SUBMITTED (canonical)

> The demo video is on YouTube at **https://youtu.be/mqBw1hc8TxY** and Devpost
> submission **1108702** (https://devpost.com/software/cinemory) is
> **submitted**, not a draft: video link, gallery images and T&C are all in.
> The owner checklists further down this file that still say "upload the video"
> and "3/5 steps" are dated history and are closed by this entry. One of them
> also calls the video 2:17, which was true of a cut two entries ago; the
> shipped cut is 2:50, described in the entry below.
>
> `README.md` now carries a badge row (CI, MIT licence, live Cloud Run app,
> YouTube demo, Devpost) directly under the title.
>
> Everything about the video's *content* is unchanged from the entry below,
> which remains the description of the cut that shipped.

## 2026-08-03: demo reshot against the shipped product

> The cut below was accurate when it was made and had gone stale in a day. Four
> things shipped after it and the video contradicted all of them: the photo cap
> is **5** (and the UI says the cap belongs to the demo, not the reel maker),
> the wait is **derived from the photo count**, generation runs
> **concurrently**, and the **job id is in the URL** so a reload no longer loses
> the run. The old narration's "about five minutes a photo" described a
> sequential pipeline that no longer exists, which by this point was not a
> stale detail but a misleading one.
>
> **Reshot, one unbroken take, a full five-photo run.** The video is now
> **2:50 (169.70s)**, under the 180s cap, and **95.9s of it (56.5%)** is live
> screen capture, up from 68.2s (44%). Ten beats, six of them footage. The take
> is a real job against the live service at the commit `/health` was reporting
> (`9fe2f24`): five photos in, the cap note held on screen, the occasion picked,
> all five model calls rolling at once, **the tab reloaded mid-job** and the same
> live reel picked back up from the link, the reel playing, Provenance verified
> **12/12**.
>
> **What the concurrency actually bought, measured on the run in the video:**
> `GET /reels/jobs/vKvu63FDtWK3b0Y-wBVsVufi` reports **1508.6s of provider work
> completed in 445.7s of wall clock** across 5 concurrent Kling calls, a 3.4x
> compression. Saved verbatim as `demo/video-assets/usage.txt`, and the beat-04
> narration quotes that run rather than an estimate. The same endpoint is the
> per-job usage accounting the storage beat refers to.
>
> **The reload beat, and what it can honestly show.** Playwright records the
> page viewport only, so `#reel/<job_id>` in the address bar can never be in
> frame. Rather than fake an overlay, the beat is built on the app's own resume
> copy, which is real in-page evidence that the reload recovered a running job:
> "Picking this reel back up. It carried on without the page open." plus
> "Already in progress" where the photo count would be. The URL is recorded in
> the take's marks file and stated in the burned-in caption.
>
> **A narration claim was cut because the picture could not back it.** The first
> pass had beat 3 say "read the line beneath" about the derived estimate, but
> that line sits below the fold behind the caption band and is not in frame in
> the take. The claim moved to beat 4, where "5 photos usually take about 6
> minutes." is plainly legible on the rolling screen for the whole beat, and
> beat 3 went back to being about the occasions.
>
> **Also fixed here, because it would have silently undone a live change:**
> `deploy/deploy-cloudrun.sh` still pinned `--memory 512Mi`. A 5-photo
> concurrent run OOM'd live earlier ("Memory limit of 512 MiB exceeded with 527
> MiB used") and the service was raised to 2Gi by hand, so the next deploy from
> that script would have put the OOM straight back. The script now pins 2Gi with
> the reason written next to it.
>
> Still ElevenLabs (**Rachel**, `21m00Tcm4TlvDq8ikWAM`, unchanged), still
> narration only and **no music** (single AAC track). `scripts/check_video.py`
> passes at 169.70s with every cue matched to its beat by order, timing and
> text. Zero em-dashes in captions, narration, SRT and beat script. Every
> footage beat is shorter than its source clip, so nothing freezes on a cloned
> frame:
>
> | Beat | Beat length | Source clip | Slack |
> |---|---|---|---|
> | 02-photos | 19.27s | 19.77s | 0.50s |
> | 03-occasion | 10.33s | 10.80s | 0.47s |
> | 04-rolling | 19.13s | 19.60s | 0.47s |
> | 05-link | 16.07s | 16.57s | 0.50s |
> | 06-reel | 10.43s | 10.93s | 0.50s |
> | 07-verify | 20.67s | 21.17s | 0.50s |

## 2026-08-03: demo narration rewritten, voice swapped by measurement (superseded)

> The picture was right and the words were wrong. The owner's verdict on the
> previous cut was that it sounded **"military"**: a run of short declaratives,
> read flat, which is the wrong register for a product that turns your photos
> into a memory film. It also under-sold: it narrated what the software does
> instead of what it gives a person, and two of the four judged criteria were
> barely in it.
>
> **The video is now 2:34 (154.00s), still under the 180s cap.** Nothing was
> taken away from the picture: the same five live-footage beats, the same one
> unbroken take, and **68.2s of live app** (up from 67.9s). Its share of the
> runtime falls from 55% to 44% because the added seconds went onto the three
> evidence cards at the end, where B2, the architecture and the live `/health`
> have to be legible and held still. Every footage beat is still **shorter than
> its source clip** (slack 0.30s to 0.87s), so nothing freezes on a cloned
> frame and no re-cut was needed.
>
> **The voice was changed on evidence, not on a voice library's adjectives.**
> `demo/pick-voice.py` (new) reads the shipped beat-01 line in eight ElevenLabs
> stock voices, at `build-video.py`'s own voice settings, and measures pace,
> articulation rate, pause share, longest pause, intonation spread and spectral
> centroid. The result is not the one you would guess: the shipped voice
> (`pNInz6obpgDQGcFmaJgB`) has the **darkest, warmest timbre of the eight**
> (centroid 1934 Hz), so timbre was never the problem. Its **intonation range
> is 8.74 semitones, sixth of eight**, against 12.12 for the new default
> (`XrExE9yKIg1WjnnlVkGX`): about 40% less pitch movement, which delivered over
> short declarative sentences is what "military" means.
>
> **The shipped voice is Rachel (`21m00Tcm4TlvDq8ikWAM`), picked by the owner
> by ear from the probe samples.** She ranks fourth of eight on spread, so
> ranking by the metric alone would not have chosen her. That is the honest
> division of labour here: the numbers ruled out the flat original and prove
> which voice actually shipped, and they are a poor judge of whether a voice
> suits a film about someone's anniversary. Two caveats kept on the record:
> ranks near a tie move between runs because each synthesis is a fresh sample,
> and these are acoustic proxies rather than taste.
> `ELEVENLABS_VOICE_ID` still overrides the default, and the TTS cache is keyed
> on (text, voice, model), so a change re-bills only what changed.
>
> *(An earlier draft of this entry said the old voice was the flattest of the
> eight. That came from a probe run at the library's default voice settings on
> an earlier draft line. Re-measured at the settings the video actually uses,
> it is sixth of eight, and the tool now sends those settings so the comparison
> matches what ships.)*
>
> **All four judged criteria now get real time**, allocated across the
> sentences in each beat: real-world utility **47.7s**, production readiness
> **54.1s**, Backblaze B2 **24.1s**, Genblaze **24.0s**. New in the narration
> and absent before: the private-bucket promise on upload, the occasion built
> for award nights and company events, Genblaze as a *pipeline step* rather
> than a byte source, the append-only B2 index that makes a bucket queryable,
> Genblaze sealing its own provenance beside ours in the same bucket, the
> contract test against the real SDK, 600+ tests, and the deploy that only
> passes when the live service reports the commit it just built.
>
> Still ElevenLabs, still **no music**, still nine beats and nine cues.
> `scripts/check_video.py` passes (154.00s, single AAC track, every cue matched
> to its beat by order, timing and text). Captions carry **zero em-dashes**, as
> do the narration, the SRT and the beat script.

## 2026-08-03: demo video rebuilt around live screen capture; unique reel names (superseded)

> **Superseded by the top entry.** The video described below was reshot on the
> same day. In particular the "9/9 checks passed" receipt quoted here was from
> the two-photo take; the current five-photo video shows **12/12**, and the
> narration deliberately states no count so it cannot go stale again.


> The previous cut was a slide deck: eight still images with a Ken Burns move,
> **not one second of the product running**. Two of those eight beats (32 of
> 125 seconds, a quarter of the runtime) were `frame-clip1-kling.png` and
> `frame-clip4-kling.png` — genuine Kling output, but generated from
> `synthetic.py`'s abstract colour gradients, so Kling faithfully animated
> nothing and a viewer saw an empty screen with a caption over it.
>
> **The video is now 2:04 (124.43s), and 67.9s of it (55%) is live screen
> capture of the deployed app.** Five of the nine beats are cut from ONE
> unbroken take against https://cinemory-...run.app at the commit `/health`
> was reporting: photos in, occasion picked, the real job submitted and
> polled, the reel playing, the Provenance panel opened and Verify pressed.
> The cards survive only as punctuation, where evidence has to be legible and
> held still (B2 objects, architecture, live `/health`). `demo/capture-live.py`
> records the take (system Chrome, no browser download), `demo/cut-footage.py`
> cuts the per-beat clips, and the capture self-checks that every phase
> supplies at least as many seconds as its narration needs, so a too-quick
> take fails loudly instead of becoming a frozen frame.
>
> **The inputs are real scenes now.** `sample-data/anniversary/` holds six
> AI-generated photos of an anniversary gathering, made through Cinemory's own
> adapter (`GenblazeMediaProvider.generate(modality=IMAGE,
> model="seedream-5.0-lite")`). The people are fictional and model-generated;
> see `sample-data/README.md` for the safety and licence position. Two of the
> six are uploaded in the take, because one live Kling call measured **~314s**
> and the frontend's poll ceiling is 12 minutes, so two photos (~10.5 min) is
> the most the product can be shown doing for real in one continuous take.
>
> **Found while shooting: provenance was broken in production for every
> guest.** The frontend named every reel `"cinemory-reel"`, but the reel name
> is the storage prefix AND the key `GET /reels/{name}` resolves by, so that
> route returned an earlier run's reel. The Provenance panel re-fetched a
> stranger's manifest and reported "the re-fetched manifest ... does not match
> the manifest_hash on screen", and the server receipt said **"10/11 checks
> passed. Tamper detected."** on a valid reel. Fixed in #48 (`newReelName()`:
> timestamp + per-tab counter + random suffix). Measured live, before: unique
> name 8/8, shared name 10/11. After, on camera in the video: **9/9 checks
> passed, All verified.**
>
> **The tremble is gone, measured not eyeballed.** `zoompan` steps its crop
> origin in whole pixels of its *input*, so at the old `scale=W*2:H*2` the
> picture sat still for three or four frames and then lurched ~0.9px, about
> eight times a second. `SUPERSAMPLE` is now 8, and `demo/measure-motion.py`
> (new) phase-correlates consecutive frames to prove it. On the SHIPPED
> artifacts, old vs new: hook beat JERK **0.5015 -> 0.0391** (12.8x), stack
> card **0.4509 -> 0.0542** (8.3x); largest single-frame jump **0.91px ->
> 0.12px**. The old series reads `0.000 0.000 0.000 0.895` (the lurch); the
> new one never exceeds 0.12. Footage beats get no synthetic move at all.
>
> Narration was rewritten to match the new picture, still ElevenLabs, still
> **no music**. `scripts/check_video.py` passes unchanged (9 beats, 9 cues,
> 124.43s, under the 180s cap, single AAC track). The three unused gradient
> frames were deleted from `video-assets/`.

## 2026-08-03: health card no longer pins a build commit; plain-language e2e guard added

> The previous entry below (same day) replaced two cards that showed a stale
> `"provider": "fake-genblaze"`. One of its replacements,
> `cinemory-03-live-health.png`, then went stale itself the same way, for a
> different reason: it pinned the exact `build.commit` hash `/health` returned
> at capture time (`2bc1b190…f6d83a`, PR #41's commit). The very next redeploy
> stamped a new commit (`99c9fdd…`), and a judge comparing the video to a live
> `curl` saw two different hashes, honestly dated on the card's face, but
> disagreeing all the same. This is structurally unfixable by recapturing:
> the video is committed to the repo, so shipping a new capture changes HEAD,
> which is exactly the commit the next redeploy stamps into `/health`.
>
> The fix stops pinning the volatile field instead of chasing it.
> `demo/render-health-card.py` (new; the card was previously composited by
> hand, with nothing in the repo backing that claim) renders the card
> programmatically from a fresh, saved capture (`video-assets/health.txt`,
> recaptured 2026-08-03, both origins re-verified byte-identical). It shows
> `status`, `service`, `mode`, `provider` and `storage` verbatim, stable
> across every deploy, and proves the `build` block is real by rendering its
> actual key names, but elides `commit`/`built_at` with a literal ellipsis
> rather than a value that would already be wrong by the next deploy. Nothing
> inside either response panel is text the live server did not send; the
> explanation ("elided below because they change on every deploy, compare it
> live") lives in the card's own caption, above the panels, never inside them.
> Verified against the actual shipped `cinemory-demo.mp4`: the caption band
> `build-video.py` burns over the bottom of every card beat does not cover the
> new annotation or either panel, only the pre-existing footer line, same as
> before. The video was rebuilt end to end (all 8 beats re-synthesized,
> narration text unchanged) to **2:05** (125.0s, was 2:06/126.2s; ElevenLabs
> synthesis timing is not byte-deterministic run to run) and passes
> `scripts/check_video.py`. `check_video.py` itself is unchanged: the old
> card's content is dated-honest, not false, so it is deliberately not added
> to the known-false denylist.
>
> Also added: `frontend/e2e/plain-language.spec.ts`, mirroring the sibling
> ClaimScene repo's guard that walks the real user journey and fails the
> build if developer vocabulary (or a broken-render symptom) leaks into
> visible text, adapted to Cinemory's own journey and vocabulary (no VLM;
> instead GMI/Kling/seedance, the models and cloud behind Genblaze, plus
> backend/endpoint/localhost/API/pipeline/B2Storage). Writing it surfaced one
> live, state-conditional leak: the header's offline badge, reachable only
> when `/health` errors, rendered "API offline" (visible text) with tooltip
> "Backend unreachable", invisible to every other e2e spec because they all
> mock a healthy `/health`. Fixed in `Header.tsx` (now "Offline" / "Can't
> reach Cinemory right now") alongside `Header.test.tsx`.

## 2026-08-03 — demo video's two false cards replaced; counts reconciled

> An independent review found the demo video embedded two gallery cards
> (`cinemory-03-live-proof.png` at beat `08-close`, `cinemory-05-provenance.png`
> at beat `05-verify`) that showed a mocked `/health` and manifest with
> `"provider": "fake-genblaze"` — stale from before the GMI account was
> funded, and false against the live app, which genuinely reports
> `provider:"genblaze"`. Both cards are replaced with `cinemory-03-live-health.png`
> and `cinemory-05-manifest-sealed.png`, built from real captures taken
> 2026-08-03: `GET /health` on both the Cloud Run origin and the Firebase
> mirror (byte-identical, including the new `build.commit` block from PR
> #41), and `GET /reels/cinemory-demo-live` — a real live Genblaze run from
> 2026-07-21 still resolvable from the live index (`manifest_hash`
> `fe507e14…`). Every hash/commit string on both cards is sliced
> programmatically from the saved JSON, never hand-typed. The `05-verify`
> narration also lost its last sentence ("A server re-check then re-hashes
> every stored file and reports each check as passed"): the named reel's
> real `GET /reels/cinemory-demo-live/verify` receipt is `success: false`
> (`structural.source_citation` fails — that run predates the field), so
> the claim did not hold for the exact data the card shows, even though the
> card itself never asserted it. The seal-recompute sentence stays; it is
> true for this reel (`seal.manifest_hash` passes). The video was rebuilt
> (`demo/build-video.py`) to **2:06** (126.2s) and passes
> `scripts/check_video.py`. That same script now also fails CI if any
> beat-referenced asset carries a known-false marker (text assets are
> content-scanned; binary assets are checked against a denylist of
> known-bad content hashes) — so this class of drift fails the build
> instead of waiting for another manual review.
>
> Authoritative current counts, from the green CI run on `main` (commit
> `2a41507`, 2026-08-02, run
> [30764058311](https://github.com/upgradedev/cinemory/actions/runs/30764058311)),
> now identical across `README.md`, `demo/SUBMISSION.md` and this file. This
> entry supersedes the 2026-07-29 entry below (counts grew: backend 314 →
> 315, frontend 280 → 282).

- **Backend: 315 passed + 4 skipped in CI** (`python` job, unit 156 ·
  integration 100 · e2e 59); the 4 skips are environment-gated,
  optional-dependency or live-credential tests that do not run without
  creds. Pen-test suite (`tests/security/`, its own `pen-test` job): 62
  passed.
- **Frontend: 282 vitest tests across 39 files** (`frontend` job).

## 2026-07-29: async generation, optional accounts and per-user isolation shipped; counts reconciled

> **Superseded 2026-08-03:** the demo video's two stale-provider gallery
> cards are replaced and the suite grew again (backend 314 → 315; frontend
> 280 → 282); see the entry at the top of this file. Kept for history.
>
> Authoritative current counts, from the green CI run on `main` (commit
> `a07c0a3`, run
> [30448211424](https://github.com/upgradedev/cinemory/actions/runs/30448211424)),
> now identical across `README.md`, `demo/SUBMISSION.md` and this file. Five
> PRs landed this week (#33 through #38); this entry supersedes the
> 2026-07-24 entry below.

- **Async generation (submit + poll):** `POST /reels/jobs` returns 202 +
  `job_id` and starts the render in a background thread; `GET
  /reels/jobs/{job_id}` polls `queued` / `running` / `done` / `failed`.
  Exists because a real live render (about 242s average) outlives the
  Firebase Hosting proxy's timeout. The frontend now submits and polls for
  every real-photo generation. Honest limitation: the worker still runs
  in-process on the instance that accepted the submit, so this is not a
  durable queue yet (see `src/cinemory/jobs.py`).
- **Optional Google sign-in:** gated on four public `VITE_FIREBASE_*`
  frontend vars plus a backend `FIREBASE_PROJECT_ID`. Unset, which is
  today's live default, the app is guest-only, byte-identical to before,
  and the Firebase SDK is never fetched. The backend verifies the ID token
  itself against Google's public certs: no Admin SDK, no service-account
  secret.
- **Per-user isolation + data control:** a signed-in visitor's reels live
  under their own `tenants/<uid>/` prefix, isolated by construction (a
  tenant's index scan cannot enumerate another tenant's rows).
  `GET /me/library` lists a tenant's own reels; `DELETE /me/data` erases
  all of it. A new concurrency test drives several tenants plus guests
  creating reels at once and asserts isolation holds under real load, not
  only when requests happen to be sequential
  (`tests/integration/test_load.py::test_concurrent_multitenant_isolation_under_load`).
- **Backend: 314 passed + 4 skipped in CI** (`python` job, unit 156 ·
  integration 99 · e2e 59); the 4 skips are environment-gated,
  optional-dependency or live-credential tests that do not run without
  creds. Pen-test suite (`tests/security/`, its own `pen-test` job): 62
  passed.
- **Frontend: 280 vitest tests across 39 files** (`frontend` job).

## 2026-07-24 — test counts reconciled to CI

> **Superseded 2026-07-29:** the suite grew again this week (backend 211 →
> 314; frontend 169 → 280) and five features shipped; see the entry at the
> top of this file. Kept for history.
>
> Authoritative current counts, from the green CI run on `main` (2026-07-24) —
> now identical across `README.md`, `demo/SUBMISSION.md` and this file. They
> supersede the interim per-date figures further down: the suite grew as features
> landed (frontend 21 → 31 → **169**; backend up to **211**), so older entries
> below show smaller numbers by date, not a regression.

- **Backend: 211 passed + 4 skipped in CI** (`python` job — unit 90 ·
  integration 62 · e2e 59); the 4 skips are environment-gated —
  optional-dependency / live-credential tests that do not run without creds.
- **Frontend: 169 vitest tests across 31 files** (`frontend` job).

## 2026-07-22 — REAL live generation PROVEN (funded run) + same-day P0 find-fix

> Supersedes the GMI-credits blocker below: the account was funded and the
> full live chain ran for real. Total spend **≈$2.6**.

- **8 real Kling I2V renders completed** (~242s average per render) against
  live GMI, plus **one live seedance FLF2V bridge** — the bridge path is
  proven end-to-end once; further bridge renders were stopped by a GMI-side
  outage (their end, not ours).
- **The composed reel is real**: h264 720p, **30.6s**, byte-exact
  sha256 `db6a3281…` — re-verified from the durable B2 bytes.
- **B2 state after the run:** bucket **133 objects**, `index.jsonl` **174
  rows**; the Genblaze **sink chain verified** (generate → ObjectStorageSink →
  B2 → readback → sha256 chain).
- **Live-box upload path generated for real:** a `POST /reels/upload-multipart`
  on Cloud Run ran a real 265s Kling render — and the request 504'd at Cloud
  Run's 300s default while the reel completed server-side. Fixed in this PR
  (`--timeout 600` in `deploy/deploy-cloudrun.sh`).
- **CORS for playback:** bucket rule `cinemoryPlayback` added — GET/HEAD only,
  scoped to the two app origins (run.app + web.app); the bucket stays private
  (presigned URLs still required).
- **P0s found by the run, all fixed in this PR** (`fix/live-run-p0s`):
  1. **Synthetic photos too small for Kling** — the 512×288 default is under
     GMI Kling's 300px minimum side, so every live synthetic submit failed
     with `Image pixel is invalid` (the `POST /reels` JSON path always
     degraded). Default bumped to **1024×576** (16:9, proven working live).
  2. **Presigned URLs 401** — the boto3 client was built without
     `region_name` + SigV4; B2 rejects region-less presigned GETs (direct
     put/get tolerate it — proven: box-minted presign → 401, region-scoped
     presign of the SAME object → 200). Client now pins
     `signature_version="s3v4"` + the resolved region.
  3. **Cloud Run 300s timeout** — real single-clip generation ≈330–350s
     end-to-end → deploy script now pins `--timeout 600`.
  4. **`index.jsonl` last-writer-wins clobbering (P1)** — concurrent writers
     (local run + live box) overwrote each other's rows → reels 404'd until
     rows were manually merged back. `_persist_index` now merge-on-writes
     (re-read remote, union by key, newest-wins per key); a small
     read-modify-write race window remains and is accepted — no locking by
     design.
- **Remaining (owner-only):** YouTube upload → paste URL into Devpost +
  `SUBMISSION.md`; gallery images onto the Devpost form; T&C + Submit.
  (After merging this PR: one redeploy to pick up the fixes, then keep the
  app up through 2026-08-11 5:00pm EDT.)

## 2026-07-21 (late) — live chain + fix

> Supersedes the earlier same-day entry below: the B2-key blocker is
> **resolved** (owner-issued key verified Put + List), the live-mode redeploy
> is **done**, and the only remaining blocker for real live generation is a
> GMI credits top-up.

- **Bug found by the first real live run:** with a working B2 key and live
  env, the first live `POST /reels` exposed that photo inputs never reached
  the Genblaze pipeline — GMI rejected the run with
  `400 image (Required parameter is missing)`.
- **Fix: PR #15 merged (`7b6223f`)** — photos are hosted content-addressed
  under `chain-inputs/<sha256>` and attached via presigned
  `external_inputs=[Asset...]`; seedance FLF2V routed via a ModelSpec registry
  override (`first_frame`/`last_frame`); honest per-request degrade in
  `_run_reel()` (live-provider failure → offline provider + same real
  storage, response `provider_degraded: true` + `degrade_reason:
  <ExceptionClass>`, manifest records the actual provider; offline-path
  failure still 500s). **+12 tests**; backend now **216 passed locally**
  (gmicloud extra) / **214 passed + 2 gmicloud-gated skips in CI**; frontend
  21 vitest unchanged.
- **A/B/C proof against live GMI** (same account, same minute): old payload →
  `400 image (Required parameter is missing)`; fixed I2V payload →
  `402 Insufficient credits`; fixed FLF2V → `402`. GMI validates the payload
  before billing, so the 400 is gone on both model paths; **$0.00 consumed**
  (GMI bills only completed requests). A sealed genblaze failure manifest
  (`genblaze/manifests/63838aad-…`) records the input asset (image/png, sha
  `b85779…`, presigned B2 URL) — the photo provably reached the SDK and the
  wire.
- **Deploy history (today):** rev **00007** (live env, exposed the 500) →
  rev **00008** (mitigation: live-no-GMI, 200s) → rev **00009-cjv** (fixed
  code `7b6223f`, full live env — **current**).
- **Current health + smoke (verified 2026-07-21):** `GET /health` on both
  https://cinemory-595784992266.europe-west1.run.app/health and
  https://upgradegr-cinemory.web.app/health →
  `{"status":"ok","service":"cinemory-api","mode":"live","provider":"genblaze","storage":"B2Storage"}`.
  `POST /reels` → **200** with `provider_degraded: true`, `degrade_reason:
  "PipelineError"`, sealed manifest_hash `b830fcd1…619d28ae`, provider
  honestly recorded `fake-genblaze` (degrade active only because the GMI
  balance is zero).
- **B2 evidence:** real writes from the live box — full object set
  (photo/clip/manifest/reel/reel.provenance) under `mitigation-smoke-1/` +
  growing `index.jsonl`; bucket total **31 objects** incl. 9 under
  `live-degrade-proof/` + `chain-inputs/`. Key history: the earlier key had
  zero capabilities (AccessDenied); the owner-issued key verified Put + List
  today.
- **Devpost:** draft filled 2026-07-21 — submission **1108702**
  (https://devpost.com/software/cinemory), DRAFT, **3/5 steps**; missing only
  the Video demo link (YouTube upload pending) + owner T&C/Submit. Gallery +
  thumbnail assets rendered (7 PNG 1200×800, held outside the repo).
- **Remaining (owner):** 1) GMI credits top-up → one real live reel
  (`CINEMORY_MODE=live bash demo/capture-demo.sh` — expected to pass
  unchanged; **no redeploy needed**); 2) YouTube upload → paste URL into
  Devpost + `SUBMISSION.md`; 3) T&C + Submit on Devpost; 4) keep the app up
  through 2026-08-11 5:00pm EDT.

## 2026-07-21 update — SDK re-verified · live box re-verified · B2 key probed

- **Genblaze SDK resolve (all released 2026-07-17):** genblaze **0.4.3**,
  genblaze-core **0.3.6**, genblaze-s3 **0.3.5**, gmicloud **0.3.3**. The SDK
  contract test passes against core 0.3.6 (verified locally today). The
  existing pins (`genblaze-core>=0.3.4,<0.4` in requirements-dev;
  `genblaze[gmicloud]>=0.4,<0.5` in the `[live]` extra) already cover these —
  no pin change needed or made.
- **Measured tests (fresh venv, genblaze-core 0.3.6, re-measured 2026-07-21
  after the playback/honesty PR):** backend **226 collected → 224 passed,
  2 gmicloud-gated skips** (226 pass with the gmicloud extra); frontend
  **31 vitest tests** (5 files).
- **Readiness gate:** automatable **100.0% (17/17) PASS**; full **85.6%** — 3
  user-gated live items remain (`production.live_redeploy`,
  `b2.live_objects_written`, `genblaze.live_reel_generated`).
- **Live box (Cloud Run), verified today:** `GET /health` → 200 in honest
  offline-degrade mode
  (`{"mode":"offline","provider":"fake-genblaze","storage":"FakeStorage"}`);
  `GET /occasions` → 200 (6 themes); `POST /reels` → **200** with a sealed
  reel + provenance manifest; `/` serves the React UI. Firebase mirror
  https://upgradegr-cinemory.web.app identical.
- **B2 key probe:** the configured application key authenticates but has
  **capabilities=[] (zero)** — PutObject AND ListObjectsV2 return
  `AccessDenied: not entitled`. Endpoint (`s3.eu-central-003.backblazeb2.com`)
  and bucket (`cinemory`) are correct. **A new write-entitled key is pending
  from the owner**; the live run and the live-mode redeploy are gated on it.
- **Remaining checklist (in order):**
  1. Upload `demo/cinemory-demo.mp4` (2:17) to YouTube; paste the URL into
     `SUBMISSION.md` + the Devpost form (repo mp4 alone does not satisfy
     Devpost's hosted-video rule).
  2. New write-entitled B2 key → one real live run.
  3. Live-mode redeploy of Cloud Run with the credentials.
  4. Devpost form before **2026-08-03 5:00pm EDT**; keep the app freely
     testable through **2026-08-11 5:00pm EDT**.

## Where it stands: ~92/100 (code/docs complete; live-run + video are owner-only)

> ✅ **Live deploy state (2026-07-12, reconcile with `/health`):** the Cloud Run
> service `cinemory` (europe-west1) is live at
> https://cinemory-595784992266.europe-west1.run.app and **the `POST /reels` 500
> is fixed** — the latest image is deployed and `GET /health` now reports the
> effective backends (`{"mode":"offline","provider":"fake-genblaze","storage":"FakeStorage"}`),
> `POST /reels` returns **200** with a real deterministic reel + sealed manifest,
> and `/` serves the **React product UI** (no longer the legacy `web/` client).
> The redeploy path is `bash deploy/deploy-cloudrun.sh` (see
> `deploy/CLOUDRUN.md`). To get *real* live generation, redeploy with
> `CINEMORY_MODE=live` + valid `GMI_API_KEY` + B2 vars whose key is **entitled to
> PutObject** on the bucket (a key without write entitlement makes the real path
> return `AccessDenied`; the credential-free path always degrades to a 200).
> The Firebase Hosting site https://upgradegr-cinemory.web.app also serves the
> React product UI. `cinemory.ai` is **not yet mapped**; the judge URL is the
> run.app / web.app link. See `deploy/DEPLOYED.md` + `demo/SUBMISSION.md`.
>
> **Superseded 2026-07-22:** the PutObject-entitlement gap is closed — a
> write-entitled B2 key landed, the live box generated for real, and **133
> objects + 174 `index.jsonl` rows** were written to real B2 with a real reel
> produced (see the 2026-07-22 section at the top). The "offline-degrade because
> the key isn't entitled" state described above is kept for history.

The former 95-blocker — "Genblaze adapter untested vs the real SDK" — is **closed**:
the adapter is verified against the real published Genblaze SDK and contract-tested
in CI. See `feat/genblaze-adapter-contract` (PR).

### Scorecard vs the 4 Devpost criteria
| Criterion | Before | After | Note |
|---|---|---|---|
| Real-World Utility | 8.5/10 | 8.5/10 | consumer + B2B event wedge; unchanged |
| Production Readiness | 8/10 | 9/10 | +SDK contract test; 315 backend passed + 4 skipped + 282 frontend across 39 files (CI on `main`, 2026-08-02); credential-free live-degrade + real-photo ingest; async job submission + optional per-user isolation shipped; playable reels via the stable `/reels/{name}/video` route + a `/reels/{name}/verify` re-verification receipt; drift guarded |
| B2 Storage & Orchestration | 8.5/10 | 9/10 | two real B2 write paths (Genblaze sink + cinemory) + a real queryable `index.jsonl` run index on both fake and B2 adapters |
| Use of Genblaze | 6/10 | 8.5/10 | load-bearing (gen+sink+manifest); sink→store→readback path covered offline, SDK-verified |

> **B2 run-index note:** `B2Storage` now keeps a durable `index.jsonl` catalogue
> (per-put write + query-time reload), so `GET /reels/{name}` / the ProvenancePanel
> work in live mode. It is **code-complete and unit-tested** (multi-instance,
> prefixed); it is **not yet exercised against real B2** — the live box currently
> runs the offline-degrade path because the B2 key in the deploy env is not
> entitled for `PutObject`. A write-entitled key closes that last gap.
> **Superseded 2026-07-22:** that key landed — the run index is now exercised
> against real B2 (133 objects / 174 `index.jsonl` rows; see the top section).
> Kept for history.

A demo video is now committed (`demo/cinemory-demo.mp4`, ~3 min, offline-honest).
Ceiling to 95+ is gated on a write-entitled B2 key + a live-B2 run + hosting the
video.

## Verified against the real SDK
_(originally against genblaze-core 0.3.4 / -s3 0.3.4 / -gmicloud 0.3.2;
re-verified 2026-07-21 against core 0.3.6 / -s3 0.3.5 / -gmicloud 0.3.3 —
same contract, no adapter change needed)_
- `Pipeline().step(provider, model=, prompt=, modality=, **params).run(sink=, timeout=, raise_on_failure=True)` ✓
- `PipelineResult(run, manifest)`; `result.run.steps[-1].assets[0]` ✓
- `Asset` is **URL-addressed** (`url`/`sha256`/`size_bytes`/`media_type`) — no `.read()/.bytes` (old adapter bug, fixed) ✓
- `S3StorageBackend.for_backblaze(bucket, region=, key_id=, app_key=)` reads `B2_BUCKET/B2_REGION/B2_KEY_ID/B2_APP_KEY` ✓
- `ObjectStorageSink(backend, ...)`, `KeyStrategy.{HIERARCHICAL,CONTENT_ADDRESSABLE}` ✓
- `genblaze_gmicloud.GMICloud{Video,Image,Audio}Provider` ✓
- `manifest.verify_hash()` ✓

## Owner action list (all require the owner's own credentials — cannot be faked)
1. Provide `GMI_API_KEY` (GMI Cloud gives first ~270 credits free). **B2 needs no
   `.env` editing** if your canonical Backblaze vars are already exported —
   `B2_APPLICATION_KEY_ID`, `B2_APPLICATION_KEY`, `B2_BUCKET_NAME`, `B2_S3_ENDPOINT`
   are resolved out-of-the-box (region is derived from the endpoint; the legacy
   `B2_KEY_ID`/`B2_APP_KEY`/`B2_ENDPOINT_URL`/`B2_REGION` names still work too).
2. `pip install -e ".[live]"` then `CINEMORY_MODE=live bash demo/capture-demo.sh` — one live reel to B2.
3. Refresh the live Cloud Run revision: **redeploy the latest image** — the code
   now auto-degrades, so this alone makes `POST /reels` return 200 (no creds
   needed to clear the old revision's 500). Attach `GMI_API_KEY` + B2 vars only
   to get *real* live generation. Then optionally map **cinemory.ai** (not yet
   mapped); until then the judge URL is the run.app link.
4. Record the ~3-min video (`demo/video-script.md`).
5. Submit the Devpost form (see `demo/SUBMISSION.md` for every field, incl. model list).

## Premium React frontend (2026-07-04)

A flagship cinematic web client now lives in `frontend/` (Vite · React 18 ·
TypeScript strict · Tailwind · shadcn-style UI · React Query · Zod · Zustand ·
framer-motion). It **replaces the bare `web/` SPA as the product UI** — a
four-step wizard (Photos → Occasion → Generate → Result + Provenance) with a
dark filmic aesthetic, full loading/empty/error/success states, responsive +
accessible, and the complete share feature set preserved.

- The Cloud Run container now serves the **React client too**: the Dockerfile
  builds `frontend/` (Vite) into the image's static dir, so the API + the premium
  UI ship in one container. `web/` is **kept** as the legacy/reference SPA (still
  type-checked, built and audited by the CI `web` job) but is no longer served by
  the container. Firebase Hosting also serves the React client and rewrites the
  API routes (`/health`, `/occasions`, `/reels/**`) to Cloud Run `cinemory`
  (europe-west1) — single origin, no CORS.
- Deploy: `cd frontend && npm run build` → `firebase login` (interactive) →
  `firebase use upgradegr-cinemory` → `firebase deploy --only hosting`. Config in
  repo-root `firebase.json` + `.firebaserc`; details in `frontend/README.md`.
- CI: new `frontend` job (typecheck + vitest + build). 21 frontend tests green;
  `npm run build` clean.

## No live-run results are claimed anywhere without credentials.
