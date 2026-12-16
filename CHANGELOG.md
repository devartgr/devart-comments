# Changelog

## 1.2.0 — 2026-12-16

- Documents host (Comments side): `DocumentsContextAccess` / `DocumentsAccessService`
  (ACL mirrors Rating Documents soft-dependency + core `#__categories`),
  `DocumentsItemUrlResolver`, `DocumentsAuthorNotifier`, settings `enable_documents`
  (default Off), category denylist, admin/module context options, and languages
- Keep `enable_documents` Off until the thin plugin in `devart-documents` ships and
  pair-QA passes
- Fix Documents admin/CLI URLs (`DocumentsAdminFrontendUrl`) so purge/email links
  match Documents SEF (single-document menu, category menu, root menu + category
  segment); stop `/administrator` from poisoning `SiteRouteAbsolute` joins
- Batch `filterViewableDocumentIds` + Documents exclusion catid preload
- Re-check context/exclusions/ACL before author and subscriber notification mail
- Gate `CommentsRenderer::count` / `counts` and `countPublishedByItems` on
  `isContextEnabled`
- `SiteRouteAbsolute` collapses only a duplicated live-site subdirectory (keeps
  valid `/docs/docs/…`); Documents admin URLs use `stringURLSafe` aliases and
  prefer Documents `routing_menu_item`
- Author/subscriber mail: reject blocked users; refresh registered email; author
  jobs re-check ACL at send time like subscribers
- Skip Documents exclusion catid preload when the denylist is empty
- Author mail send-time: same parent-thread visibility as subscribers; re-check
  `notify_item_author` and current item owner
- Sync SMTP fallback re-runs subscriber/author resolve gates so registered mail
  never goes to a stale subscription address
- Settings UI: exclusions live under each enable switch (showon); new Comment
  tab for who can comment / guest / list / sort / max length
- Clearing all exclusion categories on save now persists empty (KDC-120-02);
  denylists stay when the host switch is Off or the host is not installed
- Guest OTP UX: after Send code, Verify is the primary action; Send becomes a
  quiet Resend (Enter submits Verify)
- Guest OTP Resend: re-show and refresh reCAPTCHA / Turnstile when a new token
  is required (CAPTCHA was hidden after the first successful send; expired
  tokens no longer fail silently without a widget)
- Guest OTP: clear CAPTCHA token after a successful send so Resend never posts
  the already-consumed reCAPTCHA / Turnstile response

## 1.1.6 — 2026-12-15

- Login return URL uses the host page (`data-login-url` / request `return`) with
  `Uri::isInternal` — not the `formState` JSON endpoint (audit KDC-03)
- `formState` and `powChallenge` coerce `item_id` through an INT filter so
  `item_id[]` returns JSON instead of HTTP 500 (audit DC-01)
- Installer recovery `CREATE` for reports includes `dedupe_hash`; guarded
  `ALTER` repairs missing column/index on update; open-report hashes are
  backfilled (1.0.65 logic) before `UNIQUE` (audit KDC-01)
- Guest session token hash migration checks `Extension::store()` inside a DB
  transaction and mutates a cloned params Registry so a failed store cannot
  leave `guest_session_token_v2` for a later migration to persist (audit KDC-02)

## 1.1.5 — 2026-12-14

- Relicensed first-party code to GNU GPL version 3 or later (`GPL-3.0-or-later`)
- Ship the full GPL-3.0 license text in the repository, package ZIP, and every inner extension ZIP
- GitHub repository renamed to `devart-comments`; update and changelog URLs updated
- Dashboard external hubs for GitHub, JED and Demo with support note

## Template 1.1.0 — 2026-08-04

- Restored generic documentation placeholders for new product bootstrap.
- Added Joomla production-series and workspace awareness to `scripts/validate.php`.
- Added PHP minimum, compatibility targets, and extension checks to validation.
- Added stronger package and extension naming validation.
- Made `scripts/build.php` validation-first with a source integrity guard.
- Preserved the original simple template architecture.

Product change history for bootstrapped repositories begins below this template
section.

## Unreleased

- (none)

## 1.1.4 — 2026-11-16

- PHP headers and XML `<license>` tags use the Joomla-standard notice
  `GNU General Public License version 2 or later; see LICENSE.txt` (JED PH1).
- `LICENSE.txt` included with package members.

## 1.1.3 — 2026-11-01

- Cloudflare purge: inspect DevArt Utils `purgeUrl`/`purgeUrls` return values;
  retry soft failures; log permanent failures; batch up to 30 URLs per API call.
- Frontend/API purge URLs use a non-administrator site root; host URL resolvers
  use admin-style routing under CLI/scheduler as well as administrator.
- Pending `cf_purge` jobs refresh payload (URLs/hints) on re-enqueue; workers
  re-resolve host page + API URLs at drain time.
- Admin Comments publish/delete pass focus/replies purge hints.
- Article delete captures the public page URL before cleanup; unpublish/trash
  triggers article HTML purge via `onContentChangeState`.
- Debounced Joomla cache purge jobs use a delay cap; OTP mail sets PHPMailer Timeout.
- `item_stats.list_revision` included in fresh `install.mysql.utf8.sql`.
- Report submit and subscriber notifications gate on the comment context
  (articles + Video/Business/Events), not articles-only.

## 1.1.2 — 2026-10-28

- Administrator Comments list: Placement column links to the frontend item URL
  (articles and host contexts when resolvable).
- Guest display name limited to 40 characters (HTML maxlength + server validation)
  so comment text cannot be pasted into the name field.
- Administrator Placement links for Video / Business / Events: resolve via site
  menu path + item alias (avoids homepage /administrator / doubled-base URLs).

## 1.1.1 — 2026-10-21

- Settings Exclusions: skip Video / Business / Events category fields when those
  host tables are not installed (avoids SQL 1146 on Comments-only sites).

## 1.1.0 — 2026-10-21

First public release for Joomla 6 / PHP 8.3+.

- Unified `<creationDate>` to `2026-10-21` on package, component, module, and
  all Comments plugins (Joomla Extensions: Manage date column).

### Product

- Article comments via `context` + `item_id` (SSR first page, guest email OTP,
  registered users, replies, likes, reports, subscriptions)
- Bot protection (PoW / reCAPTCHA v2 / Turnstile), cache-safe write/OTP endpoints
- Admin moderation, bans, per-item overrides, privacy export/erase, job queue
- Multi-context Comments-side policies for Video / Business / Events
  (`enable_*` default Off until host thin plugins + pair-QA)
- Denylist exclusions and Latest Comments module source selector
- 15 bundled languages; Settings Cache help clarifies Joomla vs Cloudflare purge

### Packaging

- Schema installer no longer clamps `#__schemas` versions `>= 1.1.0` back to
  `1.0.38` (safe upgrade path onto the public line)
- Empty update SQL marker `1.1.0.sql`

## 1.0.87 — 2026-10-21

- Clarify Settings Cache help text: the Joomla cache switch does not control
  Cloudflare purge (credentials live in DevArt Utils).

## 1.0.86 — 2026-10-21

- Lazy Database/params resolution in `CommentExclusionService` (unit tests no
  longer need Joomla Factory for unknown contexts).
- Language pass: translate remaining English stubs across all 15 locales
  (component admin/site, module, plugins); preserve brands and placeholders.
- README / current-state inventory: include privacy plugin and latest module.

## 1.0.85 — 2026-10-21

- Removed reserved Settings switch “Enable comments on Liveblog” (Liveblog
  remains parked; articles already carry comments).

## 1.0.84 — 2026-10-21

- Denylist exclusions in Settings: article categories + article IDs; Video /
  Business / Events categories (incl. subcategories). Enforced via
  `ContextAccess` (panel, API, badges, module, subscriptions).
- Latest Comments module: choose comment source (Articles / Video / Business /
  Events).

## 1.0.83 — 2026-10-21

- Events host (Comments side): `EventsContextAccess` / `EventsAccessService`
  (incl. access=0 as public), URL + author registry adapters. Keep
  `enable_events` Off until the thin plugin in `devart-events` ships and
  pair-QA passes.
- Fix Business URL fallback table (`#__devartbusiness_businesses`).

## 1.0.82 — 2026-10-21

- Admin Placement column shows short labels (Article / Video / Business / …)
  instead of raw context strings; same for reports and item moderation lists.
- Business host (Comments side): `BusinessContextAccess` / `BusinessAccessService`,
  URL + author registry adapters. Keep `enable_business` Off until the thin
  plugin in `devart-business` ships and pair-QA passes.

## 1.0.81 — 2026-10-20

- Video host (Comments side): `VideoContextAccess` / `VideoAccessService`,
  URL + author registry adapters, generic `LifecycleCleanupService::purgeForItem()`,
  Cloudflare purge for non-article contexts. Keep `enable_video` Off until the
  thin plugin in `devart-video` ships and pair-QA passes.

## 1.0.80 — 2026-10-20

- Phase 0 multi-context contract: `canViewAsGuest` on every policy,
  `isContextEnabled()`, reserved enable_* flags (default Off), context
  constants, integration registry seams, host checklist docs.

## 1.0.79 — 2026-10-20

- Reply opens a single inline form: main compose is hidden while replying
  (no second “Your comment” UI); reply wraps no longer embed a duplicate form.

## 1.0.78 — 2026-10-20

- Guest formState uses POST (not cacheable GET) so Cloudflare Cache Everything
  cannot serve a stale “verify email” shell after OTP; stronger CDN no-store
  headers (`Cloudflare-CDN-Cache-Control`, `Vary: Cookie`).

## 1.0.77 — 2026-10-20

- Tools hub: Privacy export card icon circle and teal action button styles.

## 1.0.76 — 2026-10-20

- Privacy C01: erase success requires verified COUNT of all domains and no
  side-effect errors; read/count failures are never treated as empty data.
- Privacy C03: export continuation cursors + Tools → Privacy export supplemental
  download (hard caps); failed export aborts Joomla Privacy completion.
- Queue C02: per-job soft budget deadline inside claimed batches; unstarted
  claims released immediately; batch size clamp 1–50; mail SMTP timeout 15s;
  Cloudflare purge URL wall clock 10s.

## 1.0.75 — 2026-10-20

- Job queue drain: cleanup task processes due jobs in a time/budget loop
  (default 25s / 500 jobs / batch 50) instead of a fixed 25 jobs per run;
  task log reports batches, elapsed time, stop reason and backlog.
- Dashboard shows due pending backlog with warnings for large or stale due
  queues.
- Lock contention detection uses PDO/SQLSTATE codes (not bare errno
  substrings); like toggle retries once on deadlock/lock-wait.

## 1.0.74 — 2026-10-20

- Install/update seeds an enabled Scheduled Task `devartcomments.cleanup`
  (every 5 minutes) for OTP/session cleanup and job-queue drain. A seed marker
  prevents recreating the task if an admin deleted it.

## 1.0.73 — 2026-10-20

- Privacy export: cursor batches per domain, accurate incomplete status
  (limit+1 / probe), explicit registered-user scope notice; guest OTP/sessions
  documented out of scope.
- Privacy erase: `success` / `pending` / `failed` contract with remaining counts
  and job key; incomplete erase aborts Joomla Privacy completion; `privacy_erase`
  job continues until verified empty.

## 1.0.72 — 2026-10-20

- Latest list: published replies require a published root parent (same thread
  visibility as the panel / stats).
- Like locks: deadlock / lock-wait are rethrown (no unlocked continue inside an
  aborted transaction); unsupported FOR UPDATE still falls back.
- Like counter repair recounts under the same comment-row lock as toggle.
- Like `list_revision` debounce has a max wait (~300s) so continuous likes
  cannot postpone ranking revision forever.

## 1.0.71 — 2026-10-20

- Frontend comment dates use compact `d/m/Y H:i` (e.g. `25/12/2026 19:23`).
- One-time update migrates the historic default `full` date format to
  `datetime`; medium/short choices are kept.

## 1.0.70 — 2026-10-20

- Latest comments module: comment-first layout (excerpt + configurable Read
  label, then author/date as `d/m/Y H:i`, then truncated article link).
- Module colour themes (same DevArt presets as the comments panel).

## 1.0.69 — 2026-10-20

- Fix like toggle: `FOR UPDATE` locks no longer drop bound parameters (was
  surfacing as “Unable to update like”).
- Fix reply/report after guest session: action controls injected by `formState`
  are handled via root click delegation (and rebound after hydrate).

## 1.0.68 — 2026-10-20

- Frontend: stop compose regress after OTP when a stale `formState` response
  arrives under Cloudflare Cache Everything (generation + compose-ready guard).
- Report without guest/user identity shows a clear status message (like likes).
- Primary submit button keeps accent contrast (white on orange/theme accent).
- Lighter report flag icon; compact `datetime` date format (default for new
  installs); sort control is a dropdown; smaller OTP name/email fields; six
  single-digit OTP inputs with paste/autofill support.

## 1.0.67 — 2026-10-20

- Frontend: like and report action controls use icons (thumbs-up / flag) with
  screen-reader labels; like count hides at zero.

## 1.0.66 — 2026-10-20

- Site module `mod_devartcomments_latest`: latest published article comments
  the visitor may view, with excerpt, author, date, article title and
  permalink (`#devart-comment-*`).
- Component facade `CommentsRenderer::latest()` + `CommentService::listLatestPublished()`
  (ACL-filtered candidate window). Module caching defaults off (per-visitor ACL).

## 1.0.65 — 2026-10-20

- Hardening: client IP resolves `X-Forwarded-For` right-to-left; `CF-Connecting-IP`
  only when `REMOTE_ADDR` is a Cloudflare range.
- Like toggle counter integrity (affected-rows / unique-key); debounced
  `list_revision` bump (~120s); cleanup job repairs drifted like counters.
- Admin/lifecycle/privacy delete likes with counter repair; report
  `dedupe_hash` UNIQUE + transactional insert; `enable_likes` default off.
- Frontend: like responses no longer force list reload; `most_liked` load-more
  restarts when `list_version` moves. Privacy export records truncation notices.

## 1.0.64 — 2026-10-20

- Comment likes: toggle for registered users and guests with an active session;
  guests without a session reuse the existing email-OTP flow.
- `#__devartcomments_likes` storage + denormalized `likes` counter; most_liked
  sort and keyset cursor; Settings `enable_likes`.
- Abuse rate limit for `comment.like`; CF purge includes most_liked list URLs;
  privacy export/remove includes likes.

## 1.0.63 — 2026-10-20

- Notification unsubscribe: GET shows confirmation; POST (CSRF) removes the
  subscription; RFC 8058 one-click POST (`List-Unsubscribe=One-Click`) supported.
- Subscriber notification mail adds `List-Unsubscribe` and
  `List-Unsubscribe-Post` headers.
- New `plg_privacy_devartcomments`: export/remove comments, notification
  subscriptions and reports for Joomla Privacy requests (registered users).

## 1.0.62 — 2026-10-20

- Cloudflare purge URL set expanded: focus + replies with known parent/root,
  list/count first-page variants, revisions current/−1/−2 via CommentApiUrlBuilder.
- Comment publishes purge by comment id so API variants include the changed thread.
- Trusted proxy CIDRs setting (extra ranges beyond built-in Cloudflare) for
  CF-Connecting-IP / X-Forwarded-For rate-limit identity.
- Ops runbook for news Cache Everything (bypass writes, short TTL for cursors,
  WAF rules, trusted proxies).

## 1.0.61 — 2026-10-20

- Debounce Joomla `com_content`/`page` cache cleans (default 60s) with deferred
  `joomla_cache` job; Settings toggle to disable Joomla group clean; clean when
  System - Page Cache is on even if global caching is 0 (N03).
- PoW default difficulty 4; rate-limit `powChallenge`; chunked async solve UI.
- Read endpoints: parameter clamp, invalid cursor rejection, IP read rate limit;
  focus missing-ID fast path stays no-store.
- Lifecycle: finalize side tables on empty continuation (N01); worker failures
  rethrow for retry (N02).

## 1.0.60 — 2026-10-20

- R07: mail jobs never revive completed dedupe keys; fan-out continuation
  enqueue failure fails the chunk for retry.
- R08: job `claim_token` on claim; markDone/markFailed are claim-conditional;
  stale reclaim clears the token.
- R09: lifecycle cleanup is chunked with durable continuation jobs; user delete
  anonymizes roots that still have other users’ replies instead of wiping the
  thread; failures are logged.

## 1.0.59 — 2026-10-20

- R01: subscriber mail final send re-checks subscription, comment/root
  published state, recipient ACL, and rebuilds the message body.
- R03: frontend keeps the highest `list_version`, ignores stale list HTML, and
  reloads when formState reveals a newer revision.
- R04: Cloudflare purge URL set covers list/count/replies variants with sort,
  limit, offset=0, and previous revision.
- R05: item stats recompute serializes per item with row lock (transaction +
  `FOR UPDATE`), with unlocked fallback.
- R06: focus permalink appends the full replies page before setting
  `next_cursor`, so mid-page targets no longer skip later replies.

## 1.0.58 — 2026-10-20

- After SSR, purge clears Joomla `com_content` and `page` cache groups when
  site caching is enabled (once per request), plus existing Cloudflare URL
  purge when Utils credentials exist; ops docs updated.
- Comment-only schema.org JSON-LD (`commentCount` + `Comment` nodes) in the
  SSR shell for SEO; safe escaping; no emails/ids/hashes.
- Lazy hydrate: formState / list refresh wait for IntersectionObserver
  (~400px); permalink `#devart-comment-*` loads immediately; skip full list
  reload when SSR `list_version` still matches `comment.count`.

## 1.0.57 — 2026-10-20

- Lifecycle cleanup: article delete (`plg_content_devartcomments`) and user
  delete (`plg_user_devartcomments`) purge related comments, reports,
  subscriptions, bans, and item stats via `LifecycleCleanupService`.
- Content and user plugins publish on install/update; frontend comments remain
  gated by component `enable_articles`.
- Subscriber notification jobs re-check subscription at send time.
- Cloudflare purge also targets comment list/count JSON URLs (with `list_version`).
- Report reason labels in JS use site language strings (SSR data attributes +
  form-state API).
- Docs: `docs/ops-and-data.md`; architecture/README/current-state updated for
  the user plugin and ops notes. Clearer keep-data-on-uninstall help text.

## 1.0.56 — 2026-10-20

- Crawlable first comment page is SSR’d into the anonymous article shell (same
  public markup for humans and crawlers); sort buttons expose `aria-pressed`
  (audit F18).
- JSON API responses send `X-Robots-Tag: noindex, nofollow` so list/count/focus
  endpoints are not indexed as standalone results.

## 1.0.55 — 2026-10-20

- Installer: required schema/index failures abort postflight with a logged error;
  orphan cleanup is chunked and stats backfill only inserts missing rows (F20).
- Database API: `createQuery()` replaces deprecated `getQuery(true)`; query
  limits use `setLimit()`; upserts avoid deprecated MySQL `VALUES()` (F19).

## 1.0.54 — 2026-10-20

- Permalink focus: `comment.focus` + hash `#devart-comment-ID` loads the needed
  root/replies and scrolls into view; notification emails use canonical article
  routes (audit F13).
- List payload/SQL caps: max 50 roots/page, deep offset bound, HTML-only list
  and replies responses without duplicated JSON bodies (audit F14).

## 1.0.53 — 2026-10-20

- Category/featured badges batch access + counts once per request via
  `CommentsRenderer::counts()` (audit F16).
- Monotonic `list_revision` on item stats drives list/count `?v=`; submit returns
  the new version so the client stops reuse of a stale cache key (audit F17).

## 1.0.52 — 2026-10-20

- Reply pagination API `comment.replies` with keyset cursor and “show more
  replies” UI under capped roots (audit F09).
- Public counts ignore published replies whose root parent is unpublished
  (thread visibility, audit F10).
- Frontend loads the public list in parallel with `formState` so readers are not
  blocked when personal hydrate fails (audit F15).

## 1.0.51 — 2026-10-20

- Subscriber fan-out is one deferred `notify_subs` job per comment (chunked in
  the worker) so submit latency no longer scales with subscriber count (F04).
- Registered comment submit also checks email bans (same hash as guests) (F12).

## 1.0.50 — 2026-10-19

- Fix Options/Settings save regression from 1.0.49: merge now reads the
  validated params array (not a string-cast of Extension::$params).
- Settings save flushes the `_system` component-params cache after write.

## 1.0.49 — 2026-10-19

- Preserve product Settings (enable articles, theme, guests, …) when Joomla
  Options are saved — Options previously replaced the entire params JSON.
- Settings save no longer invents defaults for keys absent from the request
  (showon-hidden custom colours and partial posts).
- New `plg_extension_devartcomments` (enabled) merges Options fields into the
  existing component params blob.

## 1.0.48 — 2026-10-19

- OTP send limits use atomic DB rate-limit buckets (email / IP / cooldown).
- Administrator dashboard shows queue + scheduler health with warnings when
  the DevArt Comments cleanup task is missing, disabled, or stale.

## 1.0.47 — 2026-10-19

- Job queue: reclaim stale `processing` locks; fix ON DUPLICATE KEY reset order
  so done/failed jobs fully requeue.
- Item stats upsert is atomic (`INSERT … ON DUPLICATE KEY UPDATE`).
- Report endpoint rate-limited (10 / 10 minutes per IP).

## 1.0.46 — 2026-10-19

- Public CDN cache for list/count only when the article is guest-visible;
  authenticated-only articles always get private/no-store.
- Guest reply subscriptions require guest-visible items; notify path re-checks
  recipient access before enqueueing mail.
- Guest comment insert and session quota consume run in one DB transaction
  (reserve quota first).
- OTP consume accepts the reserved fifth attempt (`attempts <= MAX`).
- `joomla.asset.json` version synced to package; validator enforces match.

## 1.0.45 — 2026-10-19

- Default guest session duration reduced from 120 to 60 minutes
  (`guest_session_minutes`). Existing saved Settings values are unchanged.

## 1.0.44 — 2026-10-19

- Settings: replace the guest Yes/No switcher with an explicit
  **Who can comment** list — Registered users only, or Registered users and
  verified guests (same `enable_guests` param, clearer labels).

## 1.0.43 — 2026-10-19

- Clarified Settings copy for Allow guest comments: when disabled, only
  signed-in (registered) users can comment.
- Frontend shows a dedicated registered-only login prompt when guests are off.
- Guest session `canPost` now requires guests to be enabled, so a leftover
  cookie cannot authorize posting after guests are turned off.

## 1.0.42 — 2026-10-05

- Multi-context strategy documented (`docs/multi-context-strategy.md`): thin host
  plugins + `ContextAccess` policies in the component.
- Keyset root pagination (`cursor` / `next_cursor`) with capped replies per root
  (window-function soft limit) to protect hot threads.
- Admin report status actions throw user-facing exceptions instead of relying on
  `setError`/`getError` in custom controllers.
- Dev tooling: PHPUnit + PHPStan smoke (`composer.json`, not shipped in ZIP).

## 1.0.41 — 2026-10-05

- Async job queue (`#__devartcomments_jobs`) for notification mails and
  Cloudflare URL purges; processed by the existing `plg_task_devartcomments`
  cleanup routine with retries, dedupe keys, and finished-job pruning.
- DB-backed rate limiter (`#__devartcomments_rate_limits`) replaces the cache
  bucket in `AbuseGuardService` (atomic fixed-window hits).
- Sync fallback retained when the jobs table is unavailable so updates remain
  safe before schema migration completes.

## 1.0.40 — 2026-10-05

- Fix frontend stuck on "Loading comments…": correct `joomla.asset.json` URIs
  so WAM resolves `site.css` / `site.js` (omit `/css` and `/js` path segments per
  Joomla mediaPath rules). Without this, the anonymous shell rendered but assets
  never attached after the 1.0.39 cache architecture change.

## 1.0.39 — 2026-10-05

- Cache architecture: anonymous article shell (no token/list/compose in HTML),
  public cacheable list/count responses, minimal `formState`, list `v=` from
  `item_stats.last_change`, narrowed purge (no page/com_content group clean).

## 1.0.32 — 2026-09-08

- Fix broken administrator/site language INI files caused by multiline mail body strings.

## 1.0.31 — 2026-09-08

- Unsubscribe page English fallbacks when language strings are not yet loaded.

## 1.0.30 — 2026-09-08

- Force-reload site language on unsubscribe so notification strings resolve.

## 1.0.29 — 2026-09-08

- Fix site language loading for unsubscribe and notification mail strings.

## 1.0.28 — 2026-09-08

- Milestone 8: email notifications for moderators and article authors, reply
  subscriptions with opt-in + unsubscribe token, and 15-locale mail strings.

## 1.0.27 — 2026-09-08

- Fix admin hub CSS loading via `registerAndUseStyle` + inline critical hub styles
  (Consent-style circular icons and matching buttons).

## 1.0.18 — 2026-09-08

- ArticleSelect: force classic deferred script load (no type=module) plus onclick fallbacks so the button always binds.

## 1.0.17 — 2026-09-08

- ArticleSelect: switch field JS to classic defer + document capture clicks (no ES module importmap dependency) so the Select article button works reliably.

## 1.0.16 — 2026-09-08

- Fixed ArticleSelect modal URL resolution so the picker opens in administrator instead of the site frontend.

## 1.0.15 — 2026-09-08

- Item moderation form uses the DevArt bounded ArticleSelect picker instead of a raw item ID field.

## 1.0.14 — 2026-09-08

- Milestone 7: frontend report abuse (`comment.report`, no-store) and admin reports queue
  (resolve / dismiss).
- Ban list (user / email / IP) enforced on comment submit.
- Trusted authors (user IDs + emails) auto-approve; per-item moderation overrides.
- Settings: enable reports, trusted lists; Tools hub cards; dashboard open-reports counter.

## 1.0.13 — 2026-09-08

- Guest verification method dropdown under Allow guest comments (`email_otp`, extensible).
- Frontend Settings: DevArt colour themes + custom colours, detailed typography,
  spacing, form and button size controls.
- Versioned CSS/JS bootstrap with the comments panel so FPC/Cloudflare cannot
  leave the frontend unstyled.

## 1.0.12 — 2026-09-08

- Settings now uses tabs: General, Moderation, and Frontend.
- Frontend tab: list badge, sort visibility, date format, density, accent colour.
- Frontend UI polish: clearer author/date meta, stacked forms (template-float safe),
  segmented sort controls, improved spacing and primary actions.

## 1.0.11 — 2026-09-08

- Split admin configuration: product behaviour lives in Settings; Joomla Options
  keeps bot protection / API keys, uninstall data policy, and ACL.
- Added Tools submenu hub with cards linking to Settings and Options.

## 1.0.10 — 2026-09-08

- Optional bot protection (Polls-style): Proof of Work, Google reCAPTCHA v2, and
  Cloudflare Turnstile via `PowChallengeService`, `RecaptchaV2Service`, and
  `TurnstileService`, orchestrated by `BotProtectionService`.
- Enforced before guest OTP send and before comment submit; admin config keys and
  frontend widgets included.

## 1.0.9 — 2026-09-08

- Prevent native navigation to the OTP JSON endpoint: OTP form `action="#"`,
  explicit `site.js` tag on the panel, and an inline OTP submit bootstrap that
  keeps the user on the article and reveals the code field after Send code.

## 1.0.8 — 2026-09-08

- Fix guest OTP "Send code" doing nothing: both OTP actions are submit buttons,
  handled in capture-phase document submit delegation (works with cached markup /
  late binding). CSS clears template floats on the OTP form.

## 1.0.7 — 2026-09-08

- Hotfix guest OTP Send code on cached article HTML: `formState` now returns
  endpoint URLs and the frontend hydrates `data-email-otp-url` /
  `data-verify-otp-url` before OTP requests.

## 1.0.6 — 2026-09-08

- Guest commenting via Polls-style email OTP (`comment.emailOtp` /
  `comment.verifyOtp`) with `Cache-Control: no-store`.
- `GuestSessionService`: HttpOnly cookie session, configurable duration and max
  comments; HMAC email hashing; OTP codes stored with `password_hash`.
- Config: `enable_guests`, `guest_session_minutes`, `guest_max_comments`.
- Frontend OTP UI + 15-locale OTP email/UI strings.

## 1.0.5 — 2026-09-08

- Fix comment submit on nested SEF article URLs: root-relative JSON endpoints,
  `endpointUrl()` resolution against site origin, and event-delegated form
  submit that survives `formState` compose hydrate.

## 1.0.4 — 2026-09-08

- Seed Registered group `core.create` ACL on install/update when unset.
- Distinguish guest vs logged-in-without-permission messaging.
- `formState` returns `compose_html` so FPC-cached SSR can hydrate a real
  compose form for the current user.

## 1.0.3 — 2026-09-08

- Single-level replies (`parent_id`, `level` max 2) with reply UI.
- Newest/Oldest sorting, `comment.count`, optional list badge, and public
  `CommentsRenderer` helpers (`count` / `counts` / `render` / `badge`).

## 1.0.2 — 2026-09-08

- Article frontend: `plg_content_devartcomments` SSR comments panel on
  `com_content.article` when enabled.
- Site JSON endpoints `comment.formState`, `comment.submit`, `comment.list` with
  `Cache-Control: no-store`, CSRF checks, and registered-only posting.
- Pagination / load more, optimistic DOM injection, plain-text body escaping,
  native JS + site CSS (no jQuery).

## 1.0.1 — 2026-09-05

- Schema `#__devartcomments_comments` with install/update SQL and idempotent
  `script.php` migrations (`keep_data_on_uninstall`).
- Admin moderation backbone: CommentTable/Models, list filters, batch publish /
  unpublish / spam / trash / delete, edit form, ACL, config, dashboard counters.
- 15-locale administrator language coverage for the new moderation UI.

## 1.0.0 — 2026-08-29

- Product bootstrap (`pkg_devartcomments`): component and content plugin
  skeletons, 15 language packs, documentation and QA checklists. No functional
  commenting yet.

Verification status belongs in `PROJECT_STATUS.md` and must record only
confirmed Joomla testing.
