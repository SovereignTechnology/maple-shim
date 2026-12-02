# maple-shim (deployed 2026-08-23, became the key broker 2026-09-01)

The single holder of the Maple API keys, in front of maple-proxy. Originally
just an audio adapter; it now also brokers credentials and fails over between
the Max and Pro plans.

- Runs as the Kata VM `maple-shim` on port 8176 (2026-08-30 cutover; its address
  is in `kata/host-workloads.tsv` in sovtech/platform, a private repo, like the
  other `sovtech/*` repos named here). The script lives in the
  image built from this directory's `Dockerfile` — editing
  `/usr/local/bin/maple-shim.py` on the host now changes nothing.
  **No docker is needed (dockerd stays disabled on ubuntu-server):**
  [`build-image.sh`](build-image.sh) does a full base rebuild — it pulls
  the pinned `python:3.15-slim` by digest (`BASE_TAG`/`BASE_DIGEST`; the fleet
  Renovate job watches that pin and opens an MR here when upstream rebuilds the
  tag or Python moves on: merge, rebuild, deploy as below), adds
  `maple-shim.py`, squashes the rootfs to ONE OCI
  layer, writes the OCI layout by hand and `ctr images import`s it (the
  ci-runner method). Run it as root on ubuntu-server. `keys.env` and `tokens`
  are bind-mounted from the host, so the image holds no secret.
  Deploy: run `build-image.sh` (imports `docker.io/kata/host-maple-shim:<tag>`),
  snapshot the rollback (`ctr -n default image tag docker.io/kata/host-maple-shim:migrated
  docker.io/kata/host-maple-shim:pre-<change>`), retag the new build
  (`ctr -n default image tag --force docker.io/kata/host-maple-shim:<tag>
  docker.io/kata/host-maple-shim:migrated`), then `systemctl restart kata-maple-shim`.
  Rollback: retag `:pre-<change>` back to `:migrated` and restart. (The 2026-09-25
  deploy used the earlier one-layer method; its rollback is `:pre-failover`.)
- Published on the private network by Caddy over HTTPS with a local CA
  (`caddy/services.tsv` in sovtech/platform, row `maple-shim`). Below,
  `<shim-url>` is that address and `<shim-vm>` is the VM's own.

## Why it holds the keys

The Maple key used to live in six places across four hosts — opencode on two
laptops, openclaw on booty, ourtranslate, plus a ccr config and a
maple-fusion `.env`. Clients now present a **per-client token** from
`/etc/maple-shim/tokens` and the shim swaps it for the real key, so revoking
one machine does not mean re-keying the rest, and a leaked client config leaks
a token rather than the account.

Keys are delivered by systemd `LoadCredential=` from `/etc/maple-shim/keys.env`
(0600 root). www-data never gets a readable copy on disk.

    /etc/maple-shim/keys.env    MAPLE_KEY_MAX=... / MAPLE_KEY_PRO=...   0600 root
                                MAPLE_LOGIN_<TIER>_EMAIL|_ID, _PASSWORD  (transcription, below)
    /etc/maple-shim/tokens      "<token> <label> [flag...]" per line, on mtime
    /var/lib/maple-shim/state.json   quota latch (StateDirectory=)

`MAPLE_SHIM_STRICT=1` rejects unknown tokens and logs the caller's IP. It is
**on** (2026-09-01), so every client must hold a token from the table above.

### Transcription needs an account login, not a key (since 2026-11-10)

The enclave serves `POST /v1/audio/transcriptions` only to a **logged-in user
JWT on a paid plan**. An API key gets `403 transcription_app_only` (enclave
source, `web/openai.rs` `transcription_access`), so no key can do it. For this
one route the shim authenticates as a Maple **account** instead, read from
`keys.env` per tier:

    MAPLE_LOGIN_MAX_EMAIL=...     or  MAPLE_LOGIN_MAX_ID=<uuid>   (a private account has no e-mail)
    MAPLE_LOGIN_MAX_PASSWORD=...
    MAPLE_LOGIN_PRO_EMAIL=...     or  MAPLE_LOGIN_PRO_ID=<uuid>
    MAPLE_LOGIN_PRO_PASSWORD=...

A tier needs a password and exactly one of `EMAIL`/`ID`. An incomplete tier is
skipped with a log line and never half-used. Having no logins at all is not
fatal: transcription then goes out with the key as before, and the enclave
refuses it. The startup log line `loaded logins for tiers: …` says which
tiers loaded. The shim sends the login to maple-proxy as
`X-Maple-Login-{Email|Id,Password}` headers (the proxy's
`transcription-session.patch` logs in and strips them), exactly the way it
hands over a key everywhere else.

Login mode is **deliberately separate from the chat latch**: a transcription
refusal says nothing about chat quota, so it never writes `state.json`. It keeps
its own in-memory cooldown instead. Max is tried first. Refusals of `401 402 403
429 502 503` move to the other account (`503` = that account already has a
transcription running). `400` and `504` do not: the request is at fault, or
the audio may already have been processed and a replay would bill it twice.
`401 402 403 429` also cool the account for `MAPLE_COOLDOWN_SECONDS`, which ranks
it last, not never. Passwords are redacted from the log and from any error
body relayed to a client (keys too, since 2026-11-16).
Rotating a login works like rotating a key: `keys.env`, then restart.

### Why keys.env and not the bw-agent broker

`keys.env` is the runtime source of truth and stays that way. The bw-agent
broker (`secret-run`/`secret-store`, Bitwarden `shared` collection) exists only
on **latitude** — ubuntu-server has no broker, no `/etc/bw-agent`, and no unit.
Standing one up here would give the host that runs all 24 Kata VMs unattended
boot-time access to the *entire* `shared` collection, purely to fetch two keys.
That is a strictly worse blast radius than one 0600 root file holding exactly
those two keys, so it was rejected deliberately — do not "finish the migration".

Both keys ARE in the vault as `maple-api-key-max` / `maple-api-key-pro`
(stored 2026-09-01), but as the durable record for recovery and rotation, not
as a runtime dependency. Rotating a plan key means: update the vault item,
update `keys.env`, `systemctl restart maple-shim`. Clients are untouched —
that is the whole point of the token indirection.

## Quota failover

The healthy tier whose quota **resets soonest** is used, so the balance that is
about to expire is spent before one that was just refreshed. Max resets on the
**1st** and Pro on the **15th**: on the 2nd of a month Pro is nearer (the 15th
vs the 1st of next month), on the 20th Max is (the 1st vs the 15th). The order is
recomputed on every request, so it flips by itself at each reset. A tier that is
latched or cooling down is still ranked below a healthy one.

The reset days are overridable with `MAPLE_RESET_DAY_MAX` / `MAPLE_RESET_DAY_PRO`
(default `1` / `15`, valid `1`–`28`); a bad value is logged and ignored. Each
tier's upcoming `next_reset` is reported by `/health`.

**Failing over and latching are separate decisions, and that separation is the
whole design.** *Any* refusal moves to the next tier. Only a refusal we can
attribute to quota writes an exhaustion latch.

- **Failover** on any upstream error — any HTTP status, and transport failures
  too. Cost of being wrong: one extra round trip on a request that had already
  failed.
- **Latch** only on `402`, `429`, or a `403` carrying one of `QUOTA_MARKERS`
  (`usage limit`, `token limit`, `quota`, `insufficient credit`). `403` alone is
  not enough, because a rejected key is also a `403`. Cost of being wrong: a
  credential failure reported as a billing one, in `/health` and over Signal,
  until the tier's reset day.

`401` is deliberately **not** a latching signal even though a spent plan is the
likeliest cause of one here — see below.

### What exhaustion actually looks like (measured 2026-09-20)

A spent Max plan refuses `/v1/chat/completions` with a bare
`401 {"status":401,"message":"Unauthorized"}`, streaming or not, **while
`/v1/models` and `/v1/embeddings` keep answering 200 on the same key.** There is
no `403`, no marker string, and nothing to distinguish it from a revoked key
except that the key demonstrably still works elsewhere.

This is why the endpoint went down rather than failing over. The original rule —
fail over only on `403` + `usage limit`, re-raise everything else — could not
match it, so every request hard-failed on Max, Pro was never tried, no latch was
written, and **nothing was logged at all**. `active_tier` therefore never changed,
so booty's Signal watcher stayed silent too. The enclave's *other* exhaustion
error, `Free tier token limit exceeded` (fired above 20k input tokens once an
account drops to free-tier behaviour), was missed by the same rule.

A tier that refuses for an unattributable reason gets a **cooldown**
(`MAPLE_COOLDOWN_SECONDS`, default 900) instead of a latch: demoted, retried
soon, and never described as "exhausted".

### Ordering and self-healing

`_tier_order()` ranks tiers healthy → cooling down → latched, then prefers the
soonest-to-reset among equal health. `TIER_ORDER` is only the stable tie-break
for two tiers that reset on the same day. Every configured tier is still
*attempted*, so a stale latch or cooldown heals itself rather than locking you
out.

Max resets on the **1st**, Pro on the **15th**, so a latch is not a timer: it
expires at the next occurrence of its own reset day. A latch cleared too early
(their reset timezone need not match ours) costs one wasted round trip.

**`/v1/models` answers on a spent key, so a 200 from it is not evidence of
health** and must never clear a latch — `_call(..., consumes_quota=False)`.
opencode's `maple-sync.ts` polls it on every startup, so without that guard one
catalogue refresh silently un-latches a spent tier.
**`/v1/embeddings` is the same** (it answers on a spent key too): only
`/v1/chat/completions` counts as evidence. It shares the chat route, so the guard
is `consumes_quota = (path == "/v1/chat/completions")`. Found in review 2026-09-25;
it only bites with **both** tiers latched (month's end), when Max is tried first
and an embeddings 200 would clear its latch. Tests 4c/4d cover it and fail on the
code without the guard.

Failover only happens before the response starts: urllib raises on a non-2xx
before any byte reaches the client. Once an SSE stream has begun, that request
is committed to its tier.

### Tests

`./tests-failover.sh` runs the real script against a stub enclave on loopback
with fake keys — no credentials, no network, no fleet access. It covers all of
the above, including the 401 case verbatim. Against the pre-2026-09-20 code it
fails 12 of 14. It pins the reset days through the environment so the ordering
is deterministic on any day, and test 7 covers the nearest-reset selection.

`python3 test_order.py` unit-tests the selection rule directly (nearest reset
wins, a latched or cooled tier sorts last, `TIER_ORDER` tie-breaks), with no
process or network at all.

`./tests-login.sh` covers transcription login mode the same way: a stub enclave
that refuses API keys like the real one and echoes passwords back. It checks
which refusals fail over and which cool an account, that the chat state is
untouched, the no-logins fallback, a half-set tier, and that neither the log nor
a relayed error body carries a password or key. `python3 test_logins.py`
unit-tests the `MAPLE_LOGIN_*` parsing and the body redaction. Run all four in a
Kata VM (`kata-run --cwd maple-shim -- …`), never on a laptop.

## Deploys

- **2026-12-02 — fresh base, same code.** `build-image.sh` at main `a77e65e`:
  `python:3.15-slim` `sha256:08a4c22c…` (Renovate !12), Python 3.15.2, Debian 13;
  `maple-shim.py` unchanged (sha256 `0cd59f88`). `refresh-layer.sh` added one layer
  (`libzstd1` 1.5.7+dfsg-1+deb13u1, `login.defs` and `passwd` 1:4.17.4-2+deb13u1; the
  base already carried the `openssl`, `libc6` and `zlib` fixes of the 11-16 layer):
  `docker.io/kata/host-maple-shim:repo-20261201-refresh` (`sha256:d4c98925…`).
  `build-ca-layer.sh`: neither eMudhra root. Switched 01:47Z by a guarded retag, one
  restart: up in 29 s, no restarts, guest `maple-shim.py` sha256 `0cd59f88` = this
  repo's, `/health` ok with both transcription logins configured. A probe through the
  shim to the enclave with a short-lived token (on the new proxy, 0.5.1):
  `/v1/models` 200, `/v1/embeddings` 200 at 768 dimensions. Rollback: `ctr -n default
  image tag --force docker.io/kata/host-maple-shim:pre-repo-20261201
  docker.io/kata/host-maple-shim:migrated`, then restart (`ec957d0e`, the 11-16 build).
- **2026-11-16 — from git again: login mode, redaction, fresh base.** `build-image.sh`
  at main `2729e6f` (full base rebuild, `python:3.15-slim` `sha256:65a65fc7…` from
  Renovate !7, Python 3.15.2) gave `host-maple-shim:repo-20261116` (`5a1ed50f`). The
  base still had `zlib1g …-1+b1`, so `refresh-layer.sh` added one layer
  (`+deb13u1`, the fix the live image already had):
  `docker.io/kata/host-maple-shim:repo-20261116-refresh` (`sha256:ec957d0e…`).
  `build-ca-layer.sh`: neither eMudhra root. Tests first (Kata, CPython 3.15.2):
  `test_order` 6/6, `test_logins` 8/8, `tests-failover.sh` 19/19, `tests-login.sh`
  26/26. Switched 04:37Z by a guarded retag: up in 31 s, guest `maple-shim.py`
  sha256 `0cd59f88` = this repo's. A TTS→STT round trip through the shim with a
  throwaway token returned the spoken sentence. Rollback:
  `ctr -n default image tag --force docker.io/kata/host-maple-shim:pre-repo-20261116
  docker.io/kata/host-maple-shim:migrated`, then restart (`b467d484`, the 11-10 build).
- **2026-11-10 — transcription account login** (recorded 2026-11-16: the source
  stayed in ubuntu-server `/root/staging/maple-shim-login/` until then).
  `shim-derive-build.sh` swapped only `maple-shim.py` into the deployed
  `:refresh-20261110` image (`d0bb293b`). The result,
  `docker.io/kata/host-maple-shim:login-20261110` (`sha256:b467d484…`), was retagged
  `:migrated` and the unit restarted 07:18Z. Rollback then: `:pre-login-20261110`.
  `MAPLE_LOGIN_{MAX,PRO}_*` were added to `keys.env` the same day.
- **2026-11-06 — Python 3.15.** Full base rebuild from `python:3.15-slim`
  (index `sha256:e97b88e4…`, Python 3.15.2, Debian 13) by `build-image.sh`
  (Renovate !3), imported as `docker.io/kata/host-maple-shim:py315` and retagged
  `:migrated` (`sha256:429537d9…`); `build-ca-layer.sh` found neither eMudhra root.
  Before the switch both suites passed on CPython 3.15.2 in a Kata VM (`test_order.py`
  6/6, also with `-W error::DeprecationWarning`; `tests-failover.sh` 19/19).
  Verified `/health` status ok, strict, `active_tier: max`; unauthenticated chat and
  speech 401, unknown path 404. Rollback: `ctr -n default image tag --force
  docker.io/kata/host-maple-shim:pre-py315 docker.io/kata/host-maple-shim:migrated`,
  then restart (`:pre-py315` = `sha256:fc43a1a2…`, the raw-audio build on 3.14.8).
- **2026-10-02 — Transport V2 raw-audio handling.** Full base rebuild by
  `build-image.sh`, imported as `docker.io/kata/host-maple-shim:rawaudio` and
  retagged `:migrated` (`sha256:fc43a1a2…`). Rollback:
  `ctr -n default image tag --force docker.io/kata/host-maple-shim:pre-rawaudio
  docker.io/kata/host-maple-shim:migrated`, then restart
  (`:pre-rawaudio` = `sha256:4cba4834…`, the nearest-reset build).
- **2026-10-02 — nearest-reset selection.** Full base rebuild from
  `python:3.14-slim` (index `sha256:0741d101…`, Python 3.14.8) by
  `build-image.sh`, imported as `docker.io/kata/host-maple-shim:nearest-reset`
  and retagged `:migrated` (`sha256:4cba4834…`). Rollback:
  `ctr -n default image tag --force docker.io/kata/host-maple-shim:pre-nearest-reset
  docker.io/kata/host-maple-shim:migrated`, then restart. Verified `/health`
  `active_tier: pro` and a real chat call served by Pro.
- **2026-09-25 — failover detection.** One-layer rebuild over the running
  image, imported `:failover` then retagged `:migrated` (`sha256:ea252f30…`).
  Rollback `:pre-failover`.

## Notification

booty polls `/health` every 2 minutes (`maple-tier-watch.timer`) and sends a
Signal message via `/etc/nut/ups-alert.sh` when `active_tier` changes. Pull,
not push: signal-cli's JSON-RPC is loopback-only on booty and owned by
openclaw-gateway, so this needs no inbound listener there and no credential on
ubuntu-server.

## Endpoints

- `GET  /health` — active tier, and per-tier `configured`, `exhausted`,
  `exhausted_at`, `resets`, `cooling_down`, `cooldown_until` and `last_error`
  (the upstream status and first 200 bytes of its message). No secrets.
  `resets` is reported whenever `exhausted_at` is set, not only while latched.
  `transcription` has per-tier `login_configured` and `cooling_down` for login
  mode (booleans only).
- `GET  /v1/models`
- `POST /v1/chat/completions` — streaming and non-streaming. SSE is relayed
  chunk by chunk under chunked transfer encoding; the body is forwarded as raw
  bytes so provider-specific JSON fields survive.
- `POST /v1/embeddings`
- `POST /v1/audio/speech` — OpenAI TTS request in, raw audio bytes out. Forces
  model `voxtral-tts`; maps OpenAI voice names (alloy, nova, ...) to Maple
  voices; native Maple voice names pass through. Maple 0.4.x / Transport V2
  answers with the audio directly, honouring `response_format` (`audio/mpeg`,
  `audio/wav`, ...), and the shim relays it. A legacy `{content_base64,
  content_type}` JSON body is still decoded, so the shim works against both
  proxy generations.
- `POST /v1/audio/transcriptions` — OpenAI multipart in, OpenAI JSON out.
  Forces `whisper-large-v3`. A JSON body is passed through as the native Maple
  contract instead. A token client's request authenticates as an account login
  (see "Transcription needs an account login"); a relay-key client's request
  goes out with its own key, as before.

Point any OpenAI-compatible client at `<shim-url>/v1` with its
per-client token. Audio endpoints need the paid Maple tier.

**Audio requires the patched maple-proxy image** (`maple-proxy/` in this repo):
stock upstream 404s both audio paths at every version, so an unpatched proxy
makes every audio call here fail with a relayed 404, while chat keeps working.

## Token flags

A third-and-later field on a `tokens` line is a flag for that client.

- `native-audio` — re-wrap the audio in the legacy `{content_base64,
  content_type}` JSON envelope that Home Assistant's `maple_tts` expects (it
  does its own base64 decode and cannot parse raw audio). Maple 0.4.x no longer
  emits that envelope itself, so the shim synthesises it from the raw bytes;
  against a legacy proxy that still returns the envelope, it passes it through.
  `X-Maple-Native-Audio: 1` does the same per request. Key injection, quota
  failover and the latch all still apply.

## Clients

| client | endpoint | notes |
|---|---|---|
| opencode (latitude, laptop2) | `<shim-url>` | token in `auth.json` |
| openclaw (booty) | `127.0.0.1:18080` → socat → `<shim-url>` | `maple-shim-tunnel.service` |
| ourtranslate | `<shim-vm>:8176` | chat + `TTS_BACKEND`/`STT_BACKEND=maple` |
| home-assistant | `<shim-vm>:8176/v1` | `native-audio`; `maple_tts` + `maple_stt` + `llama_conversation` |
| sovtechpro[bot] broker (booty) | `127.0.0.1:18080` → socat → `<shim-url>` | token label `sovtech-bot`, sealed on booty as `sovtech-bot.maple-key`; only the broker holds it, the bot's front doors and Maple coding jobs reach Maple through the broker |

Home Assistant was found on 2026-09-02 holding a **raw Pro key** and pointing
straight at maple-proxy — outside the shim, so it had no failover and simply
broke when Pro hit its usage limit. Its config lives in a container volume
(`home-assistant/data/config/{configuration,secrets}.yaml`), which is why it was
missed in the first inventory: grepping the laptops and booty cannot see it.

HA holds Maple credentials in **two** places, and both had the raw Pro key:

- `secrets.yaml` → `maple_api_key`, used by `maple_tts` + `maple_stt`.
- `.storage/core.config_entries` → the `llama_conversation` entry (a HACS
  component, "Generic OpenAI"), which is the LLM behind the **Maple** assist
  pipeline (`stt=maple_stt`, `tts=maple_tts`, conversation =
  **`deepseek-v4-1-flash`** since 2026-10-29; `glm-5-3` 2026-09-13 → 10-29,
  `deepseek-v4-flash` before that). Restoring the audio routes alone
  would have left the pipeline mute anyway, because its brain was 403ing.

That entry is edited by stopping HA, rewriting the JSON, then starting it —
HA rewrites `.storage` on shutdown, so editing it live loses the change. Under
Kata the stop has to be `systemctl stop kata-home-assistant`: the image's s6
`finish` script halts the whole VM when HA core exits, so there is no window
inside the guest. With the VM down the edit is host-side on a guest-writable
volume, so open every path component `O_NOFOLLOW`, require a regular
single-link file, and write a backup plus a temp file through the directory fd
with `O_EXCL`, then rename (done that way 2026-10-29, ~85 s downtime). Note
`port` is stored as a **string**: writing an int makes the component fail setup
in `format_url` with no useful message.

### Changing the conversation model

The field is `subentries[].data.huggingface_model` (`const.py:90` defines
`CONF_CHAT_MODEL = "huggingface_model"`). It reaches the wire as the request
`model` via `entity.py:695` → `generic_openai.py:108` → `:121`. Set the
subentry `title` to the same value: it drives the device and entity friendly
names (`entity.py:655-660`). Nothing else needs touching.

**Do not rename the entity_id, and do not expect it to follow.** It is
`conversation.deepseek_v4_flash_deepseek_v4_flash` and it will keep that name
forever, because `_attr_unique_id = subentry.subentry_id` is a ULID — the
registry is keyed on that, not on the model string. It looks wrong and it is
deliberate: the **`Maple` assist pipeline binds that entity_id**
(`.storage/assist_pipeline.pipelines`) and the recorder history in
`home-assistant_v2.db` is keyed on it, so renaming would mute the voice
pipeline and orphan the history for a cosmetic gain. `original_name` and the
device name in `core.{entity,device}_registry` also stay at the old value after
a restart; they are display-only.

### GLM landmine: never send `enable_thinking: false` from HA

Measured against the shim on 2026-09-13, with an HA-shaped assist request:

| request | reasoning lands in | spoken text |
|---|---|---|
| default (what HA sends) | nowhere — 0 chars | clean answer |
| `chat_template_kwargs: {enable_thinking: false}` | **`content`** | *"The user wants to know if the nursery air conditioner is on… Let me use the HassGetState tool"* |

`enable_thinking:false` does not stop GLM reasoning, it **relocates the chain
into `content`** — and `content` is exactly what `maple_tts` speaks aloud. It
arrives without `<think>` tags, so the component's `thinking_prefix` /
`thinking_suffix` stripping does not catch it. `llama_conversation` sends no
`chat_template_kwargs` at all, so the default path is safe; the hazard is only
if someone adds one. The same applies to `reasoning_effort` on GLM — see the
measurements in `~/.config/opencode/opencode.jsonc:307-313`.

Second-turn latency (the reply that gets spoken, median of 3):
`glm-5-3` 4.0s [4.0–4.4] · `glm-5-3-flash` 4.5s [3.3–8.3] ·
`deepseek-v4-flash` 5.2s [4.1–8.1]. Both GLM variants tool-called correctly and
neither leaked reasoning at default settings. `glm-5-3` was chosen for the
tightest spread. Note `glm-5-3-flash` exists on the enclave but postdates the
2026-09-02 catalogue refresh in `opencode.jsonc`.

**2026-10-29: switched to `deepseek-v4-1-flash`** (Cameron: "make the new
deepseek the main one"). Re-measured from inside the HA guest with HA's own
token, streamed like `llama_conversation` (`enable_streaming: true`), system
prompt + `HassTurnOn`/`HassTurnOff`/`GetLiveContext` tools, full two-turn round
trip, 3 runs each:

| model | state question | turn-on command | tool calls | reasoning in `content` | max completion tokens |
|---|---|---|---|---|---|
| `glm-5-3` | 11.8 s [10.9–21.1] | 16.8 s [5.4–27.4] | well-formed | none | 208 |
| `deepseek-v4-1-flash` | 0.8 s [0.6–1.6] | 1.6 s [1.3–1.8] | well-formed | none (0 reasoning chars streamed) | 44 |

`max_new_tokens` stays 512 (>10× headroom). The entity_id rule above still
holds: it is still `conversation.deepseek_v4_flash_deepseek_v4_flash`, which by
coincidence now names roughly the right model again.
