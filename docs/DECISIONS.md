# Decision log

Newest first. Each entry: what we decided, why, and who decided. Proposals waiting for approval live in [`PLAN.md`](PLAN.md) §2, not here.

## 2026-11-14: Accuracy & Corrections, the standards column
- **Decision:** a public page in the newspaper (/accuracy, in the section bar): the figures with what they count and how many, the second opinion (FactsLens alone vs with Nemotron's judge), the three Hostinger directions we combine with where to see each and how it is measured, every correction we made, our blind spots, and our standards. Links to /metrics and docs/EVAL.md.
- **Why:** Hostinger asks for "transparent and measurable" and "your precision and false-positive rate". The newspaper hid the metrics; a standards and corrections column puts honesty on the front of the paper instead.
- **Rule:** a figure without data is not shown; the false-positive rate on the random sample says "not yet" until it exists, with its sample size.
- **Decided by:** team (Sebastiaan).

## 2026-11-14: The public site becomes an old newspaper
- **Decision:** the front page is a newspaper: masthead, the three latest compared stories (latest with a public picture first) with recap, who says what and where they contradict; two "advertisements" in the top-right ear for Ask the Truth and Look for the Truth. Clusters, campaigns, the 3D graph, evaluations and the review queue leave the menu for now; they still work by direct link, and the pipeline overview moved to /pipeline.
- **Why:** the audience is everyone ("the internet was made to connect people"), and a familiar form makes the findings readable without explanation.
- **Privacy kept:** front-page pictures are only ones already public (Telegram channel photos, or the picture a story's own source published), always credited and linked; pictures from individual accounts stay reviewer-only. Fonts are served from our own server, so visitors' browsers do not contact Google.
- **Note for the Hostinger submission:** /metrics is no longer in the menu; link it directly.
- **Decided by:** team (Sebastiaan).

## 2026-11-14: Ask the network, and people go before background work
- **Decision:** a public question box answered by Nemotron from our live data; and while the Lens or Ask answers someone, background Nemotron work pauses.
- **Why:**
  - our findings were only reachable by clicking through pages; a question in plain words reaches everyone;
  - one NVIDIA key, and NVIDIA rejects overlapping requests: without priority, a person's answer collided with the investigator almost every time.
- **Safety:**
  - Nemotron never writes SQL: six fixed, bounded, read-only queries;
  - no tool returns account names; only ids a tool returned can be cited;
  - the same rate limit as the Lens, and the same question within 10 minutes gets the same answer.
- **Decided by:** team (Sebastiaan): "if we lens and ask, we should pause our Nemotron with other requests, this gets priority."

## 2026-11-14: The Lens, a public check for any link
- **Decision:** add a public page where anyone pastes a link (Bluesky, Mastodon, Telegram, or any web article) and gets a plain-language report: who is behind it, whether our network has seen it, what independent news says, how it persuades.
- **Why:**
  - FactsLens served moderators only; swarm graphs exist elsewhere. Linking one post a person actually saw to the network behind it is what we did not find in other tools.
  - It reuses everything we built: the live network (clusters, campaigns, stories), the investigator's tools and its grounding.
  - "The internet was made to connect people": the reader, not only the moderator, should be able to check what reaches them.
- **Safety:**
  - no accusations: four cautious verdicts including "not enough evidence";
  - reports live in memory for 6 hours (shareable by link), nothing is stored in the database or posted;
  - public pages and APIs only, no redirects followed to non-public addresses;
  - rate limits: 6 checks per visitor per 10 minutes, 60 per hour for everyone, within Nemotron's budget.
- **Decided by:** team (Sebastiaan).

## 2026-11-14: Campaign reports instead of the spread forecast
- **Decision:** the spread forecast (M5) is dropped. Nemotron's long-context strength goes into **campaign reports** instead: clusters from the last 24 hours that share at least two accounts form one campaign, and Nemotron reads all of them at once. It reports whether they are one campaign, what it pushes, how it is run, and **which accounts to review first**. That is the moderator value the forecast was meant to give, without a simulation we could not calibrate in time.
- **Why:** on 14 Nov the 219 suspicious/watch clusters of one day formed 30 linked groups. The largest is one begging-scam template sent by 25 accounts, which showed up as 39–40 separate clusters. One report replaces 40 alerts.
- **Cost:** one model call per report, at most one every 15 minutes. First report: 10,745 prompt tokens, 51 s.
- **Decided by:** team (Sebastiaan) agreed to drop the forecast; the campaign design is Claude's.

## 2026-11-14: 72-hour deletion also covers names and investigation evidence
- **Gap found in the ops check:** after 72 hours we removed account ids and post texts, but kept account handles, display names and bios, and the post ids (which contain account ids) inside stored investigations.
- **Decision:** these are now removed after 72 hours too. Investigations keep the report itself; reviews and aggregate statistics stay. Dry run on the live database (rolled back): nothing is older than 72 hours yet.
- **Still on a laptop:** the local stream recordings (`data/recordings/`, git-ignored) hold raw ids and are used for the evaluation replays. Delete them after the event.
- **Decided by:** Claude, as the CLAUDE.md §7 rule requires; flagged here for review.

## 2026-11-14: Mastodon source (the servers on IFTAS's list)
- **Decision:** poll the public local timelines of the 78 Mastodon servers on IFTAS's list every 5 minutes (no login; 59 answered on 14 Nov, about 500 posts/hour in total). Bluesky has suspended 2,508 of the 2,850 listed accounts, but their servers keep running and new accounts appear there (e.g. two-week-old accounts with random-letter names and 1,000+ posts each), so this source sees the network where Bluesky no longer does.
- **One identity per person:** a Mastodon account that is bridged and still active on Bluesky is skipped, because Jetstream already has its posts. The detector also drops the second copy of any post by its original URL (Bridgy Fed records it). First live round: 65 of 412 posts skipped as already on Bluesky.
- **Profiles** come from each account's own server, and its `bot` flag counts as declared automation. Privacy is the same as for Bluesky: keyed-hash IDs, 72-hour retention, and names shown publicly only for accounts on IFTAS's public list.
- **Found while building it:** Bridgy Fed writes `_` in usernames as `-`. Our first lookup missed this, so the IFTAS numbers are corrected to 2,508 suspended / 241 not on Bluesky / 101 active (were 2,333 / 423 / 94).
- **Decided by:** team (Sebastiaan) chose Mastodon as a source; the scope and the identity rule are Claude's, flagged here for review.

## 2026-11-14: Nemotron checks independent news coverage
- **Decision:** the investigator gets a `search_news` tool (Google News search feeds, no key, at most one request every 2 s, results cached). Nemotron chooses the query and the edition for each claim. The team asked for this, pointing out that official news channels can themselves be the propaganda.
- **Google News finds articles; it does not vouch for them.** Every outlet in the results is checked against the propaganda-domain lists. The tool reports the number of distinct outlets, and the prompt tells Nemotron to judge independence by distinct outlets in different countries, never by size or "official" status, and to search each side's edition when a claim is contested between countries.
- **Editions:** 24, each tested on 14 Nov. Chosen to cover the languages the Pravda network targets around us (its subdomains include Finland, Sweden, the Baltic states, Czechia and Slovakia), plus English. Danish has no edition, and the Russian edition mostly returns Russian-language Ukrainian outlets.
- **Not used:** GDELT (rate-limited us with HTTP 429).
- **Decided by:** team (Sebastiaan) asked for the check and the country focus; the source and safeguards are Claude's, flagged here for review.

## 2026-11-14: M3 design choices (Claude, for team review)
- **Jobs 1 and 2 in one investigation:** the report contains the investigator's findings *and* the real-or-staged verdict, so each cluster costs 2–4 model calls instead of two separate pipelines.
- **The model does not see FactsLens's tier or score,** only the raw measurements, so its verdict is an independent second opinion that we can compare with ours (and with reviewers) in M4.
- **Account handles are not sent to NVIDIA;** accounts appear as A1, A2… with age, followers, bio and Mastodon server.
- **Own call budget** (20/min, 300/h) below the free tier's reported ~40/min per key; one key in use until key pooling is confirmed allowed.
- **Linked pages are fetched by our server** with a guard against internal addresses (SSRF), size and type limits.
- **Video goes to the model as a short re-encoded clip** (first 20 s, 2 fps, 320 px), since the API accepts video directly.

## 2026-11-14: M2 design choices (Claude, for team review)
- **Public vs reviewer view:** the public sees each cluster's shared message, signals and aggregate account statistics; account names and individual posts need the reviewer token (`REVIEWER_TOKEN` in `.env`). Follows CLAUDE.md §7 ("show content only when the reviewer needs it").
- **Coordination alone is not suspicious:** a share button's pre-filled headline coordinates people too. "Suspicious" needs account or provenance evidence on top of coordination.
- **Disclosed bots get their own tier** ("declared automation") instead of "suspicious"; provenance evidence overrides it.
- **Hosting:** the VPS template ("Ubuntu 24.04 with Docker and Traefik") already runs Traefik on 80/443, so the app registers with it via labels instead of shipping Caddy.
- **Jetstream:** all four public servers are configured; the ingest rotates on stalls (both us-east servers stalled at the same stream position on 14 Nov).

## 2026-11-14: M1 started; sources are pluggable; Telegram and Pravda added
- **Decision:** start M1 with D1–D9 as written in PLAN.md §2. Every data source implements one `Source` interface and produces the same `Event` record, so platforms plug into one pipeline. Bluesky is the live stream; **Telegram channel pages and the Pravda sites are added as upstream sources** (to trace laundered content back to where it came from).
- **Other platforms (checked 14 Nov, details in CLAUDE.md §9):** X is pay-per-use ($0.005 per post read), Reddit blocks unauthenticated access, Instagram has no official way to read arbitrary public posts, YouTube's API allows 100 searches/day. None are added now. No scraping around platform blocks.
- **Recording:** a local recorder saves the stream to `data/recordings/` (git-ignored) because Jetstream only replays about 36 hours. Recordings and the 24 h Kafka topic hold raw account IDs; keyed hashing applies to what we keep in PostgreSQL. Delete the recordings after the event.
- **Deploy detail (D1):** `infra/deploy.sh` will copy the committed tree over SSH and build on the VPS, so the VPS needs no GitHub credentials.
- **Decided by:** team (Sebastiaan); the recording and deploy details are Claude's, flagged here for review.

## 2026-11-13: No `.env` template in the repo
- **Decision:** each person creates their own `.env`; the repo has no `.env.example`, and the README doesn't explain the settings.
- **Decided by:** team (Sebastiaan).

## 2026-11-13: Project name
- **Decision:** the project is called **FactsLens**, tagline *"See who's really behind the post."* The Python package is `factslens`.
- **Why the tagline:** it echoes Hostinger's "Trust the source" wording ("who is really behind what they're reading") and makes clear we detect coordination, not just fact-check claims.
- **Decided by:** team (Sebastiaan) chose the name; the tagline is Claude's suggestion, easy to swap.

## 2026-11-13: Milestone hand-off
- **Decision:** after each milestone Claude summarises what works, what doesn't and the next step, then continues without waiting. Anything that costs money or is hard to undo still needs the team's OK. M1 starts only after the team approves D1–D9 in PLAN.md §2.
- **Decided by:** team (Sebastiaan).

## 2026-11-13: Service stack
- **Decision:**
  - **Must-haves:** the Hostinger VPS (app runs there) and NVIDIA Build (Nemotron 3.5 Super VL).
  - **Kept for the Aiven prize and real work:** Aiven PostgreSQL + Kafka. Kafka is the first thing to cut if time gets tight; Postgres would then move to the VPS.
  - **Not used:** Hostinger AI Router (kept only as a possible backup), Verda (no GPU work left: the simulation runs on CPU, Nemotron is hosted), ClickHouse, Valkey, OpenSearch, Hermes/Oxylabs.
- **Decided by:** team (Sebastiaan).

## 2026-11-13: Nemotron gets four jobs; the demo shows it at every step
- **Decision:** Nemotron 3.5 Super VL does four jobs (PLAN.md §1):
  1. investigator agent (images, video, websites, domain age, techniques, provenance);
  2. false-positive judge (real crowd vs staged);
  3. red-team generator of synthetic test campaigns;
  4. audience modelling for the spread forecast.

  Plus a feedback loop from reviewer decisions into the prompts.
- **Why:** NVIDIA scores whether Nemotron is central and whether its output is measured and improved. Each job has its own number on the metrics page.
- **Consequences:**
  - Jobs 1–3 sit in P0 milestones (M3–M4).
  - Job 4 is P1 (M5), after the metrics are safe.
  - The forecast is calibrated on observed reposts and reported with its measured error.
- **Decided by:** team (Sebastiaan).

## 2026-11-13: Keep Aiven, limited to Kafka + PostgreSQL
- **Decision:** use Aiven for Kafka and PostgreSQL only. ClickHouse and Valkey are not planned.
- **Why:**
  - a separate prize (Best Use of Aiven);
  - frees VPS memory;
  - Kafka enables replay for evaluation and buffers slow Nemotron calls.
- **If time gets tight:** Aiven is the first thing to cut; the main challenge works without it.
- **Decided by:** team (Sebastiaan).

## 15 Nov: The Puppet Post, at thepuppetpost.tech

**Decision:** the newspaper is renamed from The Facts Lens to The Puppet Post, and it is served at https://thepuppetpost.tech/ (the VPS hostname keeps working).
**Why:** we do not rule on facts; we show who is behind a post, whether a swarm pushes it and how it persuades. "The Puppet Post" says that, and fits "See who's really behind the post."
**How:** every page, title and Nemotron prompt says the new name; texts Nemotron stored before the rename are shown with "FactsLens" read as "our detector" (Jinja finalize), and generic campaign titles ("FactsLens campaign report") are named by their kind. The code name `factslens` (package, services, cookie, crawler User-Agent) stays. The domain has its own Traefik router and certificate, so a failed certificate request there cannot affect the VPS hostname.

## 15 Nov: anyone may review; visitors are counted apart

**Decision (team):** for the judging day nobody needs a reviewer key: every visitor can confirm, mark a false alarm or start the random sample.
**Safeguards:** visitors' reviews are stored with `by_visitor` (migration 013). They are shown on the Accuracy page as their own line, but never enter our precision and false-positive figures and never reach Nemotron's prompt (the feedback examples use the team's reviews only); visitors' free-text notes are not stored. Account names, posts and pictures of non-public accounts stay team-only, as before. At most 120 visitor reviews per network address per 10 minutes. The team login still exists (unlinked) so the team's own reviews keep counting.

## 15 Nov: security pass

SSH is key-only (`PasswordAuthentication no`, `PermitRootLogin prohibit-password`; 12 failed password attempts in the 24 hours before). Every HTML page hands the browser its visitor cookie, so a Look-for-the-Truth or Ask request without one comes from a script: at most 3 per network address per 10 minutes, so one script can no longer use up the hourly budget everyone shares. Checked and fine: no secrets in git history, no known vulnerable dependencies (pip-audit), output escaped and links limited to https, the fetcher refuses private addresses on every redirect, cookies HttpOnly/Secure/SameSite, only ports 22/80/443 open, Traefik dashboard off.

## 16 Nov: the paper edition goes live

**Decision (team):** after Junction the live site keeps only the newspaper: the compared stories (Front Page, Contested Stories, How We Work). Swarm detection, Look for the Truth, Ask the Truth, The Network and Accuracy & Corrections are switched off; their code stays, and `infra/deploy.sh` brings the full edition back.
**Why:** cost. Reading all of Bluesky through Kafka took about 2.5 GB of memory and 75% of the Nemotron calls; the paper edition needs about 0.7 GB and no database, so a smaller VPS (or free static hosting later) will do.
**How:** `python -m factslens.paper` compares up to four stories every 15 minutes (the full edition picked two) and writes static pages with the full edition's own templates; nginx serves them. The full edition's last 48 hours of stories were imported, without their social-media parts, so old story links keep working. A fluid newspaper grid places the stories in reading order without white gaps.

## 24 Nov: the paper edition moves to GitHub Pages

**Decision (team):** the paper edition runs as a GitHub Actions job every 15 minutes and is served by GitHub Pages at thepuppetpost.tech; the VPS (paid until 13 Dec) is no longer needed.
**Why:** free for a public repository, with no charge per deploy. Netlify was considered and rejected: its free plan allows about 20 production deploys a month; the paper needs about 2,900.
**How:** `.github/workflows/paper.yml` runs `python -m factslens.paper --once` with the NVIDIA key from a repository secret and publishes `data/paper/site`. The stories and the built pages are carried between runs in the Actions cache (so stories are now kept 3 days, not 7); the first run starts from a copy of the VPS paper. The public propaganda lists are fetched once a week.

## 1 Dec: the Pages deploy gets its own job and one retry

**Decision:** `paper.yml` builds in one job and deploys in a second (`needs: paper`), as GitHub's Pages template does; a failed deploy is tried once more after a minute.
**Why:** 5 of the first 20 runs (24 Nov – 1 Dec) failed in the deploy step alone: four times GitHub could not yet find the artifact uploaded a second earlier ("No artifacts named github-pages"), once the Pages API answered 500. The build, the cache and the upload had all worked; the site just stayed on the previous run's pages until the next run.
**Also found:** the schedule asks for a run every 15 minutes, but GitHub started only 20 runs in those 7 days, one every 4 to 9 hours. **Decision (team):** about 3 updates a day is enough, so the paper keeps GitHub's own schedule and gets no outside trigger.
