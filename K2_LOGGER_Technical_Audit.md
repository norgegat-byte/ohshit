# K2 LOGGER — comprehensive technical audit and data inventory

**Inspection:** 8 December 2026; documentation saved 9 December 2026 (UTC). **Public site:** https://k2logger.lovable.app. This is a read-only audit of the existing project, not a redesign or a deployable source export. No website files, database records, external hosted scripts or settings were changed.

## 1. Evidence, coverage and exclusions

**Source-confirmed:** all six content routes, five public API routes, custom components, navigation, conditional UI, validators, function declarations, queries, integration behavior, catalogs, asset references, dependencies and exact global styling. Appendices contain a complete filtered file/module inventory, every statically extracted JSX text node and safe short string literal, JSX styling/attribute/event declarations, full catalog data, all local asset references and complete global CSS. Identifier literals are included alongside visible text so conditional labels are not silently lost; not every literal is visible copy.

**Live-schema-confirmed:** three application tables and their columns/types/defaults/nullability, three primary keys, eight indexes, RLS enabled on all three tables, no policies returned, and no application storage buckets returned. No private row data was read for the export.

**Browser-confirmed on 8 December:** `/`, `/profile`, `/credits`, `/leaderboard`, `/ps`, `/scripts` each returned 200, had their own correct title, and showed the Discord sign-in gate in a fresh browser. The signed-out layout had no horizontal document overflow at 719×543, 390×844 and 1280×1800. These checks did not establish that the signed-in screens work. The temporary browser observation file was lost when the temporary workspace cleared; this report preserves the observed results but does not pretend that file remains available.

**Not verified:** real Discord OAuth completion, signed-in CRUD/layout, current production parity, external uploads/edits/deletes/obfuscation, in-game behavior, current media URL reachability, font downloads/rendering on every device, platform auth/secret settings, every runtime state, and live row counts. Available build telemetry at the initial inspection reported build OK; captured historical console telemetry contained a hydration warning. A build success is not an error-free runtime guarantee.

**Excluded:** credentials and `.env` values; session/access/API tokens; real logger keys/webhooks; private profiles, victim records and saved scripts; repository metadata; dependency directories and generated build output; runnable deceptive-trade/asset-theft implementations and their executable loader URLs. Existing script features are described, not reproduced as operational instructions. Public item/art data and design source are included. Media URLs are references, not copies of every remote media file.

## 2. Structure and route hierarchy

The stack is React 19 + TanStack Start/Router + Vite 7 + TypeScript + Tailwind CSS 4, with a Cloudflare Worker deployment target. There is no React Router switcher or `src/App.tsx`.

```text
src/router.tsx → generated route tree
RootShell: html/head/HeadContent/body/Scripts
└── RootComponent
    └── DiscordGate
        ├── NavDock
        ├── Tutorial
        └── Outlet
            ├── /             Index → App (Main, Promote, Auto Accept tabs)
            ├── /profile      ProfilePage
            ├── /credits      CreditsPage
            ├── /leaderboard  LeaderboardPage
            ├── /ps           PSLogger
            └── /scripts      ScriptsPage
```

| Path | Exact title | Source |
|---|---|---|
| `/` | K2 LOGGER — Script Generator | src/routes/index.tsx |
| `/profile` | Profile — K2 Logger | src/routes/profile.tsx |
| `/credits` | Credits — K2 LOGGER | src/routes/credits.tsx |
| `/leaderboard` | Top 10 Leaderboard — K2 Logger | src/routes/leaderboard.tsx |
| `/ps` | PS Logger — K2 LOGGER | src/routes/ps.tsx |
| `/scripts` | Scripts — K2 LOGGER | src/routes/scripts.tsx |

API file routes: `/api/public/auth/discord/start`, `/api/public/auth/discord/callback`, `/api/public/auth/discord/session`, `/api/public/hits/broadcast`, `/api/public/webhook/relay`. They are not navigation pages. Unknown paths use the root 404 component. The shared router error component offers retry/home and may display the actual error in development.

The root declares description “K2 LOGGER — your workspace.”, author Boa Hub, og:type website, twitter:card summary and twitter:site @Lovable. Leaf titles/descriptions/OG metadata are distinct; no absolute hero-image tags were declared in the inspected leaf metadata. Root loads global CSS and a Google Fonts stylesheet.

### Shared navigation, overlays and notifications

NavDock is fixed top-3 with z-index40 and horizontal padding3. Left dock links in order: Generator/Wand2, Profile/User, Credits/HeartHandshake, Leaderboard/Trophy, PS Logger/Swords, Scripts/Database. Current path equality sets data-active. Only the active label appears, hidden below sm; links have title/aria-label. The dock scrolls horizontally when necessary. Right controls: Open tutorial/HelpCircle; user avatar → Profile when available; Log out. There is no language selector in the current dock.

Log out removes the custom Discord token and reloads `/`. useDiscordUser reads the token and fetches session once on mount. Tutorial control dispatches `open-tutorial`. The root uses DiscordGate, not the standalone DiscordAuth pill/modal component, though that latter implementation remains in source.

Overlays: Intro; full-screen DiscordGate; standalone DiscordAuth popup/modal; TargetPicker body-portaled dialog; Tutorial spotlight/card. Profile/Scripts deletion uses native confirm dialogs; main key deletion is unconfirmed and optimistic. Messages are mostly inline strings, not a central notification queue. Sonner exists as a UI primitive, but no root Toaster is mounted in the inspected root. UI primitive file presence is not evidence it is used by a page.

404 copy: “404”, “Page not found”, “The page you're looking for doesn't exist or has been moved.”, “Go home”. Error copy: “Something went wrong”, “An unexpected error occurred. Please try again.”. Exact remaining system strings are in the content appendix.

## 3. Generator page — complete feature behavior

Centered max-w-3xl workspace, header “K2 LOGGER”, subtitle “non dualhooked”, tab navigation Main/Promote/Auto Accept and footer. Intro, theme scenery and StarField surround the content. Main panel padding is6, becoming8 at md.

**Username/user ID:** toggle between Roblox Username and Roblox User ID. Username strips non-ASCII-letter/digit/underscore and clips to20; placeholder e.g. builderman. A350ms debounce calls resolveRobloxUser. A module cache keyed by lowercased name retains successful and not-found results. States idle/loading/ok/error; loading Searching…; success avatar/display name/ID; failed lookup Username not found or backend message. ID input strips nondigits, clips20 digits, uses e.g.156 and does not verify the ID remotely. Switching modes resets transient identity display.

**Secret Key:** owner-scoped key list is loaded on mount; failures are ignored. Saved select includes “— Select a saved key —”. Selecting persists code. Delete optimistically removes the selected key, clears selection and silently ignores backend failure; there is no confirmation. New webhook input max300 and label max30; Create disabled if blank webhook or busy. Success creates a short code, refreshes keys, selects it, clears inputs. Errors inline. Visible code is small monospace. The webhook URL regex is backend-enforced; type=url alone is not the full rule.

**Targets:** category segmented control Brainrots/Base Skins/Gears, each with separate persisted selection array. Main starts all empty. Picker trigger previews up to five icons, selected count and Open ›. The shared modal uses catalog/image maps. Custom Brainrot field only in Brainrots, max60; Enter or Add trims, ignores blank, avoids exact duplicate, appends to selection and clears field. Feedback “Custom brainrot added — {name}” for1900ms. This does not add a global catalog row. Old threshold/select-all/cascade-clear helpers remain in the page source but visible catalog actions use TargetPicker.

**Visual:** stored choices Custom/Dupe/Freeze Trade/Duels. Swap All changes their displayed labels to RNG Luck/Free Admin Panel/Script Hub/Code Sniper and changes the remote visual references. Custom textarea max500 appears only for Custom without swap; no syntax validation. All In One overrides chosen visual. Anti-Leave adds an extra only when enabled. Both initially false. Executable remote URLs are omitted.

**Upload:** Pastefy/Paste.rs/SourceBin/Luarmor/GitHub Gist; exclusive but clicking current choice deselects to null. Default Pastefy. Gist-only name max60; existing default/fallback still says trade-scam. Only Gist/Pastefy uploads optionally save local records, not every host.

**Obfuscator:** Moonware/Agonix/DevToolLab; exclusive/deselectable; default Moonware. Moonware is remote despite Runs on-site copy; others use local transformations. Slaxer is absent from current choices but remains an unused local helper branch. Encoding/obfuscation is not guaranteed cryptographic secrecy.

**Generate/output:** sets busy, clears output, shows Assembling script…, waits420ms, substitutes selected identity/options into existing template, optionally transforms, optionally uploads, then shows output. No runnable implementation is exported. Missing numeric ID becomes0; an empty selected Brainrot list substitutes Headless Horseman despite empty picker defaults. It uses active logger code or encoded draft webhook/placeholder. Missing user/webhook does not disable generation. Obfuscation failure exposes current output and exits before upload; upload failure retains output; upload success returns a remote loader. Some status animations are deliberately delayed. Output is scrollable pre/max-h-96; Copy disabled when empty and feedback1500ms. No script was generated/run during the audit.

**Promote tab:** Ways to Promote; Best methods: TikTok & Scriptblox.; Scriptblox external link https://scriptblox.com/; examples https://www.tiktok.com/@nahsy55 and https://www.tiktok.com/@easy.boa7. Opens new tabs, performs no posting.

**Auto Accept tab:** fixed remote-script reference and Copy/1500ms feedback. No local save, API edit or dynamic input. Executable source/location omitted.

**Footer:** K2 LOGGER · non dualhooked; Owner/Developer:test(@test.omg); public Join Discord invite https://discord.gg/bxjXucMVqB.

## 4. Profile, Credits and Scripts pages

### Profile

Theme-reactive max-w-3xl paper/glass layout; AuroraBackdrop; centered vertical identity becomes horizontal at sm. Avatar96×96 and animated ring; Signed in with Discord, displayName,@username; Owner/Developer badge only if username equals test.omg, otherwise Member. This is display-only, not an authorization role.

Summary blocks: Discord ID/Copy; Member since; Secret keys count. Member since derives **Discord account creation**, not site joining date, from snowflake timestamp using epoch1420070400000 and right-shift22. Locale formats the date. No invited/member record is queried.

Your Secret Keys rows: label; first-row Default badge; delete icon; full code/Copy; fresh webhook draft input whose placeholder contains a masked endpoint; Save. Default means first by created_at, not a stored default flag. Save enabled only nonempty draft/not busy; replaces webhook, refreshes and clears draft. Delete confirms “Delete {label}? Scripts using it will stop sending.”. Shared busy/error state; listing failure is suppressed.

Create another Secret Key toggles inline form; label<=30/webhook<=300; blank name becomes Secret Key {count+1}; Create closes on success. Join Discord opens invite; Log out clears custom token and reloads. Clipboard feedback can appear without awaiting actual clipboard success.

Site look selects Aurora/Solar/Crimson/Midnight Void with three swatches each; instantly applies html[data-theme] and persists on this device. Copy: “Four completely different looks. Tap one to apply it instantly.” and “Saved on this device”. Not saved in user database.

### Credits

Fixed full-screen background video opacity0.6 and background overlay0.7; K2 LOGGER, Credits, “The person behind K2 LOGGER.”. One max-w-sm credit article: second looping video banner h-28, overlapping104×104 anime avatar, test,@test.omg, Owner/Developer, Join Discord ↗. Both videos autoplay/muted/loop/playsInline and hide for reduced motion. Token-based card/text/button/display font; URLs come from asset pointers. Page has no edits, filters or backend writes.

### Scripts

max-w-3xl saved upload list. Title Scripts; description “Scripts you upload with GitHub Gist or Pastefy save here. Edits update the same link.”. All/GitHub Gist/Pastefy tabs filter client-side by host. listScripts on mount; newest updated first; Loading… and “No scripts yet. Generate one with GitHub Gist or Pastefy selected.”. Read failure sets shared message.

Each row: host badge/title/local Updated timestamp; Copy raw, Copy loadstring, View ↗, Edit/Close, Delete. Copy marks Copied without awaiting clipboard success. Edit loads stored title/content into one inline editor; title clipped100, textarea h-72 monospace; Save changes disabled busy/blank draft; content backend max500000. Save updates same remote object then local row, refreshes and closes with “Saved — same link, new code”. Delete confirms “Delete this script from the host too?”. Backend can delete local row even when remote deletion fails; Deleted feedback is not proof remote disappearance. No bulk delete/search/version history/detail route.

## 5. Leaderboard and PS Logger

### Leaderboard

max-w-4xl theme backdrop; heading Global · Top 10 · Live / Leaderboard. Loader getLeaderboard; component invalidates router every5000ms, cleans interval on unmount. **Polling, not realtime.** Optional Best hit ever section: art/base name, mutation/trait tag, hitter/avatar, relative age, formatted /s. Up to ten user rows: rank/avatar/name/Discord ID; three item chips/rates; See logs/Hide logs; up to15 recent records; LOGS count. First three rank styling differs; first row border primary. Empty: No executions yet. No Live Hits section. It does not render ten empty placeholder ranks.

Exact aggregation: reads newest20000 hit rows with owner_id like d:% and all Discord-owned keys. Current key identity preferred; usable hit identity fallback; Anonymous/blank without usable identity omitted. Every eligible row increments LOGS — **duplicates count**. Top map keyed by entire Brainrot label, retains max top_value for exact label; mutation variants may occupy separate slots. Top three sort descending stored top_value. Users sort descending count then slice10. Best hit=max positive stored top_value. Recent list not deduplicated.

Pending user requests **not implemented**: unique-per-Brainrot counts; Best Hit/top3 ranked by unmutated catalog base value. Global is capped newest20000 rows, not whole-history aggregate. No reset performed. Client-supplied full rate is not recomputed from authoritative game data. formatGen abbreviates T/B/M/K per second and removes leading dollar; values aren't all original digits. BaseName strips trailing parentheses for art; missing icon gets styled empty box. Ages: <60sec just now; <3600sec minutes; <86400sec hours; otherwise days.

### PS Logger

max-w-3xl background/stars; PS Logger/private server scanner. Independent persisted namespace. Webhook<=300. Default targets=all catalog gen>=30 (unlike main empty default). Shared picker/custom<=60/count; empty generation fallback Headless Horseman. Visual choices Custom,Dupe,Freeze Trade/Script Hub,Duels/Code Sniper; two independent Freeze/Duels swap controls; Custom<=500; All In One initially off.

Post-Process scope Webhook & Script / Webhook Only; obfuscation initially off; Auto Upload to Pastefy off. Existing template contains game/executor-dependent scanner/UI, generation/mutation/trait reads, webhook reporting, and deceptive local visuals/locking behavior; runnable source is excluded. Generate waits420ms, assembles, optionally encodes/wraps, optionally anonymous Pastefy uploads. uploadPastefyFn neither uses configured API key nor creates saved_scripts: **PS uploads don't automatically appear on Scripts**. Final success status may overwrite successful-upload message with Script ready ✓. Copy1500ms; no short-key management on PS. Footer PS Logger · K2 LOGGER.

## 6. Picker, tutorial, animations and accessibility

TargetPicker portal to document.body; role dialog; overlay click/Escape/Close/Done closes after220ms; disables body scrolling while open. It resets filter All on each opening. Brainrot filters All,50M+,30M+,then rarities present in the provided list. Select all merges shown names (does not replace selections outside filter); Clear removes shown names only. Cards show art/name/abbreviated income/rarity, check when selected; selected/shown counts. No text-search field. No focus trap or aria-modal in this custom component.

Tutorial nine steps: Your Roblox username; Webhook + Secret Key; Brainrots, Base Skins & Gears; Visual or All In One; Auto Upload; Obfuscator; Generate!; Edit your scripts; Change your webhook anytime. Exact copy/labels are below. Nine MP3 assets; historical voice choice Nova, but app stores audio URLs not model metadata; audio not listened to in audit.

open-tutorial resets step0/opens/navigates to / if elsewhere; auto-opens on / if tutorialSeen absent. Locates data-tour user/key/targets/visual/upload/obf/generate; smooth center-scroll; frame loop tracks expanded10px bounds. Spotlight z60, cardz61 widthmin(340px,viewport-24px); below if230px fit else above/clamped. Completion is heuristic: nonempty input/select for first two, any data-active=true for selection steps. This **does not validate lookup/key creation/items selected** and default/category active elements can check steps early. Manual Next/Skip, not automatic advance. Back disabled first; Done/Close marks seen. Last steps link Scripts/Profile then close.

Voice starts250ms after step/open when not muted; Audio element current MP3; previous paused; playback errors silently ignored. Replay restarts/unmutes; Mute stops via cleanup; mute isn't persisted. Spotlight/card glide .55s, keyed body transitions/check animation. Reduced-motion coverage incomplete.

Intro: once per session/module guard, aurora background, Welcome/best logger(no dualhook)/Join the Discord/click to skip;5200ms or click; reduced motion suppresses. FxButton writes --rx/--ry from click, starts ripple next frame, clears650ms, forwards native props. SwapCtl uses ⇄,data-alt,title and keyed label animation. Icon components lazy/async object-contain default20px; blank URL shows box; no img onError fallback.

AuroraBackdrop observes html data-theme, chooses four bundled JPGs, ribbons/mist/two snow layers/grid/vignette. StarField canvas: DPR capped2; ~one star/9800px capped90 below700px/170 above; >=28ms frame throttle; pointer proximity150px enlarges/brightens, connects up to8 stars; hidden tab pauses; reduced motion stops motion but retains rendering. Canvas literal RGBA colors are not theme tokens. MoonLink dormant helper:1100ms fly-by/navigation after850ms, reduced motion immediate; current dock doesn't use it.

## 7. Database and permissions — schema only

All tables public; no private records exported. drizzle/schema.ts is intentionally blank: migration SQL/live metadata/generated types are schema evidence.

| Table | Columns (type, nullable/default) |
|---|---|
| logger_keys | code text PK; owner_id text NOT NULL; label text NOT NULL default Key; webhook_url text NOT NULL; created_at/updated_at timestamptz NOT NULL default now(); discord_name/discord_avatar text nullable |
| saved_scripts | id uuid PK default gen_random_uuid(); owner_id/host/remote_id text NOT NULL; filename text nullable; title text NOT NULL default Script; raw_url/view_url text NOT NULL; content text NOT NULL default empty; created_at/updated_at timestamptz NOT NULL default now() |
| hits | id uuid PK default gen_random_uuid(); logger_key text nullable; owner_id text NOT NULL; hitter_name text NOT NULL default Anonymous; hitter_avatar/victim_name text nullable; top_brainrot text NOT NULL default Unknown; top_value/total_gen numeric NOT NULL default0; item_count integer NOT NULL default0; executor text nullable; created_at timestamptz NOT NULL default now() |

Eight indexes: logger_keys_pkey(code),logger_keys_owner_idx(owner_id); saved_scripts_pkey(id),saved_scripts_owner_idx(owner_id); hits_pkey(id),hits_created_idx(created_at DESC),hits_owner_idx(owner_id),hits_value_idx(top_value DESC). No foreign keys/deduplication index/host check/updated-at trigger. Relationships are manual owner/code conventions; deleting keys doesn't cascade hits. Mutations/traits in stored label, not separate columns.

RLS enabled all; FORCE RLS false; no policies returned. Migrations grant ALL to service_role; live information_schema grants query returned no rows so effective grant list isn't independently certified. Server uses generated admin client with manual owner filters. No direct browser CRUD with end-user RLS policies in this implementation. No public storage buckets returned.

Custom owner: valid signed Discord token → d:{ID}; otherwise alphanumeric32–64 browser secret → x:{SHA256}. Browser generates40-char secret. Input auth generally24–4000. Gate normally requires Discord but server owner functions also support browser-secret identity. No user_roles/profiles/invitation table or application signup/provider UI. test.omg badge is not privilege. Generated platform backend-auth helpers are separate and do not replace custom Discord owner logic. No src/start.ts in this checkout.

Codes14 chars generated crypto bytes modulo alphabet ABCDEFGHJKLMNPQRSTUVWXYZ0123456789; no collision retry. Code possession authorizes public keyed endpoints. Webhook plaintext at rest; list returns prefix plus last6 characters only. Listing with valid Discord updates key Discord identity. No auto auth trigger. Legacy LOGGER_KEY_ is AES-GCM-derived encrypted webhook compatibility, not current row code format.

Migrations0000 logger_keys;0001 saved_scripts;0002 Discord identity columns and hits. Appendices reproduce exact migration definitions and generated metadata filenames without private data.

## 8. API, validation, queries and integration contracts

TanStack createServerFn functions use generated transport URLs (not stable named public endpoints). All internal functions POST except getLeaderboard GET. Public API routes below verify their own caller where implemented; browser gate doesn't authenticate every server request.

**GET Discord start:** configured →302 OAuth identify/prompt consent/same-origin callback. Missing setup/errors→no-store HTML200. State=random nonce HMAC, no cookie, no timestamp/session binding/used-nonce store. “Expired” text does not establish nonce expiration.

**GET Discord callback:** code/state/error query; validate signed state; POST Discord token exchange; GET users/@me; custom HMAC-SHA256 token contains base64url identity+30-day exp, signed not encrypted. HTML writes same-origin localStorage, postMessage same-origin opener and closes popup; errors escaped HTML200. No provider refresh lifecycle. Popup480×760; closure checks600ms; blocked-popup error. Client checks message origin.

**GET Discord session:** Authorization bearer→{user:null-or-profile,enabled:boolean}; no-store; not401 for missing session. user id/username/displayName/avatarUrl. enabled tests presence of three Discord env vars. Gate permits access also if enabled=false.

**POST/OPTIONS hits/broadcast:** CORS*; methods POST,OPTIONS; headers Content-Type,X-Logger-Key; options204. 14uppercase/alphanumeric key matched row before body; invalid401 Invalid logger key; invalid body400 Invalid body; insert {ok:boolean},200/500. Fields optional: victimName<=60; topBrainrot<=80; topBrainrotValue/topGenVal coerced0..1e15; topMutation<=40; topTraits coerced integer0..50; totalGen0..1e16; itemCount integer0..10000; executor<=60. Unknown fields stripped. Database created_at not payload timestamp. Value preference explicit topBrainrotValue→topGenVal→truthy totalGen if itemCount1→exact catalog gen×1e6→0. Explicit0 preserved. Tags mutation except None and nonzero trait count appended. No authoritative mutation calculation, idempotency/dedupe/rate limit in source. Any valid call inserts, identity from key or Anonymous. No runnable payload supplied here.

**POST/OPTIONS webhook/relay:** same CORS/options; short-key row lookup or legacy encrypted-key decode; Discord URL regex; invalid key401/body400. content<=2000,username<=80,avatar_url<=500,embeds array<=10 with unconstrained individual objects. POST JSON Discord;{ok:res.ok},200/502; fetch exceptions not caught. No local delivery record.

| Server function | Input and operations | Result/states |
|---|---|---|
| listLoggerKeys | auth; owner resolve; update Discord identity; select own ascending created_at | code,label,masked webhook,createdAt array; load error |
| createLoggerKey | auth,webhook<=300,label<=30; regex; insert own random code | key or validation/create error |
| updateLoggerKey | auth,code14,optional webhook<=300/label<=30; own constrained update; new timestamp | ok; rejects no updated rows; empty values not applied |
| deleteLoggerKey | auth,code14; own constrained delete | ok; DB deletion error not checked |
| listScripts | auth; select own metadata/content descending updated_at | array/error |
| updateScript | auth,UUID,content1..500000,title<=100 optional; owner row lookup; remote update then local update | ok/error; local write result not checked |
| deleteScript | auth,UUID; own row; remote deletion attempt then local deletion | ok even possible remote failure |
| uploadPasteFn | content nonblank<=500000; supported host; title<=100; auth optional clipped4000 | provider raw/view; Gist/Pastefy optional save best-effort |
| uploadPastefyFn | content nonblank<=500000; title<=100 | anonymous Pastefy id/raw, no app save |
| resolveRobloxUser | username[A-Za-z0-9_]1..20 | foundfalse or id/name/displayName/avatarUrl |
| obfuscateMoonwareFn | script nonblank<=400000 | remote transformation result/scriptId/purged or error |
| getLeaderboard | no input | privileged capped queries→best/most |

Queries are owner constrained for key/script CRUD; leaderboard reads Discord-owner global rows; broadcast/relay resolve logger code then insert/forward. uploadPasteFn validates host/content but doesn't require auth before remote upload; optional auth controls best-effort local save only. Upload save failures caught/logged; successful upload may not appear in Scripts. updateScript checks remote status then doesn't verify local update. deleteScript doesn't check remote HTTP status, catches network exceptions, then deletes local row; no distributed transactions.

External integrations:
- Discord https://discord.com/oauth2/authorize; APIv10/oauth2/token POST and/users/@me GET; webhook POST. identify-only, no bot/guild membership or role lookup.
- Roblox users.roblox.com/v1/usernames/users POST {usernames,excludeBannedUsers:false}; thumbnails.roblox.com/v1/users/avatar-headshot GET userIds,size150x150,formatPng,isCircularfalse. RoProxy equivalent fallback hosts. Three attempts delays300/600/900ms then fallback on failure; empty successful primary lookup not retried at proxy; avatar can be blank.
- Pastefy https://pastefy.app/api/v2/paste POST, /paste/{id} PUT/DELETE. Main sends optional API key and UNLISTED/PASTE; PS helper unauthenticated. Saved edits require configured key.
- Paste.rs https://paste.rs POST text/plain→URL; no app saved row.
- SourceBin https://sourceb.in/api/bins POST one file/languageId25; CDN/bins/{key}/0; no app saved row.
- GitHub https://api.github.com/gists POST;/gists/{id} PATCH/DELETE; token account; public:false means unlisted/secret Gist, not authenticated-only access. Filename sanitized/capped60, stable raw path; no live provider check.
- Luarmor-labelled option is an external Lovable-hosted paste table POST/rest/v1/pastes with random10-digit ID/public Lua; not official Luarmor API. Backend URL/publishable key omitted; result uses apiluarmor.lovable.app files/paste paths.
- Moonware https://moonware-obfuscator-fanz.onrender.com/api/stats GET;/api/scripts GET;/api/scripts/{id} DELETE;/api/upload POST. If tokens exhausted or upload fails it may purge existing remote scripts then retry once. **Potentially destructive external behavior; not triggered by audit.**
- Google Fonts stylesheet/fonts files; Lucide and Radix packages; public wiki/other art hosts; Scriptblox/TikTok/invite links; same-origin project asset paths. Remote script loaders are not reproduced.

Environment **names only**, values/presence not exported: DISCORD_CLIENT_ID,DISCORD_CLIENT_SECRET,DISCORD_SESSION_SECRET; GITHUB_PERSONAL_ACCESS_TOKEN; PASTEFY_API_KEY; LOVABLE_DB_MIGRATION_URL; generated SUPABASE_URL,SUPABASE_PUBLISHABLE_KEY,SUPABASE_SERVICE_ROLE_KEY; VITE_SUPABASE_URL,VITE_SUPABASE_PUBLISHABLE_KEY,VITE_SUPABASE_PROJECT_ID; LOVABLE_CRON_SECRET,LOVABLE_CRON_SECRET_PREVIOUS. Exact static process.env reads are in module inventory; dynamic reads can use names not mechanically enumerated. Backend URLs/project identifiers are omitted.

## 9. Storage, defaults and automatic work

Historical browser keys intentionally retained: tradescam.v2.discordToken (sensitive); deviceSecret(sensitive); theme; tutorialSeen; username/idMode/manualId; webhook/activeLoggerKey(sensitive); selected/skins/gears/category; visual/swapAll/customLoadstring/allInOne/antiLeave; uploadHost/obfuscator/gistName/tab. Prefix tradescam.v2. applies to each listed main suffix. PS prefix tradescam.ps.v1.:webhook,selected,visual,freezeMode,duelsMode,customLoadstring,allInOne,obfuscateAll,obfMode,autoPastefy. Intro sessionStorage key intro-played. No real values were exported.

usePersistedState restores JSON in an effect and saves after a restored ref is marked; invalid/unavailable storage ignored. Stored values generally not schema-validated; provider/obfuscator IDs explicitly filtered. Device values not database preferences.

Main defaults empty identity/webhook/key/selections; idModefalse; categoryBrainrots; visualCustom; SwapAll/AllInOne/AntiLeavefalse; Pastefy; Moonware; gistNametrade-scam; tabmain. PS defaults empty webhook; >=30M items selected; Custom; freeze/duels modes; blank custom; AllInOne/obfuscation/autoUploadfalse; scopeboth. Restored settings can override.

Automatic work: session/key/script reads, username debounce/cache, popup closure polling, leaderboard5sec invalidation, theme MutationObserver, intro/toast/ripple/copy timers, canvas visibility/frame loops, tutorial frames/audio. No application realtime subscription or configured schedule/cron job found. Generated cron verification helper presence doesn't establish a schedule.

## 10. Exact design specification and dependencies

The full1160-line global CSS below and JSX attributes/classes in the content appendix are authoritative for exact colors, gradients, typography, shadows, outlines, spacing, radius, interactive and responsive states. No inspiration image substituted. OKLCH/color-mix is the original color model; HEX/RGB literals remain in older CSS/canvas/OAuth HTML. OKLCH to8-bit RGB requires gamut clipping/rounding; original CSS/alpha takes precedence. A separate browser-derived RGB table could not be retained after temporary workspace loss and isn't invented here.

Base radius1.25rem(20px at default16px root); sm/md/lg/xl/2xl offsets-4/-2/0/+4/+8px. Native utility radius varies; cards aren't uniformly20px. Semantic roles background/foreground/card/popover/primary/secondary/muted/accent/destructive/border/input/ring and foreground counterparts. Scene roles aurora-mint/aurora-cyan/ice-line/glass-deep/scene-filter. Theme swatch HEX values are illustrative, not exact OKLCH token conversions.

Aurora: Manrope body/Space Grotesk display, cyan/mint glacier. Solar: Space Grotesk amber/orange sunset. Crimson: Manrope body/Playfair Display titles red/smoke. Midnight Void: Outfit violet/cyan space. Root additionally loads Orbitron,Rajdhani,Cinzel,Bebas Neue,Barlow Condensed,Audiowide and font variants. Head font links, not remote CSS import.

Paper uses token color-mix,1px border/token radius/16px blur/tinted shadow. Dock pills18px blur and primary active. Leaderboard grid3rem/1fr/auto gap1rem; chip.72rem/.6rem radius/.25rem .6rem padding. Tour spotlight9999px dimming shadow,.55s easing. Base transitions.22s colors/shadows,.18s transform. Background camera28s,ribbons18/23s,mist14s,snow20/34s,profile ring8s. Duplicated star-twinkle names exist: later keyframes win. Reduced-motion rules don't cover every newer effect.

Tailwind default sm640px/md768px; no custom breakpoint overrides found. useIsMobile<768. Exact CSS media queries below. Most pages max48rem, leaderboard56rem; credits article24rem. Tiny9–11px labels occur; headings generally36–48px. Overflow is hidden globally, which may conceal clipping; signed-in layout not verified. Generator inline hsl(var(--primary)) wraps OKLCH and can be invalid; no fix made.

Reusable Button primitive uses class-variance-authority: default/destructive/outline/secondary/ghost/link variants; default h9,smh8,lgh10,iconh9w9; Radix Slot for asChild; focus ring and disabled opacity. Custom pages also use raw buttons/FxButton/paper-btn/chip-btn. components.json style new-york,baseColorslate,cssVariablestrue,iconLibrarylucide,rtlfalse,aliases to src. File listing below distinguishes actual module imports from unused primitives.

Vite config delegates to @lovable.dev/vite-tanstack-config including React/TanStack/Tailwind/alias/worker tooling. Wrangler main@tanstack/react-start/server-entry,compatibility_date2025-09-24,nodejs_compat,name tanstack-start-app. TypeScript ES2022/react-jsx/ESNext/bundler/strict/noEmit,@/*→src/*; noUncheckedIndexedAccess/exactOptionalPropertyTypes not enabled in inspected options. ESLint TS/ReactHooks/Refresh+Prettier; unused vars off. Prettier100width,semi,true double quotes,trailingCommaall. Bun saveTextLockfile=false. Generated routeTree shouldn't be manually edited. drizzle/schema blank; generated backend configuration not reproduced with private identifiers.

Dependency declarations and versions from the checked-in npm lockfile included separately; not an independent installed-package/vulnerability scan. Existing hits.test.ts asserts100000000 qualifies and99999999 doesn't. Utility excludes nonfinite. Current leaderboard no longer uses this threshold feed filter. No fresh tests run because no implementation changed; no coverage for dedupe/base ranking/auth/upload/tour/CRUD. No manual build/typecheck or server restart performed.

## 11. Catalog, assets and findings

Effective catalog592 Brainrots,16 skins,22 gears;200 filtered project files,108 parsed modules,69 asset entries. DATA+EXTRA_BRAINROTS dedupe first case-insensitive occurrence; sort descending gen then locale name. gen in **millions/s**:0.001=1000/s. No live wiki synchronization job despite auto-synced comments. Icon map merges extras then overrides. Current art/value correctness externally unchecked. Rarity order OG,Secret,Brainrot God,Mythic,Legendary,Epic,Rare,Common. All592 actual names/values/rarities/icon URLs below.

Eight missing catalog icons: Brunito Marsito; Naughty Naughty; Trickolino; Las Vaquitas Saturnitas; La Vacca Prese Presente; Reindeer Tralala; Ginger Cisterna; Gorillo Subwoofero. Six missing rarities: Dug Dug Dug; Noo my examine; Noo My Gold; Noo My Heart; Noo My Candy; To To To Sahur. Asset inventory includes replaced/unused pointers as well as active ones; source references establish usage. Bundled image URLs resolved by Vite, not invented stable production URLs. External pointer absolute URLs constructed from published origin are references, not reachability checks.

Main unresolved findings: duplicates inflate LOGS; ranking uses full stored rate not base catalog; cap20000; PS upload not saved; remote/local operations best-effort; heuristic tour completion; browser-key storage sensitive; DiscordGate disabled-config fallback and browser-secret owner support; plaintext stored webhook; trusted client hit values; empty selection fallback; residual trade-scam naming/Boa Hub author; incomplete reduced-motion coverage/invalid model wrapper; historical hydration warning. No fixes/reset/additions performed. Proposed eleven new Brainrots remain outside this audit's changes; current presence checked below, not assumed from prior messages.

## 12. Reading the appendices

The rest is detailed static evidence. Safe short string literals include identifiers as well as UI copy; dynamic rendered values depend on source conditions and private records are never filled in. Event/attribute entries reference handlers but exclude executable exploit strings. Source file inventory is descriptive, not a source archive; dependency tree/build/repository/private credentials remain excluded. CSS/migration excerpts are included because they specify design/schema without private data.

## Appendix A. Complete filtered file inventory and purposes

| File | Bytes | Purpose | Imported by |
|---|---:|---|---|
| .gitignore | 334 | Repository/tooling configuration |  |
| .lovable/plan/add-hydra-serpent-and-repair-requested-images-2026-09-19.md | 777 | Archived project plan |  |
| .lovable/plan/cinematic-winter-aurora-redesign-2026-09-19.md | 1561 | Archived project plan |  |
| .prettierignore | 83 | Repository/tooling configuration |  |
| .prettierrc | 90 | Repository/tooling configuration |  |
| AGENTS.md | 270 | Project implementation conventions |  |
| bun.lockb | 313504 | Bun binary dependency lockfile |  |
| bunfig.toml | 35 | Bun installation settings |  |
| components.json | 443 | shadcn conventions and aliases |  |
| drizzle/migrations/0000_migration.sql | 425 | Database migration SQL or generated migration snapshot |  |
| drizzle/migrations/0001_saved_scripts.sql | 586 | Database migration SQL or generated migration snapshot |  |
| drizzle/migrations/0002_hits_leaderboard.sql | 811 | Database migration SQL or generated migration snapshot |  |
| drizzle/migrations/meta/0000_snapshot.json | 336 | Database migration SQL or generated migration snapshot |  |
| drizzle/migrations/meta/0001_snapshot.json | 336 | Database migration SQL or generated migration snapshot |  |
| drizzle/migrations/meta/0002_snapshot.json | 336 | Database migration SQL or generated migration snapshot |  |
| drizzle/migrations/meta/_journal.json | 489 | Database migration SQL or generated migration snapshot |  |
| drizzle/schema.ts | 60 | Intentionally blank generated schema file |  |
| drizzle.config.ts | 245 | Migration tooling configuration with environment name only |  |
| eslint.config.js | 881 | Lint rules |  |
| package-lock.json | 371691 | npm-resolved lockfile snapshot |  |
| package.json | 3079 | Package declarations and scripts |  |
| roadmap.md | 605 | Prior project task checklist |  |
| src/assets/arctic-aurora-bg.jpg | 188256 | Image/video/audio asset or external asset-pointer metadata | src/components/AuroraBackdrop.tsx, src/components/Intro.tsx |
| src/assets/base-skins/aquatic.png.asset.json | 439 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/bee-emperor.png.asset.json | 451 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/bunny-basket.png.asset.json | 454 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/christmas.png.asset.json | 445 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/easter.png.asset.json | 436 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/gingerbread.png.asset.json | 451 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/halloween.png.asset.json | 445 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/honey-bee-base.png.asset.json | 459 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/lucky.png.asset.json | 433 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/octo.png.asset.json | 430 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/pot-of-gold.png.asset.json | 451 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/rose.png.asset.json | 430 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/summer.png.asset.json | 436 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/taco.png.asset.json | 430 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/tralala.png.asset.json | 439 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/base-skins/valentines.png.asset.json | 448 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/credits-bg.mp4.asset.json | 451 | Image/video/audio asset or external asset-pointer metadata | src/routes/credits.tsx |
| src/assets/crimson-bg.jpg | 187152 | Image/video/audio asset or external asset-pointer metadata | src/components/AuroraBackdrop.tsx |
| src/assets/gears/alien-slap.png.asset.json | 447 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/blackhole-bomb.png.asset.json | 459 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/bloodmoon-hammer.png.asset.json | 465 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/bloodmoon-slap.png.asset.json | 459 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/candy-sentry.webp.asset.json | 456 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/cupids-wings.png.asset.json | 453 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/cursed-slap.png.asset.json | 450 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/cyber-slap.png.asset.json | 447 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/demons-head.png.asset.json | 450 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/divine-slap.png.asset.json | 450 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/lava-blaster.png.asset.json | 453 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/lava-slap.png.asset.json | 445 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/phantom-slap.png.asset.json | 453 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/radioactive-airstrike.png.asset.json | 480 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/radioactive-slap.png.asset.json | 465 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/rainbow-hammer.png.asset.json | 459 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/rainbow-slap.png.asset.json | 453 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/santas-sleigh.png.asset.json | 456 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/waverider.png.asset.json | 444 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/witchs-broom.png.asset.json | 453 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/yin-yang-lamp.png.asset.json | 456 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/gears/yin-yang-slap.png.asset.json | 456 | Image/video/audio asset or external asset-pointer metadata | src/lib/cosmetics.ts |
| src/assets/generation-tutorial.mov.asset.json | 482 | Image/video/audio asset or external asset-pointer metadata |  |
| src/assets/headless_horseman.png.asset.json | 468 | Image/video/audio asset or external asset-pointer metadata |  |
| src/assets/headless_horseman.webp.asset.json | 472 | Image/video/audio asset or external asset-pointer metadata | src/lib/brainrotIcons.ts |
| src/assets/hydra_serpent.png.asset.json | 457 | Image/video/audio asset or external asset-pointer metadata | src/lib/brainrotIcons.ts |
| src/assets/la_anniversary_grande.png.asset.json | 482 | Image/video/audio asset or external asset-pointer metadata | src/lib/brainrotIcons.ts |
| src/assets/los_chillis.png.asset.json | 452 | Image/video/audio asset or external asset-pointer metadata | src/lib/brainrotIcons.ts |
| src/assets/los_secret_combinasionas.png.asset.json | 489 | Image/video/audio asset or external asset-pointer metadata |  |
| src/assets/los_secret_combinasionas_fixed.png.asset.json | 491 | Image/video/audio asset or external asset-pointer metadata | src/lib/brainrotIcons.ts |
| src/assets/moby_bros.png.asset.json | 445 | Image/video/audio asset or external asset-pointer metadata |  |
| src/assets/moby_bros_fixed.png.asset.json | 446 | Image/video/audio asset or external asset-pointer metadata | src/lib/brainrotIcons.ts |
| src/assets/moon.png | 1353325 | Image/video/audio asset or external asset-pointer metadata | src/components/MoonLink.tsx |
| src/assets/owner-avatar.webp.asset.json | 458 | Image/video/audio asset or external asset-pointer metadata | src/routes/credits.tsx |
| src/assets/pizza_and_ranch.png.asset.json | 462 | Image/video/audio asset or external asset-pointer metadata |  |
| src/assets/pizza_and_ranch_fixed.png.asset.json | 464 | Image/video/audio asset or external asset-pointer metadata | src/lib/brainrotIcons.ts |
| src/assets/sammyni_fattini.png.asset.json | 464 | Image/video/audio asset or external asset-pointer metadata | src/lib/brainrotIcons.ts |
| src/assets/signin-avatar.webp.asset.json | 460 | Image/video/audio asset or external asset-pointer metadata | src/components/DiscordAuth.tsx |
| src/assets/signin-bg.mp4.asset.json | 447 | Image/video/audio asset or external asset-pointer metadata | src/components/DiscordAuth.tsx |
| src/assets/solar-bg.jpg | 192706 | Image/video/audio asset or external asset-pointer metadata | src/components/AuroraBackdrop.tsx |
| src/assets/tutorial/step0.mp3.asset.json | 480 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/tutorial/step1.mp3.asset.json | 480 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/tutorial/step2.mp3.asset.json | 480 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/tutorial/step3.mp3.asset.json | 480 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/tutorial/step4.mp3.asset.json | 479 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/tutorial/step5.mp3.asset.json | 479 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/tutorial/step6.mp3.asset.json | 479 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/tutorial/step7.mp3.asset.json | 479 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/tutorial/step8.mp3.asset.json | 480 | Image/video/audio asset or external asset-pointer metadata | src/components/Tutorial.tsx |
| src/assets/void-bg.jpg | 415076 | Image/video/audio asset or external asset-pointer metadata | src/components/AuroraBackdrop.tsx |
| src/components/AuroraBackdrop.tsx | 1468 | Theme-observed scenery and atmospheric layers | src/routes/index.tsx, src/routes/leaderboard.tsx, src/routes/profile.tsx, src/routes/ps.tsx, src/routes/scripts.tsx |
| src/components/BrainrotIcon.tsx | 616 | Shared catalog icon renderer | src/routes/ps.tsx |
| src/components/CosmeticIcon.tsx | 524 | Generic media icon renderer | src/components/TargetPicker.tsx, src/routes/index.tsx, src/routes/ps.tsx |
| src/components/DiscordAuth.tsx | 13762 | Standalone Discord sign-in control and shared mandatory gate | src/components/NavDock.tsx, src/routes/__root.tsx |
| src/components/FxButton.tsx | 1044 | Ripple/press button wrapper | src/routes/index.tsx, src/routes/ps.tsx |
| src/components/Intro.tsx | 2437 | Once-per-session introductory overlay | src/components/DiscordAuth.tsx, src/routes/index.tsx |
| src/components/MoonLink.tsx | 1409 | Moon-transition navigation helper |  |
| src/components/NavDock.tsx | 3443 | Shared navigation, session display and logout | src/routes/__root.tsx, src/routes/profile.tsx |
| src/components/StarField.tsx | 5005 | Animated pointer-reactive canvas stars | src/routes/index.tsx, src/routes/ps.tsx |
| src/components/SwapCtl.tsx | 470 | Mode swap control | src/routes/index.tsx, src/routes/ps.tsx |
| src/components/TargetPicker.tsx | 4801 | Portaled catalog picker/filter dialog | src/routes/index.tsx, src/routes/ps.tsx |
| src/components/Tutorial.tsx | 9548 | Nine-step spotlight tour and MP3 narration | src/routes/__root.tsx |
| src/components/ui/accordion.tsx | 2000 | Reusable design-system accordion primitive; file presence does not imply rendered usage |  |
| src/components/ui/alert-dialog.tsx | 4351 | Reusable design-system alert-dialog primitive; file presence does not imply rendered usage |  |
| src/components/ui/alert.tsx | 1589 | Reusable design-system alert primitive; file presence does not imply rendered usage |  |
| src/components/ui/aspect-ratio.tsx | 143 | Reusable design-system aspect-ratio primitive; file presence does not imply rendered usage |  |
| src/components/ui/avatar.tsx | 1413 | Reusable design-system avatar primitive; file presence does not imply rendered usage |  |
| src/components/ui/badge.tsx | 1123 | Reusable design-system badge primitive; file presence does not imply rendered usage |  |
| src/components/ui/breadcrumb.tsx | 2749 | Reusable design-system breadcrumb primitive; file presence does not imply rendered usage |  |
| src/components/ui/button.tsx | 1851 | Reusable design-system button primitive; file presence does not imply rendered usage | src/components/ui/alert-dialog.tsx, src/components/ui/calendar.tsx, src/components/ui/carousel.tsx, src/components/ui/pagination.tsx, src/components/ui/sidebar.tsx |
| src/components/ui/calendar.tsx | 7210 | Reusable design-system calendar primitive; file presence does not imply rendered usage |  |
| src/components/ui/card.tsx | 1817 | Reusable design-system card primitive; file presence does not imply rendered usage |  |
| src/components/ui/carousel.tsx | 6200 | Reusable design-system carousel primitive; file presence does not imply rendered usage |  |
| src/components/ui/chart.tsx | 10570 | Reusable design-system chart primitive; file presence does not imply rendered usage |  |
| src/components/ui/checkbox.tsx | 1028 | Reusable design-system checkbox primitive; file presence does not imply rendered usage |  |
| src/components/ui/collapsible.tsx | 335 | Reusable design-system collapsible primitive; file presence does not imply rendered usage |  |
| src/components/ui/command.tsx | 4876 | Reusable design-system command primitive; file presence does not imply rendered usage |  |
| src/components/ui/context-menu.tsx | 7391 | Reusable design-system context-menu primitive; file presence does not imply rendered usage |  |
| src/components/ui/dialog.tsx | 3801 | Reusable design-system dialog primitive; file presence does not imply rendered usage | src/components/ui/command.tsx |
| src/components/ui/drawer.tsx | 2973 | Reusable design-system drawer primitive; file presence does not imply rendered usage |  |
| src/components/ui/dropdown-menu.tsx | 7596 | Reusable design-system dropdown-menu primitive; file presence does not imply rendered usage |  |
| src/components/ui/form.tsx | 4201 | Reusable design-system form primitive; file presence does not imply rendered usage |  |
| src/components/ui/hover-card.tsx | 1246 | Reusable design-system hover-card primitive; file presence does not imply rendered usage |  |
| src/components/ui/input-otp.tsx | 2161 | Reusable design-system input-otp primitive; file presence does not imply rendered usage |  |
| src/components/ui/input.tsx | 776 | Reusable design-system input primitive; file presence does not imply rendered usage | src/components/ui/sidebar.tsx |
| src/components/ui/label.tsx | 716 | Reusable design-system label primitive; file presence does not imply rendered usage | src/components/ui/form.tsx |
| src/components/ui/menubar.tsx | 8546 | Reusable design-system menubar primitive; file presence does not imply rendered usage |  |
| src/components/ui/navigation-menu.tsx | 5109 | Reusable design-system navigation-menu primitive; file presence does not imply rendered usage |  |
| src/components/ui/pagination.tsx | 2739 | Reusable design-system pagination primitive; file presence does not imply rendered usage |  |
| src/components/ui/popover.tsx | 1352 | Reusable design-system popover primitive; file presence does not imply rendered usage |  |
| src/components/ui/progress.tsx | 781 | Reusable design-system progress primitive; file presence does not imply rendered usage |  |
| src/components/ui/radio-group.tsx | 1390 | Reusable design-system radio-group primitive; file presence does not imply rendered usage |  |
| src/components/ui/resizable.tsx | 1552 | Reusable design-system resizable primitive; file presence does not imply rendered usage |  |
| src/components/ui/scroll-area.tsx | 1635 | Reusable design-system scroll-area primitive; file presence does not imply rendered usage |  |
| src/components/ui/select.tsx | 5734 | Reusable design-system select primitive; file presence does not imply rendered usage |  |
| src/components/ui/separator.tsx | 723 | Reusable design-system separator primitive; file presence does not imply rendered usage | src/components/ui/sidebar.tsx |
| src/components/ui/sheet.tsx | 4233 | Reusable design-system sheet primitive; file presence does not imply rendered usage | src/components/ui/sidebar.tsx |
| src/components/ui/sidebar.tsx | 23859 | Reusable design-system sidebar primitive; file presence does not imply rendered usage |  |
| src/components/ui/skeleton.tsx | 239 | Reusable design-system skeleton primitive; file presence does not imply rendered usage | src/components/ui/sidebar.tsx |
| src/components/ui/slider.tsx | 1025 | Reusable design-system slider primitive; file presence does not imply rendered usage |  |
| src/components/ui/sonner.tsx | 734 | Reusable design-system sonner primitive; file presence does not imply rendered usage |  |
| src/components/ui/switch.tsx | 1156 | Reusable design-system switch primitive; file presence does not imply rendered usage |  |
| src/components/ui/table.tsx | 2820 | Reusable design-system table primitive; file presence does not imply rendered usage |  |
| src/components/ui/tabs.tsx | 1891 | Reusable design-system tabs primitive; file presence does not imply rendered usage |  |
| src/components/ui/textarea.tsx | 677 | Reusable design-system textarea primitive; file presence does not imply rendered usage |  |
| src/components/ui/toggle-group.tsx | 1752 | Reusable design-system toggle-group primitive; file presence does not imply rendered usage |  |
| src/components/ui/toggle.tsx | 1491 | Reusable design-system toggle primitive; file presence does not imply rendered usage | src/components/ui/toggle-group.tsx |
| src/components/ui/tooltip.tsx | 1278 | Reusable design-system tooltip primitive; file presence does not imply rendered usage | src/components/ui/sidebar.tsx |
| src/hooks/use-mobile.tsx | 576 | 768px mobile breakpoint hook | src/components/ui/sidebar.tsx |
| src/integrations/supabase/auth-attacher.ts | 611 | Generated backend client/auth/types infrastructure |  |
| src/integrations/supabase/auth-middleware.ts | 3236 | Generated backend client/auth/types infrastructure |  |
| src/integrations/supabase/client.server.ts | 2753 | Generated backend client/auth/types infrastructure |  |
| src/integrations/supabase/client.ts | 3569 | Generated backend client/auth/types infrastructure | src/integrations/supabase/auth-attacher.ts |
| src/integrations/supabase/cron-auth.ts | 1109 | Generated backend client/auth/types infrastructure |  |
| src/integrations/supabase/previewAuthStorage.ts | 7438 | Generated backend client/auth/types infrastructure | src/integrations/supabase/client.ts |
| src/integrations/supabase/types.ts | 8183 | Generated backend client/auth/types infrastructure | src/integrations/supabase/auth-middleware.ts, src/integrations/supabase/client.server.ts, src/integrations/supabase/client.ts |
| src/lib/brainrotIcons.ts | 31743 | Merged icon map with explicit art overrides | src/components/BrainrotIcon.tsx, src/routes/index.tsx, src/routes/leaderboard.tsx, src/routes/ps.tsx |
| src/lib/brainrots.ts | 14395 | Primary catalog, deduplication, generation map and visual enum | src/components/TargetPicker.tsx, src/lib/brainrotsExtra.ts, src/routes/index.tsx, src/routes/ps.tsx |
| src/lib/brainrotsExtra.ts | 40974 | Additional catalog and icon data | src/lib/brainrotIcons.ts, src/lib/brainrots.ts |
| src/lib/cosmetics.ts | 5086 | Base skin and gear names with asset mappings | src/routes/index.tsx |
| src/lib/discordAuth.server.ts | 5467 | Custom Discord OAuth, state and session signing | src/routes/api/public/auth/discord/callback.ts, src/routes/api/public/auth/discord/session.ts, src/routes/api/public/auth/discord/start.ts |
| src/lib/externalObf.functions.ts | 2486 | Moonware remote upload, stats and purge behavior | src/routes/index.tsx |
| src/lib/hits.test.ts | 317 | Two threshold regression tests |  |
| src/lib/hits.ts | 548 | Threshold and generation formatting helpers | src/lib/hits.test.ts, src/routes/leaderboard.tsx |
| src/lib/leaderboard.functions.ts | 3164 | Privileged capped leaderboard reads and aggregation | src/routes/leaderboard.tsx |
| src/lib/localObf.ts | 4155 | Local script transformation helpers; operational source excluded | src/routes/index.tsx |
| src/lib/loggerKey.functions.ts | 4413 | Owner-constrained logger key CRUD | src/routes/index.tsx, src/routes/profile.tsx |
| src/lib/loggerKey.server.ts | 1796 | Legacy encrypted logger-key compatibility |  |
| src/lib/luaObf.ts | 1827 | Lua/webhook encoding helpers; operational source excluded | src/routes/index.tsx, src/routes/ps.tsx |
| src/lib/owner.server.ts | 502 | Server owner identity resolution |  |
| src/lib/ownerAuth.ts | 918 | Browser owner credential resolver and snowflake date helper | src/routes/index.tsx, src/routes/profile.tsx, src/routes/scripts.tsx |
| src/lib/paste.functions.ts | 5936 | Five upload provider implementations and optional local save | src/routes/index.tsx |
| src/lib/pastefy.functions.ts | 1224 | Separate anonymous Pastefy upload helper | src/routes/ps.tsx |
| src/lib/rarities.ts | 19091 | Brainrot rarity map and filter order | src/components/TargetPicker.tsx |
| src/lib/roblox.functions.ts | 2732 | Username/avatar lookup and retry/fallback | src/routes/index.tsx |
| src/lib/scriptTemplate.ts | 661 | Main Lua generation template; operational source excluded | src/routes/index.tsx |
| src/lib/scriptTemplatePS.ts | 27411 | PS scanner Lua template; operational source excluded | src/routes/ps.tsx |
| src/lib/scripts.functions.ts | 3680 | Saved-script owner reads and remote/local edit/delete | src/routes/scripts.tsx |
| src/lib/theme.ts | 850 | Theme options and device-local selection persistence | src/routes/__root.tsx, src/routes/profile.tsx |
| src/lib/utils.ts | 169 | clsx and Tailwind class merge helper | src/components/ui/accordion.tsx, src/components/ui/alert-dialog.tsx, src/components/ui/alert.tsx, src/components/ui/avatar.tsx, src/components/ui/badge.tsx, src/components/ui/breadcrumb.tsx, src/components/ui/button.tsx, src/components/ui/calendar.tsx, src/components/ui/card.tsx, src/components/ui/carousel.tsx, src/components/ui/chart.tsx, src/components/ui/checkbox.tsx, src/components/ui/command.tsx, src/components/ui/context-menu.tsx, src/components/ui/dialog.tsx, src/components/ui/drawer.tsx, src/components/ui/dropdown-menu.tsx, src/components/ui/form.tsx, src/components/ui/hover-card.tsx, src/components/ui/input-otp.tsx, src/components/ui/input.tsx, src/components/ui/label.tsx, src/components/ui/menubar.tsx, src/components/ui/navigation-menu.tsx, src/components/ui/pagination.tsx, src/components/ui/popover.tsx, src/components/ui/progress.tsx, src/components/ui/radio-group.tsx, src/components/ui/resizable.tsx, src/components/ui/scroll-area.tsx, src/components/ui/select.tsx, src/components/ui/separator.tsx, src/components/ui/sheet.tsx, src/components/ui/sidebar.tsx, src/components/ui/skeleton.tsx, src/components/ui/slider.tsx, src/components/ui/switch.tsx, src/components/ui/table.tsx, src/components/ui/tabs.tsx, src/components/ui/textarea.tsx, src/components/ui/toggle-group.tsx, src/components/ui/toggle.tsx, src/components/ui/tooltip.tsx |
| src/routeTree.gen.ts | 10165 | Generated route registration | src/router.tsx |
| src/router.tsx | 2544 | Router creation and default error screen | src/routeTree.gen.ts |
| src/routes/__root.tsx | 3157 | HTML shell, metadata, Discord gate and shared navigation/tutorial layout | src/routeTree.gen.ts |
| src/routes/api/public/auth/discord/callback.ts | 3347 | Public HTTP handler for /api/public/auth/discord/callback | src/routeTree.gen.ts |
| src/routes/api/public/auth/discord/session.ts | 659 | Public HTTP handler for /api/public/auth/discord/session | src/routeTree.gen.ts |
| src/routes/api/public/auth/discord/start.ts | 1999 | Public HTTP handler for /api/public/auth/discord/start | src/routeTree.gen.ts |
| src/routes/api/public/hits/broadcast.ts | 3061 | Public HTTP handler for /api/public/hits/broadcast | src/routeTree.gen.ts |
| src/routes/api/public/webhook/relay.ts | 1904 | Public HTTP handler for /api/public/webhook/relay | src/routeTree.gen.ts |
| src/routes/credits.tsx | 2859 | Public owner credit content and uploaded video/avatar | src/routeTree.gen.ts |
| src/routes/index.tsx | 39100 | Main generator with Main, Promote and Auto Accept tabs | src/routeTree.gen.ts |
| src/routes/leaderboard.tsx | 6505 | Polled global leaderboard presentation | src/routeTree.gen.ts |
| src/routes/profile.tsx | 11905 | Discord profile, key/webhook management and theme selection | src/routeTree.gen.ts |
| src/routes/ps.tsx | 17601 | PS scanner generator screen | src/routeTree.gen.ts |
| src/routes/scripts.tsx | 8051 | Owner saved-script listing and inline editor | src/routeTree.gen.ts |
| src/styles.css | 51535 | Exact global tokens, theme identities, custom CSS and animations |  |
| supabase/config.toml | 35 | Project configuration or utility |  |
| tsconfig.json | 672 | TypeScript compiler and aliases |  |
| vite.config.ts | 580 | Lovable TanStack Vite configuration wrapper |  |
| wrangler.jsonc | 223 | Worker entry, compatibility date and Node-compat flag |  |

Excluded paths: .env, .git, .jj, node_modules, .oj-cache, dist, .output, tsconfig.tsbuildinfo. All included paths/hashes are also in source-inventory.json.

## Appendix B. Modules, component relationships, functions and exact static UI data

The following inventory is AST-extracted. Import statements establish relationships; declared functions include nested helpers. JSX text and literals retain source lines. Conditional/private rendered values are not supplied.

### drizzle/schema.ts

Imports: .

Exports: .


### drizzle.config.ts

Imports: drizzle-kit ({ defineConfig }).

Exports: .


Environment names: LOVABLE_DB_MIGRATION_URL.

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "drizzle-kit"
    },
    {
      "line": 4,
      "value": "postgresql"
    },
    {
      "line": 5,
      "value": "./drizzle/schema.ts"
    },
    {
      "line": 6,
      "value": "./drizzle/migrations"
    },
    {
      "line": 8,
      "value": ""
    }
  ]
}
```

### eslint.config.js

Imports: @eslint/js (js); eslint-plugin-prettier/recommended (eslintPluginPrettier); globals (globals); eslint-plugin-react-hooks (reactHooks); eslint-plugin-react-refresh (reactRefresh); typescript-eslint (tseslint).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@eslint/js"
    },
    {
      "line": 2,
      "value": "eslint-plugin-prettier/recommended"
    },
    {
      "line": 3,
      "value": "globals"
    },
    {
      "line": 4,
      "value": "eslint-plugin-react-hooks"
    },
    {
      "line": 5,
      "value": "eslint-plugin-react-refresh"
    },
    {
      "line": 6,
      "value": "typescript-eslint"
    },
    {
      "line": 9,
      "value": "dist"
    },
    {
      "line": 9,
      "value": ".output"
    },
    {
      "line": 9,
      "value": ".vinxi"
    },
    {
      "line": 12,
      "value": "**/*.{ts,tsx}"
    },
    {
      "line": 18,
      "value": "react-hooks"
    },
    {
      "line": 19,
      "value": "react-refresh"
    },
    {
      "line": 23,
      "value": "react-refresh/only-export-components"
    },
    {
      "line": 23,
      "value": "warn"
    },
    {
      "line": 24,
      "value": "@typescript-eslint/no-unused-vars"
    },
    {
      "line": 24,
      "value": "off"
    }
  ]
}
```

### src/components/AuroraBackdrop.tsx

Imports: react ({ useEffect, useState }); @/assets/arctic-aurora-bg.jpg (auroraBackground); @/assets/solar-bg.jpg (solarBackground); @/assets/crimson-bg.jpg (crimsonBackground); @/assets/void-bg.jpg (voidBackground).

Exports: AuroraBackdrop (line 15).

Declared functions:
- Line 15: AuroraBackdrop() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@/assets/arctic-aurora-bg.jpg"
    },
    {
      "line": 3,
      "value": "@/assets/solar-bg.jpg"
    },
    {
      "line": 4,
      "value": "@/assets/crimson-bg.jpg"
    },
    {
      "line": 5,
      "value": "@/assets/void-bg.jpg"
    },
    {
      "line": 16,
      "value": "aurora"
    },
    {
      "line": 18,
      "value": "aurora"
    },
    {
      "line": 21,
      "value": "data-theme"
    },
    {
      "line": 26,
      "value": "arctic-scene"
    },
    {
      "line": 30,
      "value": ""
    },
    {
      "line": 33,
      "value": "arctic-scene-image"
    },
    {
      "line": 35,
      "value": "aurora-ribbon aurora-ribbon-a"
    },
    {
      "line": 36,
      "value": "aurora-ribbon aurora-ribbon-b"
    },
    {
      "line": 37,
      "value": "ice-mist"
    },
    {
      "line": 38,
      "value": "snow-layer snow-layer-near"
    },
    {
      "line": 39,
      "value": "snow-layer snow-layer-far"
    },
    {
      "line": 40,
      "value": "theme-grid"
    },
    {
      "line": 41,
      "value": "arctic-vignette"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 26,
      "name": "className",
      "value": "\"arctic-scene\""
    },
    {
      "line": 26,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 28,
      "name": "key",
      "value": "{theme}"
    },
    {
      "line": 29,
      "name": "src",
      "value": "{BG[theme] ?? auroraBackground}"
    },
    {
      "line": 30,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 31,
      "name": "width",
      "value": "{1920}"
    },
    {
      "line": 32,
      "name": "height",
      "value": "{1080}"
    },
    {
      "line": 33,
      "name": "className",
      "value": "\"arctic-scene-image\""
    },
    {
      "line": 35,
      "name": "className",
      "value": "\"aurora-ribbon aurora-ribbon-a\""
    },
    {
      "line": 36,
      "name": "className",
      "value": "\"aurora-ribbon aurora-ribbon-b\""
    },
    {
      "line": 37,
      "name": "className",
      "value": "\"ice-mist\""
    },
    {
      "line": 38,
      "name": "className",
      "value": "\"snow-layer snow-layer-near\""
    },
    {
      "line": 39,
      "name": "className",
      "value": "\"snow-layer snow-layer-far\""
    },
    {
      "line": 40,
      "name": "className",
      "value": "\"theme-grid\""
    },
    {
      "line": 41,
      "name": "className",
      "value": "\"arctic-vignette\""
    }
  ],
  "events": []
}
```

### src/components/BrainrotIcon.tsx

Imports: @/lib/brainrotIcons ({ BRAINROT_ICONS }).

Exports: BrainrotIcon (line 3).

Declared functions:
- Line 3: BrainrotIcon({ name, size = 20 }: { name: string; size?: number }) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@/lib/brainrotIcons"
    },
    {
      "line": 9,
      "value": "shrink-0 rounded-md border border-border bg-secondary/50"
    },
    {
      "line": 17,
      "value": ""
    },
    {
      "line": 18,
      "value": "lazy"
    },
    {
      "line": 19,
      "value": "async"
    },
    {
      "line": 20,
      "value": "shrink-0 rounded-md object-contain transition-transform duration-200"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 8,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 9,
      "name": "className",
      "value": "\"shrink-0 rounded-md border border-border bg-secondary/50\""
    },
    {
      "line": 10,
      "name": "style",
      "value": "{{ width: size, height: size }}"
    },
    {
      "line": 16,
      "name": "src",
      "value": "{url}"
    },
    {
      "line": 17,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 18,
      "name": "loading",
      "value": "\"lazy\""
    },
    {
      "line": 19,
      "name": "decoding",
      "value": "\"async\""
    },
    {
      "line": 20,
      "name": "className",
      "value": "\"shrink-0 rounded-md object-contain transition-transform duration-200\""
    },
    {
      "line": 21,
      "name": "style",
      "value": "{{ width: size, height: size }}"
    }
  ],
  "events": []
}
```

### src/components/CosmeticIcon.tsx

Imports: .

Exports: CosmeticIcon (line 1).

Declared functions:
- Line 1: CosmeticIcon({ url, size = 20 }: { url?: string; size?: number }) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 6,
      "value": "shrink-0 rounded-md border border-border bg-secondary/50"
    },
    {
      "line": 14,
      "value": ""
    },
    {
      "line": 15,
      "value": "lazy"
    },
    {
      "line": 16,
      "value": "async"
    },
    {
      "line": 17,
      "value": "shrink-0 rounded-md object-contain transition-transform duration-200"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 5,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 6,
      "name": "className",
      "value": "\"shrink-0 rounded-md border border-border bg-secondary/50\""
    },
    {
      "line": 7,
      "name": "style",
      "value": "{{ width: size, height: size }}"
    },
    {
      "line": 13,
      "name": "src",
      "value": "{url}"
    },
    {
      "line": 14,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 15,
      "name": "loading",
      "value": "\"lazy\""
    },
    {
      "line": 16,
      "name": "decoding",
      "value": "\"async\""
    },
    {
      "line": 17,
      "name": "className",
      "value": "\"shrink-0 rounded-md object-contain transition-transform duration-200\""
    },
    {
      "line": 18,
      "name": "style",
      "value": "{{ width: size, height: size }}"
    }
  ],
  "events": []
}
```

### src/components/DiscordAuth.tsx

Imports: react ({ useCallback, useEffect, useRef, useState }); @/components/Intro ({ Intro }); @/assets/signin-avatar.webp.asset.json (signinAvatar); @/assets/signin-bg.mp4.asset.json (signinBg).

Exports: DiscordAuth (line 34), DiscordGate (line 258).

Declared functions:
- Line 18: DiscordMark({ size = 16 }: { size?: number }) → inferred
- Line 34: DiscordAuth({
  className = "",
  onUser,
}: {
  className?: string;
  onUser?: (u: DiscordUser | null) => void;
}) → inferred
- Line 102: onMessage(event: MessageEvent) → inferred
- Line 153: signIn() → inferred
- Line 165: signOut() → inferred
- Line 258: DiscordGate({ children }: { children: React.ReactNode }) → inferred
- Line 296: onMessage(event: MessageEvent) → inferred
- Line 331: signIn() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 200,
      "text": "×"
    },
    {
      "line": 228,
      "text": "Sign in with Discord"
    },
    {
      "line": 230,
      "text": "Ties your session to your Discord account. Only your name and picture are read — nothing else."
    },
    {
      "line": 248,
      "text": "Cancel"
    },
    {
      "line": 368,
      "text": "Sign in"
    },
    {
      "line": 370,
      "text": "Sign in with Discord to unlock the logger."
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 3,
      "value": "@/components/Intro"
    },
    {
      "line": 4,
      "value": "@/assets/signin-avatar.webp.asset.json"
    },
    {
      "line": 5,
      "value": "@/assets/signin-bg.mp4.asset.json"
    },
    {
      "line": 14,
      "value": "tradescam.v2.discordToken"
    },
    {
      "line": 15,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 16,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 21,
      "value": "0 0 24 24"
    },
    {
      "line": 24,
      "value": "currentColor"
    },
    {
      "line": 26,
      "value": "shrink-0"
    },
    {
      "line": 35,
      "value": ""
    },
    {
      "line": 50,
      "value": ""
    },
    {
      "line": 70,
      "value": ""
    },
    {
      "line": 72,
      "value": ""
    },
    {
      "line": 104,
      "value": "discord-signin"
    },
    {
      "line": 105,
      "value": "string"
    },
    {
      "line": 105,
      "value": ""
    },
    {
      "line": 118,
      "value": ""
    },
    {
      "line": 120,
      "value": "Sign-in didn't finish. Try again."
    },
    {
      "line": 123,
      "value": "message"
    },
    {
      "line": 124,
      "value": "message"
    },
    {
      "line": 135,
      "value": ""
    },
    {
      "line": 137,
      "value": ""
    },
    {
      "line": 145,
      "value": ""
    },
    {
      "line": 155,
      "value": ""
    },
    {
      "line": 156,
      "value": "discord-signin"
    },
    {
      "line": 156,
      "value": "width=480,height=760"
    },
    {
      "line": 159,
      "value": "Pop-ups are blocked — allow them for this site and try again."
    },
    {
      "line": 172,
      "value": ""
    },
    {
      "line": 178,
      "value": "glow-field discord-pill flex items-center gap-2 rounded-full border border-primary/60 bg-card/60 py-1 pl-1 pr-2 backdrop-blur"
    },
    {
      "line": 182,
      "value": ""
    },
    {
      "line": 183,
      "value": "avatar-in h-6 w-6 shrink-0 rounded-full border border-border bg-secondary object-cover"
    },
    {
      "line": 186,
      "value": "flex h-6 w-6 items-center justify-center rounded-full border border-border bg-secondary/60 text-primary"
    },
    {
      "line": 190,
      "value": "out-in max-w-[130px] truncate text-[11px] font-bold uppercase tracking-widest text-foreground"
    },
    {
      "line": 194,
      "value": "button"
    },
    {
      "line": 196,
      "value": "Sign out"
    },
    {
      "line": 197,
      "value": "Sign out"
    },
    {
      "line": 198,
      "value": "ml-0.5 rounded-full px-1 text-[13px] leading-none text-muted-foreground transition hover:text-destructive"
    },
    {
      "line": 205,
      "value": "button"
    },
    {
      "line": 207,
      "value": "glow-field discord-pill flex items-center gap-2 rounded-full border border-primary/60 bg-primary/15 px-3 py-1.5 text-[10px] font-bold uppercase tracking-widest text-primary backdrop-blur transition hover:bg-primary/25"
    },
    {
      "line": 210,
      "value": "Sign in"
    },
    {
      "line": 210,
      "value": "Discord setup needed"
    },
    {
      "line": 216,
      "value": "discord-veil fixed inset-0 z-50 flex items-center justify-center bg-background/75 p-4 backdrop-blur-sm"
    },
    {
      "line": 222,
      "value": "discord-pop min-panel w-full max-w-sm p-6 text-center"
    },
    {
      "line": 225,
      "value": "mx-auto mb-4 flex h-14 w-14 items-center justify-center rounded-2xl border border-primary/40 bg-primary/10 text-primary"
    },
    {
      "line": 228,
      "value": "title-min text-xl font-black"
    },
    {
      "line": 229,
      "value": "mt-2 text-sm text-muted-foreground"
    },
    {
      "line": 234,
      "value": "button"
    },
    {
      "line": 237,
      "value": "mt-5 flex w-full items-center justify-center gap-2 rounded-xl bg-primary px-4 py-3 text-sm font-bold text-primary-foreground transition hover:bg-primary/90 disabled:cursor-not-allowed disabled:opacity-60"
    },
    {
      "line": 240,
      "value": "Waiting for Discord…"
    },
    {
      "line": 240,
      "value": "Continue with Discord"
    },
    {
      "line": 242,
      "value": "mt-3 text-xs font-semibold text-destructive"
    },
    {
      "line": 244,
      "value": "button"
    },
    {
      "line": 246,
      "value": "mt-3 text-[10px] uppercase tracking-[0.25em] text-muted-foreground transition hover:text-foreground"
    },
    {
      "line": 259,
      "value": "checking"
    },
    {
      "line": 259,
      "value": "in"
    },
    {
      "line": 259,
      "value": "out"
    },
    {
      "line": 259,
      "value": "checking"
    },
    {
      "line": 261,
      "value": ""
    },
    {
      "line": 265,
      "value": ""
    },
    {
      "line": 267,
      "value": ""
    },
    {
      "line": 288,
      "value": "in"
    },
    {
      "line": 288,
      "value": "out"
    },
    {
      "line": 298,
      "value": "discord-signin"
    },
    {
      "line": 299,
      "value": "string"
    },
    {
      "line": 299,
      "value": ""
    },
    {
      "line": 309,
      "value": "in"
    },
    {
      "line": 310,
      "value": "Sign-in didn't finish. Try again."
    },
    {
      "line": 312,
      "value": "message"
    },
    {
      "line": 313,
      "value": "message"
    },
    {
      "line": 317,
      "value": "out"
    },
    {
      "line": 325,
      "value": "in"
    },
    {
      "line": 333,
      "value": ""
    },
    {
      "line": 334,
      "value": "discord-signin"
    },
    {
      "line": 334,
      "value": "width=480,height=760"
    },
    {
      "line": 337,
      "value": "Pop-ups are blocked — allow them for this site and try again."
    },
    {
      "line": 347,
      "value": "in"
    },
    {
      "line": 350,
      "value": "relative flex min-h-screen items-center justify-center overflow-hidden bg-background px-4"
    },
    {
      "line": 359,
      "value": "pointer-events-none absolute inset-0 h-full w-full object-cover opacity-60"
    },
    {
      "line": 361,
      "value": "pointer-events-none absolute inset-0 bg-background/60 backdrop-blur-[2px]"
    },
    {
      "line": 362,
      "value": "discord-pop min-panel relative z-10 w-full max-w-sm p-7 text-center"
    },
    {
      "line": 365,
      "value": ""
    },
    {
      "line": 366,
      "value": "mx-auto mb-4 h-14 w-14 rounded-2xl border border-primary/40 object-cover"
    },
    {
      "line": 368,
      "value": "title-min text-2xl font-black"
    },
    {
      "line": 369,
      "value": "mt-2 text-sm text-muted-foreground"
    },
    {
      "line": 373,
      "value": "button"
    },
    {
      "line": 375,
      "value": "checking"
    },
    {
      "line": 376,
      "value": "mt-5 flex w-full items-center justify-center gap-2 rounded-xl bg-primary px-4 py-3 text-sm font-bold text-primary-foreground transition hover:bg-primary/90 disabled:cursor-not-allowed disabled:opacity-60"
    },
    {
      "line": 379,
      "value": "checking"
    },
    {
      "line": 379,
      "value": "Checking…"
    },
    {
      "line": 379,
      "value": "Waiting for Discord…"
    },
    {
      "line": 379,
      "value": "Continue with Discord"
    },
    {
      "line": 381,
      "value": "mt-3 text-xs font-semibold text-destructive"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 21,
      "name": "viewBox",
      "value": "\"0 0 24 24\""
    },
    {
      "line": 22,
      "name": "width",
      "value": "{size}"
    },
    {
      "line": 23,
      "name": "height",
      "value": "{size}"
    },
    {
      "line": 24,
      "name": "fill",
      "value": "\"currentColor\""
    },
    {
      "line": 25,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 26,
      "name": "className",
      "value": "\"shrink-0\""
    },
    {
      "line": 28,
      "name": "d",
      "value": "\"M20.317 4.3698a19.7913 19.7913 0 00-4.8851-1.5152.0741.0741 0 00-.0785.0371c-.211.3758-.4447.8646-.6083 1.2495-1.8447-.2762-3.68-.2762-5.4863 0-.1636-.393-.3986-.8757-.6101-1.2495a.077.077 0 00-.0785-.037 19.7363 19.7363 0 00-4.8852 1.515.0699.0699 0 00-.0321.0277C.5334 9.0458-.319 13.5799.0992 18.0578a.0824.0824 0 00.0312.0561c2.0528 1.5076 4.0401 2.4115 5.9928 3.007a.0777.0777 0 00.0842-.0276c.4616-.6377.8731-1.3084 1.226-2.0102a.076.076 0 00-.0406-.1057c-.6507-.2462-1.27-.5468-1.871-.891a.0776.0776 0 01-.0076-.128c.1258-.0943.2517-.1923.3718-.2914a.0743.0743 0 01.0776-.0105c3.9278 1.7933 8.18 1.7933 12.0611 0a.0739.0739 0 01.0785.0095c.1202.099.246.1981.3728.2924a.0777.0777 0 01-.0066.1279 12.2986 12.2986 0 01-1.871.8909.0766.0766 0 00-.0407.1067c.3604.7047.7719 1.3754 1.225 2.0121a.076.076 0 00.0842.0267c1.9603-.5984 3.9496-1.5023 6.0023-3.009a.077.077 0 00.0313-.0552c.5004-5.177-.8382-9.6739-3.5485-13.6604a.061.061 0 00-.0312-.0286zM8.02 15.3312c-1.1825 0-2.1569-1.0857-2.1569-2.419 0-1.3332.9555-2.4189 2.157-2.4189 1.2108 0 2.1757 1.0952 2.1568 2.419 0 1.3332-.9555 2.4189-2.1569 2.4189zm7.9748 0c-1.1825 0-2.1569-1.0857-2.1569-2.419 0-1.3332.9554-2.4189 2.1569-2.4189 1.2108 0 2.1757 1.0952 2.1568 2.419 0 1.3332-.946 2.4189-2.1568 2.4189Z\""
    },
    {
      "line": 176,
      "name": "className",
      "value": "{className}"
    },
    {
      "line": 178,
      "name": "className",
      "value": "\"glow-field discord-pill flex items-center gap-2 rounded-full border border-primary/60 bg-card/60 py-1 pl-1 pr-2 backdrop-blur\""
    },
    {
      "line": 181,
      "name": "src",
      "value": "{user.avatarUrl}"
    },
    {
      "line": 182,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 183,
      "name": "className",
      "value": "\"avatar-in h-6 w-6 shrink-0 rounded-full border border-border bg-secondary object-cover\""
    },
    {
      "line": 186,
      "name": "className",
      "value": "\"flex h-6 w-6 items-center justify-center rounded-full border border-border bg-secondary/60 text-primary\""
    },
    {
      "line": 187,
      "name": "size",
      "value": "{12}"
    },
    {
      "line": 190,
      "name": "className",
      "value": "\"out-in max-w-[130px] truncate text-[11px] font-bold uppercase tracking-widest text-foreground\""
    },
    {
      "line": 194,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 196,
      "name": "title",
      "value": "\"Sign out\""
    },
    {
      "line": 197,
      "name": "aria-label",
      "value": "\"Sign out\""
    },
    {
      "line": 198,
      "name": "className",
      "value": "\"ml-0.5 rounded-full px-1 text-[13px] leading-none text-muted-foreground transition hover:text-destructive\""
    },
    {
      "line": 205,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 207,
      "name": "className",
      "value": "\"glow-field discord-pill flex items-center gap-2 rounded-full border border-primary/60 bg-primary/15 px-3 py-1.5 text-[10px] font-bold uppercase tracking-widest text-primary backdrop-blur transition hover:bg-primary/25\""
    },
    {
      "line": 216,
      "name": "className",
      "value": "\"discord-veil fixed inset-0 z-50 flex items-center justify-center bg-background/75 p-4 backdrop-blur-sm\""
    },
    {
      "line": 222,
      "name": "className",
      "value": "\"discord-pop min-panel w-full max-w-sm p-6 text-center\""
    },
    {
      "line": 225,
      "name": "className",
      "value": "\"mx-auto mb-4 flex h-14 w-14 items-center justify-center rounded-2xl border border-primary/40 bg-primary/10 text-primary\""
    },
    {
      "line": 226,
      "name": "size",
      "value": "{28}"
    },
    {
      "line": 228,
      "name": "className",
      "value": "\"title-min text-xl font-black\""
    },
    {
      "line": 229,
      "name": "className",
      "value": "\"mt-2 text-sm text-muted-foreground\""
    },
    {
      "line": 234,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 236,
      "name": "disabled",
      "value": "{busy || !enabled}"
    },
    {
      "line": 237,
      "name": "className",
      "value": "\"mt-5 flex w-full items-center justify-center gap-2 rounded-xl bg-primary px-4 py-3 text-sm font-bold text-primary-foreground transition hover:bg-primary/90 disabled:cursor-not-allowed disabled:opacity-60\""
    },
    {
      "line": 239,
      "name": "size",
      "value": "{18}"
    },
    {
      "line": 242,
      "name": "className",
      "value": "\"mt-3 text-xs font-semibold text-destructive\""
    },
    {
      "line": 244,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 246,
      "name": "className",
      "value": "\"mt-3 text-[10px] uppercase tracking-[0.25em] text-muted-foreground transition hover:text-foreground\""
    },
    {
      "line": 350,
      "name": "className",
      "value": "\"relative flex min-h-screen items-center justify-center overflow-hidden bg-background px-4\""
    },
    {
      "line": 353,
      "name": "src",
      "value": "{signinBg.url}"
    },
    {
      "line": 354,
      "name": "autoPlay",
      "value": ""
    },
    {
      "line": 355,
      "name": "muted",
      "value": ""
    },
    {
      "line": 356,
      "name": "loop",
      "value": ""
    },
    {
      "line": 357,
      "name": "playsInline",
      "value": ""
    },
    {
      "line": 358,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 359,
      "name": "className",
      "value": "\"pointer-events-none absolute inset-0 h-full w-full object-cover opacity-60\""
    },
    {
      "line": 361,
      "name": "className",
      "value": "\"pointer-events-none absolute inset-0 bg-background/60 backdrop-blur-[2px]\""
    },
    {
      "line": 361,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 362,
      "name": "className",
      "value": "\"discord-pop min-panel relative z-10 w-full max-w-sm p-7 text-center\""
    },
    {
      "line": 364,
      "name": "src",
      "value": "{signinAvatar.url}"
    },
    {
      "line": 365,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 366,
      "name": "className",
      "value": "\"mx-auto mb-4 h-14 w-14 rounded-2xl border border-primary/40 object-cover\""
    },
    {
      "line": 368,
      "name": "className",
      "value": "\"title-min text-2xl font-black\""
    },
    {
      "line": 369,
      "name": "className",
      "value": "\"mt-2 text-sm text-muted-foreground\""
    },
    {
      "line": 373,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 375,
      "name": "disabled",
      "value": "{busy || status === \"checking\"}"
    },
    {
      "line": 376,
      "name": "className",
      "value": "\"mt-5 flex w-full items-center justify-center gap-2 rounded-xl bg-primary px-4 py-3 text-sm font-bold text-primary-foreground transition hover:bg-primary/90 disabled:cursor-not-allowed disabled:opacity-60\""
    },
    {
      "line": 378,
      "name": "size",
      "value": "{18}"
    },
    {
      "line": 381,
      "name": "className",
      "value": "\"mt-3 text-xs font-semibold text-destructive\""
    }
  ],
  "events": [
    {
      "line": 195,
      "name": "onClick",
      "value": "{signOut}"
    },
    {
      "line": 206,
      "name": "onClick",
      "value": "{() => setOpen(true)}"
    },
    {
      "line": 217,
      "name": "onClick",
      "value": "{() => {\n            if (!busy) setOpen(false);\n          }}"
    },
    {
      "line": 223,
      "name": "onClick",
      "value": "{(e) => e.stopPropagation()}"
    },
    {
      "line": 235,
      "name": "onClick",
      "value": "{signIn}"
    },
    {
      "line": 245,
      "name": "onClick",
      "value": "{() => setOpen(false)}"
    },
    {
      "line": 374,
      "name": "onClick",
      "value": "{signIn}"
    }
  ]
}
```

### src/components/FxButton.tsx

Imports: react ({ useCallback, useRef, useState }).

Exports: FxButton (line 6).

Declared functions:
- Line 6: FxButton({ className = "", onClick, children, ...rest }: Props) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 6,
      "value": ""
    },
    {
      "line": 14,
      "value": "--rx"
    },
    {
      "line": 15,
      "value": "--ry"
    },
    {
      "line": 26,
      "value": "1"
    },
    {
      "line": 26,
      "value": "0"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 26,
      "name": "data-ripple",
      "value": "{ripple ? \"1\" : \"0\"}"
    },
    {
      "line": 26,
      "name": "className",
      "value": "{`fx ${className}`}"
    }
  ],
  "events": [
    {
      "line": 26,
      "name": "onClick",
      "value": "{handle}"
    }
  ]
}
```

### src/components/Intro.tsx

Imports: react ({ useEffect, useState }); @/assets/arctic-aurora-bg.jpg (auroraBackground).

Exports: Intro (line 11).

Declared functions:
- Line 11: Intro() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 50,
      "text": "Welcome"
    },
    {
      "line": 51,
      "text": "best logger (no dualhook)"
    },
    {
      "line": 62,
      "text": "Join the Discord"
    },
    {
      "line": 65,
      "text": "click to skip"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@/assets/arctic-aurora-bg.jpg"
    },
    {
      "line": 4,
      "value": "intro-played"
    },
    {
      "line": 5,
      "value": "https://discord.gg/bxjXucMVqB"
    },
    {
      "line": 15,
      "value": "undefined"
    },
    {
      "line": 18,
      "value": "(prefers-reduced-motion: reduce)"
    },
    {
      "line": 21,
      "value": "1"
    },
    {
      "line": 32,
      "value": "1"
    },
    {
      "line": 45,
      "value": "intro-veil"
    },
    {
      "line": 46,
      "value": ""
    },
    {
      "line": 46,
      "value": "intro-aurora-image"
    },
    {
      "line": 47,
      "value": "intro-aurora-wave"
    },
    {
      "line": 48,
      "value": "intro-snow"
    },
    {
      "line": 49,
      "value": "intro-copy"
    },
    {
      "line": 50,
      "value": "intro-title"
    },
    {
      "line": 51,
      "value": "intro-sub"
    },
    {
      "line": 54,
      "value": "_blank"
    },
    {
      "line": 55,
      "value": "noopener noreferrer"
    },
    {
      "line": 56,
      "value": "intro-discord"
    },
    {
      "line": 59,
      "value": "0 0 24 24"
    },
    {
      "line": 59,
      "value": "16"
    },
    {
      "line": 59,
      "value": "16"
    },
    {
      "line": 59,
      "value": "currentColor"
    },
    {
      "line": 60,
      "value": "M20.3 4.5A19 19 0 0 0 15.7 3l-.3.6a17 17 0 0 1 4 1.3 13.6 13.6 0 0 0-11 0 17 17 0 0 1 4-1.3L12.2 3a19 19 0 0 0-4.6 1.5C4.2 9.4 3.3 14.2 3.7 19a19 19 0 0 0 5.8 2.9l1.2-1.9c-.7-.2-1.4-.5-2-1l.5-.4a13.6 13.6 0 0 0 11.6 0l.5.4c-.6.4-1.3.7-2 1l1.2 1.9a19 19 0 0 0 5.8-2.9c.5-5.6-.9-10.4-3.9-14.5ZM9.4 16c-1 0-1.9-1-1.9-2.2S8.3 11.6 9.4 11.6c1.1 0 2 1 1.9 2.2 0 1.2-.8 2.2-1.9 2.2Zm5.2 0c-1 0-1.9-1-1.9-2.2s.8-2.2 1.9-2.2c1.1 0 2 1 1.9 2.2 0 1.2-.8 2.2-1.9 2.2Z"
    },
    {
      "line": 65,
      "value": "intro-skip"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 45,
      "name": "className",
      "value": "\"intro-veil\""
    },
    {
      "line": 46,
      "name": "src",
      "value": "{auroraBackground}"
    },
    {
      "line": 46,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 46,
      "name": "width",
      "value": "{1920}"
    },
    {
      "line": 46,
      "name": "height",
      "value": "{1080}"
    },
    {
      "line": 46,
      "name": "className",
      "value": "\"intro-aurora-image\""
    },
    {
      "line": 47,
      "name": "className",
      "value": "\"intro-aurora-wave\""
    },
    {
      "line": 47,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 48,
      "name": "className",
      "value": "\"intro-snow\""
    },
    {
      "line": 48,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 49,
      "name": "className",
      "value": "\"intro-copy\""
    },
    {
      "line": 50,
      "name": "className",
      "value": "\"intro-title\""
    },
    {
      "line": 51,
      "name": "className",
      "value": "\"intro-sub\""
    },
    {
      "line": 53,
      "name": "href",
      "value": "{DISCORD}"
    },
    {
      "line": 54,
      "name": "target",
      "value": "\"_blank\""
    },
    {
      "line": 55,
      "name": "rel",
      "value": "\"noopener noreferrer\""
    },
    {
      "line": 56,
      "name": "className",
      "value": "\"intro-discord\""
    },
    {
      "line": 59,
      "name": "viewBox",
      "value": "\"0 0 24 24\""
    },
    {
      "line": 59,
      "name": "width",
      "value": "\"16\""
    },
    {
      "line": 59,
      "name": "height",
      "value": "\"16\""
    },
    {
      "line": 59,
      "name": "fill",
      "value": "\"currentColor\""
    },
    {
      "line": 59,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 60,
      "name": "d",
      "value": "\"M20.3 4.5A19 19 0 0 0 15.7 3l-.3.6a17 17 0 0 1 4 1.3 13.6 13.6 0 0 0-11 0 17 17 0 0 1 4-1.3L12.2 3a19 19 0 0 0-4.6 1.5C4.2 9.4 3.3 14.2 3.7 19a19 19 0 0 0 5.8 2.9l1.2-1.9c-.7-.2-1.4-.5-2-1l.5-.4a13.6 13.6 0 0 0 11.6 0l.5.4c-.6.4-1.3.7-2 1l1.2 1.9a19 19 0 0 0 5.8-2.9c.5-5.6-.9-10.4-3.9-14.5ZM9.4 16c-1 0-1.9-1-1.9-2.2S8.3 11.6 9.4 11.6c1.1 0 2 1 1.9 2.2 0 1.2-.8 2.2-1.9 2.2Zm5.2 0c-1 0-1.9-1-1.9-2.2s.8-2.2 1.9-2.2c1.1 0 2 1 1.9 2.2 0 1.2-.8 2.2-1.9 2.2Z\""
    },
    {
      "line": 65,
      "name": "className",
      "value": "\"intro-skip\""
    }
  ],
  "events": [
    {
      "line": 45,
      "name": "onClick",
      "value": "{() => setShow(false)}"
    },
    {
      "line": 57,
      "name": "onClick",
      "value": "{(e) => e.stopPropagation()}"
    }
  ]
}
```

### src/components/MoonLink.tsx

Imports: @tanstack/react-router ({ useNavigate }); react ({ useEffect, useRef, useState }); @/assets/moon.png (moonImg).

Exports: MoonLink (line 15).

Declared functions:
- Line 15: MoonLink({ to, label, caption, className = "" }: Props) → inferred
- Line 22: go() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "react"
    },
    {
      "line": 3,
      "value": "@/assets/moon.png"
    },
    {
      "line": 15,
      "value": ""
    },
    {
      "line": 25,
      "value": "undefined"
    },
    {
      "line": 26,
      "value": "(prefers-reduced-motion: reduce)"
    },
    {
      "line": 39,
      "value": "button"
    },
    {
      "line": 43,
      "value": "moon-transit"
    },
    {
      "line": 44,
      "value": ""
    },
    {
      "line": 44,
      "value": "moon-transit-moon"
    },
    {
      "line": 45,
      "value": "moon-transit-copy"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 39,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 39,
      "name": "className",
      "value": "{className}"
    },
    {
      "line": 43,
      "name": "className",
      "value": "\"moon-transit\""
    },
    {
      "line": 43,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 44,
      "name": "src",
      "value": "{moonImg}"
    },
    {
      "line": 44,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 44,
      "name": "width",
      "value": "{512}"
    },
    {
      "line": 44,
      "name": "height",
      "value": "{512}"
    },
    {
      "line": 44,
      "name": "className",
      "value": "\"moon-transit-moon\""
    },
    {
      "line": 45,
      "name": "className",
      "value": "\"moon-transit-copy\""
    }
  ],
  "events": [
    {
      "line": 39,
      "name": "onClick",
      "value": "{go}"
    }
  ]
}
```

### src/components/NavDock.tsx

Imports: @tanstack/react-router ({ Link, useRouterState }); lucide-react ({ Database, HeartHandshake, HelpCircle, LogOut, Swords, Trophy, User, Wand2 }); react ({ useEffect, useState }); @/components/DiscordAuth (type { DiscordUser }).

Exports: useDiscordUser (line 10), signOutDiscord (line 28), NavDock (line 46).

Declared functions:
- Line 10: useDiscordUser() → DiscordUser | null
- Line 28: signOutDiscord() → inferred
- Line 46: NavDock() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "lucide-react"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 5,
      "value": "@/components/DiscordAuth"
    },
    {
      "line": 7,
      "value": "tradescam.v2.discordToken"
    },
    {
      "line": 13,
      "value": ""
    },
    {
      "line": 15,
      "value": ""
    },
    {
      "line": 20,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 34,
      "value": "/"
    },
    {
      "line": 38,
      "value": "/"
    },
    {
      "line": 38,
      "value": "Generator"
    },
    {
      "line": 39,
      "value": "/profile"
    },
    {
      "line": 39,
      "value": "Profile"
    },
    {
      "line": 40,
      "value": "/credits"
    },
    {
      "line": 40,
      "value": "Credits"
    },
    {
      "line": 41,
      "value": "/leaderboard"
    },
    {
      "line": 41,
      "value": "Leaderboard"
    },
    {
      "line": 42,
      "value": "/ps"
    },
    {
      "line": 42,
      "value": "PS Logger"
    },
    {
      "line": 43,
      "value": "/scripts"
    },
    {
      "line": 43,
      "value": "Scripts"
    },
    {
      "line": 50,
      "value": "pointer-events-none fixed inset-x-0 top-3 z-40 flex items-center justify-between gap-2 px-3"
    },
    {
      "line": 51,
      "value": "dock pointer-events-auto flex items-center gap-1 overflow-x-auto p-1.5"
    },
    {
      "line": 61,
      "value": "dock-link flex shrink-0 items-center gap-2 px-3 py-2 text-sm font-semibold"
    },
    {
      "line": 63,
      "value": "h-4 w-4"
    },
    {
      "line": 64,
      "value": "hidden sm:inline"
    },
    {
      "line": 69,
      "value": "pointer-events-auto flex items-center gap-2"
    },
    {
      "line": 71,
      "value": "button"
    },
    {
      "line": 72,
      "value": "Tutorial"
    },
    {
      "line": 73,
      "value": "Open tutorial"
    },
    {
      "line": 74,
      "value": "open-tutorial"
    },
    {
      "line": 75,
      "value": "dock flex h-10 w-10 items-center justify-center text-foreground transition hover:text-primary"
    },
    {
      "line": 77,
      "value": "h-5 w-5"
    },
    {
      "line": 80,
      "value": "/profile"
    },
    {
      "line": 84,
      "value": "h-10 w-10 rounded-full border-2 border-primary object-cover"
    },
    {
      "line": 89,
      "value": "button"
    },
    {
      "line": 90,
      "value": "Log out"
    },
    {
      "line": 91,
      "value": "Log out"
    },
    {
      "line": 93,
      "value": "dock flex h-10 w-10 items-center justify-center text-foreground transition hover:text-primary"
    },
    {
      "line": 95,
      "value": "h-4 w-4"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 50,
      "name": "className",
      "value": "\"pointer-events-none fixed inset-x-0 top-3 z-40 flex items-center justify-between gap-2 px-3\""
    },
    {
      "line": 51,
      "name": "className",
      "value": "\"dock pointer-events-auto flex items-center gap-1 overflow-x-auto p-1.5\""
    },
    {
      "line": 56,
      "name": "key",
      "value": "{to}"
    },
    {
      "line": 57,
      "name": "to",
      "value": "{to}"
    },
    {
      "line": 58,
      "name": "title",
      "value": "{label}"
    },
    {
      "line": 59,
      "name": "aria-label",
      "value": "{label}"
    },
    {
      "line": 60,
      "name": "data-active",
      "value": "{active}"
    },
    {
      "line": 61,
      "name": "className",
      "value": "\"dock-link flex shrink-0 items-center gap-2 px-3 py-2 text-sm font-semibold\""
    },
    {
      "line": 63,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 64,
      "name": "className",
      "value": "\"hidden sm:inline\""
    },
    {
      "line": 69,
      "name": "className",
      "value": "\"pointer-events-auto flex items-center gap-2\""
    },
    {
      "line": 71,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 72,
      "name": "title",
      "value": "\"Tutorial\""
    },
    {
      "line": 73,
      "name": "aria-label",
      "value": "\"Open tutorial\""
    },
    {
      "line": 75,
      "name": "className",
      "value": "\"dock flex h-10 w-10 items-center justify-center text-foreground transition hover:text-primary\""
    },
    {
      "line": 77,
      "name": "className",
      "value": "\"h-5 w-5\""
    },
    {
      "line": 80,
      "name": "to",
      "value": "\"/profile\""
    },
    {
      "line": 80,
      "name": "title",
      "value": "{user.displayName}"
    },
    {
      "line": 82,
      "name": "src",
      "value": "{user.avatarUrl}"
    },
    {
      "line": 83,
      "name": "alt",
      "value": "{user.displayName}"
    },
    {
      "line": 84,
      "name": "className",
      "value": "\"h-10 w-10 rounded-full border-2 border-primary object-cover\""
    },
    {
      "line": 89,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 90,
      "name": "title",
      "value": "\"Log out\""
    },
    {
      "line": 91,
      "name": "aria-label",
      "value": "\"Log out\""
    },
    {
      "line": 93,
      "name": "className",
      "value": "\"dock flex h-10 w-10 items-center justify-center text-foreground transition hover:text-primary\""
    },
    {
      "line": 95,
      "name": "className",
      "value": "\"h-4 w-4\""
    }
  ],
  "events": [
    {
      "line": 74,
      "name": "onClick",
      "value": "{() => window.dispatchEvent(new Event(\"open-tutorial\"))}"
    },
    {
      "line": 92,
      "name": "onClick",
      "value": "{signOutDiscord}"
    }
  ]
}
```

### src/components/StarField.tsx

Imports: react ({ useEffect, useRef }).

Exports: StarField (line 5).

Declared functions:
- Line 5: StarField() → inferred
- Line 25: resize() → inferred
- Line 48: onMove(e: PointerEvent) → inferred
- Line 52: onLeave() → inferred
- Line 60: frame(now = 0) → inferred
- Line 134: onVisibility() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 11,
      "value": "2d"
    },
    {
      "line": 23,
      "value": "(prefers-reduced-motion: reduce)"
    },
    {
      "line": 32,
      "value": "px"
    },
    {
      "line": 33,
      "value": "px"
    },
    {
      "line": 94,
      "value": "rgba(210,255,247,0.9)"
    },
    {
      "line": 145,
      "value": "resize"
    },
    {
      "line": 146,
      "value": "pointermove"
    },
    {
      "line": 147,
      "value": "pointerleave"
    },
    {
      "line": 148,
      "value": "visibilitychange"
    },
    {
      "line": 154,
      "value": "resize"
    },
    {
      "line": 155,
      "value": "pointermove"
    },
    {
      "line": 156,
      "value": "pointerleave"
    },
    {
      "line": 157,
      "value": "visibilitychange"
    },
    {
      "line": 165,
      "value": "pointer-events-none fixed inset-0 z-0"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 163,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 164,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 165,
      "name": "className",
      "value": "\"pointer-events-none fixed inset-0 z-0\""
    }
  ],
  "events": []
}
```

### src/components/SwapCtl.tsx

Imports: .

Exports: SwapCtl (line 9).

Declared functions:
- Line 9: SwapCtl({ alt, onToggle, label, title }: Props) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 12,
      "text": "⇄"
    }
  ],
  "string_literals": [
    {
      "line": 11,
      "value": "button"
    },
    {
      "line": 11,
      "value": "swap-ctl"
    },
    {
      "line": 12,
      "value": "swap-glyph"
    },
    {
      "line": 13,
      "value": "swap-label"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 11,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 11,
      "name": "data-alt",
      "value": "{alt}"
    },
    {
      "line": 11,
      "name": "className",
      "value": "\"swap-ctl\""
    },
    {
      "line": 11,
      "name": "title",
      "value": "{title ?? label}"
    },
    {
      "line": 12,
      "name": "className",
      "value": "\"swap-glyph\""
    },
    {
      "line": 13,
      "name": "key",
      "value": "{label}"
    },
    {
      "line": 13,
      "name": "className",
      "value": "\"swap-label\""
    }
  ],
  "events": [
    {
      "line": 11,
      "name": "onClick",
      "value": "{onToggle}"
    }
  ]
}
```

### src/components/TargetPicker.tsx

Imports: react ({ useEffect, useMemo, useState }); react-dom ({ createPortal }); @/components/CosmeticIcon ({ CosmeticIcon }); @/lib/brainrots ({ BRAINROT_GEN }); @/lib/rarities ({ BRAINROT_RARITY, RARITIES }).

Exports: TargetPicker (line 20).

Declared functions:
- Line 20: TargetPicker({ open, onClose, title, items, selected, setSelected, iconFor, isBrainrot }: Props) → inferred
- Line 41: close() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 53,
      "text": "selected ·"
    },
    {
      "line": 53,
      "text": "shown"
    },
    {
      "line": 55,
      "text": "✕"
    },
    {
      "line": 64,
      "text": "Select all"
    },
    {
      "line": 65,
      "text": "Clear"
    },
    {
      "line": 74,
      "text": "✓"
    },
    {
      "line": 77,
      "text": "/s"
    },
    {
      "line": 82,
      "text": "Nothing here."
    },
    {
      "line": 86,
      "text": "Done"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "react-dom"
    },
    {
      "line": 3,
      "value": "@/components/CosmeticIcon"
    },
    {
      "line": 4,
      "value": "@/lib/brainrots"
    },
    {
      "line": 5,
      "value": "@/lib/rarities"
    },
    {
      "line": 21,
      "value": "All"
    },
    {
      "line": 24,
      "value": "All"
    },
    {
      "line": 27,
      "value": "Escape"
    },
    {
      "line": 28,
      "value": "keydown"
    },
    {
      "line": 29,
      "value": "hidden"
    },
    {
      "line": 30,
      "value": "keydown"
    },
    {
      "line": 30,
      "value": ""
    },
    {
      "line": 33,
      "value": "All"
    },
    {
      "line": 33,
      "value": "50M+"
    },
    {
      "line": 33,
      "value": "30M+"
    },
    {
      "line": 33,
      "value": "All"
    },
    {
      "line": 35,
      "value": "All"
    },
    {
      "line": 36,
      "value": "50M+"
    },
    {
      "line": 37,
      "value": "30M+"
    },
    {
      "line": 46,
      "value": "undefined"
    },
    {
      "line": 48,
      "value": "is-closing"
    },
    {
      "line": 48,
      "value": ""
    },
    {
      "line": 49,
      "value": "picker-panel"
    },
    {
      "line": 49,
      "value": "dialog"
    },
    {
      "line": 50,
      "value": "flex items-center justify-between gap-3 border-b border-border px-5 py-4"
    },
    {
      "line": 52,
      "value": "text-lg font-bold text-foreground"
    },
    {
      "line": 53,
      "value": "text-xs text-muted-foreground"
    },
    {
      "line": 53,
      "value": "font-semibold text-primary"
    },
    {
      "line": 55,
      "value": "button"
    },
    {
      "line": 55,
      "value": "chip-btn glow-field px-3"
    },
    {
      "line": 55,
      "value": "Close"
    },
    {
      "line": 58,
      "value": "flex flex-wrap gap-2 px-5 pt-4"
    },
    {
      "line": 60,
      "value": "button"
    },
    {
      "line": 60,
      "value": "picker-pill"
    },
    {
      "line": 63,
      "value": "flex gap-2 px-5 pt-3"
    },
    {
      "line": 64,
      "value": "button"
    },
    {
      "line": 64,
      "value": "chip-btn glow-field flex-1"
    },
    {
      "line": 65,
      "value": "button"
    },
    {
      "line": 65,
      "value": "chip-btn glow-field flex-1"
    },
    {
      "line": 68,
      "value": "picker-grid list-swap"
    },
    {
      "line": 73,
      "value": "button"
    },
    {
      "line": 73,
      "value": "picker-card"
    },
    {
      "line": 74,
      "value": "picker-check"
    },
    {
      "line": 75,
      "value": "picker-img"
    },
    {
      "line": 76,
      "value": "line-clamp-2 text-center text-[11px] font-semibold leading-tight text-foreground"
    },
    {
      "line": 77,
      "value": "text-[10px] tabular-nums text-primary"
    },
    {
      "line": 78,
      "value": "text-[9px] uppercase tracking-wider text-muted-foreground"
    },
    {
      "line": 82,
      "value": "col-span-full py-10 text-center text-sm text-muted-foreground"
    },
    {
      "line": 85,
      "value": "border-t border-border px-5 py-3"
    },
    {
      "line": 86,
      "value": "button"
    },
    {
      "line": 86,
      "value": "chip-btn glow-field w-full"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 48,
      "name": "className",
      "value": "{`picker-overlay ${closing ? \"is-closing\" : \"\"}`}"
    },
    {
      "line": 49,
      "name": "className",
      "value": "\"picker-panel\""
    },
    {
      "line": 49,
      "name": "role",
      "value": "\"dialog\""
    },
    {
      "line": 49,
      "name": "aria-label",
      "value": "{title}"
    },
    {
      "line": 50,
      "name": "className",
      "value": "\"flex items-center justify-between gap-3 border-b border-border px-5 py-4\""
    },
    {
      "line": 52,
      "name": "className",
      "value": "\"text-lg font-bold text-foreground\""
    },
    {
      "line": 53,
      "name": "className",
      "value": "\"text-xs text-muted-foreground\""
    },
    {
      "line": 53,
      "name": "className",
      "value": "\"font-semibold text-primary\""
    },
    {
      "line": 55,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 55,
      "name": "className",
      "value": "\"chip-btn glow-field px-3\""
    },
    {
      "line": 55,
      "name": "aria-label",
      "value": "\"Close\""
    },
    {
      "line": 58,
      "name": "className",
      "value": "\"flex flex-wrap gap-2 px-5 pt-4\""
    },
    {
      "line": 60,
      "name": "key",
      "value": "{f}"
    },
    {
      "line": 60,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 60,
      "name": "data-active",
      "value": "{filter === f}"
    },
    {
      "line": 60,
      "name": "className",
      "value": "\"picker-pill\""
    },
    {
      "line": 63,
      "name": "className",
      "value": "\"flex gap-2 px-5 pt-3\""
    },
    {
      "line": 64,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 64,
      "name": "className",
      "value": "\"chip-btn glow-field flex-1\""
    },
    {
      "line": 65,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 65,
      "name": "className",
      "value": "\"chip-btn glow-field flex-1\""
    },
    {
      "line": 68,
      "name": "key",
      "value": "{filter}"
    },
    {
      "line": 68,
      "name": "className",
      "value": "\"picker-grid list-swap\""
    },
    {
      "line": 73,
      "name": "key",
      "value": "{n}"
    },
    {
      "line": 73,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 73,
      "name": "data-active",
      "value": "{on}"
    },
    {
      "line": 73,
      "name": "className",
      "value": "\"picker-card\""
    },
    {
      "line": 73,
      "name": "style",
      "value": "{{ animationDelay: `${Math.min(i, 30) * 14}ms` }}"
    },
    {
      "line": 74,
      "name": "className",
      "value": "\"picker-check\""
    },
    {
      "line": 75,
      "name": "className",
      "value": "\"picker-img\""
    },
    {
      "line": 75,
      "name": "url",
      "value": "{iconFor(n)}"
    },
    {
      "line": 75,
      "name": "size",
      "value": "{56}"
    },
    {
      "line": 76,
      "name": "className",
      "value": "\"line-clamp-2 text-center text-[11px] font-semibold leading-tight text-foreground\""
    },
    {
      "line": 77,
      "name": "className",
      "value": "\"text-[10px] tabular-nums text-primary\""
    },
    {
      "line": 78,
      "name": "className",
      "value": "\"text-[9px] uppercase tracking-wider text-muted-foreground\""
    },
    {
      "line": 82,
      "name": "className",
      "value": "\"col-span-full py-10 text-center text-sm text-muted-foreground\""
    },
    {
      "line": 85,
      "name": "className",
      "value": "\"border-t border-border px-5 py-3\""
    },
    {
      "line": 86,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 86,
      "name": "className",
      "value": "\"chip-btn glow-field w-full\""
    }
  ],
  "events": [
    {
      "line": 48,
      "name": "onMouseDown",
      "value": "{(e) => e.target === e.currentTarget && close()}"
    },
    {
      "line": 55,
      "name": "onClick",
      "value": "{close}"
    },
    {
      "line": 60,
      "name": "onClick",
      "value": "{() => setFilter(f)}"
    },
    {
      "line": 64,
      "name": "onClick",
      "value": "{selectShown}"
    },
    {
      "line": 65,
      "name": "onClick",
      "value": "{clearShown}"
    },
    {
      "line": 73,
      "name": "onClick",
      "value": "{() => toggle(n)}"
    },
    {
      "line": 86,
      "name": "onClick",
      "value": "{close}"
    }
  ]
}
```

### src/components/Tutorial.tsx

Imports: @tanstack/react-router ({ Link, useNavigate, useRouterState }); lucide-react ({ Check, ChevronLeft, ChevronRight, RotateCcw, Volume2, VolumeX, X }); react ({ useCallback, useEffect, useState }); @/assets/tutorial/step0.mp3.asset.json (v0); @/assets/tutorial/step1.mp3.asset.json (v1); @/assets/tutorial/step2.mp3.asset.json (v2); @/assets/tutorial/step3.mp3.asset.json (v3); @/assets/tutorial/step4.mp3.asset.json (v4); @/assets/tutorial/step5.mp3.asset.json (v5); @/assets/tutorial/step6.mp3.asset.json (v6); @/assets/tutorial/step7.mp3.asset.json (v7); @/assets/tutorial/step8.mp3.asset.json (v8).

Exports: Tutorial (line 49).

Declared functions:
- Line 49: Tutorial() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 158,
      "text": "Step"
    },
    {
      "line": 158,
      "text": "of"
    },
    {
      "line": 188,
      "text": "→"
    },
    {
      "line": 194,
      "text": "Back"
    },
    {
      "line": 202,
      "text": "Done"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "lucide-react"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@/assets/tutorial/step0.mp3.asset.json"
    },
    {
      "line": 5,
      "value": "@/assets/tutorial/step1.mp3.asset.json"
    },
    {
      "line": 6,
      "value": "@/assets/tutorial/step2.mp3.asset.json"
    },
    {
      "line": 7,
      "value": "@/assets/tutorial/step3.mp3.asset.json"
    },
    {
      "line": 8,
      "value": "@/assets/tutorial/step4.mp3.asset.json"
    },
    {
      "line": 9,
      "value": "@/assets/tutorial/step5.mp3.asset.json"
    },
    {
      "line": 10,
      "value": "@/assets/tutorial/step6.mp3.asset.json"
    },
    {
      "line": 11,
      "value": "@/assets/tutorial/step7.mp3.asset.json"
    },
    {
      "line": 12,
      "value": "@/assets/tutorial/step8.mp3.asset.json"
    },
    {
      "line": 21,
      "value": "tradescam.v2.tutorialSeen"
    },
    {
      "line": 29,
      "value": "/profile"
    },
    {
      "line": 29,
      "value": "/scripts"
    },
    {
      "line": 32,
      "value": "input,select"
    },
    {
      "line": 32,
      "value": ""
    },
    {
      "line": 33,
      "value": "[data-active=\"true\"]"
    },
    {
      "line": 36,
      "value": "user"
    },
    {
      "line": 36,
      "value": "Your Roblox username"
    },
    {
      "line": 36,
      "value": "Type your Roblox username here. Your avatar pops up when it's found. Can't find it? Tap “Use user ID” and type your ID."
    },
    {
      "line": 37,
      "value": "key"
    },
    {
      "line": 37,
      "value": "Webhook + Secret Key"
    },
    {
      "line": 37,
      "value": "Paste your Discord webhook, give the key a name and tap Create. Your webhook stays hidden inside the key — you can change it later."
    },
    {
      "line": 38,
      "value": "targets"
    },
    {
      "line": 38,
      "value": "Brainrots, Base Skins & Gears"
    },
    {
      "line": 38,
      "value": "Open Select Brainrots and tap the ones you want (filters: 50M+, 30M+, rarities). Then swap to Base Skins and Gears and pick those too."
    },
    {
      "line": 39,
      "value": "visual"
    },
    {
      "line": 39,
      "value": "Visual or All In One"
    },
    {
      "line": 39,
      "value": "Pick one visual, or turn on All In One for everything. Use Swap All to see more visuals. Anti-Leave is only added if you switch it on."
    },
    {
      "line": 40,
      "value": "upload"
    },
    {
      "line": 40,
      "value": "Auto Upload"
    },
    {
      "line": 40,
      "value": "Choose where the script gets uploaded. Tap it again to turn it off."
    },
    {
      "line": 41,
      "value": "obf"
    },
    {
      "line": 41,
      "value": "Obfuscator"
    },
    {
      "line": 41,
      "value": "Pick an obfuscator to protect the script, or leave none selected."
    },
    {
      "line": 42,
      "value": "generate"
    },
    {
      "line": 42,
      "value": "Generate!"
    },
    {
      "line": 42,
      "value": "Tap Generate Script and copy the loadstring — that's your finished script."
    },
    {
      "line": 43,
      "value": "Edit your scripts"
    },
    {
      "line": 43,
      "value": "Every uploaded script is saved on the Scripts page, where you can view, edit or delete it."
    },
    {
      "line": 43,
      "value": "/scripts"
    },
    {
      "line": 43,
      "value": "Open Scripts"
    },
    {
      "line": 44,
      "value": "Change your webhook anytime"
    },
    {
      "line": 44,
      "value": "On your Profile, edit the webhook on any Secret Key. Scripts using that key switch right away."
    },
    {
      "line": 44,
      "value": "/profile"
    },
    {
      "line": 44,
      "value": "Open Profile"
    },
    {
      "line": 61,
      "value": "/"
    },
    {
      "line": 61,
      "value": "/"
    },
    {
      "line": 63,
      "value": "open-tutorial"
    },
    {
      "line": 65,
      "value": "/"
    },
    {
      "line": 69,
      "value": "open-tutorial"
    },
    {
      "line": 78,
      "value": "BUTTON"
    },
    {
      "line": 78,
      "value": "section > div"
    },
    {
      "line": 85,
      "value": "smooth"
    },
    {
      "line": 85,
      "value": "center"
    },
    {
      "line": 110,
      "value": "undefined"
    },
    {
      "line": 136,
      "value": "1"
    },
    {
      "line": 144,
      "value": "undefined"
    },
    {
      "line": 145,
      "value": "undefined"
    },
    {
      "line": 155,
      "value": "tour-spot"
    },
    {
      "line": 155,
      "value": "fixed inset-0 z-[60] bg-background/70 backdrop-blur-sm"
    },
    {
      "line": 156,
      "value": "paper tour-card p-5"
    },
    {
      "line": 157,
      "value": "mb-3 flex items-center justify-between"
    },
    {
      "line": 158,
      "value": "label-eyebrow"
    },
    {
      "line": 159,
      "value": "flex gap-1"
    },
    {
      "line": 160,
      "value": "button"
    },
    {
      "line": 160,
      "value": "Replay voice"
    },
    {
      "line": 160,
      "value": "paper-btn p-1"
    },
    {
      "line": 160,
      "value": "Replay voice"
    },
    {
      "line": 161,
      "value": "h-4 w-4"
    },
    {
      "line": 163,
      "value": "button"
    },
    {
      "line": 163,
      "value": "Unmute voice"
    },
    {
      "line": 163,
      "value": "Mute voice"
    },
    {
      "line": 163,
      "value": "paper-btn p-1"
    },
    {
      "line": 164,
      "value": "h-4 w-4"
    },
    {
      "line": 164,
      "value": "h-4 w-4"
    },
    {
      "line": 166,
      "value": "button"
    },
    {
      "line": 166,
      "value": "Close tutorial"
    },
    {
      "line": 166,
      "value": "paper-btn p-1"
    },
    {
      "line": 167,
      "value": "h-4 w-4"
    },
    {
      "line": 171,
      "value": "mb-3 flex gap-1"
    },
    {
      "line": 173,
      "value": "bg-primary"
    },
    {
      "line": 173,
      "value": "bg-secondary"
    },
    {
      "line": 176,
      "value": "tour-body"
    },
    {
      "line": 177,
      "value": "theme-display flex items-center gap-2 text-lg font-bold"
    },
    {
      "line": 180,
      "value": "tour-check flex h-5 w-5 items-center justify-center rounded-full bg-primary text-primary-foreground"
    },
    {
      "line": 181,
      "value": "h-3 w-3"
    },
    {
      "line": 185,
      "value": "mt-1.5 text-sm leading-relaxed paper-muted"
    },
    {
      "line": 187,
      "value": "paper-btn paper-orange mt-3 inline-block px-4 py-1.5 text-sm font-bold"
    },
    {
      "line": 192,
      "value": "mt-4 flex justify-between gap-2"
    },
    {
      "line": 193,
      "value": "button"
    },
    {
      "line": 193,
      "value": "paper-btn flex items-center gap-1 px-3 py-1.5 text-sm font-bold disabled:opacity-40"
    },
    {
      "line": 194,
      "value": "h-4 w-4"
    },
    {
      "line": 197,
      "value": "button"
    },
    {
      "line": 197,
      "value": "paper-btn paper-orange flex items-center gap-1 px-3 py-1.5 text-sm font-bold"
    },
    {
      "line": 198,
      "value": "Next"
    },
    {
      "line": 198,
      "value": "Skip"
    },
    {
      "line": 198,
      "value": "Next"
    },
    {
      "line": 198,
      "value": "h-4 w-4"
    },
    {
      "line": 201,
      "value": "button"
    },
    {
      "line": 201,
      "value": "paper-btn paper-orange px-3 py-1.5 text-sm font-bold"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 155,
      "name": "className",
      "value": "\"tour-spot\""
    },
    {
      "line": 155,
      "name": "style",
      "value": "{box}"
    },
    {
      "line": 155,
      "name": "className",
      "value": "\"fixed inset-0 z-[60] bg-background/70 backdrop-blur-sm\""
    },
    {
      "line": 156,
      "name": "className",
      "value": "\"paper tour-card p-5\""
    },
    {
      "line": 156,
      "name": "style",
      "value": "{cardStyle}"
    },
    {
      "line": 157,
      "name": "className",
      "value": "\"mb-3 flex items-center justify-between\""
    },
    {
      "line": 158,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 159,
      "name": "className",
      "value": "\"flex gap-1\""
    },
    {
      "line": 160,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 160,
      "name": "aria-label",
      "value": "\"Replay voice\""
    },
    {
      "line": 160,
      "name": "className",
      "value": "\"paper-btn p-1\""
    },
    {
      "line": 160,
      "name": "title",
      "value": "\"Replay voice\""
    },
    {
      "line": 161,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 163,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 163,
      "name": "aria-label",
      "value": "{muted ? \"Unmute voice\" : \"Mute voice\"}"
    },
    {
      "line": 163,
      "name": "className",
      "value": "\"paper-btn p-1\""
    },
    {
      "line": 164,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 164,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 166,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 166,
      "name": "aria-label",
      "value": "\"Close tutorial\""
    },
    {
      "line": 166,
      "name": "className",
      "value": "\"paper-btn p-1\""
    },
    {
      "line": 167,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 171,
      "name": "className",
      "value": "\"mb-3 flex gap-1\""
    },
    {
      "line": 173,
      "name": "key",
      "value": "{j}"
    },
    {
      "line": 173,
      "name": "className",
      "value": "{`h-1 flex-1 rounded-full transition-colors duration-500 ${j <= i ? \"bg-primary\" : \"bg-secondary\"}`}"
    },
    {
      "line": 176,
      "name": "key",
      "value": "{i}"
    },
    {
      "line": 176,
      "name": "className",
      "value": "\"tour-body\""
    },
    {
      "line": 177,
      "name": "className",
      "value": "\"theme-display flex items-center gap-2 text-lg font-bold\""
    },
    {
      "line": 180,
      "name": "className",
      "value": "\"tour-check flex h-5 w-5 items-center justify-center rounded-full bg-primary text-primary-foreground\""
    },
    {
      "line": 181,
      "name": "className",
      "value": "\"h-3 w-3\""
    },
    {
      "line": 185,
      "name": "className",
      "value": "\"mt-1.5 text-sm leading-relaxed paper-muted\""
    },
    {
      "line": 187,
      "name": "to",
      "value": "{step.link.to}"
    },
    {
      "line": 187,
      "name": "className",
      "value": "\"paper-btn paper-orange mt-3 inline-block px-4 py-1.5 text-sm font-bold\""
    },
    {
      "line": 192,
      "name": "className",
      "value": "\"mt-4 flex justify-between gap-2\""
    },
    {
      "line": 193,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 193,
      "name": "disabled",
      "value": "{i === 0}"
    },
    {
      "line": 193,
      "name": "className",
      "value": "\"paper-btn flex items-center gap-1 px-3 py-1.5 text-sm font-bold disabled:opacity-40\""
    },
    {
      "line": 194,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 197,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 197,
      "name": "className",
      "value": "\"paper-btn paper-orange flex items-center gap-1 px-3 py-1.5 text-sm font-bold\""
    },
    {
      "line": 198,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 201,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 201,
      "name": "className",
      "value": "\"paper-btn paper-orange px-3 py-1.5 text-sm font-bold\""
    }
  ],
  "events": [
    {
      "line": 155,
      "name": "onClick",
      "value": "{close}"
    },
    {
      "line": 160,
      "name": "onClick",
      "value": "{() => (muted ? setMuted(false) : speak())}"
    },
    {
      "line": 163,
      "name": "onClick",
      "value": "{() => setMuted((m) => !m)}"
    },
    {
      "line": 166,
      "name": "onClick",
      "value": "{close}"
    },
    {
      "line": 187,
      "name": "onClick",
      "value": "{close}"
    },
    {
      "line": 193,
      "name": "onClick",
      "value": "{() => setI(i - 1)}"
    },
    {
      "line": 197,
      "name": "onClick",
      "value": "{() => setI(i + 1)}"
    },
    {
      "line": 201,
      "name": "onClick",
      "value": "{close}"
    }
  ]
}
```

### src/components/ui/accordion.tsx

Imports: react (* as React); @radix-ui/react-accordion (* as AccordionPrimitive); lucide-react ({ ChevronDown }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-accordion"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 13,
      "value": "border-b"
    },
    {
      "line": 15,
      "value": "AccordionItem"
    },
    {
      "line": 21,
      "value": "flex"
    },
    {
      "line": 25,
      "value": "flex flex-1 items-center justify-between py-4 text-sm font-medium transition-all hover:underline text-left [&[data-state=open]>svg]:rotate-180"
    },
    {
      "line": 31,
      "value": "h-4 w-4 shrink-0 text-muted-foreground transition-transform duration-200"
    },
    {
      "line": 43,
      "value": "overflow-hidden text-sm data-[state=closed]:animate-accordion-up data-[state=open]:animate-accordion-down"
    },
    {
      "line": 46,
      "value": "pb-4 pt-0"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 13,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 13,
      "name": "className",
      "value": "{cn(\"border-b\", className)}"
    },
    {
      "line": 21,
      "name": "className",
      "value": "\"flex\""
    },
    {
      "line": 23,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 24,
      "name": "className",
      "value": "{cn(\n        \"flex flex-1 items-center justify-between py-4 text-sm font-medium transition-all hover:underline text-left [&[data-state=open]>svg]:rotate-180\",\n        className,\n      )}"
    },
    {
      "line": 31,
      "name": "className",
      "value": "\"h-4 w-4 shrink-0 text-muted-foreground transition-transform duration-200\""
    },
    {
      "line": 42,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 43,
      "name": "className",
      "value": "\"overflow-hidden text-sm data-[state=closed]:animate-accordion-up data-[state=open]:animate-accordion-down\""
    },
    {
      "line": 46,
      "name": "className",
      "value": "{cn(\"pb-4 pt-0\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/alert-dialog.tsx

Imports: react (* as React); @radix-ui/react-alert-dialog (* as AlertDialogPrimitive); @/lib/utils ({ cn }); @/components/ui/button ({ buttonVariants }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-alert-dialog"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 5,
      "value": "@/components/ui/button"
    },
    {
      "line": 19,
      "value": "fixed inset-0 z-50 bg-black/80 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0"
    },
    {
      "line": 37,
      "value": "fixed left-[50%] top-[50%] z-50 grid w-full max-w-lg translate-x-[-50%] translate-y-[-50%] gap-4 border bg-background p-6 shadow-lg duration-200 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[state=closed]:slide-out-to-left-1/2 data-[state=closed]:slide-out-to-top-[48%] data-[state=open]:slide-in-from-left-1/2 data-[state=open]:slide-in-from-top-[48%] sm:rounded-lg"
    },
    {
      "line": 47,
      "value": "flex flex-col space-y-2 text-center sm:text-left"
    },
    {
      "line": 49,
      "value": "AlertDialogHeader"
    },
    {
      "line": 53,
      "value": "flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2"
    },
    {
      "line": 57,
      "value": "AlertDialogFooter"
    },
    {
      "line": 65,
      "value": "text-lg font-semibold"
    },
    {
      "line": 77,
      "value": "text-sm text-muted-foreground"
    },
    {
      "line": 97,
      "value": "outline"
    },
    {
      "line": 97,
      "value": "mt-2 sm:mt-0"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 18,
      "name": "className",
      "value": "{cn(\n      \"fixed inset-0 z-50 bg-black/80 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0\",\n      className,\n    )}"
    },
    {
      "line": 23,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 35,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 36,
      "name": "className",
      "value": "{cn(\n        \"fixed left-[50%] top-[50%] z-50 grid w-full max-w-lg translate-x-[-50%] translate-y-[-50%] gap-4 border bg-background p-6 shadow-lg duration-200 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[state=closed]:slide-out-to-left-1/2 data-[state=closed]:slide-out-to-top-[48%] data-[state=open]:slide-in-from-left-1/2 data-[state=open]:slide-in-from-top-[48%] sm:rounded-lg\",\n        className,\n      )}"
    },
    {
      "line": 47,
      "name": "className",
      "value": "{cn(\"flex flex-col space-y-2 text-center sm:text-left\", className)}"
    },
    {
      "line": 53,
      "name": "className",
      "value": "{cn(\"flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2\", className)}"
    },
    {
      "line": 64,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 65,
      "name": "className",
      "value": "{cn(\"text-lg font-semibold\", className)}"
    },
    {
      "line": 76,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 77,
      "name": "className",
      "value": "{cn(\"text-sm text-muted-foreground\", className)}"
    },
    {
      "line": 87,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 87,
      "name": "className",
      "value": "{cn(buttonVariants(), className)}"
    },
    {
      "line": 96,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 97,
      "name": "className",
      "value": "{cn(buttonVariants({ variant: \"outline\" }), \"mt-2 sm:mt-0\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/alert.tsx

Imports: react (* as React); class-variance-authority ({ cva, type VariantProps }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "class-variance-authority"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 7,
      "value": "relative w-full rounded-lg border px-4 py-3 text-sm [&>svg+div]:translate-y-[-3px] [&>svg]:absolute [&>svg]:left-4 [&>svg]:top-4 [&>svg]:text-foreground [&>svg~*]:pl-7"
    },
    {
      "line": 11,
      "value": "bg-background text-foreground"
    },
    {
      "line": 13,
      "value": "border-destructive/50 text-destructive dark:border-destructive [&>svg]:text-destructive"
    },
    {
      "line": 17,
      "value": "default"
    },
    {
      "line": 26,
      "value": "alert"
    },
    {
      "line": 28,
      "value": "Alert"
    },
    {
      "line": 34,
      "value": "mb-1 font-medium leading-none tracking-tight"
    },
    {
      "line": 39,
      "value": "AlertTitle"
    },
    {
      "line": 45,
      "value": "text-sm [&_p]:leading-relaxed"
    },
    {
      "line": 47,
      "value": "AlertDescription"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 26,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 26,
      "name": "role",
      "value": "\"alert\""
    },
    {
      "line": 26,
      "name": "className",
      "value": "{cn(alertVariants({ variant }), className)}"
    },
    {
      "line": 33,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 34,
      "name": "className",
      "value": "{cn(\"mb-1 font-medium leading-none tracking-tight\", className)}"
    },
    {
      "line": 45,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 45,
      "name": "className",
      "value": "{cn(\"text-sm [&_p]:leading-relaxed\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/aspect-ratio.tsx

Imports: @radix-ui/react-aspect-ratio (* as AspectRatioPrimitive).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@radix-ui/react-aspect-ratio"
    }
  ]
}
```

### src/components/ui/avatar.tsx

Imports: react (* as React); @radix-ui/react-avatar (* as AvatarPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-avatar"
    },
    {
      "line": 6,
      "value": "@/lib/utils"
    },
    {
      "line": 14,
      "value": "relative flex h-10 w-10 shrink-0 overflow-hidden rounded-full"
    },
    {
      "line": 26,
      "value": "aspect-square h-full w-full"
    },
    {
      "line": 39,
      "value": "flex h-full w-full items-center justify-center rounded-full bg-muted"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 13,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 14,
      "name": "className",
      "value": "{cn(\"relative flex h-10 w-10 shrink-0 overflow-hidden rounded-full\", className)}"
    },
    {
      "line": 25,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 26,
      "name": "className",
      "value": "{cn(\"aspect-square h-full w-full\", className)}"
    },
    {
      "line": 37,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 38,
      "name": "className",
      "value": "{cn(\n      \"flex h-full w-full items-center justify-center rounded-full bg-muted\",\n      className,\n    )}"
    }
  ],
  "events": []
}
```

### src/components/ui/badge.tsx

Imports: react (* as React); class-variance-authority ({ cva, type VariantProps }); @/lib/utils ({ cn }).

Exports: .

Declared functions:
- Line 28: Badge({ className, variant, ...props }: BadgeProps) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "class-variance-authority"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 7,
      "value": "inline-flex items-center rounded-md border px-2.5 py-0.5 text-xs font-semibold transition-colors focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2"
    },
    {
      "line": 11,
      "value": "border-transparent bg-primary text-primary-foreground shadow hover:bg-primary/80"
    },
    {
      "line": 13,
      "value": "border-transparent bg-secondary text-secondary-foreground hover:bg-secondary/80"
    },
    {
      "line": 15,
      "value": "border-transparent bg-destructive text-destructive-foreground shadow hover:bg-destructive/80"
    },
    {
      "line": 16,
      "value": "text-foreground"
    },
    {
      "line": 20,
      "value": "default"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 29,
      "name": "className",
      "value": "{cn(badgeVariants({ variant }), className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/breadcrumb.tsx

Imports: react (* as React); @radix-ui/react-slot ({ Slot }); lucide-react ({ ChevronRight, MoreHorizontal }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 88,
      "text": "More"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-slot"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 9,
      "value": "nav"
    },
    {
      "line": 12,
      "value": "breadcrumb"
    },
    {
      "line": 13,
      "value": "Breadcrumb"
    },
    {
      "line": 15,
      "value": "ol"
    },
    {
      "line": 20,
      "value": "flex flex-wrap items-center gap-1.5 break-words text-sm text-muted-foreground sm:gap-2.5"
    },
    {
      "line": 27,
      "value": "BreadcrumbList"
    },
    {
      "line": 29,
      "value": "li"
    },
    {
      "line": 31,
      "value": "inline-flex items-center gap-1.5"
    },
    {
      "line": 34,
      "value": "BreadcrumbItem"
    },
    {
      "line": 38,
      "value": "a"
    },
    {
      "line": 42,
      "value": "a"
    },
    {
      "line": 47,
      "value": "transition-colors hover:text-foreground"
    },
    {
      "line": 52,
      "value": "BreadcrumbLink"
    },
    {
      "line": 54,
      "value": "span"
    },
    {
      "line": 58,
      "value": "link"
    },
    {
      "line": 59,
      "value": "true"
    },
    {
      "line": 60,
      "value": "page"
    },
    {
      "line": 61,
      "value": "font-normal text-foreground"
    },
    {
      "line": 66,
      "value": "BreadcrumbPage"
    },
    {
      "line": 68,
      "value": "li"
    },
    {
      "line": 70,
      "value": "presentation"
    },
    {
      "line": 71,
      "value": "true"
    },
    {
      "line": 72,
      "value": "[&>svg]:w-3.5 [&>svg]:h-3.5"
    },
    {
      "line": 78,
      "value": "BreadcrumbSeparator"
    },
    {
      "line": 80,
      "value": "span"
    },
    {
      "line": 82,
      "value": "presentation"
    },
    {
      "line": 83,
      "value": "true"
    },
    {
      "line": 84,
      "value": "flex h-9 w-9 items-center justify-center"
    },
    {
      "line": 87,
      "value": "h-4 w-4"
    },
    {
      "line": 88,
      "value": "sr-only"
    },
    {
      "line": 91,
      "value": "BreadcrumbElipssis"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 12,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 12,
      "name": "aria-label",
      "value": "\"breadcrumb\""
    },
    {
      "line": 18,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 19,
      "name": "className",
      "value": "{cn(\n        \"flex flex-wrap items-center gap-1.5 break-words text-sm text-muted-foreground sm:gap-2.5\",\n        className,\n      )}"
    },
    {
      "line": 31,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 31,
      "name": "className",
      "value": "{cn(\"inline-flex items-center gap-1.5\", className)}"
    },
    {
      "line": 46,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 47,
      "name": "className",
      "value": "{cn(\"transition-colors hover:text-foreground\", className)}"
    },
    {
      "line": 57,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 58,
      "name": "role",
      "value": "\"link\""
    },
    {
      "line": 59,
      "name": "aria-disabled",
      "value": "\"true\""
    },
    {
      "line": 60,
      "name": "aria-current",
      "value": "\"page\""
    },
    {
      "line": 61,
      "name": "className",
      "value": "{cn(\"font-normal text-foreground\", className)}"
    },
    {
      "line": 70,
      "name": "role",
      "value": "\"presentation\""
    },
    {
      "line": 71,
      "name": "aria-hidden",
      "value": "\"true\""
    },
    {
      "line": 72,
      "name": "className",
      "value": "{cn(\"[&>svg]:w-3.5 [&>svg]:h-3.5\", className)}"
    },
    {
      "line": 82,
      "name": "role",
      "value": "\"presentation\""
    },
    {
      "line": 83,
      "name": "aria-hidden",
      "value": "\"true\""
    },
    {
      "line": 84,
      "name": "className",
      "value": "{cn(\"flex h-9 w-9 items-center justify-center\", className)}"
    },
    {
      "line": 87,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 88,
      "name": "className",
      "value": "\"sr-only\""
    }
  ],
  "events": []
}
```

### src/components/ui/button.tsx

Imports: react (* as React); @radix-ui/react-slot ({ Slot }); class-variance-authority ({ cva, type VariantProps }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-slot"
    },
    {
      "line": 3,
      "value": "class-variance-authority"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 8,
      "value": "inline-flex items-center justify-center gap-2 whitespace-nowrap rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50 [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0"
    },
    {
      "line": 12,
      "value": "bg-primary text-primary-foreground shadow hover:bg-primary/90"
    },
    {
      "line": 13,
      "value": "bg-destructive text-destructive-foreground shadow-sm hover:bg-destructive/90"
    },
    {
      "line": 15,
      "value": "border border-input bg-background shadow-sm hover:bg-accent hover:text-accent-foreground"
    },
    {
      "line": 16,
      "value": "bg-secondary text-secondary-foreground shadow-sm hover:bg-secondary/80"
    },
    {
      "line": 17,
      "value": "hover:bg-accent hover:text-accent-foreground"
    },
    {
      "line": 18,
      "value": "text-primary underline-offset-4 hover:underline"
    },
    {
      "line": 21,
      "value": "h-9 px-4 py-2"
    },
    {
      "line": 22,
      "value": "h-8 rounded-md px-3 text-xs"
    },
    {
      "line": 23,
      "value": "h-10 rounded-md px-8"
    },
    {
      "line": 24,
      "value": "h-9 w-9"
    },
    {
      "line": 28,
      "value": "default"
    },
    {
      "line": 29,
      "value": "default"
    },
    {
      "line": 41,
      "value": "button"
    },
    {
      "line": 47,
      "value": "Button"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 43,
      "name": "className",
      "value": "{cn(buttonVariants({ variant, size, className }))}"
    },
    {
      "line": 43,
      "name": "ref",
      "value": "{ref}"
    }
  ],
  "events": []
}
```

### src/components/ui/calendar.tsx

Imports: react (* as React); lucide-react ({ ChevronDownIcon, ChevronLeftIcon, ChevronRightIcon }); react-day-picker ({ DayButton, DayPicker, getDefaultClassNames }); @/lib/utils ({ cn }); @/components/ui/button ({ Button, buttonVariants }).

Exports: .

Declared functions:
- Line 10: Calendar({
  className,
  classNames,
  showOutsideDays = true,
  captionLayout = "label",
  buttonVariant = "ghost",
  formatters,
  components,
  ...props
}: React.ComponentProps<typeof DayPicker> & {
  buttonVariant?: React.ComponentProps<typeof Button>["variant"];
}) → inferred
- Line 139: CalendarDayButton({
  className,
  day,
  modifiers,
  ...props
}: React.ComponentProps<typeof DayButton>) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "react-day-picker"
    },
    {
      "line": 7,
      "value": "@/lib/utils"
    },
    {
      "line": 8,
      "value": "@/components/ui/button"
    },
    {
      "line": 14,
      "value": "label"
    },
    {
      "line": 15,
      "value": "ghost"
    },
    {
      "line": 20,
      "value": "variant"
    },
    {
      "line": 28,
      "value": "bg-background group/calendar p-3 [--cell-size:2rem] [[data-slot=card-content]_&]:bg-transparent [[data-slot=popover-content]_&]:bg-transparent"
    },
    {
      "line": 29,
      "value": "rtl:**:[.rdp-button_next>svg]:rotate-180"
    },
    {
      "line": 30,
      "value": "rtl:**:[.rdp-button_previous>svg]:rotate-180"
    },
    {
      "line": 35,
      "value": "default"
    },
    {
      "line": 35,
      "value": "short"
    },
    {
      "line": 39,
      "value": "w-fit"
    },
    {
      "line": 40,
      "value": "relative flex flex-col gap-4 md:flex-row"
    },
    {
      "line": 41,
      "value": "flex w-full flex-col gap-4"
    },
    {
      "line": 43,
      "value": "absolute inset-x-0 top-0 flex w-full items-center justify-between gap-1"
    },
    {
      "line": 48,
      "value": "h-(--cell-size) w-(--cell-size) select-none p-0 aria-disabled:opacity-50"
    },
    {
      "line": 53,
      "value": "h-(--cell-size) w-(--cell-size) select-none p-0 aria-disabled:opacity-50"
    },
    {
      "line": 57,
      "value": "flex h-(--cell-size) w-full items-center justify-center px-(--cell-size)"
    },
    {
      "line": 61,
      "value": "flex h-(--cell-size) w-full items-center justify-center gap-1.5 text-sm font-medium"
    },
    {
      "line": 65,
      "value": "has-focus:border-ring border-input shadow-xs has-focus:ring-ring/50 has-focus:ring-[3px] relative rounded-md border"
    },
    {
      "line": 68,
      "value": "bg-popover absolute inset-0 opacity-0"
    },
    {
      "line": 70,
      "value": "select-none font-medium"
    },
    {
      "line": 71,
      "value": "label"
    },
    {
      "line": 72,
      "value": "text-sm"
    },
    {
      "line": 73,
      "value": "[&>svg]:text-muted-foreground flex h-8 items-center gap-1 rounded-md pl-2 pr-1 text-sm [&>svg]:size-3.5"
    },
    {
      "line": 76,
      "value": "w-full border-collapse"
    },
    {
      "line": 77,
      "value": "flex"
    },
    {
      "line": 79,
      "value": "text-muted-foreground flex-1 select-none rounded-md text-[0.8rem] font-normal"
    },
    {
      "line": 82,
      "value": "mt-2 flex w-full"
    },
    {
      "line": 83,
      "value": "w-(--cell-size) select-none"
    },
    {
      "line": 85,
      "value": "text-muted-foreground select-none text-[0.8rem]"
    },
    {
      "line": 89,
      "value": "group/day relative aspect-square h-full w-full select-none p-0 text-center [&:first-child[data-selected=true]_button]:rounded-l-md [&:last-child[data-selected=true]_button]:rounded-r-md"
    },
    {
      "line": 92,
      "value": "bg-accent rounded-l-md"
    },
    {
      "line": 93,
      "value": "rounded-none"
    },
    {
      "line": 94,
      "value": "bg-accent rounded-r-md"
    },
    {
      "line": 96,
      "value": "bg-accent text-accent-foreground rounded-md data-[selected=true]:rounded-none"
    },
    {
      "line": 100,
      "value": "text-muted-foreground aria-selected:text-muted-foreground"
    },
    {
      "line": 103,
      "value": "text-muted-foreground opacity-50"
    },
    {
      "line": 104,
      "value": "invisible"
    },
    {
      "line": 109,
      "value": "calendar"
    },
    {
      "line": 112,
      "value": "left"
    },
    {
      "line": 113,
      "value": "size-4"
    },
    {
      "line": 116,
      "value": "right"
    },
    {
      "line": 117,
      "value": "size-4"
    },
    {
      "line": 120,
      "value": "size-4"
    },
    {
      "line": 126,
      "value": "flex size-(--cell-size) items-center justify-center text-center"
    },
    {
      "line": 155,
      "value": "ghost"
    },
    {
      "line": 156,
      "value": "icon"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 26,
      "name": "showOutsideDays",
      "value": "{showOutsideDays}"
    },
    {
      "line": 27,
      "name": "className",
      "value": "{cn(\n        \"bg-background group/calendar p-3 [--cell-size:2rem] [[data-slot=card-content]_&]:bg-transparent [[data-slot=popover-content]_&]:bg-transparent\",\n        String.raw`rtl:**:[.rdp-button\\_next>svg]:rotate-180`,\n        String.raw`rtl:**:[.rdp-button\\_previous>svg]:rotate-180`,\n        className,\n      )}"
    },
    {
      "line": 33,
      "name": "captionLayout",
      "value": "{captionLayout}"
    },
    {
      "line": 34,
      "name": "formatters",
      "value": "{{\n        formatMonthDropdown: (date) => date.toLocaleString(\"default\", { month: \"short\" }),\n        ...formatters,\n      }}"
    },
    {
      "line": 38,
      "name": "classNames",
      "value": "{{\n        root: cn(\"w-fit\", defaultClassNames.root),\n        months: cn(\"relative flex flex-col gap-4 md:flex-row\", defaultClassNames.months),\n        month: cn(\"flex w-full flex-col gap-4\", defaultClassNames.month),\n        nav: cn(\n          \"absolute inset-x-0 top-0 flex w-full items-center justify-between gap-1\",\n          defaultClassNames.nav,\n        ),\n        button_previous: cn(\n          buttonVariants({ variant: buttonVariant }),\n          \"h-(--cell-size) w-(--cell-size) select-none p-0 aria-disabled:opacity-50\",\n          defaultClassNames.button_previous,\n        ),\n        button_next: cn(\n          buttonVariants({ variant: buttonVariant }),\n          \"h-(--cell-size) w-(--cell-size) select-none p-0 aria-disabled:opacity-50\",\n          defaultClassNames.button_next,\n        ),\n        month_caption: cn(\n          \"flex h-(--cell-size) w-full items-center justify-center px-(--cell-size)\",\n          defaultClassNames.month_caption,\n        ),\n        dropdowns: cn(\n          \"flex h-(--cell-size) w-full items-center justify-center gap-1.5 text-sm font-medium\",\n          defaultClassNames.dropdowns,\n        ),\n        dropdown_root: cn(\n          \"has-focus:border-ring border-input shadow-xs has-focus:ring-ring/50 has-focus:ring-[3px] relative rounded-md border\",\n          defaultClassNames.dropdown_root,\n        ),\n        dropdown: cn(\"bg-popover absolute inset-0 opacity-0\", defaultClassNames.dropdown),\n        caption_label: cn(\n          \"select-none font-medium\",\n          captionLayout === \"label\"\n            ? \"text-sm\"\n            : \"[&>svg]:text-muted-foreground flex h-8 items-center gap-1 rounded-md pl-2 pr-1 text-sm [&>svg]:size-3.5\",\n          defaultClassNames.caption_label,\n        ),\n        table: \"w-full border-collapse\",\n        weekdays: cn(\"flex\", defaultClassNames.weekdays),\n        weekday: cn(\n          \"text-muted-foreground flex-1 select-none rounded-md text-[0.8rem] font-normal\",\n          defaultClassNames.weekday,\n        ),\n        week: cn(\"mt-2 flex w-full\", defaultClassNames.week),\n        week_number_header: cn(\"w-(--cell-size) select-none\", defaultClassNames.week_number_header),\n        week_number: cn(\n          \"text-muted-foreground select-none text-[0.8rem]\",\n          defaultClassNames.week_number,\n        ),\n        day: cn(\n          \"group/day relative aspect-square h-full w-full select-none p-0 text-center [&:first-child[data-selected=true]_button]:rounded-l-md [&:last-child[data-selected=true]_button]:rounded-r-md\",\n          defaultClassNames.day,\n        ),\n        range_start: cn(\"bg-accent rounded-l-md\", defaultClassNames.range_start),\n        range_middle: cn(\"rounded-none\", defaultClassNames.range_middle),\n        range_end: cn(\"bg-accent rounded-r-md\", defaultClassNames.range_end),\n        today: cn(\n          \"bg-accent text-accent-foreground rounded-md data-[selected=true]:rounded-none\",\n          defaultClassNames.today,\n        ),\n        outside: cn(\n          \"text-muted-foreground aria-selected:text-muted-foreground\",\n          defaultClassNames.outside,\n        ),\n        disabled: cn(\"text-muted-foreground opacity-50\", defaultClassNames.disabled),\n        hidden: cn(\"invisible\", defaultClassNames.hidden),\n        ...classNames,\n      }}"
    },
    {
      "line": 107,
      "name": "components",
      "value": "{{\n        Root: ({ className, rootRef, ...props }) => {\n          return <div data-slot=\"calendar\" ref={rootRef} className={cn(className)} {...props} />;\n        },\n        Chevron: ({ className, orientation, ...props }) => {\n          if (orientation === \"left\") {\n            return <ChevronLeftIcon className={cn(\"size-4\", className)} {...props} />;\n          }\n\n          if (orientation === \"right\") {\n            return <ChevronRightIcon className={cn(\"size-4\", className)} {...props} />;\n          }\n\n          return <ChevronDownIcon className={cn(\"size-4\", className)} {...props} />;\n        },\n        DayButton: CalendarDayButton,\n        WeekNumber: ({ children, ...props }) => {\n          return (\n            <td {...props}>\n              <div className=\"flex size-(--cell-size) items-center justify-center text-center\">\n                {children}\n              </div>\n            </td>\n          );\n        },\n        ...components,\n      }}"
    },
    {
      "line": 109,
      "name": "data-slot",
      "value": "\"calendar\""
    },
    {
      "line": 109,
      "name": "ref",
      "value": "{rootRef}"
    },
    {
      "line": 109,
      "name": "className",
      "value": "{cn(className)}"
    },
    {
      "line": 113,
      "name": "className",
      "value": "{cn(\"size-4\", className)}"
    },
    {
      "line": 117,
      "name": "className",
      "value": "{cn(\"size-4\", className)}"
    },
    {
      "line": 120,
      "name": "className",
      "value": "{cn(\"size-4\", className)}"
    },
    {
      "line": 126,
      "name": "className",
      "value": "\"flex size-(--cell-size) items-center justify-center text-center\""
    },
    {
      "line": 154,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 155,
      "name": "variant",
      "value": "\"ghost\""
    },
    {
      "line": 156,
      "name": "size",
      "value": "\"icon\""
    },
    {
      "line": 157,
      "name": "data-day",
      "value": "{day.date.toLocaleDateString()}"
    },
    {
      "line": 158,
      "name": "data-selected-single",
      "value": "{\n        modifiers.selected &&\n        !modifiers.range_start &&\n        !modifiers.range_end &&\n        !modifiers.range_middle\n      }"
    },
    {
      "line": 164,
      "name": "data-range-start",
      "value": "{modifiers.range_start}"
    },
    {
      "line": 165,
      "name": "data-range-end",
      "value": "{modifiers.range_end}"
    },
    {
      "line": 166,
      "name": "data-range-middle",
      "value": "{modifiers.range_middle}"
    },
    {
      "line": 167,
      "name": "className",
      "value": "{cn(\n        \"data-[selected-single=true]:bg-primary data-[selected-single=true]:text-primary-foreground data-[range-middle=true]:bg-accent data-[range-middle=true]:text-accent-foreground data-[range-start=true]:bg-primary data-[range-start=true]:text-primary-foreground data-[range-end=true]:bg-primary data-[range-end=true]:text-primary-foreground group-data-[focused=true]/day:border-ring group-data-[focused=true]/day:ring-ring/50 flex aspect-square h-auto w-full min-w-(--cell-size) flex-col gap-1 font-normal leading-none data-[range-end=true]:rounded-md data-[range-middle=true]:rounded-none data-[range-start=true]:rounded-md group-data-[focused=true]/day:relative group-data-[focused=true]/day:z-10 group-data-[focused=true]/day:ring-[3px] [&>span]:text-xs [&>span]:opacity-70\",\n        defaultClassNames.day,\n        className,\n      )}"
    }
  ],
  "events": []
}
```

### src/components/ui/card.tsx

Imports: react (* as React); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 3,
      "value": "@/lib/utils"
    },
    {
      "line": 9,
      "value": "rounded-xl border bg-card text-card-foreground shadow"
    },
    {
      "line": 14,
      "value": "Card"
    },
    {
      "line": 18,
      "value": "flex flex-col space-y-1.5 p-6"
    },
    {
      "line": 21,
      "value": "CardHeader"
    },
    {
      "line": 27,
      "value": "font-semibold leading-none tracking-tight"
    },
    {
      "line": 32,
      "value": "CardTitle"
    },
    {
      "line": 36,
      "value": "text-sm text-muted-foreground"
    },
    {
      "line": 39,
      "value": "CardDescription"
    },
    {
      "line": 43,
      "value": "p-6 pt-0"
    },
    {
      "line": 46,
      "value": "CardContent"
    },
    {
      "line": 50,
      "value": "flex items-center p-6 pt-0"
    },
    {
      "line": 53,
      "value": "CardFooter"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 8,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 9,
      "name": "className",
      "value": "{cn(\"rounded-xl border bg-card text-card-foreground shadow\", className)}"
    },
    {
      "line": 18,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 18,
      "name": "className",
      "value": "{cn(\"flex flex-col space-y-1.5 p-6\", className)}"
    },
    {
      "line": 26,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 27,
      "name": "className",
      "value": "{cn(\"font-semibold leading-none tracking-tight\", className)}"
    },
    {
      "line": 36,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 36,
      "name": "className",
      "value": "{cn(\"text-sm text-muted-foreground\", className)}"
    },
    {
      "line": 43,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 43,
      "name": "className",
      "value": "{cn(\"p-6 pt-0\", className)}"
    },
    {
      "line": 50,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 50,
      "name": "className",
      "value": "{cn(\"flex items-center p-6 pt-0\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/carousel.tsx

Imports: react (* as React); embla-carousel-react (useEmblaCarousel, { type UseEmblaCarouselType }); lucide-react ({ ArrowLeft, ArrowRight }); @/lib/utils ({ cn }); @/components/ui/button ({ Button }).

Exports: .

Declared functions:
- Line 31: useCarousel() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 198,
      "text": "Previous slide"
    },
    {
      "line": 226,
      "text": "Next slide"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "embla-carousel-react"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 6,
      "value": "@/components/ui/button"
    },
    {
      "line": 16,
      "value": "horizontal"
    },
    {
      "line": 16,
      "value": "vertical"
    },
    {
      "line": 35,
      "value": "useCarousel must be used within a <Carousel />"
    },
    {
      "line": 44,
      "value": "horizontal"
    },
    {
      "line": 48,
      "value": "horizontal"
    },
    {
      "line": 48,
      "value": "x"
    },
    {
      "line": 48,
      "value": "y"
    },
    {
      "line": 74,
      "value": "ArrowLeft"
    },
    {
      "line": 77,
      "value": "ArrowRight"
    },
    {
      "line": 99,
      "value": "reInit"
    },
    {
      "line": 100,
      "value": "select"
    },
    {
      "line": 103,
      "value": "select"
    },
    {
      "line": 113,
      "value": "y"
    },
    {
      "line": 113,
      "value": "vertical"
    },
    {
      "line": 113,
      "value": "horizontal"
    },
    {
      "line": 123,
      "value": "relative"
    },
    {
      "line": 124,
      "value": "region"
    },
    {
      "line": 125,
      "value": "carousel"
    },
    {
      "line": 133,
      "value": "Carousel"
    },
    {
      "line": 140,
      "value": "overflow-hidden"
    },
    {
      "line": 144,
      "value": "flex"
    },
    {
      "line": 145,
      "value": "horizontal"
    },
    {
      "line": 145,
      "value": "-ml-4"
    },
    {
      "line": 145,
      "value": "-mt-4 flex-col"
    },
    {
      "line": 154,
      "value": "CarouselContent"
    },
    {
      "line": 163,
      "value": "group"
    },
    {
      "line": 164,
      "value": "slide"
    },
    {
      "line": 166,
      "value": "min-w-0 shrink-0 grow-0 basis-full"
    },
    {
      "line": 167,
      "value": "horizontal"
    },
    {
      "line": 167,
      "value": "pl-4"
    },
    {
      "line": 167,
      "value": "pt-4"
    },
    {
      "line": 175,
      "value": "CarouselItem"
    },
    {
      "line": 178,
      "value": "outline"
    },
    {
      "line": 178,
      "value": "icon"
    },
    {
      "line": 187,
      "value": "absolute  h-8 w-8 rounded-full"
    },
    {
      "line": 188,
      "value": "horizontal"
    },
    {
      "line": 189,
      "value": "-left-12 top-1/2 -translate-y-1/2"
    },
    {
      "line": 190,
      "value": "-top-12 left-1/2 -translate-x-1/2 rotate-90"
    },
    {
      "line": 197,
      "value": "h-4 w-4"
    },
    {
      "line": 198,
      "value": "sr-only"
    },
    {
      "line": 203,
      "value": "CarouselPrevious"
    },
    {
      "line": 206,
      "value": "outline"
    },
    {
      "line": 206,
      "value": "icon"
    },
    {
      "line": 215,
      "value": "absolute h-8 w-8 rounded-full"
    },
    {
      "line": 216,
      "value": "horizontal"
    },
    {
      "line": 217,
      "value": "-right-12 top-1/2 -translate-y-1/2"
    },
    {
      "line": 218,
      "value": "-bottom-12 left-1/2 -translate-x-1/2 rotate-90"
    },
    {
      "line": 225,
      "value": "h-4 w-4"
    },
    {
      "line": 226,
      "value": "sr-only"
    },
    {
      "line": 231,
      "value": "CarouselNext"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 109,
      "name": "value",
      "value": "{{\n        carouselRef,\n        api: api,\n        opts,\n        orientation: orientation || (opts?.axis === \"y\" ? \"vertical\" : \"horizontal\"),\n        scrollPrev,\n        scrollNext,\n        canScrollPrev,\n        canScrollNext,\n      }}"
    },
    {
      "line": 121,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 123,
      "name": "className",
      "value": "{cn(\"relative\", className)}"
    },
    {
      "line": 124,
      "name": "role",
      "value": "\"region\""
    },
    {
      "line": 125,
      "name": "aria-roledescription",
      "value": "\"carousel\""
    },
    {
      "line": 140,
      "name": "ref",
      "value": "{carouselRef}"
    },
    {
      "line": 140,
      "name": "className",
      "value": "\"overflow-hidden\""
    },
    {
      "line": 142,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 143,
      "name": "className",
      "value": "{cn(\n            \"flex\",\n            orientation === \"horizontal\" ? \"-ml-4\" : \"-mt-4 flex-col\",\n            className,\n          )}"
    },
    {
      "line": 162,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 163,
      "name": "role",
      "value": "\"group\""
    },
    {
      "line": 164,
      "name": "aria-roledescription",
      "value": "\"slide\""
    },
    {
      "line": 165,
      "name": "className",
      "value": "{cn(\n          \"min-w-0 shrink-0 grow-0 basis-full\",\n          orientation === \"horizontal\" ? \"pl-4\" : \"pt-4\",\n          className,\n        )}"
    },
    {
      "line": 183,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 184,
      "name": "variant",
      "value": "{variant}"
    },
    {
      "line": 185,
      "name": "size",
      "value": "{size}"
    },
    {
      "line": 186,
      "name": "className",
      "value": "{cn(\n          \"absolute  h-8 w-8 rounded-full\",\n          orientation === \"horizontal\"\n            ? \"-left-12 top-1/2 -translate-y-1/2\"\n            : \"-top-12 left-1/2 -translate-x-1/2 rotate-90\",\n          className,\n        )}"
    },
    {
      "line": 193,
      "name": "disabled",
      "value": "{!canScrollPrev}"
    },
    {
      "line": 197,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 198,
      "name": "className",
      "value": "\"sr-only\""
    },
    {
      "line": 211,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 212,
      "name": "variant",
      "value": "{variant}"
    },
    {
      "line": 213,
      "name": "size",
      "value": "{size}"
    },
    {
      "line": 214,
      "name": "className",
      "value": "{cn(\n          \"absolute h-8 w-8 rounded-full\",\n          orientation === \"horizontal\"\n            ? \"-right-12 top-1/2 -translate-y-1/2\"\n            : \"-bottom-12 left-1/2 -translate-x-1/2 rotate-90\",\n          className,\n        )}"
    },
    {
      "line": 221,
      "name": "disabled",
      "value": "{!canScrollNext}"
    },
    {
      "line": 225,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 226,
      "name": "className",
      "value": "\"sr-only\""
    }
  ],
  "events": [
    {
      "line": 122,
      "name": "onKeyDownCapture",
      "value": "{handleKeyDown}"
    },
    {
      "line": 194,
      "name": "onClick",
      "value": "{scrollPrev}"
    },
    {
      "line": 222,
      "name": "onClick",
      "value": "{scrollNext}"
    }
  ]
}
```

### src/components/ui/chart.tsx

Imports: react (* as React); recharts (* as RechartsPrimitive); @/lib/utils ({ cn }).

Exports: .

Declared functions:
- Line 25: useChart() → inferred
- Line 299: getPayloadConfigFromPayload(config: ChartConfig, payload: unknown, key: string) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "recharts"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 7,
      "value": ""
    },
    {
      "line": 7,
      "value": ".dark"
    },
    {
      "line": 29,
      "value": "useChart must be used within a <ChartContainer />"
    },
    {
      "line": 37,
      "value": "div"
    },
    {
      "line": 39,
      "value": "children"
    },
    {
      "line": 43,
      "value": ""
    },
    {
      "line": 62,
      "value": "Chart"
    },
    {
      "line": 83,
      "value": "\n"
    },
    {
      "line": 87,
      "value": "\n"
    },
    {
      "line": 98,
      "value": "div"
    },
    {
      "line": 101,
      "value": "line"
    },
    {
      "line": 101,
      "value": "dot"
    },
    {
      "line": 101,
      "value": "dashed"
    },
    {
      "line": 111,
      "value": "dot"
    },
    {
      "line": 132,
      "value": "value"
    },
    {
      "line": 135,
      "value": "string"
    },
    {
      "line": 141,
      "value": "font-medium"
    },
    {
      "line": 149,
      "value": "font-medium"
    },
    {
      "line": 156,
      "value": "dot"
    },
    {
      "line": 162,
      "value": "grid min-w-[8rem] items-start gap-1.5 rounded-lg border border-border/50 bg-background px-2.5 py-1.5 text-xs shadow-xl"
    },
    {
      "line": 167,
      "value": "grid gap-1.5"
    },
    {
      "line": 169,
      "value": "none"
    },
    {
      "line": 171,
      "value": "value"
    },
    {
      "line": 179,
      "value": "flex w-full flex-wrap items-stretch gap-2 [&>svg]:h-2.5 [&>svg]:w-2.5 [&>svg]:text-muted-foreground"
    },
    {
      "line": 180,
      "value": "dot"
    },
    {
      "line": 180,
      "value": "items-center"
    },
    {
      "line": 193,
      "value": "shrink-0 rounded-[2px] border-(--color-border) bg-(--color-bg)"
    },
    {
      "line": 195,
      "value": "h-2.5 w-2.5"
    },
    {
      "line": 195,
      "value": "dot"
    },
    {
      "line": 196,
      "value": "w-1"
    },
    {
      "line": 196,
      "value": "line"
    },
    {
      "line": 197,
      "value": "w-0 border-[1.5px] border-dashed bg-transparent"
    },
    {
      "line": 198,
      "value": "dashed"
    },
    {
      "line": 199,
      "value": "my-0.5"
    },
    {
      "line": 199,
      "value": "dashed"
    },
    {
      "line": 204,
      "value": "--color-bg"
    },
    {
      "line": 205,
      "value": "--color-border"
    },
    {
      "line": 213,
      "value": "flex flex-1 justify-between leading-none"
    },
    {
      "line": 214,
      "value": "items-end"
    },
    {
      "line": 214,
      "value": "items-center"
    },
    {
      "line": 217,
      "value": "grid gap-1.5"
    },
    {
      "line": 219,
      "value": "text-muted-foreground"
    },
    {
      "line": 224,
      "value": "font-mono font-medium tabular-nums text-foreground"
    },
    {
      "line": 239,
      "value": "ChartTooltip"
    },
    {
      "line": 245,
      "value": "div"
    },
    {
      "line": 246,
      "value": "payload"
    },
    {
      "line": 246,
      "value": "verticalAlign"
    },
    {
      "line": 250,
      "value": "bottom"
    },
    {
      "line": 261,
      "value": "flex items-center justify-center gap-4"
    },
    {
      "line": 262,
      "value": "top"
    },
    {
      "line": 262,
      "value": "pb-3"
    },
    {
      "line": 262,
      "value": "pt-3"
    },
    {
      "line": 267,
      "value": "none"
    },
    {
      "line": 269,
      "value": "value"
    },
    {
      "line": 276,
      "value": "flex items-center gap-1.5 [&>svg]:h-3 [&>svg]:w-3 [&>svg]:text-muted-foreground"
    },
    {
      "line": 283,
      "value": "h-2 w-2 shrink-0 rounded-[2px]"
    },
    {
      "line": 296,
      "value": "ChartLegend"
    },
    {
      "line": 300,
      "value": "object"
    },
    {
      "line": 305,
      "value": "payload"
    },
    {
      "line": 305,
      "value": "object"
    },
    {
      "line": 311,
      "value": "string"
    },
    {
      "line": 316,
      "value": "string"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 46,
      "name": "value",
      "value": "{{ config }}"
    },
    {
      "line": 48,
      "name": "data-chart",
      "value": "{chartId}"
    },
    {
      "line": 49,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 50,
      "name": "className",
      "value": "{cn(\n          \"flex aspect-video justify-center text-xs [&_.recharts-cartesian-axis-tick_text]:fill-muted-foreground [&_.recharts-cartesian-grid_line[stroke='#ccc']]:stroke-border/50 [&_.recharts-curve.recharts-tooltip-cursor]:stroke-border [&_.recharts-dot[stroke='#fff']]:stroke-transparent [&_.recharts-layer]:outline-none [&_.recharts-polar-grid_[stroke='#ccc']]:stroke-border [&_.recharts-radial-bar-background-sector]:fill-muted [&_.recharts-rectangle.recharts-tooltip-cursor]:fill-muted [&_.recharts-reference-line_[stroke='#ccc']]:stroke-border [&_.recharts-sector[stroke='#fff']]:stroke-transparent [&_.recharts-sector]:outline-none [&_.recharts-surface]:outline-none\",\n          className,\n        )}"
    },
    {
      "line": 56,
      "name": "id",
      "value": "{chartId}"
    },
    {
      "line": 56,
      "name": "config",
      "value": "{config}"
    },
    {
      "line": 73,
      "name": "dangerouslySetInnerHTML",
      "value": "{{\n        __html: Object.entries(THEMES)\n          .map(\n            ([theme, prefix]) => `\n${prefix} [data-chart=${id}] {\n${colorConfig\n  .map(([key, itemConfig]) => {\n    const color = itemConfig.theme?.[theme as keyof typeof itemConfig.theme] || itemConfig.color;\n    return color ? `  --color-${key}: ${color};` : null;\n  })\n  .join(\"\\n\")}\n}\n`,\n          )\n          .join(\"\\n\"),\n      }}"
    },
    {
      "line": 141,
      "name": "className",
      "value": "{cn(\"font-medium\", labelClassName)}"
    },
    {
      "line": 149,
      "name": "className",
      "value": "{cn(\"font-medium\", labelClassName)}"
    },
    {
      "line": 160,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 161,
      "name": "className",
      "value": "{cn(\n          \"grid min-w-[8rem] items-start gap-1.5 rounded-lg border border-border/50 bg-background px-2.5 py-1.5 text-xs shadow-xl\",\n          className,\n        )}"
    },
    {
      "line": 167,
      "name": "className",
      "value": "\"grid gap-1.5\""
    },
    {
      "line": 177,
      "name": "key",
      "value": "{item.dataKey}"
    },
    {
      "line": 178,
      "name": "className",
      "value": "{cn(\n                    \"flex w-full flex-wrap items-stretch gap-2 [&>svg]:h-2.5 [&>svg]:w-2.5 [&>svg]:text-muted-foreground\",\n                    indicator === \"dot\" && \"items-center\",\n                  )}"
    },
    {
      "line": 192,
      "name": "className",
      "value": "{cn(\n                              \"shrink-0 rounded-[2px] border-(--color-border) bg-(--color-bg)\",\n                              {\n                                \"h-2.5 w-2.5\": indicator === \"dot\",\n                                \"w-1\": indicator === \"line\",\n                                \"w-0 border-[1.5px] border-dashed bg-transparent\":\n                                  indicator === \"dashed\",\n                                \"my-0.5\": nestLabel && indicator === \"dashed\",\n                              },\n                            )}"
    },
    {
      "line": 202,
      "name": "style",
      "value": "{\n                              {\n                                \"--color-bg\": indicatorColor,\n                                \"--color-border\": indicatorColor,\n                              } as React.CSSProperties\n                            }"
    },
    {
      "line": 212,
      "name": "className",
      "value": "{cn(\n                          \"flex flex-1 justify-between leading-none\",\n                          nestLabel ? \"items-end\" : \"items-center\",\n                        )}"
    },
    {
      "line": 217,
      "name": "className",
      "value": "\"grid gap-1.5\""
    },
    {
      "line": 219,
      "name": "className",
      "value": "\"text-muted-foreground\""
    },
    {
      "line": 224,
      "name": "className",
      "value": "\"font-mono font-medium tabular-nums text-foreground\""
    },
    {
      "line": 259,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 260,
      "name": "className",
      "value": "{cn(\n        \"flex items-center justify-center gap-4\",\n        verticalAlign === \"top\" ? \"pb-3\" : \"pt-3\",\n        className,\n      )}"
    },
    {
      "line": 274,
      "name": "key",
      "value": "{item.value}"
    },
    {
      "line": 275,
      "name": "className",
      "value": "{cn(\n                \"flex items-center gap-1.5 [&>svg]:h-3 [&>svg]:w-3 [&>svg]:text-muted-foreground\",\n              )}"
    },
    {
      "line": 283,
      "name": "className",
      "value": "\"h-2 w-2 shrink-0 rounded-[2px]\""
    },
    {
      "line": 284,
      "name": "style",
      "value": "{{\n                    backgroundColor: item.color,\n                  }}"
    }
  ],
  "events": []
}
```

### src/components/ui/checkbox.tsx

Imports: react (* as React); @radix-ui/react-checkbox (* as CheckboxPrimitive); lucide-react ({ Check }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-checkbox"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 14,
      "value": "grid place-content-center peer h-4 w-4 shrink-0 rounded-sm border border-primary shadow focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50 data-[state=checked]:bg-primary data-[state=checked]:text-primary-foreground"
    },
    {
      "line": 19,
      "value": "grid place-content-center text-current"
    },
    {
      "line": 20,
      "value": "h-4 w-4"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 12,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 13,
      "name": "className",
      "value": "{cn(\n      \"grid place-content-center peer h-4 w-4 shrink-0 rounded-sm border border-primary shadow focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50 data-[state=checked]:bg-primary data-[state=checked]:text-primary-foreground\",\n      className,\n    )}"
    },
    {
      "line": 19,
      "name": "className",
      "value": "{cn(\"grid place-content-center text-current\")}"
    },
    {
      "line": 20,
      "name": "className",
      "value": "\"h-4 w-4\""
    }
  ],
  "events": []
}
```

### src/components/ui/collapsible.tsx

Imports: @radix-ui/react-collapsible (* as CollapsiblePrimitive).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "@radix-ui/react-collapsible"
    }
  ]
}
```

### src/components/ui/command.tsx

Imports: react (* as React); @radix-ui/react-dialog ({ type DialogProps }); cmdk ({ Command as CommandPrimitive }); lucide-react ({ Search }); @/lib/utils ({ cn }); @/components/ui/dialog ({ Dialog, DialogContent }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-dialog"
    },
    {
      "line": 5,
      "value": "cmdk"
    },
    {
      "line": 6,
      "value": "lucide-react"
    },
    {
      "line": 8,
      "value": "@/lib/utils"
    },
    {
      "line": 9,
      "value": "@/components/ui/dialog"
    },
    {
      "line": 18,
      "value": "flex h-full w-full flex-col overflow-hidden rounded-md bg-popover text-popover-foreground"
    },
    {
      "line": 29,
      "value": "overflow-hidden p-0"
    },
    {
      "line": 30,
      "value": "[&_[cmdk-group-heading]]:px-2 [&_[cmdk-group-heading]]:font-medium [&_[cmdk-group-heading]]:text-muted-foreground [&_[cmdk-group]:not([hidden])_~[cmdk-group]]:pt-0 [&_[cmdk-group]]:px-2 [&_[cmdk-input-wrapper]_svg]:h-5 [&_[cmdk-input-wrapper]_svg]:w-5 [&_[cmdk-input]]:h-12 [&_[cmdk-item]]:px-2 [&_[cmdk-item]]:py-3 [&_[cmdk-item]_svg]:h-5 [&_[cmdk-item]_svg]:w-5"
    },
    {
      "line": 42,
      "value": "flex items-center border-b px-3"
    },
    {
      "line": 42,
      "value": ""
    },
    {
      "line": 43,
      "value": "mr-2 h-4 w-4 shrink-0 opacity-50"
    },
    {
      "line": 47,
      "value": "flex h-10 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50"
    },
    {
      "line": 63,
      "value": "max-h-[300px] overflow-y-auto overflow-x-hidden"
    },
    {
      "line": 74,
      "value": "py-6 text-center text-sm"
    },
    {
      "line": 86,
      "value": "overflow-hidden p-1 text-foreground [&_[cmdk-group-heading]]:px-2 [&_[cmdk-group-heading]]:py-1.5 [&_[cmdk-group-heading]]:text-xs [&_[cmdk-group-heading]]:font-medium [&_[cmdk-group-heading]]:text-muted-foreground"
    },
    {
      "line": 101,
      "value": "-mx-1 h-px bg-border"
    },
    {
      "line": 114,
      "value": "relative flex cursor-default gap-2 select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none data-[disabled=true]:pointer-events-none data-[selected=true]:bg-accent data-[selected=true]:text-accent-foreground data-[disabled=true]:opacity-50 [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0"
    },
    {
      "line": 126,
      "value": "ml-auto text-xs tracking-widest text-muted-foreground"
    },
    {
      "line": 131,
      "value": "CommandShortcut"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 16,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 17,
      "name": "className",
      "value": "{cn(\n      \"flex h-full w-full flex-col overflow-hidden rounded-md bg-popover text-popover-foreground\",\n      className,\n    )}"
    },
    {
      "line": 29,
      "name": "className",
      "value": "\"overflow-hidden p-0\""
    },
    {
      "line": 30,
      "name": "className",
      "value": "\"[&_[cmdk-group-heading]]:px-2 [&_[cmdk-group-heading]]:font-medium [&_[cmdk-group-heading]]:text-muted-foreground [&_[cmdk-group]:not([hidden])_~[cmdk-group]]:pt-0 [&_[cmdk-group]]:px-2 [&_[cmdk-input-wrapper]_svg]:h-5 [&_[cmdk-input-wrapper]_svg]:w-5 [&_[cmdk-input]]:h-12 [&_[cmdk-item]]:px-2 [&_[cmdk-item]]:py-3 [&_[cmdk-item]_svg]:h-5 [&_[cmdk-item]_svg]:w-5\""
    },
    {
      "line": 42,
      "name": "className",
      "value": "\"flex items-center border-b px-3\""
    },
    {
      "line": 42,
      "name": "cmdk-input-wrapper",
      "value": "\"\""
    },
    {
      "line": 43,
      "name": "className",
      "value": "\"mr-2 h-4 w-4 shrink-0 opacity-50\""
    },
    {
      "line": 45,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 46,
      "name": "className",
      "value": "{cn(\n        \"flex h-10 w-full rounded-md bg-transparent py-3 text-sm outline-none placeholder:text-muted-foreground disabled:cursor-not-allowed disabled:opacity-50\",\n        className,\n      )}"
    },
    {
      "line": 62,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 63,
      "name": "className",
      "value": "{cn(\"max-h-[300px] overflow-y-auto overflow-x-hidden\", className)}"
    },
    {
      "line": 74,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 74,
      "name": "className",
      "value": "\"py-6 text-center text-sm\""
    },
    {
      "line": 84,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 85,
      "name": "className",
      "value": "{cn(\n      \"overflow-hidden p-1 text-foreground [&_[cmdk-group-heading]]:px-2 [&_[cmdk-group-heading]]:py-1.5 [&_[cmdk-group-heading]]:text-xs [&_[cmdk-group-heading]]:font-medium [&_[cmdk-group-heading]]:text-muted-foreground\",\n      className,\n    )}"
    },
    {
      "line": 100,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 101,
      "name": "className",
      "value": "{cn(\"-mx-1 h-px bg-border\", className)}"
    },
    {
      "line": 112,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 113,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default gap-2 select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none data-[disabled=true]:pointer-events-none data-[selected=true]:bg-accent data-[selected=true]:text-accent-foreground data-[disabled=true]:opacity-50 [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0\",\n      className,\n    )}"
    },
    {
      "line": 126,
      "name": "className",
      "value": "{cn(\"ml-auto text-xs tracking-widest text-muted-foreground\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/context-menu.tsx

Imports: react (* as React); @radix-ui/react-context-menu (* as ContextMenuPrimitive); lucide-react ({ Check, ChevronRight, Circle }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-context-menu"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 28,
      "value": "flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground"
    },
    {
      "line": 29,
      "value": "pl-8"
    },
    {
      "line": 35,
      "value": "ml-auto h-4 w-4"
    },
    {
      "line": 47,
      "value": "z-50 min-w-[8rem] overflow-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-lg data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-context-menu-content-transform-origin)"
    },
    {
      "line": 63,
      "value": "z-50 max-h-(--radix-context-menu-content-available-height) min-w-[8rem] overflow-y-auto overflow-x-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-md data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-context-menu-content-transform-origin)"
    },
    {
      "line": 81,
      "value": "relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 82,
      "value": "pl-8"
    },
    {
      "line": 97,
      "value": "relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 103,
      "value": "absolute left-2 flex h-3.5 w-3.5 items-center justify-center"
    },
    {
      "line": 105,
      "value": "h-4 w-4"
    },
    {
      "line": 120,
      "value": "relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 125,
      "value": "absolute left-2 flex h-3.5 w-3.5 items-center justify-center"
    },
    {
      "line": 127,
      "value": "h-4 w-4 fill-current"
    },
    {
      "line": 143,
      "value": "px-2 py-1.5 text-sm font-semibold text-foreground"
    },
    {
      "line": 143,
      "value": "pl-8"
    },
    {
      "line": 155,
      "value": "-mx-1 my-1 h-px bg-border"
    },
    {
      "line": 164,
      "value": "ml-auto text-xs tracking-widest text-muted-foreground"
    },
    {
      "line": 169,
      "value": "ContextMenuShortcut"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 26,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 27,
      "name": "className",
      "value": "{cn(\n      \"flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground\",\n      inset && \"pl-8\",\n      className,\n    )}"
    },
    {
      "line": 35,
      "name": "className",
      "value": "\"ml-auto h-4 w-4\""
    },
    {
      "line": 45,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 46,
      "name": "className",
      "value": "{cn(\n      \"z-50 min-w-[8rem] overflow-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-lg data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-context-menu-content-transform-origin)\",\n      className,\n    )}"
    },
    {
      "line": 61,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 62,
      "name": "className",
      "value": "{cn(\n        \"z-50 max-h-(--radix-context-menu-content-available-height) min-w-[8rem] overflow-y-auto overflow-x-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-md data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-context-menu-content-transform-origin)\",\n        className,\n      )}"
    },
    {
      "line": 79,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 80,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      inset && \"pl-8\",\n      className,\n    )}"
    },
    {
      "line": 95,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 96,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      className,\n    )}"
    },
    {
      "line": 100,
      "name": "checked",
      "value": "{checked}"
    },
    {
      "line": 103,
      "name": "className",
      "value": "\"absolute left-2 flex h-3.5 w-3.5 items-center justify-center\""
    },
    {
      "line": 105,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 118,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 119,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      className,\n    )}"
    },
    {
      "line": 125,
      "name": "className",
      "value": "\"absolute left-2 flex h-3.5 w-3.5 items-center justify-center\""
    },
    {
      "line": 127,
      "name": "className",
      "value": "\"h-4 w-4 fill-current\""
    },
    {
      "line": 142,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 143,
      "name": "className",
      "value": "{cn(\"px-2 py-1.5 text-sm font-semibold text-foreground\", inset && \"pl-8\", className)}"
    },
    {
      "line": 154,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 155,
      "name": "className",
      "value": "{cn(\"-mx-1 my-1 h-px bg-border\", className)}"
    },
    {
      "line": 164,
      "name": "className",
      "value": "{cn(\"ml-auto text-xs tracking-widest text-muted-foreground\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/dialog.tsx

Imports: react (* as React); @radix-ui/react-dialog (* as DialogPrimitive); lucide-react ({ X }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 49,
      "text": "Close"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-dialog"
    },
    {
      "line": 5,
      "value": "lucide-react"
    },
    {
      "line": 7,
      "value": "@/lib/utils"
    },
    {
      "line": 24,
      "value": "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0"
    },
    {
      "line": 41,
      "value": "fixed left-[50%] top-[50%] z-50 grid w-full max-w-lg translate-x-[-50%] translate-y-[-50%] gap-4 border bg-background p-6 shadow-lg duration-200 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[state=closed]:slide-out-to-left-1/2 data-[state=closed]:slide-out-to-top-[48%] data-[state=open]:slide-in-from-left-1/2 data-[state=open]:slide-in-from-top-[48%] sm:rounded-lg"
    },
    {
      "line": 47,
      "value": "absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none data-[state=open]:bg-accent data-[state=open]:text-muted-foreground"
    },
    {
      "line": 48,
      "value": "h-4 w-4"
    },
    {
      "line": 49,
      "value": "sr-only"
    },
    {
      "line": 57,
      "value": "flex flex-col space-y-1.5 text-center sm:text-left"
    },
    {
      "line": 59,
      "value": "DialogHeader"
    },
    {
      "line": 63,
      "value": "flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2"
    },
    {
      "line": 67,
      "value": "DialogFooter"
    },
    {
      "line": 75,
      "value": "text-lg font-semibold leading-none tracking-tight"
    },
    {
      "line": 87,
      "value": "text-sm text-muted-foreground"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 22,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 23,
      "name": "className",
      "value": "{cn(\n      \"fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0\",\n      className,\n    )}"
    },
    {
      "line": 39,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 40,
      "name": "className",
      "value": "{cn(\n        \"fixed left-[50%] top-[50%] z-50 grid w-full max-w-lg translate-x-[-50%] translate-y-[-50%] gap-4 border bg-background p-6 shadow-lg duration-200 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[state=closed]:slide-out-to-left-1/2 data-[state=closed]:slide-out-to-top-[48%] data-[state=open]:slide-in-from-left-1/2 data-[state=open]:slide-in-from-top-[48%] sm:rounded-lg\",\n        className,\n      )}"
    },
    {
      "line": 47,
      "name": "className",
      "value": "\"absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none data-[state=open]:bg-accent data-[state=open]:text-muted-foreground\""
    },
    {
      "line": 48,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 49,
      "name": "className",
      "value": "\"sr-only\""
    },
    {
      "line": 57,
      "name": "className",
      "value": "{cn(\"flex flex-col space-y-1.5 text-center sm:text-left\", className)}"
    },
    {
      "line": 63,
      "name": "className",
      "value": "{cn(\"flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2\", className)}"
    },
    {
      "line": 74,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 75,
      "name": "className",
      "value": "{cn(\"text-lg font-semibold leading-none tracking-tight\", className)}"
    },
    {
      "line": 86,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 87,
      "name": "className",
      "value": "{cn(\"text-sm text-muted-foreground\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/drawer.tsx

Imports: react (* as React); vaul ({ Drawer as DrawerPrimitive }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "vaul"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 12,
      "value": "Drawer"
    },
    {
      "line": 26,
      "value": "fixed inset-0 z-50 bg-black/80"
    },
    {
      "line": 41,
      "value": "fixed inset-x-0 bottom-0 z-50 mt-24 flex h-auto flex-col rounded-t-[10px] border bg-background"
    },
    {
      "line": 46,
      "value": "mx-auto mt-4 h-2 w-[100px] rounded-full bg-muted"
    },
    {
      "line": 51,
      "value": "DrawerContent"
    },
    {
      "line": 54,
      "value": "grid gap-1.5 p-4 text-center sm:text-left"
    },
    {
      "line": 56,
      "value": "DrawerHeader"
    },
    {
      "line": 59,
      "value": "mt-auto flex flex-col gap-2 p-4"
    },
    {
      "line": 61,
      "value": "DrawerFooter"
    },
    {
      "line": 69,
      "value": "text-lg font-semibold leading-none tracking-tight"
    },
    {
      "line": 81,
      "value": "text-sm text-muted-foreground"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 10,
      "name": "shouldScaleBackground",
      "value": "{shouldScaleBackground}"
    },
    {
      "line": 25,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 26,
      "name": "className",
      "value": "{cn(\"fixed inset-0 z-50 bg-black/80\", className)}"
    },
    {
      "line": 39,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 40,
      "name": "className",
      "value": "{cn(\n        \"fixed inset-x-0 bottom-0 z-50 mt-24 flex h-auto flex-col rounded-t-[10px] border bg-background\",\n        className,\n      )}"
    },
    {
      "line": 46,
      "name": "className",
      "value": "\"mx-auto mt-4 h-2 w-[100px] rounded-full bg-muted\""
    },
    {
      "line": 54,
      "name": "className",
      "value": "{cn(\"grid gap-1.5 p-4 text-center sm:text-left\", className)}"
    },
    {
      "line": 59,
      "name": "className",
      "value": "{cn(\"mt-auto flex flex-col gap-2 p-4\", className)}"
    },
    {
      "line": 68,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 69,
      "name": "className",
      "value": "{cn(\"text-lg font-semibold leading-none tracking-tight\", className)}"
    },
    {
      "line": 80,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 81,
      "name": "className",
      "value": "{cn(\"text-sm text-muted-foreground\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/dropdown-menu.tsx

Imports: react (* as React); @radix-ui/react-dropdown-menu (* as DropdownMenuPrimitive); lucide-react ({ Check, ChevronRight, Circle }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-dropdown-menu"
    },
    {
      "line": 5,
      "value": "lucide-react"
    },
    {
      "line": 7,
      "value": "@/lib/utils"
    },
    {
      "line": 30,
      "value": "flex cursor-default select-none items-center gap-2 rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent data-[state=open]:bg-accent [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0"
    },
    {
      "line": 31,
      "value": "pl-8"
    },
    {
      "line": 37,
      "value": "ml-auto"
    },
    {
      "line": 49,
      "value": "z-50 min-w-[8rem] overflow-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-lg data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-dropdown-menu-content-transform-origin)"
    },
    {
      "line": 66,
      "value": "z-50 max-h-[var(--radix-dropdown-menu-content-available-height)] min-w-[8rem] overflow-y-auto overflow-x-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-md"
    },
    {
      "line": 67,
      "value": "data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-dropdown-menu-content-transform-origin)"
    },
    {
      "line": 85,
      "value": "relative flex cursor-default select-none items-center gap-2 rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 [&>svg]:size-4 [&>svg]:shrink-0"
    },
    {
      "line": 86,
      "value": "pl-8"
    },
    {
      "line": 101,
      "value": "relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 107,
      "value": "absolute left-2 flex h-3.5 w-3.5 items-center justify-center"
    },
    {
      "line": 109,
      "value": "h-4 w-4"
    },
    {
      "line": 124,
      "value": "relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 129,
      "value": "absolute left-2 flex h-3.5 w-3.5 items-center justify-center"
    },
    {
      "line": 131,
      "value": "h-2 w-2 fill-current"
    },
    {
      "line": 147,
      "value": "px-2 py-1.5 text-sm font-semibold"
    },
    {
      "line": 147,
      "value": "pl-8"
    },
    {
      "line": 159,
      "value": "-mx-1 my-1 h-px bg-muted"
    },
    {
      "line": 167,
      "value": "ml-auto text-xs tracking-widest opacity-60"
    },
    {
      "line": 170,
      "value": "DropdownMenuShortcut"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 28,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 29,
      "name": "className",
      "value": "{cn(\n      \"flex cursor-default select-none items-center gap-2 rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent data-[state=open]:bg-accent [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0\",\n      inset && \"pl-8\",\n      className,\n    )}"
    },
    {
      "line": 37,
      "name": "className",
      "value": "\"ml-auto\""
    },
    {
      "line": 47,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 48,
      "name": "className",
      "value": "{cn(\n      \"z-50 min-w-[8rem] overflow-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-lg data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-dropdown-menu-content-transform-origin)\",\n      className,\n    )}"
    },
    {
      "line": 63,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 64,
      "name": "sideOffset",
      "value": "{sideOffset}"
    },
    {
      "line": 65,
      "name": "className",
      "value": "{cn(\n        \"z-50 max-h-[var(--radix-dropdown-menu-content-available-height)] min-w-[8rem] overflow-y-auto overflow-x-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-md\",\n        \"data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-dropdown-menu-content-transform-origin)\",\n        className,\n      )}"
    },
    {
      "line": 83,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 84,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center gap-2 rounded-sm px-2 py-1.5 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50 [&>svg]:size-4 [&>svg]:shrink-0\",\n      inset && \"pl-8\",\n      className,\n    )}"
    },
    {
      "line": 99,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 100,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      className,\n    )}"
    },
    {
      "line": 104,
      "name": "checked",
      "value": "{checked}"
    },
    {
      "line": 107,
      "name": "className",
      "value": "\"absolute left-2 flex h-3.5 w-3.5 items-center justify-center\""
    },
    {
      "line": 109,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 122,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 123,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none transition-colors focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      className,\n    )}"
    },
    {
      "line": 129,
      "name": "className",
      "value": "\"absolute left-2 flex h-3.5 w-3.5 items-center justify-center\""
    },
    {
      "line": 131,
      "name": "className",
      "value": "\"h-2 w-2 fill-current\""
    },
    {
      "line": 146,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 147,
      "name": "className",
      "value": "{cn(\"px-2 py-1.5 text-sm font-semibold\", inset && \"pl-8\", className)}"
    },
    {
      "line": 158,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 159,
      "name": "className",
      "value": "{cn(\"-mx-1 my-1 h-px bg-muted\", className)}"
    },
    {
      "line": 167,
      "name": "className",
      "value": "{cn(\"ml-auto text-xs tracking-widest opacity-60\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/form.tsx

Imports: react (* as React); @radix-ui/react-label (* as LabelPrimitive); @radix-ui/react-slot ({ Slot }); react-hook-form ({
  Controller,
  FormProvider,
  useFormContext,
  type ControllerProps,
  type FieldPath,
  type FieldValues,
}); @/lib/utils ({ cn }); @/components/ui/label ({ Label }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-label"
    },
    {
      "line": 3,
      "value": "@radix-ui/react-slot"
    },
    {
      "line": 11,
      "value": "react-hook-form"
    },
    {
      "line": 13,
      "value": "@/lib/utils"
    },
    {
      "line": 14,
      "value": "@/components/ui/label"
    },
    {
      "line": 46,
      "value": "useFormField should be used within <FormField>"
    },
    {
      "line": 50,
      "value": "useFormField should be used within <FormItem>"
    },
    {
      "line": 79,
      "value": "space-y-2"
    },
    {
      "line": 84,
      "value": "FormItem"
    },
    {
      "line": 95,
      "value": "text-destructive"
    },
    {
      "line": 101,
      "value": "FormLabel"
    },
    {
      "line": 119,
      "value": "FormControl"
    },
    {
      "line": 131,
      "value": "text-[0.8rem] text-muted-foreground"
    },
    {
      "line": 136,
      "value": "FormDescription"
    },
    {
      "line": 143,
      "value": ""
    },
    {
      "line": 153,
      "value": "text-[0.8rem] font-medium text-destructive"
    },
    {
      "line": 160,
      "value": "FormMessage"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 34,
      "name": "value",
      "value": "{{ name: props.name }}"
    },
    {
      "line": 78,
      "name": "value",
      "value": "{{ id }}"
    },
    {
      "line": 79,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 79,
      "name": "className",
      "value": "{cn(\"space-y-2\", className)}"
    },
    {
      "line": 94,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 95,
      "name": "className",
      "value": "{cn(error && \"text-destructive\", className)}"
    },
    {
      "line": 96,
      "name": "htmlFor",
      "value": "{formItemId}"
    },
    {
      "line": 111,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 112,
      "name": "id",
      "value": "{formItemId}"
    },
    {
      "line": 113,
      "name": "aria-describedby",
      "value": "{!error ? `${formDescriptionId}` : `${formDescriptionId} ${formMessageId}`}"
    },
    {
      "line": 114,
      "name": "aria-invalid",
      "value": "{!!error}"
    },
    {
      "line": 129,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 130,
      "name": "id",
      "value": "{formDescriptionId}"
    },
    {
      "line": 131,
      "name": "className",
      "value": "{cn(\"text-[0.8rem] text-muted-foreground\", className)}"
    },
    {
      "line": 151,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 152,
      "name": "id",
      "value": "{formMessageId}"
    },
    {
      "line": 153,
      "name": "className",
      "value": "{cn(\"text-[0.8rem] font-medium text-destructive\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/hover-card.tsx

Imports: react (* as React); @radix-ui/react-hover-card (* as HoverCardPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-hover-card"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 13,
      "value": "center"
    },
    {
      "line": 19,
      "value": "z-50 w-64 rounded-md border bg-popover p-4 text-popover-foreground shadow-md outline-none data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-hover-card-content-transform-origin)"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 15,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 16,
      "name": "align",
      "value": "{align}"
    },
    {
      "line": 17,
      "name": "sideOffset",
      "value": "{sideOffset}"
    },
    {
      "line": 18,
      "name": "className",
      "value": "{cn(\n      \"z-50 w-64 rounded-md border bg-popover p-4 text-popover-foreground shadow-md outline-none data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-hover-card-content-transform-origin)\",\n      className,\n    )}"
    }
  ],
  "events": []
}
```

### src/components/ui/input-otp.tsx

Imports: react (* as React); input-otp ({ OTPInput, OTPInputContext }); lucide-react ({ Minus }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "input-otp"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 14,
      "value": "flex items-center gap-2 has-[:disabled]:opacity-50"
    },
    {
      "line": 17,
      "value": "disabled:cursor-not-allowed"
    },
    {
      "line": 21,
      "value": "InputOTP"
    },
    {
      "line": 24,
      "value": "div"
    },
    {
      "line": 25,
      "value": "div"
    },
    {
      "line": 27,
      "value": "flex items-center"
    },
    {
      "line": 29,
      "value": "InputOTPGroup"
    },
    {
      "line": 32,
      "value": "div"
    },
    {
      "line": 33,
      "value": "div"
    },
    {
      "line": 42,
      "value": "relative flex h-9 w-9 items-center justify-center border-y border-r border-input text-sm shadow-sm transition-all first:rounded-l-md first:border-l last:rounded-r-md"
    },
    {
      "line": 43,
      "value": "z-10 ring-1 ring-ring"
    },
    {
      "line": 50,
      "value": "pointer-events-none absolute inset-0 flex items-center justify-center"
    },
    {
      "line": 51,
      "value": "h-4 w-px animate-caret-blink bg-foreground duration-1000"
    },
    {
      "line": 57,
      "value": "InputOTPSlot"
    },
    {
      "line": 60,
      "value": "div"
    },
    {
      "line": 61,
      "value": "div"
    },
    {
      "line": 63,
      "value": "separator"
    },
    {
      "line": 67,
      "value": "InputOTPSeparator"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 12,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 13,
      "name": "containerClassName",
      "value": "{cn(\n      \"flex items-center gap-2 has-[:disabled]:opacity-50\",\n      containerClassName,\n    )}"
    },
    {
      "line": 17,
      "name": "className",
      "value": "{cn(\"disabled:cursor-not-allowed\", className)}"
    },
    {
      "line": 27,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 27,
      "name": "className",
      "value": "{cn(\"flex items-center\", className)}"
    },
    {
      "line": 40,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 41,
      "name": "className",
      "value": "{cn(\n        \"relative flex h-9 w-9 items-center justify-center border-y border-r border-input text-sm shadow-sm transition-all first:rounded-l-md first:border-l last:rounded-r-md\",\n        isActive && \"z-10 ring-1 ring-ring\",\n        className,\n      )}"
    },
    {
      "line": 50,
      "name": "className",
      "value": "\"pointer-events-none absolute inset-0 flex items-center justify-center\""
    },
    {
      "line": 51,
      "name": "className",
      "value": "\"h-4 w-px animate-caret-blink bg-foreground duration-1000\""
    },
    {
      "line": 63,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 63,
      "name": "role",
      "value": "\"separator\""
    }
  ],
  "events": []
}
```

### src/components/ui/input.tsx

Imports: react (* as React); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 3,
      "value": "@/lib/utils"
    },
    {
      "line": 5,
      "value": "input"
    },
    {
      "line": 11,
      "value": "flex h-9 w-full rounded-md border border-input bg-transparent px-3 py-1 text-base shadow-sm transition-colors file:border-0 file:bg-transparent file:text-sm file:font-medium file:text-foreground placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50 md:text-sm"
    },
    {
      "line": 20,
      "value": "Input"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 9,
      "name": "type",
      "value": "{type}"
    },
    {
      "line": 10,
      "name": "className",
      "value": "{cn(\n          \"flex h-9 w-full rounded-md border border-input bg-transparent px-3 py-1 text-base shadow-sm transition-colors file:border-0 file:bg-transparent file:text-sm file:font-medium file:text-foreground placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50 md:text-sm\",\n          className,\n        )}"
    },
    {
      "line": 14,
      "name": "ref",
      "value": "{ref}"
    }
  ],
  "events": []
}
```

### src/components/ui/label.tsx

Imports: react (* as React); @radix-ui/react-label (* as LabelPrimitive); class-variance-authority ({ cva, type VariantProps }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-label"
    },
    {
      "line": 5,
      "value": "class-variance-authority"
    },
    {
      "line": 7,
      "value": "@/lib/utils"
    },
    {
      "line": 10,
      "value": "text-sm font-medium leading-none peer-disabled:cursor-not-allowed peer-disabled:opacity-70"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 17,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 17,
      "name": "className",
      "value": "{cn(labelVariants(), className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/menubar.tsx

Imports: react (* as React); @radix-ui/react-menubar (* as MenubarPrimitive); lucide-react ({ Check, ChevronRight, Circle }); @/lib/utils ({ cn }).

Exports: .

Declared functions:
- Line 7: MenubarMenu({ ...props }: React.ComponentProps<typeof MenubarPrimitive.Menu>) → inferred
- Line 11: MenubarGroup({ ...props }: React.ComponentProps<typeof MenubarPrimitive.Group>) → inferred
- Line 15: MenubarPortal({ ...props }: React.ComponentProps<typeof MenubarPrimitive.Portal>) → inferred
- Line 19: MenubarRadioGroup({ ...props }: React.ComponentProps<typeof MenubarPrimitive.RadioGroup>) → inferred
- Line 23: MenubarSub({ ...props }: React.ComponentProps<typeof MenubarPrimitive.Sub>) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-menubar"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 24,
      "value": "menubar-sub"
    },
    {
      "line": 34,
      "value": "flex h-9 items-center space-x-1 rounded-md border bg-background p-1 shadow-sm"
    },
    {
      "line": 49,
      "value": "flex cursor-default select-none items-center rounded-sm px-3 py-1 text-sm font-medium outline-none focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground"
    },
    {
      "line": 66,
      "value": "flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground"
    },
    {
      "line": 67,
      "value": "pl-8"
    },
    {
      "line": 73,
      "value": "ml-auto h-4 w-4"
    },
    {
      "line": 85,
      "value": "z-50 min-w-[8rem] overflow-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-lg data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-menubar-content-transform-origin)"
    },
    {
      "line": 96,
      "value": "start"
    },
    {
      "line": 104,
      "value": "z-50 min-w-[12rem] overflow-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-md data-[state=open]:animate-in data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-menubar-content-transform-origin)"
    },
    {
      "line": 122,
      "value": "relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 123,
      "value": "pl-8"
    },
    {
      "line": 138,
      "value": "relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 144,
      "value": "absolute left-2 flex h-3.5 w-3.5 items-center justify-center"
    },
    {
      "line": 146,
      "value": "h-4 w-4"
    },
    {
      "line": 161,
      "value": "relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 166,
      "value": "absolute left-2 flex h-3.5 w-3.5 items-center justify-center"
    },
    {
      "line": 168,
      "value": "h-4 w-4 fill-current"
    },
    {
      "line": 184,
      "value": "px-2 py-1.5 text-sm font-semibold"
    },
    {
      "line": 184,
      "value": "pl-8"
    },
    {
      "line": 196,
      "value": "-mx-1 my-1 h-px bg-muted"
    },
    {
      "line": 205,
      "value": "ml-auto text-xs tracking-widest text-muted-foreground"
    },
    {
      "line": 210,
      "value": "MenubarShortcut"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 24,
      "name": "data-slot",
      "value": "\"menubar-sub\""
    },
    {
      "line": 32,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 33,
      "name": "className",
      "value": "{cn(\n      \"flex h-9 items-center space-x-1 rounded-md border bg-background p-1 shadow-sm\",\n      className,\n    )}"
    },
    {
      "line": 47,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 48,
      "name": "className",
      "value": "{cn(\n      \"flex cursor-default select-none items-center rounded-sm px-3 py-1 text-sm font-medium outline-none focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground\",\n      className,\n    )}"
    },
    {
      "line": 64,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 65,
      "name": "className",
      "value": "{cn(\n      \"flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[state=open]:bg-accent data-[state=open]:text-accent-foreground\",\n      inset && \"pl-8\",\n      className,\n    )}"
    },
    {
      "line": 73,
      "name": "className",
      "value": "\"ml-auto h-4 w-4\""
    },
    {
      "line": 83,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 84,
      "name": "className",
      "value": "{cn(\n      \"z-50 min-w-[8rem] overflow-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-lg data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-menubar-content-transform-origin)\",\n      className,\n    )}"
    },
    {
      "line": 99,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 100,
      "name": "align",
      "value": "{align}"
    },
    {
      "line": 101,
      "name": "alignOffset",
      "value": "{alignOffset}"
    },
    {
      "line": 102,
      "name": "sideOffset",
      "value": "{sideOffset}"
    },
    {
      "line": 103,
      "name": "className",
      "value": "{cn(\n        \"z-50 min-w-[12rem] overflow-hidden rounded-md border bg-popover p-1 text-popover-foreground shadow-md data-[state=open]:animate-in data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-menubar-content-transform-origin)\",\n        className,\n      )}"
    },
    {
      "line": 120,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 121,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      inset && \"pl-8\",\n      className,\n    )}"
    },
    {
      "line": 136,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 137,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      className,\n    )}"
    },
    {
      "line": 141,
      "name": "checked",
      "value": "{checked}"
    },
    {
      "line": 144,
      "name": "className",
      "value": "\"absolute left-2 flex h-3.5 w-3.5 items-center justify-center\""
    },
    {
      "line": 146,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 159,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 160,
      "name": "className",
      "value": "{cn(\n      \"relative flex cursor-default select-none items-center rounded-sm py-1.5 pl-8 pr-2 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      className,\n    )}"
    },
    {
      "line": 166,
      "name": "className",
      "value": "\"absolute left-2 flex h-3.5 w-3.5 items-center justify-center\""
    },
    {
      "line": 168,
      "name": "className",
      "value": "\"h-4 w-4 fill-current\""
    },
    {
      "line": 183,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 184,
      "name": "className",
      "value": "{cn(\"px-2 py-1.5 text-sm font-semibold\", inset && \"pl-8\", className)}"
    },
    {
      "line": 195,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 196,
      "name": "className",
      "value": "{cn(\"-mx-1 my-1 h-px bg-muted\", className)}"
    },
    {
      "line": 205,
      "name": "className",
      "value": "{cn(\"ml-auto text-xs tracking-widest text-muted-foreground\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/navigation-menu.tsx

Imports: react (* as React); @radix-ui/react-navigation-menu (* as NavigationMenuPrimitive); class-variance-authority ({ cva }); lucide-react ({ ChevronDown }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-navigation-menu"
    },
    {
      "line": 3,
      "value": "class-variance-authority"
    },
    {
      "line": 4,
      "value": "lucide-react"
    },
    {
      "line": 6,
      "value": "@/lib/utils"
    },
    {
      "line": 14,
      "value": "relative z-10 flex max-w-max flex-1 items-center justify-center"
    },
    {
      "line": 29,
      "value": "group flex flex-1 list-none items-center justify-center space-x-1"
    },
    {
      "line": 38,
      "value": "group inline-flex h-9 w-max items-center justify-center rounded-md bg-background px-4 py-2 text-sm font-medium transition-colors hover:bg-accent hover:text-accent-foreground focus:bg-accent focus:text-accent-foreground focus:outline-none disabled:pointer-events-none disabled:opacity-50 data-[state=open]:text-accent-foreground data-[state=open]:bg-accent/50 data-[state=open]:hover:bg-accent data-[state=open]:focus:bg-accent"
    },
    {
      "line": 47,
      "value": "group"
    },
    {
      "line": 50,
      "value": " "
    },
    {
      "line": 52,
      "value": "relative top-[1px] ml-1 h-3 w-3 transition duration-300 group-data-[state=open]:rotate-180"
    },
    {
      "line": 53,
      "value": "true"
    },
    {
      "line": 66,
      "value": "left-0 top-0 w-full data-[motion^=from-]:animate-in data-[motion^=to-]:animate-out data-[motion^=from-]:fade-in data-[motion^=to-]:fade-out data-[motion=from-end]:slide-in-from-right-52 data-[motion=from-start]:slide-in-from-left-52 data-[motion=to-end]:slide-out-to-right-52 data-[motion=to-start]:slide-out-to-left-52 md:absolute md:w-auto "
    },
    {
      "line": 80,
      "value": "absolute left-0 top-full flex justify-center"
    },
    {
      "line": 83,
      "value": "origin-top-center relative mt-1.5 h-[var(--radix-navigation-menu-viewport-height)] w-full overflow-hidden rounded-md border bg-popover text-popover-foreground shadow data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-90 md:w-[var(--radix-navigation-menu-viewport-width)]"
    },
    {
      "line": 100,
      "value": "top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in"
    },
    {
      "line": 105,
      "value": "relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm bg-border shadow-md"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 13,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 14,
      "name": "className",
      "value": "{cn(\"relative z-10 flex max-w-max flex-1 items-center justify-center\", className)}"
    },
    {
      "line": 28,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 29,
      "name": "className",
      "value": "{cn(\"group flex flex-1 list-none items-center justify-center space-x-1\", className)}"
    },
    {
      "line": 46,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 47,
      "name": "className",
      "value": "{cn(navigationMenuTriggerStyle(), \"group\", className)}"
    },
    {
      "line": 52,
      "name": "className",
      "value": "\"relative top-[1px] ml-1 h-3 w-3 transition duration-300 group-data-[state=open]:rotate-180\""
    },
    {
      "line": 53,
      "name": "aria-hidden",
      "value": "\"true\""
    },
    {
      "line": 64,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 65,
      "name": "className",
      "value": "{cn(\n      \"left-0 top-0 w-full data-[motion^=from-]:animate-in data-[motion^=to-]:animate-out data-[motion^=from-]:fade-in data-[motion^=to-]:fade-out data-[motion=from-end]:slide-in-from-right-52 data-[motion=from-start]:slide-in-from-left-52 data-[motion=to-end]:slide-out-to-right-52 data-[motion=to-start]:slide-out-to-left-52 md:absolute md:w-auto \",\n      className,\n    )}"
    },
    {
      "line": 80,
      "name": "className",
      "value": "{cn(\"absolute left-0 top-full flex justify-center\")}"
    },
    {
      "line": 82,
      "name": "className",
      "value": "{cn(\n        \"origin-top-center relative mt-1.5 h-[var(--radix-navigation-menu-viewport-height)] w-full overflow-hidden rounded-md border bg-popover text-popover-foreground shadow data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-90 md:w-[var(--radix-navigation-menu-viewport-width)]\",\n        className,\n      )}"
    },
    {
      "line": 86,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 98,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 99,
      "name": "className",
      "value": "{cn(\n      \"top-full z-[1] flex h-1.5 items-end justify-center overflow-hidden data-[state=visible]:animate-in data-[state=hidden]:animate-out data-[state=hidden]:fade-out data-[state=visible]:fade-in\",\n      className,\n    )}"
    },
    {
      "line": 105,
      "name": "className",
      "value": "\"relative top-[60%] h-2 w-2 rotate-45 rounded-tl-sm bg-border shadow-md\""
    }
  ],
  "events": []
}
```

### src/components/ui/pagination.tsx

Imports: react (* as React); lucide-react ({ ChevronLeft, ChevronRight, MoreHorizontal }); @/lib/utils ({ cn }); @/components/ui/button ({ ButtonProps, buttonVariants }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 60,
      "text": "Previous"
    },
    {
      "line": 72,
      "text": "Next"
    },
    {
      "line": 85,
      "text": "More pages"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "lucide-react"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 5,
      "value": "@/components/ui/button"
    },
    {
      "line": 7,
      "value": "nav"
    },
    {
      "line": 9,
      "value": "navigation"
    },
    {
      "line": 10,
      "value": "pagination"
    },
    {
      "line": 11,
      "value": "mx-auto flex w-full justify-center"
    },
    {
      "line": 15,
      "value": "Pagination"
    },
    {
      "line": 17,
      "value": "ul"
    },
    {
      "line": 19,
      "value": "flex flex-row items-center gap-1"
    },
    {
      "line": 22,
      "value": "PaginationContent"
    },
    {
      "line": 24,
      "value": "li"
    },
    {
      "line": 25,
      "value": ""
    },
    {
      "line": 27,
      "value": "PaginationItem"
    },
    {
      "line": 31,
      "value": "size"
    },
    {
      "line": 32,
      "value": "a"
    },
    {
      "line": 34,
      "value": "icon"
    },
    {
      "line": 36,
      "value": "page"
    },
    {
      "line": 39,
      "value": "outline"
    },
    {
      "line": 39,
      "value": "ghost"
    },
    {
      "line": 47,
      "value": "PaginationLink"
    },
    {
      "line": 54,
      "value": "Go to previous page"
    },
    {
      "line": 55,
      "value": "default"
    },
    {
      "line": 56,
      "value": "gap-1 pl-2.5"
    },
    {
      "line": 59,
      "value": "h-4 w-4"
    },
    {
      "line": 63,
      "value": "PaginationPrevious"
    },
    {
      "line": 67,
      "value": "Go to next page"
    },
    {
      "line": 68,
      "value": "default"
    },
    {
      "line": 69,
      "value": "gap-1 pr-2.5"
    },
    {
      "line": 73,
      "value": "h-4 w-4"
    },
    {
      "line": 76,
      "value": "PaginationNext"
    },
    {
      "line": 78,
      "value": "span"
    },
    {
      "line": 81,
      "value": "flex h-9 w-9 items-center justify-center"
    },
    {
      "line": 84,
      "value": "h-4 w-4"
    },
    {
      "line": 85,
      "value": "sr-only"
    },
    {
      "line": 88,
      "value": "PaginationEllipsis"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 9,
      "name": "role",
      "value": "\"navigation\""
    },
    {
      "line": 10,
      "name": "aria-label",
      "value": "\"pagination\""
    },
    {
      "line": 11,
      "name": "className",
      "value": "{cn(\"mx-auto flex w-full justify-center\", className)}"
    },
    {
      "line": 19,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 19,
      "name": "className",
      "value": "{cn(\"flex flex-row items-center gap-1\", className)}"
    },
    {
      "line": 25,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 25,
      "name": "className",
      "value": "{cn(\"\", className)}"
    },
    {
      "line": 36,
      "name": "aria-current",
      "value": "{isActive ? \"page\" : undefined}"
    },
    {
      "line": 37,
      "name": "className",
      "value": "{cn(\n      buttonVariants({\n        variant: isActive ? \"outline\" : \"ghost\",\n        size,\n      }),\n      className,\n    )}"
    },
    {
      "line": 54,
      "name": "aria-label",
      "value": "\"Go to previous page\""
    },
    {
      "line": 55,
      "name": "size",
      "value": "\"default\""
    },
    {
      "line": 56,
      "name": "className",
      "value": "{cn(\"gap-1 pl-2.5\", className)}"
    },
    {
      "line": 59,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 67,
      "name": "aria-label",
      "value": "\"Go to next page\""
    },
    {
      "line": 68,
      "name": "size",
      "value": "\"default\""
    },
    {
      "line": 69,
      "name": "className",
      "value": "{cn(\"gap-1 pr-2.5\", className)}"
    },
    {
      "line": 73,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 80,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 81,
      "name": "className",
      "value": "{cn(\"flex h-9 w-9 items-center justify-center\", className)}"
    },
    {
      "line": 84,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 85,
      "name": "className",
      "value": "\"sr-only\""
    }
  ],
  "events": []
}
```

### src/components/ui/popover.tsx

Imports: react (* as React); @radix-ui/react-popover (* as PopoverPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-popover"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 15,
      "value": "center"
    },
    {
      "line": 22,
      "value": "z-50 w-72 rounded-md border bg-popover p-4 text-popover-foreground shadow-md outline-none data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-popover-content-transform-origin)"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 18,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 19,
      "name": "align",
      "value": "{align}"
    },
    {
      "line": 20,
      "name": "sideOffset",
      "value": "{sideOffset}"
    },
    {
      "line": 21,
      "name": "className",
      "value": "{cn(\n        \"z-50 w-72 rounded-md border bg-popover p-4 text-popover-foreground shadow-md outline-none data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-popover-content-transform-origin)\",\n        className,\n      )}"
    }
  ],
  "events": []
}
```

### src/components/ui/progress.tsx

Imports: react (* as React); @radix-ui/react-progress (* as ProgressPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-progress"
    },
    {
      "line": 6,
      "value": "@/lib/utils"
    },
    {
      "line": 14,
      "value": "relative h-2 w-full overflow-hidden rounded-full bg-primary/20"
    },
    {
      "line": 18,
      "value": "h-full w-full flex-1 bg-primary transition-all"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 13,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 14,
      "name": "className",
      "value": "{cn(\"relative h-2 w-full overflow-hidden rounded-full bg-primary/20\", className)}"
    },
    {
      "line": 18,
      "name": "className",
      "value": "\"h-full w-full flex-1 bg-primary transition-all\""
    },
    {
      "line": 19,
      "name": "style",
      "value": "{{ transform: `translateX(-${100 - (value || 0)}%)` }}"
    }
  ],
  "events": []
}
```

### src/components/ui/radio-group.tsx

Imports: react (* as React); @radix-ui/react-radio-group (* as RadioGroupPrimitive); lucide-react ({ Circle }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-radio-group"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 11,
      "value": "grid gap-2"
    },
    {
      "line": 23,
      "value": "aspect-square h-4 w-4 rounded-full border border-primary text-primary shadow focus:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50"
    },
    {
      "line": 28,
      "value": "flex items-center justify-center"
    },
    {
      "line": 29,
      "value": "h-3.5 w-3.5 fill-primary"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 11,
      "name": "className",
      "value": "{cn(\"grid gap-2\", className)}"
    },
    {
      "line": 11,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 21,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 22,
      "name": "className",
      "value": "{cn(\n        \"aspect-square h-4 w-4 rounded-full border border-primary text-primary shadow focus:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50\",\n        className,\n      )}"
    },
    {
      "line": 28,
      "name": "className",
      "value": "\"flex items-center justify-center\""
    },
    {
      "line": 29,
      "name": "className",
      "value": "\"h-3.5 w-3.5 fill-primary\""
    }
  ],
  "events": []
}
```

### src/components/ui/resizable.tsx

Imports: lucide-react ({ GripVertical }); react-resizable-panels ({ Group, Panel, Separator }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "lucide-react"
    },
    {
      "line": 2,
      "value": "react-resizable-panels"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 8,
      "value": "flex h-full w-full data-[panel-group-direction=vertical]:flex-col"
    },
    {
      "line": 30,
      "value": "z-10 flex h-4 w-3 items-center justify-center rounded-sm border bg-border"
    },
    {
      "line": 31,
      "value": "h-2.5 w-2.5"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 8,
      "name": "className",
      "value": "{cn(\"flex h-full w-full data-[panel-group-direction=vertical]:flex-col\", className)}"
    },
    {
      "line": 23,
      "name": "className",
      "value": "{cn(\n      \"relative flex w-px items-center justify-center bg-border after:absolute after:inset-y-0 after:left-1/2 after:w-1 after:-translate-x-1/2 focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring focus-visible:ring-offset-1 data-[panel-group-direction=vertical]:h-px data-[panel-group-direction=vertical]:w-full data-[panel-group-direction=vertical]:after:left-0 data-[panel-group-direction=vertical]:after:h-1 data-[panel-group-direction=vertical]:after:w-full data-[panel-group-direction=vertical]:after:-translate-y-1/2 data-[panel-group-direction=vertical]:after:translate-x-0 [&[data-panel-group-direction=vertical]>div]:rotate-90\",\n      className,\n    )}"
    },
    {
      "line": 30,
      "name": "className",
      "value": "\"z-10 flex h-4 w-3 items-center justify-center rounded-sm border bg-border\""
    },
    {
      "line": 31,
      "name": "className",
      "value": "\"h-2.5 w-2.5\""
    }
  ],
  "events": []
}
```

### src/components/ui/scroll-area.tsx

Imports: react (* as React); @radix-ui/react-scroll-area (* as ScrollAreaPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-scroll-area"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 12,
      "value": "relative overflow-hidden"
    },
    {
      "line": 15,
      "value": "h-full w-full rounded-[inherit]"
    },
    {
      "line": 27,
      "value": "vertical"
    },
    {
      "line": 32,
      "value": "flex touch-none select-none transition-colors"
    },
    {
      "line": 33,
      "value": "vertical"
    },
    {
      "line": 33,
      "value": "h-full w-2.5 border-l border-l-transparent p-[1px]"
    },
    {
      "line": 34,
      "value": "horizontal"
    },
    {
      "line": 34,
      "value": "h-2.5 flex-col border-t border-t-transparent p-[1px]"
    },
    {
      "line": 39,
      "value": "relative flex-1 rounded-full bg-border"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 11,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 12,
      "name": "className",
      "value": "{cn(\"relative overflow-hidden\", className)}"
    },
    {
      "line": 15,
      "name": "className",
      "value": "\"h-full w-full rounded-[inherit]\""
    },
    {
      "line": 29,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 30,
      "name": "orientation",
      "value": "{orientation}"
    },
    {
      "line": 31,
      "name": "className",
      "value": "{cn(\n      \"flex touch-none select-none transition-colors\",\n      orientation === \"vertical\" && \"h-full w-2.5 border-l border-l-transparent p-[1px]\",\n      orientation === \"horizontal\" && \"h-2.5 flex-col border-t border-t-transparent p-[1px]\",\n      className,\n    )}"
    },
    {
      "line": 39,
      "name": "className",
      "value": "\"relative flex-1 rounded-full bg-border\""
    }
  ],
  "events": []
}
```

### src/components/ui/select.tsx

Imports: react (* as React); @radix-ui/react-select (* as SelectPrimitive); lucide-react ({ Check, ChevronDown, ChevronUp }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-select"
    },
    {
      "line": 5,
      "value": "lucide-react"
    },
    {
      "line": 7,
      "value": "@/lib/utils"
    },
    {
      "line": 22,
      "value": "flex h-9 w-full items-center justify-between whitespace-nowrap rounded-md border border-input bg-transparent px-3 py-2 text-sm shadow-sm ring-offset-background data-[placeholder]:text-muted-foreground focus:outline-none focus:ring-1 focus:ring-ring disabled:cursor-not-allowed disabled:opacity-50 [&>span]:line-clamp-1"
    },
    {
      "line": 29,
      "value": "h-4 w-4 opacity-50"
    },
    {
      "line": 41,
      "value": "flex cursor-default items-center justify-center py-1"
    },
    {
      "line": 44,
      "value": "h-4 w-4"
    },
    {
      "line": 55,
      "value": "flex cursor-default items-center justify-center py-1"
    },
    {
      "line": 58,
      "value": "h-4 w-4"
    },
    {
      "line": 66,
      "value": "popper"
    },
    {
      "line": 71,
      "value": "relative z-50 max-h-(--radix-select-content-available-height) min-w-[8rem] overflow-y-auto overflow-x-hidden rounded-md border bg-popover text-popover-foreground shadow-md data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-select-content-transform-origin)"
    },
    {
      "line": 72,
      "value": "popper"
    },
    {
      "line": 73,
      "value": "data-[side=bottom]:translate-y-1 data-[side=left]:-translate-x-1 data-[side=right]:translate-x-1 data-[side=top]:-translate-y-1"
    },
    {
      "line": 82,
      "value": "p-1"
    },
    {
      "line": 83,
      "value": "popper"
    },
    {
      "line": 84,
      "value": "h-[var(--radix-select-trigger-height)] w-full min-w-[var(--radix-select-trigger-width)]"
    },
    {
      "line": 101,
      "value": "px-2 py-1.5 text-sm font-semibold"
    },
    {
      "line": 114,
      "value": "relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-2 pr-8 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50"
    },
    {
      "line": 119,
      "value": "absolute right-2 flex h-3.5 w-3.5 items-center justify-center"
    },
    {
      "line": 121,
      "value": "h-4 w-4"
    },
    {
      "line": 135,
      "value": "-mx-1 my-1 h-px bg-muted"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 20,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 21,
      "name": "className",
      "value": "{cn(\n      \"flex h-9 w-full items-center justify-between whitespace-nowrap rounded-md border border-input bg-transparent px-3 py-2 text-sm shadow-sm ring-offset-background data-[placeholder]:text-muted-foreground focus:outline-none focus:ring-1 focus:ring-ring disabled:cursor-not-allowed disabled:opacity-50 [&>span]:line-clamp-1\",\n      className,\n    )}"
    },
    {
      "line": 28,
      "name": "asChild",
      "value": ""
    },
    {
      "line": 29,
      "name": "className",
      "value": "\"h-4 w-4 opacity-50\""
    },
    {
      "line": 40,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 41,
      "name": "className",
      "value": "{cn(\"flex cursor-default items-center justify-center py-1\", className)}"
    },
    {
      "line": 44,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 54,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 55,
      "name": "className",
      "value": "{cn(\"flex cursor-default items-center justify-center py-1\", className)}"
    },
    {
      "line": 58,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 69,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 70,
      "name": "className",
      "value": "{cn(\n        \"relative z-50 max-h-(--radix-select-content-available-height) min-w-[8rem] overflow-y-auto overflow-x-hidden rounded-md border bg-popover text-popover-foreground shadow-md data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-select-content-transform-origin)\",\n        position === \"popper\" &&\n          \"data-[side=bottom]:translate-y-1 data-[side=left]:-translate-x-1 data-[side=right]:translate-x-1 data-[side=top]:-translate-y-1\",\n        className,\n      )}"
    },
    {
      "line": 76,
      "name": "position",
      "value": "{position}"
    },
    {
      "line": 81,
      "name": "className",
      "value": "{cn(\n          \"p-1\",\n          position === \"popper\" &&\n            \"h-[var(--radix-select-trigger-height)] w-full min-w-[var(--radix-select-trigger-width)]\",\n        )}"
    },
    {
      "line": 100,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 101,
      "name": "className",
      "value": "{cn(\"px-2 py-1.5 text-sm font-semibold\", className)}"
    },
    {
      "line": 112,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 113,
      "name": "className",
      "value": "{cn(\n      \"relative flex w-full cursor-default select-none items-center rounded-sm py-1.5 pl-2 pr-8 text-sm outline-none focus:bg-accent focus:text-accent-foreground data-[disabled]:pointer-events-none data-[disabled]:opacity-50\",\n      className,\n    )}"
    },
    {
      "line": 119,
      "name": "className",
      "value": "\"absolute right-2 flex h-3.5 w-3.5 items-center justify-center\""
    },
    {
      "line": 121,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 134,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 135,
      "name": "className",
      "value": "{cn(\"-mx-1 my-1 h-px bg-muted\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/separator.tsx

Imports: react (* as React); @radix-ui/react-separator (* as SeparatorPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-separator"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 9,
      "value": "horizontal"
    },
    {
      "line": 15,
      "value": "shrink-0 bg-border"
    },
    {
      "line": 16,
      "value": "horizontal"
    },
    {
      "line": 16,
      "value": "h-[1px] w-full"
    },
    {
      "line": 16,
      "value": "h-full w-[1px]"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 11,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 12,
      "name": "decorative",
      "value": "{decorative}"
    },
    {
      "line": 13,
      "name": "orientation",
      "value": "{orientation}"
    },
    {
      "line": 14,
      "name": "className",
      "value": "{cn(\n      \"shrink-0 bg-border\",\n      orientation === \"horizontal\" ? \"h-[1px] w-full\" : \"h-full w-[1px]\",\n      className,\n    )}"
    }
  ],
  "events": []
}
```

### src/components/ui/sheet.tsx

Imports: react (* as React); @radix-ui/react-dialog (* as SheetPrimitive); class-variance-authority ({ cva, type VariantProps }); lucide-react ({ X }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 66,
      "text": "Close"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-dialog"
    },
    {
      "line": 5,
      "value": "class-variance-authority"
    },
    {
      "line": 6,
      "value": "lucide-react"
    },
    {
      "line": 8,
      "value": "@/lib/utils"
    },
    {
      "line": 24,
      "value": "fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0"
    },
    {
      "line": 34,
      "value": "fixed z-50 gap-4 bg-background p-6 shadow-lg transition ease-in-out data-[state=closed]:duration-300 data-[state=open]:duration-500 data-[state=open]:animate-in data-[state=closed]:animate-out"
    },
    {
      "line": 38,
      "value": "inset-x-0 top-0 border-b data-[state=closed]:slide-out-to-top data-[state=open]:slide-in-from-top"
    },
    {
      "line": 40,
      "value": "inset-x-0 bottom-0 border-t data-[state=closed]:slide-out-to-bottom data-[state=open]:slide-in-from-bottom"
    },
    {
      "line": 41,
      "value": "inset-y-0 left-0 h-full w-3/4 border-r data-[state=closed]:slide-out-to-left data-[state=open]:slide-in-from-left sm:max-w-sm"
    },
    {
      "line": 43,
      "value": "inset-y-0 right-0 h-full w-3/4 border-l data-[state=closed]:slide-out-to-right data-[state=open]:slide-in-from-right sm:max-w-sm"
    },
    {
      "line": 47,
      "value": "right"
    },
    {
      "line": 60,
      "value": "right"
    },
    {
      "line": 64,
      "value": "absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none data-[state=open]:bg-secondary"
    },
    {
      "line": 65,
      "value": "h-4 w-4"
    },
    {
      "line": 66,
      "value": "sr-only"
    },
    {
      "line": 75,
      "value": "flex flex-col space-y-2 text-center sm:text-left"
    },
    {
      "line": 77,
      "value": "SheetHeader"
    },
    {
      "line": 81,
      "value": "flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2"
    },
    {
      "line": 85,
      "value": "SheetFooter"
    },
    {
      "line": 93,
      "value": "text-lg font-semibold text-foreground"
    },
    {
      "line": 105,
      "value": "text-sm text-muted-foreground"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 23,
      "name": "className",
      "value": "{cn(\n      \"fixed inset-0 z-50 bg-black/80  data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0\",\n      className,\n    )}"
    },
    {
      "line": 28,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 63,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 63,
      "name": "className",
      "value": "{cn(sheetVariants({ side }), className)}"
    },
    {
      "line": 64,
      "name": "className",
      "value": "\"absolute right-4 top-4 rounded-sm opacity-70 ring-offset-background transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2 disabled:pointer-events-none data-[state=open]:bg-secondary\""
    },
    {
      "line": 65,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 66,
      "name": "className",
      "value": "\"sr-only\""
    },
    {
      "line": 75,
      "name": "className",
      "value": "{cn(\"flex flex-col space-y-2 text-center sm:text-left\", className)}"
    },
    {
      "line": 81,
      "name": "className",
      "value": "{cn(\"flex flex-col-reverse sm:flex-row sm:justify-end sm:space-x-2\", className)}"
    },
    {
      "line": 92,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 93,
      "name": "className",
      "value": "{cn(\"text-lg font-semibold text-foreground\", className)}"
    },
    {
      "line": 104,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 105,
      "name": "className",
      "value": "{cn(\"text-sm text-muted-foreground\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/sidebar.tsx

Imports: react (* as React); @radix-ui/react-slot ({ Slot }); class-variance-authority ({ cva, type VariantProps }); lucide-react ({ PanelLeft }); @/hooks/use-mobile ({ useIsMobile }); @/lib/utils ({ cn }); @/components/ui/button ({ Button }); @/components/ui/input ({ Input }); @/components/ui/separator ({ Separator }); @/components/ui/sheet ({
  Sheet,
  SheetContent,
  SheetDescription,
  SheetHeader,
  SheetTitle,
}); @/components/ui/skeleton ({ Skeleton }); @/components/ui/tooltip ({ Tooltip, TooltipContent, TooltipProvider, TooltipTrigger }).

Exports: .

Declared functions:
- Line 40: useSidebar() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 204,
      "text": "Sidebar"
    },
    {
      "line": 205,
      "text": "Displays the mobile sidebar."
    },
    {
      "line": 280,
      "text": "Toggle Sidebar"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-slot"
    },
    {
      "line": 3,
      "value": "class-variance-authority"
    },
    {
      "line": 4,
      "value": "lucide-react"
    },
    {
      "line": 6,
      "value": "@/hooks/use-mobile"
    },
    {
      "line": 7,
      "value": "@/lib/utils"
    },
    {
      "line": 8,
      "value": "@/components/ui/button"
    },
    {
      "line": 9,
      "value": "@/components/ui/input"
    },
    {
      "line": 10,
      "value": "@/components/ui/separator"
    },
    {
      "line": 17,
      "value": "@/components/ui/sheet"
    },
    {
      "line": 18,
      "value": "@/components/ui/skeleton"
    },
    {
      "line": 19,
      "value": "@/components/ui/tooltip"
    },
    {
      "line": 21,
      "value": "sidebar_state"
    },
    {
      "line": 23,
      "value": "16rem"
    },
    {
      "line": 24,
      "value": "18rem"
    },
    {
      "line": 25,
      "value": "3rem"
    },
    {
      "line": 26,
      "value": "b"
    },
    {
      "line": 29,
      "value": "expanded"
    },
    {
      "line": 29,
      "value": "collapsed"
    },
    {
      "line": 43,
      "value": "useSidebar must be used within a SidebarProvider."
    },
    {
      "line": 51,
      "value": "div"
    },
    {
      "line": 78,
      "value": "function"
    },
    {
      "line": 105,
      "value": "keydown"
    },
    {
      "line": 106,
      "value": "keydown"
    },
    {
      "line": 111,
      "value": "expanded"
    },
    {
      "line": 111,
      "value": "collapsed"
    },
    {
      "line": 132,
      "value": "--sidebar-width"
    },
    {
      "line": 133,
      "value": "--sidebar-width-icon"
    },
    {
      "line": 138,
      "value": "group/sidebar-wrapper flex min-h-svh w-full has-[[data-variant=inset]]:bg-sidebar"
    },
    {
      "line": 151,
      "value": "SidebarProvider"
    },
    {
      "line": 155,
      "value": "div"
    },
    {
      "line": 156,
      "value": "left"
    },
    {
      "line": 156,
      "value": "right"
    },
    {
      "line": 157,
      "value": "sidebar"
    },
    {
      "line": 157,
      "value": "floating"
    },
    {
      "line": 157,
      "value": "inset"
    },
    {
      "line": 158,
      "value": "offcanvas"
    },
    {
      "line": 158,
      "value": "icon"
    },
    {
      "line": 158,
      "value": "none"
    },
    {
      "line": 163,
      "value": "left"
    },
    {
      "line": 164,
      "value": "sidebar"
    },
    {
      "line": 165,
      "value": "offcanvas"
    },
    {
      "line": 174,
      "value": "none"
    },
    {
      "line": 178,
      "value": "flex h-full w-(--sidebar-width) flex-col bg-sidebar text-sidebar-foreground"
    },
    {
      "line": 193,
      "value": "sidebar"
    },
    {
      "line": 194,
      "value": "true"
    },
    {
      "line": 195,
      "value": "w-(--sidebar-width) bg-sidebar p-0 text-sidebar-foreground [&>button]:hidden"
    },
    {
      "line": 198,
      "value": "--sidebar-width"
    },
    {
      "line": 203,
      "value": "sr-only"
    },
    {
      "line": 207,
      "value": "flex h-full w-full flex-col"
    },
    {
      "line": 216,
      "value": "group peer hidden text-sidebar-foreground md:block"
    },
    {
      "line": 218,
      "value": "collapsed"
    },
    {
      "line": 218,
      "value": ""
    },
    {
      "line": 225,
      "value": "relative w-(--sidebar-width) bg-transparent transition-[width] duration-200 ease-linear"
    },
    {
      "line": 226,
      "value": "group-data-[collapsible=offcanvas]:w-0"
    },
    {
      "line": 227,
      "value": "group-data-[side=right]:rotate-180"
    },
    {
      "line": 228,
      "value": "floating"
    },
    {
      "line": 228,
      "value": "inset"
    },
    {
      "line": 229,
      "value": "group-data-[collapsible=icon]:w-[calc(var(--sidebar-width-icon)_+_theme(spacing.4))]"
    },
    {
      "line": 230,
      "value": "group-data-[collapsible=icon]:w-(--sidebar-width-icon)"
    },
    {
      "line": 235,
      "value": "fixed inset-y-0 z-10 hidden h-svh w-(--sidebar-width) transition-[left,right,width] duration-200 ease-linear md:flex"
    },
    {
      "line": 236,
      "value": "left"
    },
    {
      "line": 237,
      "value": "left-0 group-data-[collapsible=offcanvas]:left-[calc(var(--sidebar-width)*-1)]"
    },
    {
      "line": 238,
      "value": "right-0 group-data-[collapsible=offcanvas]:right-[calc(var(--sidebar-width)*-1)]"
    },
    {
      "line": 240,
      "value": "floating"
    },
    {
      "line": 240,
      "value": "inset"
    },
    {
      "line": 241,
      "value": "p-2 group-data-[collapsible=icon]:w-[calc(var(--sidebar-width-icon)_+_theme(spacing.4)_+2px)]"
    },
    {
      "line": 242,
      "value": "group-data-[collapsible=icon]:w-(--sidebar-width-icon) group-data-[side=left]:border-r group-data-[side=right]:border-l"
    },
    {
      "line": 248,
      "value": "sidebar"
    },
    {
      "line": 249,
      "value": "flex h-full w-full flex-col bg-sidebar group-data-[variant=floating]:rounded-lg group-data-[variant=floating]:border group-data-[variant=floating]:border-sidebar-border group-data-[variant=floating]:shadow"
    },
    {
      "line": 258,
      "value": "Sidebar"
    },
    {
      "line": 269,
      "value": "trigger"
    },
    {
      "line": 270,
      "value": "ghost"
    },
    {
      "line": 271,
      "value": "icon"
    },
    {
      "line": 272,
      "value": "h-7 w-7"
    },
    {
      "line": 280,
      "value": "sr-only"
    },
    {
      "line": 284,
      "value": "SidebarTrigger"
    },
    {
      "line": 286,
      "value": "button"
    },
    {
      "line": 293,
      "value": "rail"
    },
    {
      "line": 294,
      "value": "Toggle Sidebar"
    },
    {
      "line": 297,
      "value": "Toggle Sidebar"
    },
    {
      "line": 299,
      "value": "absolute inset-y-0 z-20 hidden w-4 -translate-x-1/2 transition-all ease-linear after:absolute after:inset-y-0 after:left-1/2 after:w-[2px] hover:after:bg-sidebar-border group-data-[side=left]:-right-4 group-data-[side=right]:left-0 sm:flex"
    },
    {
      "line": 300,
      "value": "[[data-side=left]_&]:cursor-w-resize [[data-side=right]_&]:cursor-e-resize"
    },
    {
      "line": 301,
      "value": "[[data-side=left][data-state=collapsed]_&]:cursor-e-resize [[data-side=right][data-state=collapsed]_&]:cursor-w-resize"
    },
    {
      "line": 302,
      "value": "group-data-[collapsible=offcanvas]:translate-x-0 group-data-[collapsible=offcanvas]:after:left-full group-data-[collapsible=offcanvas]:hover:bg-sidebar"
    },
    {
      "line": 303,
      "value": "[[data-side=left][data-collapsible=offcanvas]_&]:-right-2"
    },
    {
      "line": 304,
      "value": "[[data-side=right][data-collapsible=offcanvas]_&]:-left-2"
    },
    {
      "line": 312,
      "value": "SidebarRail"
    },
    {
      "line": 314,
      "value": "main"
    },
    {
      "line": 320,
      "value": "relative flex w-full flex-1 flex-col bg-background"
    },
    {
      "line": 321,
      "value": "md:peer-data-[variant=inset]:m-2 md:peer-data-[state=collapsed]:peer-data-[variant=inset]:ml-2 md:peer-data-[variant=inset]:ml-0 md:peer-data-[variant=inset]:rounded-xl md:peer-data-[variant=inset]:shadow"
    },
    {
      "line": 329,
      "value": "SidebarInset"
    },
    {
      "line": 338,
      "value": "input"
    },
    {
      "line": 340,
      "value": "h-8 w-full bg-background shadow-none focus-visible:ring-2 focus-visible:ring-sidebar-ring"
    },
    {
      "line": 347,
      "value": "SidebarInput"
    },
    {
      "line": 349,
      "value": "div"
    },
    {
      "line": 354,
      "value": "header"
    },
    {
      "line": 355,
      "value": "flex flex-col gap-2 p-2"
    },
    {
      "line": 361,
      "value": "SidebarHeader"
    },
    {
      "line": 363,
      "value": "div"
    },
    {
      "line": 368,
      "value": "footer"
    },
    {
      "line": 369,
      "value": "flex flex-col gap-2 p-2"
    },
    {
      "line": 375,
      "value": "SidebarFooter"
    },
    {
      "line": 384,
      "value": "separator"
    },
    {
      "line": 385,
      "value": "mx-2 w-auto bg-sidebar-border"
    },
    {
      "line": 390,
      "value": "SidebarSeparator"
    },
    {
      "line": 392,
      "value": "div"
    },
    {
      "line": 397,
      "value": "content"
    },
    {
      "line": 399,
      "value": "flex min-h-0 flex-1 flex-col gap-2 overflow-auto group-data-[collapsible=icon]:overflow-hidden"
    },
    {
      "line": 407,
      "value": "SidebarContent"
    },
    {
      "line": 409,
      "value": "div"
    },
    {
      "line": 414,
      "value": "group"
    },
    {
      "line": 415,
      "value": "relative flex w-full min-w-0 flex-col p-2"
    },
    {
      "line": 421,
      "value": "SidebarGroup"
    },
    {
      "line": 425,
      "value": "div"
    },
    {
      "line": 427,
      "value": "div"
    },
    {
      "line": 432,
      "value": "group-label"
    },
    {
      "line": 434,
      "value": "flex h-8 shrink-0 items-center rounded-md px-2 text-xs font-medium text-sidebar-foreground/70 outline-none ring-sidebar-ring transition-[margin,opacity] duration-200 ease-linear focus-visible:ring-2 [&>svg]:size-4 [&>svg]:shrink-0"
    },
    {
      "line": 435,
      "value": "group-data-[collapsible=icon]:-mt-8 group-data-[collapsible=icon]:opacity-0"
    },
    {
      "line": 442,
      "value": "SidebarGroupLabel"
    },
    {
      "line": 446,
      "value": "button"
    },
    {
      "line": 448,
      "value": "button"
    },
    {
      "line": 453,
      "value": "group-action"
    },
    {
      "line": 455,
      "value": "absolute right-3 top-3.5 flex aspect-square w-5 items-center justify-center rounded-md p-0 text-sidebar-foreground outline-none ring-sidebar-ring transition-transform hover:bg-sidebar-accent hover:text-sidebar-accent-foreground focus-visible:ring-2 [&>svg]:size-4 [&>svg]:shrink-0"
    },
    {
      "line": 457,
      "value": "after:absolute after:-inset-2 after:md:hidden"
    },
    {
      "line": 458,
      "value": "group-data-[collapsible=icon]:hidden"
    },
    {
      "line": 465,
      "value": "SidebarGroupAction"
    },
    {
      "line": 467,
      "value": "div"
    },
    {
      "line": 471,
      "value": "group-content"
    },
    {
      "line": 472,
      "value": "w-full text-sm"
    },
    {
      "line": 477,
      "value": "SidebarGroupContent"
    },
    {
      "line": 479,
      "value": "ul"
    },
    {
      "line": 483,
      "value": "menu"
    },
    {
      "line": 484,
      "value": "flex w-full min-w-0 flex-col gap-1"
    },
    {
      "line": 489,
      "value": "SidebarMenu"
    },
    {
      "line": 491,
      "value": "li"
    },
    {
      "line": 495,
      "value": "menu-item"
    },
    {
      "line": 496,
      "value": "group/menu-item relative"
    },
    {
      "line": 501,
      "value": "SidebarMenuItem"
    },
    {
      "line": 508,
      "value": "hover:bg-sidebar-accent hover:text-sidebar-accent-foreground"
    },
    {
      "line": 510,
      "value": "bg-background shadow-[0_0_0_1px_var(--sidebar-border)] hover:bg-sidebar-accent hover:text-sidebar-accent-foreground hover:shadow-[0_0_0_1px_var(--sidebar-accent)]"
    },
    {
      "line": 513,
      "value": "h-8 text-sm"
    },
    {
      "line": 514,
      "value": "h-7 text-xs"
    },
    {
      "line": 515,
      "value": "h-12 text-sm group-data-[collapsible=icon]:!p-0"
    },
    {
      "line": 519,
      "value": "default"
    },
    {
      "line": 520,
      "value": "default"
    },
    {
      "line": 527,
      "value": "button"
    },
    {
      "line": 537,
      "value": "default"
    },
    {
      "line": 538,
      "value": "default"
    },
    {
      "line": 545,
      "value": "button"
    },
    {
      "line": 551,
      "value": "menu-button"
    },
    {
      "line": 563,
      "value": "string"
    },
    {
      "line": 573,
      "value": "right"
    },
    {
      "line": 574,
      "value": "center"
    },
    {
      "line": 575,
      "value": "collapsed"
    },
    {
      "line": 582,
      "value": "SidebarMenuButton"
    },
    {
      "line": 586,
      "value": "button"
    },
    {
      "line": 591,
      "value": "button"
    },
    {
      "line": 596,
      "value": "menu-action"
    },
    {
      "line": 598,
      "value": "absolute right-1 top-1.5 flex aspect-square w-5 items-center justify-center rounded-md p-0 text-sidebar-foreground outline-none ring-sidebar-ring transition-transform hover:bg-sidebar-accent hover:text-sidebar-accent-foreground focus-visible:ring-2 peer-hover/menu-button:text-sidebar-accent-foreground [&>svg]:size-4 [&>svg]:shrink-0"
    },
    {
      "line": 600,
      "value": "after:absolute after:-inset-2 after:md:hidden"
    },
    {
      "line": 601,
      "value": "peer-data-[size=sm]/menu-button:top-1"
    },
    {
      "line": 602,
      "value": "peer-data-[size=default]/menu-button:top-1.5"
    },
    {
      "line": 603,
      "value": "peer-data-[size=lg]/menu-button:top-2.5"
    },
    {
      "line": 604,
      "value": "group-data-[collapsible=icon]:hidden"
    },
    {
      "line": 606,
      "value": "group-focus-within/menu-item:opacity-100 group-hover/menu-item:opacity-100 data-[state=open]:opacity-100 peer-data-[active=true]/menu-button:text-sidebar-accent-foreground md:opacity-0"
    },
    {
      "line": 613,
      "value": "SidebarMenuAction"
    },
    {
      "line": 615,
      "value": "div"
    },
    {
      "line": 619,
      "value": "menu-badge"
    },
    {
      "line": 621,
      "value": "pointer-events-none absolute right-1 flex h-5 min-w-5 select-none items-center justify-center rounded-md px-1 text-xs font-medium tabular-nums text-sidebar-foreground"
    },
    {
      "line": 622,
      "value": "peer-hover/menu-button:text-sidebar-accent-foreground peer-data-[active=true]/menu-button:text-sidebar-accent-foreground"
    },
    {
      "line": 623,
      "value": "peer-data-[size=sm]/menu-button:top-1"
    },
    {
      "line": 624,
      "value": "peer-data-[size=default]/menu-button:top-1.5"
    },
    {
      "line": 625,
      "value": "peer-data-[size=lg]/menu-button:top-2.5"
    },
    {
      "line": 626,
      "value": "group-data-[collapsible=icon]:hidden"
    },
    {
      "line": 633,
      "value": "SidebarMenuBadge"
    },
    {
      "line": 637,
      "value": "div"
    },
    {
      "line": 649,
      "value": "menu-skeleton"
    },
    {
      "line": 650,
      "value": "flex h-8 items-center gap-2 rounded-md px-2"
    },
    {
      "line": 653,
      "value": "size-4 rounded-md"
    },
    {
      "line": 653,
      "value": "menu-skeleton-icon"
    },
    {
      "line": 655,
      "value": "h-4 max-w-(--skeleton-width) flex-1"
    },
    {
      "line": 656,
      "value": "menu-skeleton-text"
    },
    {
      "line": 659,
      "value": "--skeleton-width"
    },
    {
      "line": 666,
      "value": "SidebarMenuSkeleton"
    },
    {
      "line": 668,
      "value": "ul"
    },
    {
      "line": 672,
      "value": "menu-sub"
    },
    {
      "line": 674,
      "value": "mx-3.5 flex min-w-0 translate-x-px flex-col gap-1 border-l border-sidebar-border px-2.5 py-0.5"
    },
    {
      "line": 675,
      "value": "group-data-[collapsible=icon]:hidden"
    },
    {
      "line": 682,
      "value": "SidebarMenuSub"
    },
    {
      "line": 684,
      "value": "li"
    },
    {
      "line": 687,
      "value": "SidebarMenuSubItem"
    },
    {
      "line": 691,
      "value": "a"
    },
    {
      "line": 693,
      "value": "sm"
    },
    {
      "line": 693,
      "value": "md"
    },
    {
      "line": 696,
      "value": "md"
    },
    {
      "line": 697,
      "value": "a"
    },
    {
      "line": 702,
      "value": "menu-sub-button"
    },
    {
      "line": 706,
      "value": "flex h-7 min-w-0 -translate-x-px items-center gap-2 overflow-hidden rounded-md px-2 text-sidebar-foreground outline-none ring-sidebar-ring hover:bg-sidebar-accent hover:text-sidebar-accent-foreground focus-visible:ring-2 active:bg-sidebar-accent active:text-sidebar-accent-foreground disabled:pointer-events-none disabled:opacity-50 aria-disabled:pointer-events-none aria-disabled:opacity-50 [&>span:last-child]:truncate [&>svg]:size-4 [&>svg]:shrink-0 [&>svg]:text-sidebar-accent-foreground"
    },
    {
      "line": 707,
      "value": "data-[active=true]:bg-sidebar-accent data-[active=true]:text-sidebar-accent-foreground"
    },
    {
      "line": 708,
      "value": "sm"
    },
    {
      "line": 708,
      "value": "text-xs"
    },
    {
      "line": 709,
      "value": "md"
    },
    {
      "line": 709,
      "value": "text-sm"
    },
    {
      "line": 710,
      "value": "group-data-[collapsible=icon]:hidden"
    },
    {
      "line": 717,
      "value": "SidebarMenuSubButton"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 127,
      "name": "value",
      "value": "{contextValue}"
    },
    {
      "line": 128,
      "name": "delayDuration",
      "value": "{0}"
    },
    {
      "line": 130,
      "name": "style",
      "value": "{\n              {\n                \"--sidebar-width\": SIDEBAR_WIDTH,\n                \"--sidebar-width-icon\": SIDEBAR_WIDTH_ICON,\n                ...style,\n              } as React.CSSProperties\n            }"
    },
    {
      "line": 137,
      "name": "className",
      "value": "{cn(\n              \"group/sidebar-wrapper flex min-h-svh w-full has-[[data-variant=inset]]:bg-sidebar\",\n              className,\n            )}"
    },
    {
      "line": 141,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 177,
      "name": "className",
      "value": "{cn(\n            \"flex h-full w-(--sidebar-width) flex-col bg-sidebar text-sidebar-foreground\",\n            className,\n          )}"
    },
    {
      "line": 181,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 191,
      "name": "open",
      "value": "{openMobile}"
    },
    {
      "line": 193,
      "name": "data-sidebar",
      "value": "\"sidebar\""
    },
    {
      "line": 194,
      "name": "data-mobile",
      "value": "\"true\""
    },
    {
      "line": 195,
      "name": "className",
      "value": "\"w-(--sidebar-width) bg-sidebar p-0 text-sidebar-foreground [&>button]:hidden\""
    },
    {
      "line": 196,
      "name": "style",
      "value": "{\n              {\n                \"--sidebar-width\": SIDEBAR_WIDTH_MOBILE,\n              } as React.CSSProperties\n            }"
    },
    {
      "line": 201,
      "name": "side",
      "value": "{side}"
    },
    {
      "line": 203,
      "name": "className",
      "value": "\"sr-only\""
    },
    {
      "line": 207,
      "name": "className",
      "value": "\"flex h-full w-full flex-col\""
    },
    {
      "line": 215,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 216,
      "name": "className",
      "value": "\"group peer hidden text-sidebar-foreground md:block\""
    },
    {
      "line": 217,
      "name": "data-state",
      "value": "{state}"
    },
    {
      "line": 218,
      "name": "data-collapsible",
      "value": "{state === \"collapsed\" ? collapsible : \"\"}"
    },
    {
      "line": 219,
      "name": "data-variant",
      "value": "{variant}"
    },
    {
      "line": 220,
      "name": "data-side",
      "value": "{side}"
    },
    {
      "line": 224,
      "name": "className",
      "value": "{cn(\n            \"relative w-(--sidebar-width) bg-transparent transition-[width] duration-200 ease-linear\",\n            \"group-data-[collapsible=offcanvas]:w-0\",\n            \"group-data-[side=right]:rotate-180\",\n            variant === \"floating\" || variant === \"inset\"\n              ? \"group-data-[collapsible=icon]:w-[calc(var(--sidebar-width-icon)_+_theme(spacing.4))]\"\n              : \"group-data-[collapsible=icon]:w-(--sidebar-width-icon)\",\n          )}"
    },
    {
      "line": 234,
      "name": "className",
      "value": "{cn(\n            \"fixed inset-y-0 z-10 hidden h-svh w-(--sidebar-width) transition-[left,right,width] duration-200 ease-linear md:flex\",\n            side === \"left\"\n              ? \"left-0 group-data-[collapsible=offcanvas]:left-[calc(var(--sidebar-width)*-1)]\"\n              : \"right-0 group-data-[collapsible=offcanvas]:right-[calc(var(--sidebar-width)*-1)]\",\n            // Adjust the padding for floating and inset variants.\n            variant === \"floating\" || variant === \"inset\"\n              ? \"p-2 group-data-[collapsible=icon]:w-[calc(var(--sidebar-width-icon)_+_theme(spacing.4)_+2px)]\"\n              : \"group-data-[collapsible=icon]:w-(--sidebar-width-icon) group-data-[side=left]:border-r group-data-[side=right]:border-l\",\n            className,\n          )}"
    },
    {
      "line": 248,
      "name": "data-sidebar",
      "value": "\"sidebar\""
    },
    {
      "line": 249,
      "name": "className",
      "value": "\"flex h-full w-full flex-col bg-sidebar group-data-[variant=floating]:rounded-lg group-data-[variant=floating]:border group-data-[variant=floating]:border-sidebar-border group-data-[variant=floating]:shadow\""
    },
    {
      "line": 268,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 269,
      "name": "data-sidebar",
      "value": "\"trigger\""
    },
    {
      "line": 270,
      "name": "variant",
      "value": "\"ghost\""
    },
    {
      "line": 271,
      "name": "size",
      "value": "\"icon\""
    },
    {
      "line": 272,
      "name": "className",
      "value": "{cn(\"h-7 w-7\", className)}"
    },
    {
      "line": 280,
      "name": "className",
      "value": "\"sr-only\""
    },
    {
      "line": 292,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 293,
      "name": "data-sidebar",
      "value": "\"rail\""
    },
    {
      "line": 294,
      "name": "aria-label",
      "value": "\"Toggle Sidebar\""
    },
    {
      "line": 295,
      "name": "tabIndex",
      "value": "{-1}"
    },
    {
      "line": 297,
      "name": "title",
      "value": "\"Toggle Sidebar\""
    },
    {
      "line": 298,
      "name": "className",
      "value": "{cn(\n          \"absolute inset-y-0 z-20 hidden w-4 -translate-x-1/2 transition-all ease-linear after:absolute after:inset-y-0 after:left-1/2 after:w-[2px] hover:after:bg-sidebar-border group-data-[side=left]:-right-4 group-data-[side=right]:left-0 sm:flex\",\n          \"[[data-side=left]_&]:cursor-w-resize [[data-side=right]_&]:cursor-e-resize\",\n          \"[[data-side=left][data-state=collapsed]_&]:cursor-e-resize [[data-side=right][data-state=collapsed]_&]:cursor-w-resize\",\n          \"group-data-[collapsible=offcanvas]:translate-x-0 group-data-[collapsible=offcanvas]:after:left-full group-data-[collapsible=offcanvas]:hover:bg-sidebar\",\n          \"[[data-side=left][data-collapsible=offcanvas]_&]:-right-2\",\n          \"[[data-side=right][data-collapsible=offcanvas]_&]:-left-2\",\n          className,\n        )}"
    },
    {
      "line": 318,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 319,
      "name": "className",
      "value": "{cn(\n          \"relative flex w-full flex-1 flex-col bg-background\",\n          \"md:peer-data-[variant=inset]:m-2 md:peer-data-[state=collapsed]:peer-data-[variant=inset]:ml-2 md:peer-data-[variant=inset]:ml-0 md:peer-data-[variant=inset]:rounded-xl md:peer-data-[variant=inset]:shadow\",\n          className,\n        )}"
    },
    {
      "line": 337,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 338,
      "name": "data-sidebar",
      "value": "\"input\""
    },
    {
      "line": 339,
      "name": "className",
      "value": "{cn(\n        \"h-8 w-full bg-background shadow-none focus-visible:ring-2 focus-visible:ring-sidebar-ring\",\n        className,\n      )}"
    },
    {
      "line": 353,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 354,
      "name": "data-sidebar",
      "value": "\"header\""
    },
    {
      "line": 355,
      "name": "className",
      "value": "{cn(\"flex flex-col gap-2 p-2\", className)}"
    },
    {
      "line": 367,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 368,
      "name": "data-sidebar",
      "value": "\"footer\""
    },
    {
      "line": 369,
      "name": "className",
      "value": "{cn(\"flex flex-col gap-2 p-2\", className)}"
    },
    {
      "line": 383,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 384,
      "name": "data-sidebar",
      "value": "\"separator\""
    },
    {
      "line": 385,
      "name": "className",
      "value": "{cn(\"mx-2 w-auto bg-sidebar-border\", className)}"
    },
    {
      "line": 396,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 397,
      "name": "data-sidebar",
      "value": "\"content\""
    },
    {
      "line": 398,
      "name": "className",
      "value": "{cn(\n          \"flex min-h-0 flex-1 flex-col gap-2 overflow-auto group-data-[collapsible=icon]:overflow-hidden\",\n          className,\n        )}"
    },
    {
      "line": 413,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 414,
      "name": "data-sidebar",
      "value": "\"group\""
    },
    {
      "line": 415,
      "name": "className",
      "value": "{cn(\"relative flex w-full min-w-0 flex-col p-2\", className)}"
    },
    {
      "line": 431,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 432,
      "name": "data-sidebar",
      "value": "\"group-label\""
    },
    {
      "line": 433,
      "name": "className",
      "value": "{cn(\n        \"flex h-8 shrink-0 items-center rounded-md px-2 text-xs font-medium text-sidebar-foreground/70 outline-none ring-sidebar-ring transition-[margin,opacity] duration-200 ease-linear focus-visible:ring-2 [&>svg]:size-4 [&>svg]:shrink-0\",\n        \"group-data-[collapsible=icon]:-mt-8 group-data-[collapsible=icon]:opacity-0\",\n        className,\n      )}"
    },
    {
      "line": 452,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 453,
      "name": "data-sidebar",
      "value": "\"group-action\""
    },
    {
      "line": 454,
      "name": "className",
      "value": "{cn(\n        \"absolute right-3 top-3.5 flex aspect-square w-5 items-center justify-center rounded-md p-0 text-sidebar-foreground outline-none ring-sidebar-ring transition-transform hover:bg-sidebar-accent hover:text-sidebar-accent-foreground focus-visible:ring-2 [&>svg]:size-4 [&>svg]:shrink-0\",\n        // Increases the hit area of the button on mobile.\n        \"after:absolute after:-inset-2 after:md:hidden\",\n        \"group-data-[collapsible=icon]:hidden\",\n        className,\n      )}"
    },
    {
      "line": 470,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 471,
      "name": "data-sidebar",
      "value": "\"group-content\""
    },
    {
      "line": 472,
      "name": "className",
      "value": "{cn(\"w-full text-sm\", className)}"
    },
    {
      "line": 482,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 483,
      "name": "data-sidebar",
      "value": "\"menu\""
    },
    {
      "line": 484,
      "name": "className",
      "value": "{cn(\"flex w-full min-w-0 flex-col gap-1\", className)}"
    },
    {
      "line": 494,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 495,
      "name": "data-sidebar",
      "value": "\"menu-item\""
    },
    {
      "line": 496,
      "name": "className",
      "value": "{cn(\"group/menu-item relative\", className)}"
    },
    {
      "line": 550,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 551,
      "name": "data-sidebar",
      "value": "\"menu-button\""
    },
    {
      "line": 552,
      "name": "data-size",
      "value": "{size}"
    },
    {
      "line": 553,
      "name": "data-active",
      "value": "{isActive}"
    },
    {
      "line": 554,
      "name": "className",
      "value": "{cn(sidebarMenuButtonVariants({ variant, size }), className)}"
    },
    {
      "line": 571,
      "name": "asChild",
      "value": ""
    },
    {
      "line": 573,
      "name": "side",
      "value": "\"right\""
    },
    {
      "line": 574,
      "name": "align",
      "value": "\"center\""
    },
    {
      "line": 575,
      "name": "hidden",
      "value": "{state !== \"collapsed\" || isMobile}"
    },
    {
      "line": 595,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 596,
      "name": "data-sidebar",
      "value": "\"menu-action\""
    },
    {
      "line": 597,
      "name": "className",
      "value": "{cn(\n        \"absolute right-1 top-1.5 flex aspect-square w-5 items-center justify-center rounded-md p-0 text-sidebar-foreground outline-none ring-sidebar-ring transition-transform hover:bg-sidebar-accent hover:text-sidebar-accent-foreground focus-visible:ring-2 peer-hover/menu-button:text-sidebar-accent-foreground [&>svg]:size-4 [&>svg]:shrink-0\",\n        // Increases the hit area of the button on mobile.\n        \"after:absolute after:-inset-2 after:md:hidden\",\n        \"peer-data-[size=sm]/menu-button:top-1\",\n        \"peer-data-[size=default]/menu-button:top-1.5\",\n        \"peer-data-[size=lg]/menu-button:top-2.5\",\n        \"group-data-[collapsible=icon]:hidden\",\n        showOnHover &&\n          \"group-focus-within/menu-item:opacity-100 group-hover/menu-item:opacity-100 data-[state=open]:opacity-100 peer-data-[active=true]/menu-button:text-sidebar-accent-foreground md:opacity-0\",\n        className,\n      )}"
    },
    {
      "line": 618,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 619,
      "name": "data-sidebar",
      "value": "\"menu-badge\""
    },
    {
      "line": 620,
      "name": "className",
      "value": "{cn(\n        \"pointer-events-none absolute right-1 flex h-5 min-w-5 select-none items-center justify-center rounded-md px-1 text-xs font-medium tabular-nums text-sidebar-foreground\",\n        \"peer-hover/menu-button:text-sidebar-accent-foreground peer-data-[active=true]/menu-button:text-sidebar-accent-foreground\",\n        \"peer-data-[size=sm]/menu-button:top-1\",\n        \"peer-data-[size=default]/menu-button:top-1.5\",\n        \"peer-data-[size=lg]/menu-button:top-2.5\",\n        \"group-data-[collapsible=icon]:hidden\",\n        className,\n      )}"
    },
    {
      "line": 648,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 649,
      "name": "data-sidebar",
      "value": "\"menu-skeleton\""
    },
    {
      "line": 650,
      "name": "className",
      "value": "{cn(\"flex h-8 items-center gap-2 rounded-md px-2\", className)}"
    },
    {
      "line": 653,
      "name": "className",
      "value": "\"size-4 rounded-md\""
    },
    {
      "line": 653,
      "name": "data-sidebar",
      "value": "\"menu-skeleton-icon\""
    },
    {
      "line": 655,
      "name": "className",
      "value": "\"h-4 max-w-(--skeleton-width) flex-1\""
    },
    {
      "line": 656,
      "name": "data-sidebar",
      "value": "\"menu-skeleton-text\""
    },
    {
      "line": 657,
      "name": "style",
      "value": "{\n          {\n            \"--skeleton-width\": width,\n          } as React.CSSProperties\n        }"
    },
    {
      "line": 671,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 672,
      "name": "data-sidebar",
      "value": "\"menu-sub\""
    },
    {
      "line": 673,
      "name": "className",
      "value": "{cn(\n        \"mx-3.5 flex min-w-0 translate-x-px flex-col gap-1 border-l border-sidebar-border px-2.5 py-0.5\",\n        \"group-data-[collapsible=icon]:hidden\",\n        className,\n      )}"
    },
    {
      "line": 685,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 701,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 702,
      "name": "data-sidebar",
      "value": "\"menu-sub-button\""
    },
    {
      "line": 703,
      "name": "data-size",
      "value": "{size}"
    },
    {
      "line": 704,
      "name": "data-active",
      "value": "{isActive}"
    },
    {
      "line": 705,
      "name": "className",
      "value": "{cn(\n        \"flex h-7 min-w-0 -translate-x-px items-center gap-2 overflow-hidden rounded-md px-2 text-sidebar-foreground outline-none ring-sidebar-ring hover:bg-sidebar-accent hover:text-sidebar-accent-foreground focus-visible:ring-2 active:bg-sidebar-accent active:text-sidebar-accent-foreground disabled:pointer-events-none disabled:opacity-50 aria-disabled:pointer-events-none aria-disabled:opacity-50 [&>span:last-child]:truncate [&>svg]:size-4 [&>svg]:shrink-0 [&>svg]:text-sidebar-accent-foreground\",\n        \"data-[active=true]:bg-sidebar-accent data-[active=true]:text-sidebar-accent-foreground\",\n        size === \"sm\" && \"text-xs\",\n        size === \"md\" && \"text-sm\",\n        \"group-data-[collapsible=icon]:hidden\",\n        className,\n      )}"
    }
  ],
  "events": [
    {
      "line": 191,
      "name": "onOpenChange",
      "value": "{setOpenMobile}"
    },
    {
      "line": 273,
      "name": "onClick",
      "value": "{(event) => {\n        onClick?.(event);\n        toggleSidebar();\n      }}"
    },
    {
      "line": 296,
      "name": "onClick",
      "value": "{toggleSidebar}"
    }
  ]
}
```

### src/components/ui/skeleton.tsx

Imports: @/lib/utils ({ cn }).

Exports: .

Declared functions:
- Line 3: Skeleton({ className, ...props }: React.HTMLAttributes<HTMLDivElement>) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@/lib/utils"
    },
    {
      "line": 4,
      "value": "animate-pulse rounded-md bg-primary/10"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 4,
      "name": "className",
      "value": "{cn(\"animate-pulse rounded-md bg-primary/10\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/slider.tsx

Imports: react (* as React); @radix-ui/react-slider (* as SliderPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-slider"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 12,
      "value": "relative flex w-full touch-none select-none items-center"
    },
    {
      "line": 15,
      "value": "relative h-1.5 w-full grow overflow-hidden rounded-full bg-primary/20"
    },
    {
      "line": 16,
      "value": "absolute h-full bg-primary"
    },
    {
      "line": 18,
      "value": "block h-4 w-4 rounded-full border border-primary/50 bg-background shadow transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 11,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 12,
      "name": "className",
      "value": "{cn(\"relative flex w-full touch-none select-none items-center\", className)}"
    },
    {
      "line": 15,
      "name": "className",
      "value": "\"relative h-1.5 w-full grow overflow-hidden rounded-full bg-primary/20\""
    },
    {
      "line": 16,
      "name": "className",
      "value": "\"absolute h-full bg-primary\""
    },
    {
      "line": 18,
      "name": "className",
      "value": "\"block h-4 w-4 rounded-full border border-primary/50 bg-background shadow transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50\""
    }
  ],
  "events": []
}
```

### src/components/ui/sonner.tsx

Imports: sonner ({ Toaster as Sonner }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "sonner"
    },
    {
      "line": 8,
      "value": "toaster group"
    },
    {
      "line": 12,
      "value": "group toast group-[.toaster]:bg-background group-[.toaster]:text-foreground group-[.toaster]:border-border group-[.toaster]:shadow-lg"
    },
    {
      "line": 13,
      "value": "group-[.toast]:text-muted-foreground"
    },
    {
      "line": 14,
      "value": "group-[.toast]:bg-primary group-[.toast]:text-primary-foreground"
    },
    {
      "line": 15,
      "value": "group-[.toast]:bg-muted group-[.toast]:text-muted-foreground"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 8,
      "name": "className",
      "value": "\"toaster group\""
    },
    {
      "line": 9,
      "name": "toastOptions",
      "value": "{{\n        classNames: {\n          toast:\n            \"group toast group-[.toaster]:bg-background group-[.toaster]:text-foreground group-[.toaster]:border-border group-[.toaster]:shadow-lg\",\n          description: \"group-[.toast]:text-muted-foreground\",\n          actionButton: \"group-[.toast]:bg-primary group-[.toast]:text-primary-foreground\",\n          cancelButton: \"group-[.toast]:bg-muted group-[.toast]:text-muted-foreground\",\n        },\n      }}"
    }
  ],
  "events": []
}
```

### src/components/ui/switch.tsx

Imports: react (* as React); @radix-ui/react-switch (* as SwitchPrimitives); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-switch"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 12,
      "value": "peer inline-flex h-5 w-9 shrink-0 cursor-pointer items-center rounded-full border-2 border-transparent shadow-sm transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-background disabled:cursor-not-allowed disabled:opacity-50 data-[state=checked]:bg-primary data-[state=unchecked]:bg-input"
    },
    {
      "line": 20,
      "value": "pointer-events-none block h-4 w-4 rounded-full bg-background shadow-lg ring-0 transition-transform data-[state=checked]:translate-x-4 data-[state=unchecked]:translate-x-0"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 11,
      "name": "className",
      "value": "{cn(\n      \"peer inline-flex h-5 w-9 shrink-0 cursor-pointer items-center rounded-full border-2 border-transparent shadow-sm transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-background disabled:cursor-not-allowed disabled:opacity-50 data-[state=checked]:bg-primary data-[state=unchecked]:bg-input\",\n      className,\n    )}"
    },
    {
      "line": 16,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 19,
      "name": "className",
      "value": "{cn(\n        \"pointer-events-none block h-4 w-4 rounded-full bg-background shadow-lg ring-0 transition-transform data-[state=checked]:translate-x-4 data-[state=unchecked]:translate-x-0\",\n      )}"
    }
  ],
  "events": []
}
```

### src/components/ui/table.tsx

Imports: react (* as React); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 3,
      "value": "@/lib/utils"
    },
    {
      "line": 7,
      "value": "relative w-full overflow-auto"
    },
    {
      "line": 8,
      "value": "w-full caption-bottom text-sm"
    },
    {
      "line": 12,
      "value": "Table"
    },
    {
      "line": 18,
      "value": "[&_tr]:border-b"
    },
    {
      "line": 20,
      "value": "TableHeader"
    },
    {
      "line": 26,
      "value": "[&_tr:last-child]:border-0"
    },
    {
      "line": 28,
      "value": "TableBody"
    },
    {
      "line": 36,
      "value": "border-t bg-muted/50 font-medium [&>tr]:last:border-b-0"
    },
    {
      "line": 40,
      "value": "TableFooter"
    },
    {
      "line": 47,
      "value": "border-b transition-colors hover:bg-muted/50 data-[state=selected]:bg-muted"
    },
    {
      "line": 54,
      "value": "TableRow"
    },
    {
      "line": 63,
      "value": "h-10 px-2 text-left align-middle font-medium text-muted-foreground [&:has([role=checkbox])]:pr-0 [&>[role=checkbox]]:translate-y-[2px]"
    },
    {
      "line": 69,
      "value": "TableHead"
    },
    {
      "line": 78,
      "value": "p-2 align-middle [&:has([role=checkbox])]:pr-0 [&>[role=checkbox]]:translate-y-[2px]"
    },
    {
      "line": 84,
      "value": "TableCell"
    },
    {
      "line": 90,
      "value": "mt-4 text-sm text-muted-foreground"
    },
    {
      "line": 92,
      "value": "TableCaption"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 7,
      "name": "className",
      "value": "\"relative w-full overflow-auto\""
    },
    {
      "line": 8,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 8,
      "name": "className",
      "value": "{cn(\"w-full caption-bottom text-sm\", className)}"
    },
    {
      "line": 18,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 18,
      "name": "className",
      "value": "{cn(\"[&_tr]:border-b\", className)}"
    },
    {
      "line": 26,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 26,
      "name": "className",
      "value": "{cn(\"[&_tr:last-child]:border-0\", className)}"
    },
    {
      "line": 35,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 36,
      "name": "className",
      "value": "{cn(\"border-t bg-muted/50 font-medium [&>tr]:last:border-b-0\", className)}"
    },
    {
      "line": 45,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 46,
      "name": "className",
      "value": "{cn(\n        \"border-b transition-colors hover:bg-muted/50 data-[state=selected]:bg-muted\",\n        className,\n      )}"
    },
    {
      "line": 61,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 62,
      "name": "className",
      "value": "{cn(\n      \"h-10 px-2 text-left align-middle font-medium text-muted-foreground [&:has([role=checkbox])]:pr-0 [&>[role=checkbox]]:translate-y-[2px]\",\n      className,\n    )}"
    },
    {
      "line": 76,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 77,
      "name": "className",
      "value": "{cn(\n      \"p-2 align-middle [&:has([role=checkbox])]:pr-0 [&>[role=checkbox]]:translate-y-[2px]\",\n      className,\n    )}"
    },
    {
      "line": 90,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 90,
      "name": "className",
      "value": "{cn(\"mt-4 text-sm text-muted-foreground\", className)}"
    }
  ],
  "events": []
}
```

### src/components/ui/tabs.tsx

Imports: react (* as React); @radix-ui/react-tabs (* as TabsPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-tabs"
    },
    {
      "line": 4,
      "value": "@/lib/utils"
    },
    {
      "line": 15,
      "value": "inline-flex h-9 items-center justify-center rounded-lg bg-muted p-1 text-muted-foreground"
    },
    {
      "line": 30,
      "value": "inline-flex items-center justify-center whitespace-nowrap rounded-md px-3 py-1 text-sm font-medium ring-offset-background transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=active]:bg-background data-[state=active]:text-foreground data-[state=active]:shadow"
    },
    {
      "line": 45,
      "value": "mt-2 ring-offset-background focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 13,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 14,
      "name": "className",
      "value": "{cn(\n      \"inline-flex h-9 items-center justify-center rounded-lg bg-muted p-1 text-muted-foreground\",\n      className,\n    )}"
    },
    {
      "line": 28,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 29,
      "name": "className",
      "value": "{cn(\n      \"inline-flex items-center justify-center whitespace-nowrap rounded-md px-3 py-1 text-sm font-medium ring-offset-background transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50 data-[state=active]:bg-background data-[state=active]:text-foreground data-[state=active]:shadow\",\n      className,\n    )}"
    },
    {
      "line": 43,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 44,
      "name": "className",
      "value": "{cn(\n      \"mt-2 ring-offset-background focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2\",\n      className,\n    )}"
    }
  ],
  "events": []
}
```

### src/components/ui/textarea.tsx

Imports: react (* as React); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 3,
      "value": "@/lib/utils"
    },
    {
      "line": 5,
      "value": "textarea"
    },
    {
      "line": 10,
      "value": "flex min-h-[60px] w-full rounded-md border border-input bg-transparent px-3 py-2 text-base shadow-sm placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50 md:text-sm"
    },
    {
      "line": 19,
      "value": "Textarea"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 9,
      "name": "className",
      "value": "{cn(\n          \"flex min-h-[60px] w-full rounded-md border border-input bg-transparent px-3 py-2 text-base shadow-sm placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:cursor-not-allowed disabled:opacity-50 md:text-sm\",\n          className,\n        )}"
    },
    {
      "line": 13,
      "name": "ref",
      "value": "{ref}"
    }
  ],
  "events": []
}
```

### src/components/ui/toggle-group.tsx

Imports: react (* as React); @radix-ui/react-toggle-group (* as ToggleGroupPrimitive); class-variance-authority ({ type VariantProps }); @/lib/utils ({ cn }); @/components/ui/toggle ({ toggleVariants }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-toggle-group"
    },
    {
      "line": 5,
      "value": "class-variance-authority"
    },
    {
      "line": 7,
      "value": "@/lib/utils"
    },
    {
      "line": 8,
      "value": "@/components/ui/toggle"
    },
    {
      "line": 11,
      "value": "default"
    },
    {
      "line": 12,
      "value": "default"
    },
    {
      "line": 22,
      "value": "flex items-center justify-center gap-1"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 21,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 22,
      "name": "className",
      "value": "{cn(\"flex items-center justify-center gap-1\", className)}"
    },
    {
      "line": 25,
      "name": "value",
      "value": "{{ variant, size }}"
    },
    {
      "line": 40,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 41,
      "name": "className",
      "value": "{cn(\n        toggleVariants({\n          variant: context.variant || variant,\n          size: context.size || size,\n        }),\n        className,\n      )}"
    }
  ],
  "events": []
}
```

### src/components/ui/toggle.tsx

Imports: react (* as React); @radix-ui/react-toggle (* as TogglePrimitive); class-variance-authority ({ cva, type VariantProps }); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 2,
      "value": "@radix-ui/react-toggle"
    },
    {
      "line": 3,
      "value": "class-variance-authority"
    },
    {
      "line": 5,
      "value": "@/lib/utils"
    },
    {
      "line": 8,
      "value": "inline-flex items-center justify-center gap-2 rounded-md text-sm font-medium transition-colors hover:bg-muted hover:text-muted-foreground focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50 data-[state=on]:bg-accent data-[state=on]:text-accent-foreground [&_svg]:pointer-events-none [&_svg]:size-4 [&_svg]:shrink-0"
    },
    {
      "line": 12,
      "value": "bg-transparent"
    },
    {
      "line": 14,
      "value": "border border-input bg-transparent shadow-sm hover:bg-accent hover:text-accent-foreground"
    },
    {
      "line": 17,
      "value": "h-9 px-2 min-w-9"
    },
    {
      "line": 18,
      "value": "h-8 px-1.5 min-w-8"
    },
    {
      "line": 19,
      "value": "h-10 px-2.5 min-w-10"
    },
    {
      "line": 23,
      "value": "default"
    },
    {
      "line": 24,
      "value": "default"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 34,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 35,
      "name": "className",
      "value": "{cn(toggleVariants({ variant, size, className }))}"
    }
  ],
  "events": []
}
```

### src/components/ui/tooltip.tsx

Imports: react (* as React); @radix-ui/react-tooltip (* as TooltipPrimitive); @/lib/utils ({ cn }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "use client"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@radix-ui/react-tooltip"
    },
    {
      "line": 6,
      "value": "@/lib/utils"
    },
    {
      "line": 23,
      "value": "z-50 overflow-hidden rounded-md bg-primary px-3 py-1.5 text-xs text-primary-foreground animate-in fade-in-0 zoom-in-95 data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=closed]:zoom-out-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-tooltip-content-transform-origin)"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 20,
      "name": "ref",
      "value": "{ref}"
    },
    {
      "line": 21,
      "name": "sideOffset",
      "value": "{sideOffset}"
    },
    {
      "line": 22,
      "name": "className",
      "value": "{cn(\n        \"z-50 overflow-hidden rounded-md bg-primary px-3 py-1.5 text-xs text-primary-foreground animate-in fade-in-0 zoom-in-95 data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=closed]:zoom-out-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 origin-(--radix-tooltip-content-transform-origin)\",\n        className,\n      )}"
    }
  ],
  "events": []
}
```

### src/hooks/use-mobile.tsx

Imports: react (* as React).

Exports: useIsMobile (line 5).

Declared functions:
- Line 5: useIsMobile() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "react"
    },
    {
      "line": 13,
      "value": "change"
    },
    {
      "line": 15,
      "value": "change"
    }
  ]
}
```

### src/integrations/supabase/auth-attacher.ts

Imports: @tanstack/react-start ({ createMiddleware }); ./client ({ supabase }).

Exports: attachSupabaseAuth (line 7).


Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/integrations/supabase/auth-middleware.ts

Imports: @tanstack/react-start ({ createMiddleware }); @tanstack/react-start/server ({ getRequest }); @supabase/supabase-js ({ createClient }); ./types (type { Database }).

Exports: requireSupabaseAuth (line 34).

Declared functions:
- Line 10: isNewSupabaseApiKey(value: string) → boolean
- Line 14: createSupabaseFetch(supabaseKey: string) → typeof fetch

Environment names: SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY.

Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/integrations/supabase/client.server.ts

Imports: @supabase/supabase-js ({ createClient }); ./types (type { Database }).

Exports: supabaseAdmin (line 64).

Declared functions:
- Line 8: isNewSupabaseApiKey(value: string) → boolean
- Line 12: createSupabaseFetch(supabaseKey: string) → typeof fetch
- Line 32: createSupabaseAdminClient() → inferred

Environment names: SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY.

Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/integrations/supabase/client.ts

Imports: @supabase/supabase-js ({ createClient }); ./types (type { Database }); ./previewAuthStorage ({ brokeredPreviewStorage }).

Exports: supabase (line 81).

Declared functions:
- Line 6: isNewSupabaseApiKey(value: string) → boolean
- Line 11: serverSupabaseUrl(publicUrl: string, supabaseKey: string) → string | undefined
- Line 18: createSupabaseFetch(supabaseUrl: string, supabaseKey: string) → typeof fetch
- Line 49: createSupabaseClient() → inferred

Environment names: SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY.

Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/integrations/supabase/cron-auth.ts

Imports: .

Exports: authenticateCronRequest (line 2).

Declared functions:
- Line 2: authenticateCronRequest(request: Request) → Promise<Response | null>

Environment names: LOVABLE_CRON_SECRET, LOVABLE_CRON_SECRET_PREVIOUS.

Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/integrations/supabase/previewAuthStorage.ts

Imports: .

Exports: brokeredPreviewStorage (line 53).

Declared functions:
- Line 27: readBrokerReply(data: unknown, requestId: string) → BrokerReply | null
- Line 38: safeLocalStorage() → Storage | undefined
- Line 53: brokeredPreviewStorage() → PreviewAuthStorage | undefined

Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/integrations/supabase/types.ts

Imports: .

Exports: Constants (line 270).


Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/lib/brainrotIcons.ts

Imports: @/assets/hydra_serpent.png.asset.json (hydraSerpent); @/assets/moby_bros_fixed.png.asset.json (mobyBros); @/assets/headless_horseman.webp.asset.json (headlessHorseman); @/assets/pizza_and_ranch_fixed.png.asset.json (pizzaAndRanch); @/assets/los_secret_combinasionas_fixed.png.asset.json (losSecretCombinasionas); @/assets/los_chillis.png.asset.json (losChillis); @/assets/sammyni_fattini.png.asset.json (sammyniFattini); @/assets/la_anniversary_grande.png.asset.json (laAnniversaryGrande); ./brainrotsExtra ({ EXTRA_ICONS }).

Exports: BRAINROT_ICONS (line 13).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 2,
      "value": "@/assets/hydra_serpent.png.asset.json"
    },
    {
      "line": 3,
      "value": "@/assets/moby_bros_fixed.png.asset.json"
    },
    {
      "line": 4,
      "value": "@/assets/headless_horseman.webp.asset.json"
    },
    {
      "line": 5,
      "value": "@/assets/pizza_and_ranch_fixed.png.asset.json"
    },
    {
      "line": 6,
      "value": "@/assets/los_secret_combinasionas_fixed.png.asset.json"
    },
    {
      "line": 7,
      "value": "@/assets/los_chillis.png.asset.json"
    },
    {
      "line": 8,
      "value": "@/assets/sammyni_fattini.png.asset.json"
    },
    {
      "line": 9,
      "value": "@/assets/la_anniversary_grande.png.asset.json"
    },
    {
      "line": 11,
      "value": "./brainrotsExtra"
    },
    {
      "line": 15,
      "value": "Puppetmaster"
    },
    {
      "line": 15,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/aa/Puppetmaster.png"
    },
    {
      "line": 16,
      "value": "Scarino Crowino"
    },
    {
      "line": 16,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/85/Scarino_Crowino.png"
    },
    {
      "line": 17,
      "value": "Scorpi Inferni"
    },
    {
      "line": 17,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4b/Scorpi_Inferni.png"
    },
    {
      "line": 18,
      "value": "Jacko Jakat"
    },
    {
      "line": 18,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8f/Jacko_Jakat.png"
    },
    {
      "line": 19,
      "value": "Spooky Kart"
    },
    {
      "line": 19,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/30/Mutated_Spooky_Kart.png"
    },
    {
      "line": 20,
      "value": "Skul Skuli Skuli"
    },
    {
      "line": 20,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2a/Skul_Skuli_Skuli.png"
    },
    {
      "line": 21,
      "value": "Skooter Skelly"
    },
    {
      "line": 21,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/01/Skooter_Skelly.png"
    },
    {
      "line": 22,
      "value": "Money Money Cat"
    },
    {
      "line": 22,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/27/Money_Money_Cat.png"
    },
    {
      "line": 23,
      "value": "Fang Fang Draculang"
    },
    {
      "line": 23,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ef/Fang_Fang_Draculang.png"
    },
    {
      "line": 24,
      "value": "Pum Pum Pum"
    },
    {
      "line": 24,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/da/Pumpumpum.png"
    },
    {
      "line": 25,
      "value": "Spooky Spooky Sahur"
    },
    {
      "line": 25,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d0/Headshoulderkneesandtoes.png"
    },
    {
      "line": 26,
      "value": "Spooketti Tualetti"
    },
    {
      "line": 26,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fb/Ohno.png"
    },
    {
      "line": 27,
      "value": "Co Co Co Sahur"
    },
    {
      "line": 27,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c3/Co_Co_Co_Sahur.png"
    },
    {
      "line": 28,
      "value": "Chicken Zombie"
    },
    {
      "line": 28,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c4/Chicken_Zombie.png"
    },
    {
      "line": 29,
      "value": "Skelly and Coffy"
    },
    {
      "line": 29,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7b/Skelly_and_Coffy.png"
    },
    {
      "line": 30,
      "value": "Candi Corni"
    },
    {
      "line": 30,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/59/CandiCorni.png"
    },
    {
      "line": 31,
      "value": "Grim Cheese"
    },
    {
      "line": 31,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/72/Grim_Cheese.png"
    },
    {
      "line": 32,
      "value": "Zombie Bowl"
    },
    {
      "line": 32,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a2/Zombie_Bowl.png"
    },
    {
      "line": 33,
      "value": "Bananito Skelito"
    },
    {
      "line": 33,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/71/Bananito_Skelito.png"
    },
    {
      "line": 34,
      "value": "Bat-in-the-Box"
    },
    {
      "line": 34,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c2/Bat-in-the-Box.png"
    },
    {
      "line": 35,
      "value": "Boo Boo Rocket"
    },
    {
      "line": 35,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f5/Boo_Boo_Rocket.png"
    },
    {
      "line": 36,
      "value": "Flying Dutchman"
    },
    {
      "line": 36,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/ba/Flying_Dutchman.png"
    },
    {
      "line": 37,
      "value": "Dragon Skeletonini"
    },
    {
      "line": 37,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/51/Dragon_Skeletonini.png"
    },
    {
      "line": 38,
      "value": "Penguino Pumpkino"
    },
    {
      "line": 38,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a0/Penguino_Pumpkino.png"
    },
    {
      "line": 39,
      "value": "Frostino Vampiro"
    },
    {
      "line": 39,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0c/Frostino_Vampiro.png"
    },
    {
      "line": 40,
      "value": "Vampi Ribbitini"
    },
    {
      "line": 40,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ca/Vampi_Ribbitini.png"
    },
    {
      "line": 41,
      "value": "Mummelo Bandello"
    },
    {
      "line": 41,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/99/Mummelo_Bandello.png"
    },
    {
      "line": 42,
      "value": "Mortaruga"
    },
    {
      "line": 42,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fd/Mortaruga.png"
    },
    {
      "line": 43,
      "value": "Los Treaters"
    },
    {
      "line": 43,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a5/Los_Treaters.png"
    },
    {
      "line": 44,
      "value": "Fangaro Lupino"
    },
    {
      "line": 44,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7c/Fangaro_Lupino.png"
    },
    {
      "line": 45,
      "value": "Oni Oni Panda"
    },
    {
      "line": 45,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f2/Oni_Oni_Panda.png"
    },
    {
      "line": 46,
      "value": "Sammyni Spookyni"
    },
    {
      "line": 46,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0f/Sammyni_Spookyni.png"
    },
    {
      "line": 47,
      "value": "Medusini and Demonini"
    },
    {
      "line": 47,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/41/Medusini_and_Demonini.png"
    },
    {
      "line": 48,
      "value": "Los Dragons"
    },
    {
      "line": 48,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/43/Los_Dragons.png"
    },
    {
      "line": 49,
      "value": "La Craft Machine"
    },
    {
      "line": 49,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/71/La_Craft_Machine.png"
    },
    {
      "line": 50,
      "value": "Deputy Leopard"
    },
    {
      "line": 50,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/95/Deputy_Leopard.png"
    },
    {
      "line": 51,
      "value": "Gold and Diamond"
    },
    {
      "line": 51,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/26/Gold_and_Diamond.png"
    },
    {
      "line": 52,
      "value": "Chicli Chicla"
    },
    {
      "line": 52,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/14/Default_Chicli_Chicla.png"
    },
    {
      "line": 53,
      "value": "Phoenix"
    },
    {
      "line": 53,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c1/Phoenix.png"
    },
    {
      "line": 54,
      "value": "Draculino"
    },
    {
      "line": 54,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cd/Draculino.png"
    },
    {
      "line": 55,
      "value": "Plant Bros"
    },
    {
      "line": 55,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9f/Plant_Bros.png"
    },
    {
      "line": 56,
      "value": "Moby Bros"
    },
    {
      "line": 57,
      "value": "Headless Horseman"
    },
    {
      "line": 58,
      "value": "Pizza and Ranch"
    },
    {
      "line": 59,
      "value": "Los Secret Combinasionas"
    },
    {
      "line": 60,
      "value": "Hydra Serpent"
    },
    {
      "line": 61,
      "value": "1x1x1x1"
    },
    {
      "line": 61,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7b/1x1x1x1.png"
    },
    {
      "line": 62,
      "value": "25"
    },
    {
      "line": 62,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a9/25.png"
    },
    {
      "line": 63,
      "value": "4th Bros"
    },
    {
      "line": 63,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/06/4th_Bros.png"
    },
    {
      "line": 64,
      "value": "67"
    },
    {
      "line": 64,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/30/67.png"
    },
    {
      "line": 65,
      "value": "Abyssaloco"
    },
    {
      "line": 65,
      "value": "https://loggercreate.xyz/brainrot-thumbs/abyssaloco.png"
    },
    {
      "line": 66,
      "value": "Agarrini la Palini"
    },
    {
      "line": 66,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/de/Agarrini_la_Palini.png"
    },
    {
      "line": 67,
      "value": "Antonio"
    },
    {
      "line": 67,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f0/Antonio.png"
    },
    {
      "line": 68,
      "value": "Arcadopus"
    },
    {
      "line": 68,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/37/Arcadopus.png"
    },
    {
      "line": 69,
      "value": "Arcadragon"
    },
    {
      "line": 69,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/47/Arcadragon_Brainrot.png"
    },
    {
      "line": 70,
      "value": "Bacuru and Egguru"
    },
    {
      "line": 70,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b5/Bacuru_and_Egguru.png"
    },
    {
      "line": 71,
      "value": "Bananito"
    },
    {
      "line": 71,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7e/Bananito.png"
    },
    {
      "line": 72,
      "value": "Baskito"
    },
    {
      "line": 72,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e6/Baskito.png"
    },
    {
      "line": 73,
      "value": "Bearito Cabinito"
    },
    {
      "line": 73,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6e/Bearito_Cabinito.png"
    },
    {
      "line": 74,
      "value": "Berryno"
    },
    {
      "line": 74,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/64/Berryno.png"
    },
    {
      "line": 75,
      "value": "Bisonte Giuppitere"
    },
    {
      "line": 75,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1d/Bisonte_Giuppitere_normal.png"
    },
    {
      "line": 76,
      "value": "Boatito Auratito"
    },
    {
      "line": 76,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9e/Boatito_Auratito.png"
    },
    {
      "line": 77,
      "value": "Boppin Bunny"
    },
    {
      "line": 77,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/bc/Boppin_Bunny.png"
    },
    {
      "line": 78,
      "value": "Bufalino Boomberino"
    },
    {
      "line": 78,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/32/Bufalino_Boomberino.png"
    },
    {
      "line": 79,
      "value": "Bumbatron"
    },
    {
      "line": 79,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/03/Bumbatron.png"
    },
    {
      "line": 80,
      "value": "Bunito Bunito Spinito"
    },
    {
      "line": 80,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f7/Bunito_Bunito_Spinito.png"
    },
    {
      "line": 81,
      "value": "Bunny Bunny Bunny Sahur"
    },
    {
      "line": 81,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7f/Bunny_Bunny_Bunny_Sahur.png"
    },
    {
      "line": 82,
      "value": "Bunny and Eggy"
    },
    {
      "line": 82,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/65/Bunny_and_Eggy.png"
    },
    {
      "line": 83,
      "value": "Bunnyman"
    },
    {
      "line": 83,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6b/Bunnyman.png"
    },
    {
      "line": 84,
      "value": "Buntteo"
    },
    {
      "line": 84,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d1/Buntteo.png"
    },
    {
      "line": 85,
      "value": "Burguro And Fryuro"
    },
    {
      "line": 85,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ef/Burguro_And_Fryuro.png"
    },
    {
      "line": 86,
      "value": "Burrito Bandito"
    },
    {
      "line": 86,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f4/Burrito_Bandito.png"
    },
    {
      "line": 87,
      "value": "Burrito Bat"
    },
    {
      "line": 87,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/3c/Burrito_Bat.png"
    },
    {
      "line": 88,
      "value": "Camera Ramena"
    },
    {
      "line": 88,
      "value": "https://loggercreate.xyz/brainrot-thumbs/camera_ramena.png"
    },
    {
      "line": 89,
      "value": "Candini Fluffini"
    },
    {
      "line": 89,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/81/Candini_Fluffini.png"
    },
    {
      "line": 90,
      "value": "Cangurato Gelato"
    },
    {
      "line": 90,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b1/Cangurato_Gelato.png"
    },
    {
      "line": 91,
      "value": "Capitano Americano"
    },
    {
      "line": 91,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/43/Capitano_Americano.png"
    },
    {
      "line": 92,
      "value": "Capitano Gullini"
    },
    {
      "line": 92,
      "value": "https://loggercreate.xyz/brainrot-thumbs/capitano_gullini.png"
    },
    {
      "line": 93,
      "value": "Capitano Moby"
    },
    {
      "line": 93,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/be/Capitano_Moby.png"
    },
    {
      "line": 94,
      "value": "Cash or Card"
    },
    {
      "line": 94,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/39/Cash_or_Card_New.png"
    },
    {
      "line": 95,
      "value": "Caylusaurus"
    },
    {
      "line": 95,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/30/Caylusaurus.png"
    },
    {
      "line": 96,
      "value": "Celestial Pegasus"
    },
    {
      "line": 96,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ce/Celestial_Pegasus.png"
    },
    {
      "line": 97,
      "value": "Celularcini Viciosini"
    },
    {
      "line": 97,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a2/Celularcini_Viciosini.png"
    },
    {
      "line": 98,
      "value": "Centrucci Nuclucci"
    },
    {
      "line": 98,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6e/Centrucci_Nuclucci.png"
    },
    {
      "line": 99,
      "value": "Cerberus"
    },
    {
      "line": 99,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/45/Cerberus.png"
    },
    {
      "line": 100,
      "value": "Chachechi"
    },
    {
      "line": 100,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/bb/Chachechi.png"
    },
    {
      "line": 101,
      "value": "Chicleteira Bicicleteira"
    },
    {
      "line": 101,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ad/Default_Chicleteira_Bicicleteira.png"
    },
    {
      "line": 102,
      "value": "Chicleteira Champeona"
    },
    {
      "line": 102,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0e/Chicleteira_Champeona.png"
    },
    {
      "line": 103,
      "value": "Chicleteira Cupideira"
    },
    {
      "line": 103,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6f/Chicleteira_Cupideira.png"
    },
    {
      "line": 104,
      "value": "Chicleteira Noelteira"
    },
    {
      "line": 104,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b3/Noel.png"
    },
    {
      "line": 105,
      "value": "Chicleteira Surfeiteira"
    },
    {
      "line": 105,
      "value": "https://loggercreate.xyz/brainrot-thumbs/chicleteira_surfeiteira.png"
    },
    {
      "line": 106,
      "value": "Chicleteirina Bicicleteirina"
    },
    {
      "line": 106,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/83/Chicleteirina_Bicicleteirina.png"
    },
    {
      "line": 107,
      "value": "Chill Puppy"
    },
    {
      "line": 107,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e0/Chill_Puppy.png"
    },
    {
      "line": 108,
      "value": "Chillin Chili"
    },
    {
      "line": 108,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/70/Chilin_Chili.png"
    },
    {
      "line": 109,
      "value": "Chimnino"
    },
    {
      "line": 109,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c5/Chimnino.png"
    },
    {
      "line": 110,
      "value": "Chipso and Queso"
    },
    {
      "line": 110,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f8/Chipsoqueso.png"
    },
    {
      "line": 111,
      "value": "Churrito Bunnito"
    },
    {
      "line": 111,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/05/Churrito_Bunnito.png"
    },
    {
      "line": 112,
      "value": "Cigno Fulgoro"
    },
    {
      "line": 112,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f7/Cigno_Fulgoro.png"
    },
    {
      "line": 113,
      "value": "Cloverat Clapat"
    },
    {
      "line": 113,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fd/Cloverat_Clapat.png"
    },
    {
      "line": 114,
      "value": "Coco and Mango"
    },
    {
      "line": 114,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e6/Coco_and_Mango.png"
    },
    {
      "line": 115,
      "value": "Conetto Morsetto"
    },
    {
      "line": 115,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/55/Conetto_Morsetto.png"
    },
    {
      "line": 116,
      "value": "Cooki and Milki"
    },
    {
      "line": 116,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/96/Cooki_and_Milki.png"
    },
    {
      "line": 117,
      "value": "Cuadramat and Pakrahmatmamat"
    },
    {
      "line": 117,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/86/Cuadramat_and_Pakrahmatmamat.png"
    },
    {
      "line": 118,
      "value": "Cupid Cupid Sahur"
    },
    {
      "line": 118,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/89/Cupid_Cupid_Sahur.png"
    },
    {
      "line": 119,
      "value": "Cupid Hotspot"
    },
    {
      "line": 119,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e4/Cupid_Hotspot.png"
    },
    {
      "line": 120,
      "value": "DJ Panda"
    },
    {
      "line": 120,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/38/DJ_Panda.png"
    },
    {
      "line": 121,
      "value": "Digi Narwhal"
    },
    {
      "line": 121,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7f/Digi_Narwhal.png"
    },
    {
      "line": 122,
      "value": "Donkeyturbo Express"
    },
    {
      "line": 122,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9a/DonkeyturboExpress.png"
    },
    {
      "line": 123,
      "value": "Dragon Aquanini"
    },
    {
      "line": 123,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0c/Dragon_aquanini_but_high_graphism.png"
    },
    {
      "line": 124,
      "value": "Dragon Cannelloni"
    },
    {
      "line": 124,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a5/Dragon_Cannelloni.png"
    },
    {
      "line": 125,
      "value": "Dragon Gingerini"
    },
    {
      "line": 125,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a6/Dragon_Gingerini.png"
    },
    {
      "line": 126,
      "value": "Dug Dug Dug"
    },
    {
      "line": 126,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/df/Dug_dug_dug.png"
    },
    {
      "line": 127,
      "value": "Duggy Bros"
    },
    {
      "line": 127,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/69/Duggy_Bros.png"
    },
    {
      "line": 128,
      "value": "Dul Dul Dul"
    },
    {
      "line": 128,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/82/Dul_Dul_Dul.png"
    },
    {
      "line": 129,
      "value": "Easter Easter Easter Sahur"
    },
    {
      "line": 129,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/66/Easter_Easter_Easter_Sahur.png"
    },
    {
      "line": 130,
      "value": "Eid Eid Eid Sahur"
    },
    {
      "line": 130,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1c/Eid_Eid_Eid_Sahur.png"
    },
    {
      "line": 131,
      "value": "Elefanto Frigo"
    },
    {
      "line": 131,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4b/Elefanto_Frigo.png"
    },
    {
      "line": 132,
      "value": "Esok Goala"
    },
    {
      "line": 132,
      "value": "https://loggercreate.xyz/brainrot-thumbs/esok_goala.png"
    },
    {
      "line": 133,
      "value": "Esok Sekolah"
    },
    {
      "line": 133,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1e/Esok_Sekolah.png"
    },
    {
      "line": 134,
      "value": "Eviledon"
    },
    {
      "line": 134,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/72/Eviledon.png"
    },
    {
      "line": 135,
      "value": "Examen Bros"
    },
    {
      "line": 135,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ca/Examen_Bros.png"
    },
    {
      "line": 136,
      "value": "Extinct Matteo"
    },
    {
      "line": 136,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/63/Extinct_Matteo.png"
    },
    {
      "line": 137,
      "value": "Extinct Tralalero"
    },
    {
      "line": 137,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fb/Extinct_Tralalero.png"
    },
    {
      "line": 138,
      "value": "Festive 67"
    },
    {
      "line": 138,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2a/Festive_67.png"
    },
    {
      "line": 139,
      "value": "Fishboard"
    },
    {
      "line": 139,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/da/Fishboard.png"
    },
    {
      "line": 140,
      "value": "Fishino Clownino"
    },
    {
      "line": 140,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d6/Fishino_Clownino.png"
    },
    {
      "line": 141,
      "value": "Fortunu and Cashuru"
    },
    {
      "line": 141,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ab/Fortunu_and_Cashuru.png"
    },
    {
      "line": 142,
      "value": "Foxini Lanternini"
    },
    {
      "line": 142,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/41/Foxini_Lanternini.png"
    },
    {
      "line": 143,
      "value": "Fragola La La La"
    },
    {
      "line": 143,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/aa/Fragola_La_La_La.png"
    },
    {
      "line": 144,
      "value": "Fragrama and Chocrama"
    },
    {
      "line": 144,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/56/Fragrama.png"
    },
    {
      "line": 145,
      "value": "Frankentteo"
    },
    {
      "line": 145,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/60/Frankentteo.png"
    },
    {
      "line": 146,
      "value": "GOAT"
    },
    {
      "line": 146,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7b/GOAT.png"
    },
    {
      "line": 147,
      "value": "Garama and Madundung"
    },
    {
      "line": 147,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ee/Garamadundung.png"
    },
    {
      "line": 148,
      "value": "Giftini Spyderini"
    },
    {
      "line": 148,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a8/Giftini_Spyderini.png"
    },
    {
      "line": 149,
      "value": "Ginger Gerat"
    },
    {
      "line": 149,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/be/Ginger_gerat.png"
    },
    {
      "line": 150,
      "value": "Girafini Raftini"
    },
    {
      "line": 150,
      "value": "https://loggercreate.xyz/brainrot-thumbs/girafini_raftini.png"
    },
    {
      "line": 151,
      "value": "Glaciator"
    },
    {
      "line": 151,
      "value": "https://loggercreate.xyz/brainrot-thumbs/glaciator.png"
    },
    {
      "line": 152,
      "value": "Globa Steppa"
    },
    {
      "line": 152,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1c/Default_Globa_Steppa.png"
    },
    {
      "line": 153,
      "value": "Gobblino Uniciclino"
    },
    {
      "line": 153,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c5/Gobblino_Uniciclino.png"
    },
    {
      "line": 154,
      "value": "Gold Gold Gold"
    },
    {
      "line": 154,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/25/Gold_Gold_Gold.png"
    },
    {
      "line": 155,
      "value": "Grabatron"
    },
    {
      "line": 155,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/31/Grabatron.png"
    },
    {
      "line": 156,
      "value": "Graipuss Medussi"
    },
    {
      "line": 156,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/55/Graipuss_Medussi.png"
    },
    {
      "line": 157,
      "value": "Granny"
    },
    {
      "line": 157,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/92/Granny_Brainrot.png"
    },
    {
      "line": 158,
      "value": "Griffin"
    },
    {
      "line": 158,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f8/Griffin.png"
    },
    {
      "line": 159,
      "value": "Guerriro Digitale"
    },
    {
      "line": 159,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7c/Guerriro_Digitale.png"
    },
    {
      "line": 160,
      "value": "Guest 666"
    },
    {
      "line": 160,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/05/Guest_666.png"
    },
    {
      "line": 161,
      "value": "Gym Bros"
    },
    {
      "line": 161,
      "value": "https://loggercreate.xyz/brainrot-thumbs/gym_bros.png"
    },
    {
      "line": 162,
      "value": "Ho Ho Ho Sahur"
    },
    {
      "line": 162,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/5e/HoHoHoSahur.png"
    },
    {
      "line": 163,
      "value": "Honey Honey Bear"
    },
    {
      "line": 163,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/73/Honey_Honey_Bear.png"
    },
    {
      "line": 164,
      "value": "Hopilikalika Hopilikalako"
    },
    {
      "line": 164,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7f/Hopilikalika_Hopilikalako.png"
    },
    {
      "line": 165,
      "value": "Horegini Boom"
    },
    {
      "line": 165,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8b/Horegini_Boom.png"
    },
    {
      "line": 166,
      "value": "Hydra Bunny"
    },
    {
      "line": 166,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0b/Hydra_Bunny.png"
    },
    {
      "line": 167,
      "value": "Hydra Dragon Cannelloni"
    },
    {
      "line": 167,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ee/Hydra_Dragon_Cannelloni.png"
    },
    {
      "line": 168,
      "value": "Jackorilla"
    },
    {
      "line": 168,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/32/Jackorilla.png"
    },
    {
      "line": 169,
      "value": "Jelly Moby"
    },
    {
      "line": 169,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ad/Jelly_Moby.png"
    },
    {
      "line": 170,
      "value": "Job Job Job Sahur"
    },
    {
      "line": 170,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ad/Job_Job_Job_Sahur.png"
    },
    {
      "line": 171,
      "value": "John Doe"
    },
    {
      "line": 171,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/33/John_Doe.png"
    },
    {
      "line": 172,
      "value": "John Pork"
    },
    {
      "line": 172,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d2/John_Pork.png"
    },
    {
      "line": 173,
      "value": "Jolly Jolly Sahur"
    },
    {
      "line": 173,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f1/JollyJollySahur.png"
    },
    {
      "line": 174,
      "value": "Kalika Bros"
    },
    {
      "line": 174,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f3/Kalika_Bros.png"
    },
    {
      "line": 175,
      "value": "Karker Sahur"
    },
    {
      "line": 175,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/14/Karker_Sahur.png"
    },
    {
      "line": 176,
      "value": "Karkerkar Kurkur"
    },
    {
      "line": 176,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d9/Karkerkar_kurkur.png"
    },
    {
      "line": 177,
      "value": "Ketchuru and Musturu"
    },
    {
      "line": 177,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/14/Ketchuru.png"
    },
    {
      "line": 178,
      "value": "Ketupat Bros"
    },
    {
      "line": 178,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4d/Ketupat_Bros.png"
    },
    {
      "line": 179,
      "value": "Ketupat Kepat"
    },
    {
      "line": 179,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ac/KetupatKepat.png"
    },
    {
      "line": 180,
      "value": "Kraken"
    },
    {
      "line": 180,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d3/Kraken.png"
    },
    {
      "line": 181,
      "value": "La Anniversary Grande"
    },
    {
      "line": 182,
      "value": "La Breakfast Combinasion"
    },
    {
      "line": 182,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c8/La_Breakfast_Combinasion.png"
    },
    {
      "line": 183,
      "value": "La Casa Boo"
    },
    {
      "line": 183,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8c/La_Casa_Boo.png"
    },
    {
      "line": 184,
      "value": "La Cucaracha"
    },
    {
      "line": 184,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/46/La_Cucaracha.png"
    },
    {
      "line": 185,
      "value": "La Easter Grande"
    },
    {
      "line": 185,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2e/Easter_La_Grande.png"
    },
    {
      "line": 186,
      "value": "La Extinct Grande"
    },
    {
      "line": 186,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cd/La_Extinct_Grande.png"
    },
    {
      "line": 187,
      "value": "La Food Combinasion"
    },
    {
      "line": 187,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/28/La_Food_Combinasion.png"
    },
    {
      "line": 188,
      "value": "La Fuse Machine"
    },
    {
      "line": 188,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ae/La_Fuse_Machine.png"
    },
    {
      "line": 189,
      "value": "La Ginger Sekolah"
    },
    {
      "line": 189,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6b/La_Ginger_Sekolah.png"
    },
    {
      "line": 190,
      "value": "La Grande Combinasion"
    },
    {
      "line": 190,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b2/La_Grande_Combinasion.png"
    },
    {
      "line": 191,
      "value": "La Jolly Grande"
    },
    {
      "line": 191,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c6/La_Jolly_Grande.png"
    },
    {
      "line": 192,
      "value": "La Karkerkar Combinasion"
    },
    {
      "line": 192,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b7/La_Karkerkar_Combinasion.png"
    },
    {
      "line": 193,
      "value": "La Lucky Grande"
    },
    {
      "line": 193,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/55/La_Lucky_Grande.png"
    },
    {
      "line": 194,
      "value": "La Romantic Grande"
    },
    {
      "line": 194,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/06/La_Romantic_Grande.png"
    },
    {
      "line": 195,
      "value": "La Sahur Combinasion"
    },
    {
      "line": 195,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c8/La_Sahur_Combinasion.png"
    },
    {
      "line": 196,
      "value": "La Secret Combinasion"
    },
    {
      "line": 196,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1c/La_Secret_Combinasion.png"
    },
    {
      "line": 197,
      "value": "La Spooky Grande"
    },
    {
      "line": 197,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0a/La_Spooky_Grande.png"
    },
    {
      "line": 198,
      "value": "La Summer Grande"
    },
    {
      "line": 198,
      "value": "https://loggercreate.xyz/brainrot-thumbs/la_summer_grande.png"
    },
    {
      "line": 199,
      "value": "La Supreme Combinasion"
    },
    {
      "line": 199,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c8/La_Supreme_Combinasion.png"
    },
    {
      "line": 200,
      "value": "La Taco Combinasion"
    },
    {
      "line": 200,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e4/La_Taco_Combinasion.png"
    },
    {
      "line": 201,
      "value": "La Vacca Jacko Linterino"
    },
    {
      "line": 201,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/af/La_Vacca_Jacko_Linterino.png"
    },
    {
      "line": 202,
      "value": "La Vacca Lepre Lepreino"
    },
    {
      "line": 202,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c1/La_Vacca_Lepre_Lepreino.png"
    },
    {
      "line": 203,
      "value": "La Vacca Saturno Saturnita"
    },
    {
      "line": 203,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ec/La_Vacca_Saturno_Saturnita.png"
    },
    {
      "line": 204,
      "value": "Las Sis"
    },
    {
      "line": 204,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e8/Las_Sis.png"
    },
    {
      "line": 205,
      "value": "Las Tralaleritas"
    },
    {
      "line": 205,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cb/Las_Tralalaleritas.png"
    },
    {
      "line": 206,
      "value": "Lavadorito Spinito"
    },
    {
      "line": 206,
      "value": "https://loggercreate.xyz/brainrot-thumbs/lavadorito_spinito.png"
    },
    {
      "line": 207,
      "value": "List List List Sahur"
    },
    {
      "line": 207,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d6/List_List_List_Sahur.png"
    },
    {
      "line": 208,
      "value": "Los 25"
    },
    {
      "line": 208,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/19/Los_25.png"
    },
    {
      "line": 209,
      "value": "Los 67"
    },
    {
      "line": 209,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c1/Los_67.png"
    },
    {
      "line": 210,
      "value": "Los Admins"
    },
    {
      "line": 210,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d8/Los_Admins.png"
    },
    {
      "line": 211,
      "value": "Los Amigos"
    },
    {
      "line": 211,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/01/Los_Amigos.png"
    },
    {
      "line": 212,
      "value": "Los Bros"
    },
    {
      "line": 212,
      "value": "https://loggercreate.xyz/brainrot-thumbs/los_bros.png"
    },
    {
      "line": 213,
      "value": "Los Bunitos"
    },
    {
      "line": 213,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6a/Los_Bunitos.png"
    },
    {
      "line": 214,
      "value": "Los Burritos"
    },
    {
      "line": 214,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/36/Los_Burritos.png"
    },
    {
      "line": 215,
      "value": "Los Candies"
    },
    {
      "line": 215,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2a/Los_Candies.png"
    },
    {
      "line": 216,
      "value": "Los Chicleteiras"
    },
    {
      "line": 216,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9b/Los_Chicleteiras.png"
    },
    {
      "line": 217,
      "value": "Los Chillis"
    },
    {
      "line": 218,
      "value": "Los Combinasionas"
    },
    {
      "line": 218,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f6/Los_Combinasionas.png"
    },
    {
      "line": 219,
      "value": "Los Cucarachas"
    },
    {
      "line": 219,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a5/Los_Cucarachas.png"
    },
    {
      "line": 220,
      "value": "Los Cupids"
    },
    {
      "line": 220,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c4/Los_Cupids.png"
    },
    {
      "line": 221,
      "value": "Los Fruits"
    },
    {
      "line": 221,
      "value": "https://loggercreate.xyz/brainrot-thumbs/los_fruits.png"
    },
    {
      "line": 222,
      "value": "Los Hackers"
    },
    {
      "line": 222,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/91/Los_Hackers.png"
    },
    {
      "line": 223,
      "value": "Los Hotspotsitos"
    },
    {
      "line": 223,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/69/Loshotspotsitos.png"
    },
    {
      "line": 224,
      "value": "Los Jobcitos"
    },
    {
      "line": 224,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0e/Los_Jobcitos.png"
    },
    {
      "line": 225,
      "value": "Los Jolly Combinasionas"
    },
    {
      "line": 225,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7b/Los_jollycombos.png"
    },
    {
      "line": 226,
      "value": "Los Karkeritos"
    },
    {
      "line": 226,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ce/Los_Karkeritos.png"
    },
    {
      "line": 227,
      "value": "Los Mariachis"
    },
    {
      "line": 227,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f8/Los_Mariachis.png"
    },
    {
      "line": 228,
      "value": "Los Matteos"
    },
    {
      "line": 228,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8a/LosMatteos.png"
    },
    {
      "line": 229,
      "value": "Los Mi Gatitos"
    },
    {
      "line": 229,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/57/Los_Mi_Gatitos.png"
    },
    {
      "line": 230,
      "value": "Los Mobilis"
    },
    {
      "line": 230,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/27/Losmobil.png"
    },
    {
      "line": 231,
      "value": "Los Nooo My Hotspotsitos"
    },
    {
      "line": 231,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cb/LosNooMyHotspotsitos.png"
    },
    {
      "line": 232,
      "value": "Los Planitos"
    },
    {
      "line": 232,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/83/Los_Planitos.png"
    },
    {
      "line": 233,
      "value": "Los Primos"
    },
    {
      "line": 233,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fa/Los_Primos.png"
    },
    {
      "line": 234,
      "value": "Los Puggies"
    },
    {
      "line": 234,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c8/LosPuggies2.png"
    },
    {
      "line": 235,
      "value": "Los Quesadillas"
    },
    {
      "line": 235,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a8/Los_Quesadillas.png"
    },
    {
      "line": 236,
      "value": "Los Sekolahs"
    },
    {
      "line": 236,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b8/Los_Sekolahs.png"
    },
    {
      "line": 237,
      "value": "Los Spaghettis"
    },
    {
      "line": 237,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/33/Los_Spaghettis.png"
    },
    {
      "line": 238,
      "value": "Los Spooky Combinasionas"
    },
    {
      "line": 238,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/88/Los_Spooky_Combinasionas.png"
    },
    {
      "line": 239,
      "value": "Los Spyderinis"
    },
    {
      "line": 239,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/ff/Los_Spyderinis.png"
    },
    {
      "line": 240,
      "value": "Los Sweethearts"
    },
    {
      "line": 240,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a3/Los_Sweethearts.png"
    },
    {
      "line": 241,
      "value": "Los Tacoritas"
    },
    {
      "line": 241,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cb/Los_Tacoritas.png"
    },
    {
      "line": 242,
      "value": "Los Tangcitos"
    },
    {
      "line": 242,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/50/Los_Tangcitos.png"
    },
    {
      "line": 243,
      "value": "Los Tictacs"
    },
    {
      "line": 243,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a7/Los_Tictacs.png"
    },
    {
      "line": 244,
      "value": "Los Tortus"
    },
    {
      "line": 244,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9a/Los_Tortus.png"
    },
    {
      "line": 245,
      "value": "Los Tralaleritos"
    },
    {
      "line": 245,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0f/Los_Tralaleritos.png"
    },
    {
      "line": 246,
      "value": "Los Trios"
    },
    {
      "line": 246,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f1/Los_Trios.png"
    },
    {
      "line": 247,
      "value": "Love Love Bear"
    },
    {
      "line": 247,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/bf/Love_Love_Bear.png"
    },
    {
      "line": 248,
      "value": "Love Love Love Sahur"
    },
    {
      "line": 248,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0a/Love_Love_Love_Sahur.png"
    },
    {
      "line": 249,
      "value": "Lovin Rose"
    },
    {
      "line": 249,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/22/Lovin_Rose.png"
    },
    {
      "line": 250,
      "value": "Luck Luck Luck Sahur"
    },
    {
      "line": 250,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c4/Luck_Luck_Luck_Sahur.png"
    },
    {
      "line": 251,
      "value": "Mariachi Corazoni"
    },
    {
      "line": 251,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/33/Mariachi_Corazoni.png"
    },
    {
      "line": 252,
      "value": "Meowl"
    },
    {
      "line": 252,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/62/Meowl.png"
    },
    {
      "line": 253,
      "value": "Mi Gatito"
    },
    {
      "line": 253,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7e/Mi_Gatito.png"
    },
    {
      "line": 254,
      "value": "Mieteteira Bicicleteira"
    },
    {
      "line": 254,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/86/Mieteteira_Bicicleteira.png"
    },
    {
      "line": 255,
      "value": "Money Money Bros"
    },
    {
      "line": 255,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8e/Money_Money_Bros.png"
    },
    {
      "line": 256,
      "value": "Money Money Puggy"
    },
    {
      "line": 256,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d6/Money_Money_Puggy.png"
    },
    {
      "line": 257,
      "value": "Money Money Reindeer"
    },
    {
      "line": 257,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/95/Money_Money_Reindeer.png"
    },
    {
      "line": 258,
      "value": "Motorino Bumbino"
    },
    {
      "line": 258,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/18/Motorino_Bumbino.png"
    },
    {
      "line": 259,
      "value": "Nacho Spyder"
    },
    {
      "line": 259,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/36/Nacho_Spyder.png"
    },
    {
      "line": 260,
      "value": "Nachorilla"
    },
    {
      "line": 260,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2c/Nachorilla.png"
    },
    {
      "line": 261,
      "value": "Noo My Candy"
    },
    {
      "line": 261,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/12/Noo_my_candy_transparent.png"
    },
    {
      "line": 262,
      "value": "Noo My Gold"
    },
    {
      "line": 262,
      "value": "https://loggercreate.xyz/brainrot-thumbs/noo_my_gold.png"
    },
    {
      "line": 263,
      "value": "Noo My Heart"
    },
    {
      "line": 263,
      "value": "https://loggercreate.xyz/brainrot-thumbs/noo_my_heart.png"
    },
    {
      "line": 264,
      "value": "Noo my examine"
    },
    {
      "line": 264,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b9/Noo_My_Examen.png"
    },
    {
      "line": 265,
      "value": "Noodle Noodle Poodle"
    },
    {
      "line": 265,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f1/Noodle_Noodle_Poodle.png"
    },
    {
      "line": 266,
      "value": "Nooo My Hotspot"
    },
    {
      "line": 266,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/97/NoMyHotspot.png"
    },
    {
      "line": 267,
      "value": "Nuclearo Dinossauro"
    },
    {
      "line": 267,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b5/Nuclearo_Dinossauro.png"
    },
    {
      "line": 268,
      "value": "Octoball"
    },
    {
      "line": 268,
      "value": "https://loggercreate.xyz/brainrot-thumbs/octoball.png"
    },
    {
      "line": 269,
      "value": "Orcaledon"
    },
    {
      "line": 269,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6d/OrcaledonTest1.png"
    },
    {
      "line": 270,
      "value": "Orchidox"
    },
    {
      "line": 270,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/57/Orchidox.png"
    },
    {
      "line": 271,
      "value": "Pancake and Syrup"
    },
    {
      "line": 271,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/56/Pancake_and_Syrup.png"
    },
    {
      "line": 272,
      "value": "Paradiso Axolottino"
    },
    {
      "line": 272,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c1/Paradiso_Axolottino.png"
    },
    {
      "line": 273,
      "value": "Perrito Burrito"
    },
    {
      "line": 273,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e2/Perrito_Burrito.png"
    },
    {
      "line": 274,
      "value": "Pirulitoita Bicicleteira"
    },
    {
      "line": 274,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8a/Pirulitoita_Bicicleteira.png"
    },
    {
      "line": 275,
      "value": "Pogo Pogo Penguin"
    },
    {
      "line": 275,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ef/Pogo_Pogo_Penguin.png"
    },
    {
      "line": 276,
      "value": "Polaroidini"
    },
    {
      "line": 276,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/76/Polaroidini.png"
    },
    {
      "line": 277,
      "value": "Pop Pop Petalini"
    },
    {
      "line": 277,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d6/Pop_Pop_Petalini.png"
    },
    {
      "line": 278,
      "value": "Popcuru and Fizzuru"
    },
    {
      "line": 278,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/82/Popcuru_and_Fizzuru.png"
    },
    {
      "line": 279,
      "value": "Pot Hotspot"
    },
    {
      "line": 279,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4b/Pot_Hotspot.png"
    },
    {
      "line": 280,
      "value": "Pot Pumpkin"
    },
    {
      "line": 280,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cb/Pot_Pumpkin.png"
    },
    {
      "line": 281,
      "value": "Pumpkini Spyderini"
    },
    {
      "line": 281,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0d/PumpkiniSpyderini.png"
    },
    {
      "line": 282,
      "value": "Quackini Snackini"
    },
    {
      "line": 282,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1d/Quackini_Snackini.png"
    },
    {
      "line": 283,
      "value": "Queen Bee"
    },
    {
      "line": 283,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f0/Queen_Bee.png"
    },
    {
      "line": 284,
      "value": "Quesadilla Crocodila"
    },
    {
      "line": 284,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e4/Quesadilla_Crocodila.png"
    },
    {
      "line": 285,
      "value": "Quesadillo Vampiro"
    },
    {
      "line": 285,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/3c/Quesadillo_Vampiro.png"
    },
    {
      "line": 286,
      "value": "Rang Ring Bus"
    },
    {
      "line": 286,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/01/Rang_Ring_Bus.png"
    },
    {
      "line": 287,
      "value": "Reinito Sleighito"
    },
    {
      "line": 287,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ca/Reinito_Sleighito.png"
    },
    {
      "line": 288,
      "value": "Rhino Helicopterino"
    },
    {
      "line": 288,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/10/Rhino_Helicopterino.png"
    },
    {
      "line": 289,
      "value": "Rico Dinero"
    },
    {
      "line": 289,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/3b/Rico_Dinero.png"
    },
    {
      "line": 290,
      "value": "Rocco Disco"
    },
    {
      "line": 290,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/55/Rocco_Discoooooo.png"
    },
    {
      "line": 291,
      "value": "Rosatops Triceratino"
    },
    {
      "line": 291,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/18/Rosatrops_Triceratino.png"
    },
    {
      "line": 292,
      "value": "Rosetti Tualetti"
    },
    {
      "line": 292,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f8/Rossetti_Tualetti.png"
    },
    {
      "line": 293,
      "value": "Rosey and Teddy"
    },
    {
      "line": 293,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9b/Rosey_and_Teddy.png"
    },
    {
      "line": 294,
      "value": "Rubiko and Kubiko"
    },
    {
      "line": 294,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/13/Rubiko_and_Kubiko.png"
    },
    {
      "line": 295,
      "value": "Rubrikiko"
    },
    {
      "line": 295,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9f/Rubrikiko.png"
    },
    {
      "line": 296,
      "value": "S'more Serat"
    },
    {
      "line": 296,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/96/S%27more_Serat.png"
    },
    {
      "line": 297,
      "value": "Sammyni Cakini"
    },
    {
      "line": 297,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1f/Sammyni_Cakini.png"
    },
    {
      "line": 298,
      "value": "Sammyni Fattini"
    },
    {
      "line": 299,
      "value": "Sammyni Spyderini"
    },
    {
      "line": 299,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1f/Sammyni_Spyderini.png"
    },
    {
      "line": 300,
      "value": "Sammyni Truckini"
    },
    {
      "line": 300,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/76/Sammyni_Truckini.png"
    },
    {
      "line": 301,
      "value": "Sand Sand Sand"
    },
    {
      "line": 301,
      "value": "https://loggercreate.xyz/brainrot-thumbs/sand_sand_sand.png"
    },
    {
      "line": 302,
      "value": "Santa Hotspot"
    },
    {
      "line": 302,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4d/Santa_Hotspot.png"
    },
    {
      "line": 303,
      "value": "Santteo"
    },
    {
      "line": 303,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c8/Santteo.png"
    },
    {
      "line": 304,
      "value": "Scorpino Coasterino"
    },
    {
      "line": 304,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/88/Scorpino_Coasterino.png"
    },
    {
      "line": 305,
      "value": "Serafinna Medusella"
    },
    {
      "line": 305,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2d/Serafinna_Medusella.png"
    },
    {
      "line": 306,
      "value": "Signore Carapace"
    },
    {
      "line": 306,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4a/Default_Signore_Carapace.png"
    },
    {
      "line": 307,
      "value": "Skibidi Toilet"
    },
    {
      "line": 307,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a7/Default_Skibidi_Toilet.png"
    },
    {
      "line": 308,
      "value": "Snailo Clovero"
    },
    {
      "line": 308,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ae/Snailo_Clovero.png"
    },
    {
      "line": 309,
      "value": "Spaghetti Tualetti"
    },
    {
      "line": 309,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ce/Spaghetti_Tualetti.png"
    },
    {
      "line": 310,
      "value": "Spinny Hammy"
    },
    {
      "line": 310,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cb/Spinny_Hammy.png"
    },
    {
      "line": 311,
      "value": "Spooky and Pumpky"
    },
    {
      "line": 311,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/3e/Spooky_and_Pumpky.png"
    },
    {
      "line": 312,
      "value": "Steakini Fattini"
    },
    {
      "line": 312,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9e/Steakini_Fattini.png"
    },
    {
      "line": 313,
      "value": "Strawberrita"
    },
    {
      "line": 313,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a5/Strawberrita.png"
    },
    {
      "line": 314,
      "value": "Strawberry Elephant"
    },
    {
      "line": 314,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7b/Strawberry_Elephant.png"
    },
    {
      "line": 315,
      "value": "Swag Soda"
    },
    {
      "line": 315,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9f/Swag_Soda.png"
    },
    {
      "line": 316,
      "value": "Swaggy Bros"
    },
    {
      "line": 316,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/85/Swaggy_Bros.png"
    },
    {
      "line": 317,
      "value": "Syrup Samurai"
    },
    {
      "line": 317,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7c/Syrup_Samurai.png"
    },
    {
      "line": 318,
      "value": "Tacorillo Crocodillo"
    },
    {
      "line": 318,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b9/Tacorillo_Crocodillo.png"
    },
    {
      "line": 319,
      "value": "Tacorita Bicicleta"
    },
    {
      "line": 319,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9d/Tacorita_Bicicleta.png"
    },
    {
      "line": 320,
      "value": "Tacoturbo Tacorito"
    },
    {
      "line": 320,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a3/Tacoturbo_Tacorito.png"
    },
    {
      "line": 321,
      "value": "Tang Tang Keletang"
    },
    {
      "line": 321,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/55/Tang_Tang_Keletang.png"
    },
    {
      "line": 322,
      "value": "Telemorte"
    },
    {
      "line": 322,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/20/Telemorte.png"
    },
    {
      "line": 323,
      "value": "Tictac Sahur"
    },
    {
      "line": 323,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6f/Time_moving_slow.png"
    },
    {
      "line": 324,
      "value": "Tirilikalika Tirilikalako"
    },
    {
      "line": 324,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1f/Tirilikalika_Tirilikalako.png"
    },
    {
      "line": 325,
      "value": "To To To Sahur"
    },
    {
      "line": 325,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e7/To_to_to_Sahur.png"
    },
    {
      "line": 326,
      "value": "Torrtuginni Dragonfrutini"
    },
    {
      "line": 326,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7f/Torrtuginni_Dragonfrutini.png"
    },
    {
      "line": 327,
      "value": "Tralaledon"
    },
    {
      "line": 327,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/34/Tralaledon.png"
    },
    {
      "line": 328,
      "value": "Trenostruzzo Turbo 4000"
    },
    {
      "line": 328,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7f/Trenostruzzo_Turbo_4000.png"
    },
    {
      "line": 329,
      "value": "Triplito Tralaleritos"
    },
    {
      "line": 329,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9b/Triplito_Tralaleritos.png"
    },
    {
      "line": 330,
      "value": "Tuff Toucan"
    },
    {
      "line": 330,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/3e/TuffToucan.png"
    },
    {
      "line": 331,
      "value": "Tung Tung Tung Sahur"
    },
    {
      "line": 331,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e3/Tung_Tung_Tung_Sahur.png"
    },
    {
      "line": 332,
      "value": "Ventoliero Pavonero"
    },
    {
      "line": 332,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e5/Pavoneroventoliero.png"
    },
    {
      "line": 333,
      "value": "Venuspino"
    },
    {
      "line": 333,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0c/Venuspino.png"
    },
    {
      "line": 334,
      "value": "Vulturino Skeletono"
    },
    {
      "line": 334,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e0/Vulturino.png"
    },
    {
      "line": 335,
      "value": "W or L"
    },
    {
      "line": 335,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/28/Win_Or_Lose.png"
    },
    {
      "line": 336,
      "value": "Yetimatic"
    },
    {
      "line": 336,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ea/Yetimatic.png"
    },
    {
      "line": 337,
      "value": "Zombie Tralala"
    },
    {
      "line": 337,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/62/ZombieTralala.png"
    }
  ]
}
```

### src/lib/brainrots.ts

Imports: ./brainrotsExtra ({ EXTRA_BRAINROTS }).

Exports: BRAINROT_ENTRIES (line 354), BRAINROTS (line 355), BRAINROT_GEN (line 356), VISUALS (line 360).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 7,
      "value": "Puppetmaster"
    },
    {
      "line": 8,
      "value": "Scarino Crowino"
    },
    {
      "line": 9,
      "value": "Scorpi Inferni"
    },
    {
      "line": 10,
      "value": "Jacko Jakat"
    },
    {
      "line": 11,
      "value": "Spooky Kart"
    },
    {
      "line": 12,
      "value": "Skul Skuli Skuli"
    },
    {
      "line": 13,
      "value": "Skooter Skelly"
    },
    {
      "line": 14,
      "value": "Money Money Cat"
    },
    {
      "line": 15,
      "value": "Fang Fang Draculang"
    },
    {
      "line": 16,
      "value": "Pum Pum Pum"
    },
    {
      "line": 17,
      "value": "Spooky Spooky Sahur"
    },
    {
      "line": 18,
      "value": "Spooketti Tualetti"
    },
    {
      "line": 19,
      "value": "Co Co Co Sahur"
    },
    {
      "line": 20,
      "value": "Chicken Zombie"
    },
    {
      "line": 21,
      "value": "Skelly and Coffy"
    },
    {
      "line": 22,
      "value": "Candi Corni"
    },
    {
      "line": 23,
      "value": "Grim Cheese"
    },
    {
      "line": 24,
      "value": "Zombie Bowl"
    },
    {
      "line": 25,
      "value": "Bananito Skelito"
    },
    {
      "line": 26,
      "value": "Bat-in-the-Box"
    },
    {
      "line": 27,
      "value": "Boo Boo Rocket"
    },
    {
      "line": 28,
      "value": "Flying Dutchman"
    },
    {
      "line": 29,
      "value": "Dragon Skeletonini"
    },
    {
      "line": 30,
      "value": "Penguino Pumpkino"
    },
    {
      "line": 31,
      "value": "Frostino Vampiro"
    },
    {
      "line": 32,
      "value": "Vampi Ribbitini"
    },
    {
      "line": 33,
      "value": "Mummelo Bandello"
    },
    {
      "line": 34,
      "value": "Mortaruga"
    },
    {
      "line": 35,
      "value": "Los Treaters"
    },
    {
      "line": 36,
      "value": "Fangaro Lupino"
    },
    {
      "line": 37,
      "value": "Oni Oni Panda"
    },
    {
      "line": 38,
      "value": "Sammyni Spookyni"
    },
    {
      "line": 39,
      "value": "Medusini and Demonini"
    },
    {
      "line": 40,
      "value": "Strawberry Elephant"
    },
    {
      "line": 41,
      "value": "Headless Horseman"
    },
    {
      "line": 42,
      "value": "Meowl"
    },
    {
      "line": 43,
      "value": "John Pork"
    },
    {
      "line": 44,
      "value": "Skibidi Toilet"
    },
    {
      "line": 45,
      "value": "Los Dragons"
    },
    {
      "line": 46,
      "value": "Phoenix"
    },
    {
      "line": 47,
      "value": "Griffin"
    },
    {
      "line": 48,
      "value": "Dragon Aquanini"
    },
    {
      "line": 49,
      "value": "Dragon Gingerini"
    },
    {
      "line": 50,
      "value": "Hydra Dragon Cannelloni"
    },
    {
      "line": 51,
      "value": "Plant Bros"
    },
    {
      "line": 52,
      "value": "Signore Carapace"
    },
    {
      "line": 53,
      "value": "Dragon Cannelloni"
    },
    {
      "line": 54,
      "value": "Love Love Bear"
    },
    {
      "line": 55,
      "value": "Moby Bros"
    },
    {
      "line": 56,
      "value": "Hydra Serpent"
    },
    {
      "line": 57,
      "value": "Arcadragon"
    },
    {
      "line": 58,
      "value": "Digi Narwhal"
    },
    {
      "line": 59,
      "value": "Kraken"
    },
    {
      "line": 60,
      "value": "La Supreme Combinasion"
    },
    {
      "line": 61,
      "value": "Elefanto Frigo"
    },
    {
      "line": 62,
      "value": "Hydra Bunny"
    },
    {
      "line": 63,
      "value": "Celestial Pegasus"
    },
    {
      "line": 64,
      "value": "Cerberus"
    },
    {
      "line": 65,
      "value": "Jelly Moby"
    },
    {
      "line": 66,
      "value": "Venuspino"
    },
    {
      "line": 67,
      "value": "Bumbatron"
    },
    {
      "line": 68,
      "value": "Bunny and Eggy"
    },
    {
      "line": 69,
      "value": "Popcuru and Fizzuru"
    },
    {
      "line": 70,
      "value": "La Breakfast Combinasion"
    },
    {
      "line": 71,
      "value": "Rosey and Teddy"
    },
    {
      "line": 72,
      "value": "Capitano Moby"
    },
    {
      "line": 73,
      "value": "Cooki and Milki"
    },
    {
      "line": 74,
      "value": "Orchidox"
    },
    {
      "line": 75,
      "value": "Burguro And Fryuro"
    },
    {
      "line": 76,
      "value": "Los Secret Combinasionas"
    },
    {
      "line": 77,
      "value": "Ketupat Bros"
    },
    {
      "line": 78,
      "value": "Reinito Sleighito"
    },
    {
      "line": 79,
      "value": "Fortunu and Cashuru"
    },
    {
      "line": 80,
      "value": "Los Amigos"
    },
    {
      "line": 81,
      "value": "Pizza and Ranch"
    },
    {
      "line": 82,
      "value": "Antonio"
    },
    {
      "line": 83,
      "value": "La Secret Combinasion"
    },
    {
      "line": 84,
      "value": "Pancake and Syrup"
    },
    {
      "line": 85,
      "value": "Fishino Clownino"
    },
    {
      "line": 86,
      "value": "Draculino"
    },
    {
      "line": 87,
      "value": "Foxini Lanternini"
    },
    {
      "line": 88,
      "value": "Kalika Bros"
    },
    {
      "line": 89,
      "value": "Los Sekolahs"
    },
    {
      "line": 90,
      "value": "Sammyni Truckini"
    },
    {
      "line": 91,
      "value": "Cash or Card"
    },
    {
      "line": 92,
      "value": "Fragrama and Chocrama"
    },
    {
      "line": 93,
      "value": "La Casa Boo"
    },
    {
      "line": 94,
      "value": "La Fuse Machine"
    },
    {
      "line": 95,
      "value": "Los Admins"
    },
    {
      "line": 96,
      "value": "Duggy Bros"
    },
    {
      "line": 97,
      "value": "La Food Combinasion"
    },
    {
      "line": 98,
      "value": "Yetimatic"
    },
    {
      "line": 99,
      "value": "Gold and Diamond"
    },
    {
      "line": 100,
      "value": "S'more Serat"
    },
    {
      "line": 101,
      "value": "Sammyni Cakini"
    },
    {
      "line": 102,
      "value": "Boppin Bunny"
    },
    {
      "line": 103,
      "value": "Spooky and Pumpky"
    },
    {
      "line": 104,
      "value": "Cangurato Gelato"
    },
    {
      "line": 105,
      "value": "Ginger Gerat"
    },
    {
      "line": 106,
      "value": "La Craft Machine"
    },
    {
      "line": 107,
      "value": "La Ginger Sekolah"
    },
    {
      "line": 108,
      "value": "Los Chillis"
    },
    {
      "line": 109,
      "value": "Los Hackers"
    },
    {
      "line": 110,
      "value": "Bearito Cabinito"
    },
    {
      "line": 111,
      "value": "Capitano Americano"
    },
    {
      "line": 112,
      "value": "Rubiko and Kubiko"
    },
    {
      "line": 113,
      "value": "Examen Bros"
    },
    {
      "line": 114,
      "value": "Los Spaghettis"
    },
    {
      "line": 115,
      "value": "Rubrikiko"
    },
    {
      "line": 116,
      "value": "Sammyni Fattini"
    },
    {
      "line": 117,
      "value": "Festive 67"
    },
    {
      "line": 118,
      "value": "Guest 666"
    },
    {
      "line": 119,
      "value": "Quackini Snackini"
    },
    {
      "line": 120,
      "value": "Queen Bee"
    },
    {
      "line": 121,
      "value": "Ventoliero Pavonero"
    },
    {
      "line": 122,
      "value": "Grabatron"
    },
    {
      "line": 123,
      "value": "Pop Pop Petalini"
    },
    {
      "line": 124,
      "value": "Cloverat Clapat"
    },
    {
      "line": 125,
      "value": "La Summer Grande"
    },
    {
      "line": 126,
      "value": "Los Tictacs"
    },
    {
      "line": 127,
      "value": "Spaghetti Tualetti"
    },
    {
      "line": 128,
      "value": "Candini Fluffini"
    },
    {
      "line": 129,
      "value": "Caylusaurus"
    },
    {
      "line": 130,
      "value": "Hopilikalika Hopilikalako"
    },
    {
      "line": 131,
      "value": "La Easter Grande"
    },
    {
      "line": 132,
      "value": "Polaroidini"
    },
    {
      "line": 133,
      "value": "Steakini Fattini"
    },
    {
      "line": 134,
      "value": "Garama and Madundung"
    },
    {
      "line": 135,
      "value": "La Anniversary Grande"
    },
    {
      "line": 136,
      "value": "Nacho Spyder"
    },
    {
      "line": 137,
      "value": "Rosetti Tualetti"
    },
    {
      "line": 138,
      "value": "Chicli Chicla"
    },
    {
      "line": 139,
      "value": "Nachorilla"
    },
    {
      "line": 140,
      "value": "Scorpino Coasterino"
    },
    {
      "line": 141,
      "value": "Money Money Bros"
    },
    {
      "line": 142,
      "value": "Gold Gold Gold"
    },
    {
      "line": 143,
      "value": "Jolly Jolly Sahur"
    },
    {
      "line": 144,
      "value": "Lavadorito Spinito"
    },
    {
      "line": 145,
      "value": "Gym Bros"
    },
    {
      "line": 146,
      "value": "Ketchuru and Musturu"
    },
    {
      "line": 147,
      "value": "Los Tangcitos"
    },
    {
      "line": 148,
      "value": "Rico Dinero"
    },
    {
      "line": 149,
      "value": "Tirilikalika Tirilikalako"
    },
    {
      "line": 150,
      "value": "La Lucky Grande"
    },
    {
      "line": 151,
      "value": "La Romantic Grande"
    },
    {
      "line": 152,
      "value": "Los Puggies"
    },
    {
      "line": 153,
      "value": "Orcaledon"
    },
    {
      "line": 154,
      "value": "Swaggy Bros"
    },
    {
      "line": 155,
      "value": "Tictac Sahur"
    },
    {
      "line": 156,
      "value": "Dug Dug Dug"
    },
    {
      "line": 157,
      "value": "Ketupat Kepat"
    },
    {
      "line": 158,
      "value": "La Taco Combinasion"
    },
    {
      "line": 159,
      "value": "Coco and Mango"
    },
    {
      "line": 160,
      "value": "Tang Tang Keletang"
    },
    {
      "line": 161,
      "value": "Abyssaloco"
    },
    {
      "line": 162,
      "value": "Esok Goala"
    },
    {
      "line": 163,
      "value": "Fragola La La La"
    },
    {
      "line": 164,
      "value": "Lovin Rose"
    },
    {
      "line": 165,
      "value": "Noo my examine"
    },
    {
      "line": 166,
      "value": "Bufalino Boomberino"
    },
    {
      "line": 167,
      "value": "Honey Honey Bear"
    },
    {
      "line": 168,
      "value": "Los Tacoritas"
    },
    {
      "line": 169,
      "value": "Eviledon"
    },
    {
      "line": 170,
      "value": "Los Primos"
    },
    {
      "line": 171,
      "value": "Esok Sekolah"
    },
    {
      "line": 172,
      "value": "La Jolly Grande"
    },
    {
      "line": 173,
      "value": "Los Cupids"
    },
    {
      "line": 174,
      "value": "Los Mariachis"
    },
    {
      "line": 175,
      "value": "Sand Sand Sand"
    },
    {
      "line": 176,
      "value": "W or L"
    },
    {
      "line": 177,
      "value": "Globa Steppa"
    },
    {
      "line": 178,
      "value": "Gobblino Uniciclino"
    },
    {
      "line": 179,
      "value": "Noodle Noodle Poodle"
    },
    {
      "line": 180,
      "value": "Tralaledon"
    },
    {
      "line": 181,
      "value": "Mieteteira Bicicleteira"
    },
    {
      "line": 182,
      "value": "Tacoturbo Tacorito"
    },
    {
      "line": 183,
      "value": "Tuff Toucan"
    },
    {
      "line": 184,
      "value": "Chillin Chili"
    },
    {
      "line": 185,
      "value": "Chipso and Queso"
    },
    {
      "line": 186,
      "value": "Money Money Reindeer"
    },
    {
      "line": 187,
      "value": "La Spooky Grande"
    },
    {
      "line": 188,
      "value": "Bacuru and Egguru"
    },
    {
      "line": 189,
      "value": "Los Bros"
    },
    {
      "line": 190,
      "value": "La Extinct Grande"
    },
    {
      "line": 191,
      "value": "Los Candies"
    },
    {
      "line": 192,
      "value": "Los Fruits"
    },
    {
      "line": 193,
      "value": "Celularcini Viciosini"
    },
    {
      "line": 194,
      "value": "Los 67"
    },
    {
      "line": 195,
      "value": "Capitano Gullini"
    },
    {
      "line": 196,
      "value": "Los Mobilis"
    },
    {
      "line": 197,
      "value": "Churrito Bunnito"
    },
    {
      "line": 198,
      "value": "Money Money Puggy"
    },
    {
      "line": 199,
      "value": "Cigno Fulgoro"
    },
    {
      "line": 200,
      "value": "Los Hotspotsitos"
    },
    {
      "line": 201,
      "value": "Los Jolly Combinasionas"
    },
    {
      "line": 202,
      "value": "Los Spooky Combinasionas"
    },
    {
      "line": 203,
      "value": "Chicleteira Champeona"
    },
    {
      "line": 204,
      "value": "Los Planitos"
    },
    {
      "line": 205,
      "value": "Snailo Clovero"
    },
    {
      "line": 206,
      "value": "Deputy Leopard"
    },
    {
      "line": 207,
      "value": "Girafini Raftini"
    },
    {
      "line": 208,
      "value": "Chicleteira Cupideira"
    },
    {
      "line": 209,
      "value": "DJ Panda"
    },
    {
      "line": 210,
      "value": "Las Sis"
    },
    {
      "line": 211,
      "value": "Camera Ramena"
    },
    {
      "line": 212,
      "value": "Spinny Hammy"
    },
    {
      "line": 213,
      "value": "Los Sweethearts"
    },
    {
      "line": 214,
      "value": "Motorino Bumbino"
    },
    {
      "line": 215,
      "value": "Tacorita Bicicleta"
    },
    {
      "line": 216,
      "value": "Baskito"
    },
    {
      "line": 217,
      "value": "Chicleteira Surfeiteira"
    },
    {
      "line": 218,
      "value": "Bananito"
    },
    {
      "line": 219,
      "value": "Chicleteira Noelteira"
    },
    {
      "line": 220,
      "value": "Los Combinasionas"
    },
    {
      "line": 221,
      "value": "Nuclearo Dinossauro"
    },
    {
      "line": 222,
      "value": "Chimnino"
    },
    {
      "line": 223,
      "value": "Noo My Gold"
    },
    {
      "line": 224,
      "value": "Noo My Heart"
    },
    {
      "line": 225,
      "value": "Swag Soda"
    },
    {
      "line": 226,
      "value": "Mariachi Corazoni"
    },
    {
      "line": 227,
      "value": "Pogo Pogo Penguin"
    },
    {
      "line": 228,
      "value": "Tacorillo Crocodillo"
    },
    {
      "line": 229,
      "value": "Conetto Morsetto"
    },
    {
      "line": 230,
      "value": "La Grande Combinasion"
    },
    {
      "line": 231,
      "value": "Los 25"
    },
    {
      "line": 232,
      "value": "Los Burritos"
    },
    {
      "line": 233,
      "value": "67"
    },
    {
      "line": 234,
      "value": "Donkeyturbo Express"
    },
    {
      "line": 235,
      "value": "John Doe"
    },
    {
      "line": 236,
      "value": "Burrito Bat"
    },
    {
      "line": 237,
      "value": "Los Chicleteiras"
    },
    {
      "line": 238,
      "value": "Syrup Samurai"
    },
    {
      "line": 239,
      "value": "Los Mi Gatitos"
    },
    {
      "line": 240,
      "value": "Strawberrita"
    },
    {
      "line": 241,
      "value": "Rang Ring Bus"
    },
    {
      "line": 242,
      "value": "Los Nooo My Hotspotsitos"
    },
    {
      "line": 243,
      "value": "Serafinna Medusella"
    },
    {
      "line": 244,
      "value": "Arcadopus"
    },
    {
      "line": 245,
      "value": "Noo My Candy"
    },
    {
      "line": 246,
      "value": "Los Quesadillas"
    },
    {
      "line": 247,
      "value": "Los Bunitos"
    },
    {
      "line": 248,
      "value": "Burrito Bandito"
    },
    {
      "line": 249,
      "value": "Chicleteirina Bicicleteirina"
    },
    {
      "line": 250,
      "value": "Chill Puppy"
    },
    {
      "line": 251,
      "value": "Granny"
    },
    {
      "line": 252,
      "value": "4th Bros"
    },
    {
      "line": 253,
      "value": "Luck Luck Luck Sahur"
    },
    {
      "line": 254,
      "value": "Brunito Marsito"
    },
    {
      "line": 255,
      "value": "Chicleteira Bicicleteira"
    },
    {
      "line": 256,
      "value": "Cupid Hotspot"
    },
    {
      "line": 257,
      "value": "Eid Eid Eid Sahur"
    },
    {
      "line": 258,
      "value": "Quesadillo Vampiro"
    },
    {
      "line": 259,
      "value": "Ho Ho Ho Sahur"
    },
    {
      "line": 260,
      "value": "Mi Gatito"
    },
    {
      "line": 261,
      "value": "Octoball"
    },
    {
      "line": 262,
      "value": "Cupid Cupid Sahur"
    },
    {
      "line": 263,
      "value": "Rosatops Triceratino"
    },
    {
      "line": 264,
      "value": "Bunito Bunito Spinito"
    },
    {
      "line": 265,
      "value": "Naughty Naughty"
    },
    {
      "line": 266,
      "value": "Pot Pumpkin"
    },
    {
      "line": 267,
      "value": "Quesadilla Crocodila"
    },
    {
      "line": 268,
      "value": "Horegini Boom"
    },
    {
      "line": 269,
      "value": "Santa Hotspot"
    },
    {
      "line": 270,
      "value": "25"
    },
    {
      "line": 271,
      "value": "Glaciator"
    },
    {
      "line": 272,
      "value": "Pirulitoita Bicicleteira"
    },
    {
      "line": 273,
      "value": "Pot Hotspot"
    },
    {
      "line": 274,
      "value": "Bunny Bunny Bunny Sahur"
    },
    {
      "line": 275,
      "value": "To To To Sahur"
    },
    {
      "line": 276,
      "value": "La Sahur Combinasion"
    },
    {
      "line": 277,
      "value": "List List List Sahur"
    },
    {
      "line": 278,
      "value": "Telemorte"
    },
    {
      "line": 279,
      "value": "Berryno"
    },
    {
      "line": 280,
      "value": "Bunnyman"
    },
    {
      "line": 281,
      "value": "Los Jobcitos"
    },
    {
      "line": 282,
      "value": "Nooo My Hotspot"
    },
    {
      "line": 283,
      "value": "Tung Tung Tung Sahur"
    },
    {
      "line": 284,
      "value": "Cuadramat and Pakrahmatmamat"
    },
    {
      "line": 285,
      "value": "Easter Easter Easter Sahur"
    },
    {
      "line": 286,
      "value": "Los Cucarachas"
    },
    {
      "line": 287,
      "value": "1x1x1x1"
    },
    {
      "line": 288,
      "value": "La Vacca Lepre Lepreino"
    },
    {
      "line": 289,
      "value": "Graipuss Medussi"
    },
    {
      "line": 290,
      "value": "Love Love Love Sahur"
    },
    {
      "line": 291,
      "value": "Perrito Burrito"
    },
    {
      "line": 292,
      "value": "Giftini Spyderini"
    },
    {
      "line": 293,
      "value": "GOAT"
    },
    {
      "line": 294,
      "value": "Paradiso Axolottino"
    },
    {
      "line": 295,
      "value": "Trickolino"
    },
    {
      "line": 296,
      "value": "Triplito Tralaleritos"
    },
    {
      "line": 297,
      "value": "Buntteo"
    },
    {
      "line": 298,
      "value": "La Vacca Jacko Linterino"
    },
    {
      "line": 299,
      "value": "Fishboard"
    },
    {
      "line": 300,
      "value": "Santteo"
    },
    {
      "line": 301,
      "value": "Las Vaquitas Saturnitas"
    },
    {
      "line": 302,
      "value": "Los Karkeritos"
    },
    {
      "line": 303,
      "value": "Karker Sahur"
    },
    {
      "line": 304,
      "value": "Frankentteo"
    },
    {
      "line": 305,
      "value": "Job Job Job Sahur"
    },
    {
      "line": 306,
      "value": "Los Trios"
    },
    {
      "line": 307,
      "value": "Las Tralaleritas"
    },
    {
      "line": 308,
      "value": "Pumpkini Spyderini"
    },
    {
      "line": 309,
      "value": "Rocco Disco"
    },
    {
      "line": 310,
      "value": "Extinct Matteo"
    },
    {
      "line": 311,
      "value": "La Karkerkar Combinasion"
    },
    {
      "line": 312,
      "value": "La Vacca Prese Presente"
    },
    {
      "line": 313,
      "value": "Reindeer Tralala"
    },
    {
      "line": 314,
      "value": "Guerriro Digitale"
    },
    {
      "line": 315,
      "value": "Boatito Auratito"
    },
    {
      "line": 316,
      "value": "Los Tortus"
    },
    {
      "line": 317,
      "value": "Los Tralaleritos"
    },
    {
      "line": 318,
      "value": "Vulturino Skeletono"
    },
    {
      "line": 319,
      "value": "Zombie Tralala"
    },
    {
      "line": 320,
      "value": "La Cucaracha"
    },
    {
      "line": 321,
      "value": "Extinct Tralalero"
    },
    {
      "line": 322,
      "value": "Agarrini la Palini"
    },
    {
      "line": 323,
      "value": "Los Spyderinis"
    },
    {
      "line": 324,
      "value": "Chachechi"
    },
    {
      "line": 325,
      "value": "Dul Dul Dul"
    },
    {
      "line": 326,
      "value": "Torrtuginni Dragonfrutini"
    },
    {
      "line": 327,
      "value": "Trenostruzzo Turbo 4000"
    },
    {
      "line": 328,
      "value": "Bisonte Giuppitere"
    },
    {
      "line": 329,
      "value": "Karkerkar Kurkur"
    },
    {
      "line": 330,
      "value": "La Vacca Saturno Saturnita"
    },
    {
      "line": 331,
      "value": "Los Matteos"
    },
    {
      "line": 332,
      "value": "Sammyni Spyderini"
    },
    {
      "line": 333,
      "value": "Jackorilla"
    },
    {
      "line": 334,
      "value": "Ginger Cisterna"
    },
    {
      "line": 335,
      "value": "Centrucci Nuclucci"
    },
    {
      "line": 336,
      "value": "Rhino Helicopterino"
    },
    {
      "line": 337,
      "value": "Gorillo Subwoofero"
    },
    {
      "line": 340,
      "value": "./brainrotsExtra"
    },
    {
      "line": 360,
      "value": "Custom"
    },
    {
      "line": 360,
      "value": "Dupe"
    },
    {
      "line": 360,
      "value": "Freeze Trade"
    },
    {
      "line": 360,
      "value": "Duels"
    }
  ]
}
```

### src/lib/brainrotsExtra.ts

Imports: ./brainrots (type { BrainrotEntry }).

Exports: EXTRA_BRAINROTS (line 3), EXTRA_ICONS (line 293).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 2,
      "value": "./brainrots"
    },
    {
      "line": 4,
      "value": "Alessio"
    },
    {
      "line": 5,
      "value": "Anpali Babel"
    },
    {
      "line": 6,
      "value": "Appelini"
    },
    {
      "line": 7,
      "value": "Aquanaut"
    },
    {
      "line": 8,
      "value": "Aquarino"
    },
    {
      "line": 9,
      "value": "Arca Bros"
    },
    {
      "line": 10,
      "value": "Astrolero Cervalero"
    },
    {
      "line": 11,
      "value": "Avocadini Antilopini"
    },
    {
      "line": 12,
      "value": "Avocadini Guffo"
    },
    {
      "line": 13,
      "value": "Avocadorilla"
    },
    {
      "line": 14,
      "value": "Ballerina Cappuccina"
    },
    {
      "line": 15,
      "value": "Ballerina Peppermintina"
    },
    {
      "line": 16,
      "value": "Ballerino Lololo"
    },
    {
      "line": 17,
      "value": "Bambini Crostini"
    },
    {
      "line": 18,
      "value": "Bambu Bambu Sahur"
    },
    {
      "line": 19,
      "value": "Bananita Dolphinita"
    },
    {
      "line": 20,
      "value": "Bananito Bandito"
    },
    {
      "line": 21,
      "value": "Bananito Skelito"
    },
    {
      "line": 22,
      "value": "Bandito Axolito"
    },
    {
      "line": 23,
      "value": "Bandito Bobritto"
    },
    {
      "line": 24,
      "value": "Bat-in-the-Box"
    },
    {
      "line": 25,
      "value": "Beavo Potto"
    },
    {
      "line": 26,
      "value": "Bee Loco"
    },
    {
      "line": 27,
      "value": "Belula Beluga"
    },
    {
      "line": 28,
      "value": "Berenjello Angello"
    },
    {
      "line": 29,
      "value": "Blackhole Goat"
    },
    {
      "line": 30,
      "value": "Blueberrinni Octopusini"
    },
    {
      "line": 31,
      "value": "Boba Panda"
    },
    {
      "line": 32,
      "value": "Bombardini Tortinii"
    },
    {
      "line": 33,
      "value": "Bombardiro Crocodilo"
    },
    {
      "line": 34,
      "value": "Bombardiro Vaccariro"
    },
    {
      "line": 35,
      "value": "Bombombini Gusini"
    },
    {
      "line": 36,
      "value": "Boneca Ambalabu"
    },
    {
      "line": 37,
      "value": "Boo Boo Rocket"
    },
    {
      "line": 38,
      "value": "Brasilini Berimbini"
    },
    {
      "line": 39,
      "value": "Brr Brr Patapim"
    },
    {
      "line": 40,
      "value": "Brr es Teh Patipum"
    },
    {
      "line": 41,
      "value": "Brri Brri Bicus Dicus Bombicus"
    },
    {
      "line": 42,
      "value": "Brutto Gialutto"
    },
    {
      "line": 43,
      "value": "Bucketoro"
    },
    {
      "line": 44,
      "value": "Buho de Fuego"
    },
    {
      "line": 45,
      "value": "Buho de Noelo"
    },
    {
      "line": 46,
      "value": "Buho de Volto"
    },
    {
      "line": 47,
      "value": "Buho del Cielo"
    },
    {
      "line": 48,
      "value": "Bulbito Bandito Traktorito"
    },
    {
      "line": 49,
      "value": "Bunny Tralala"
    },
    {
      "line": 50,
      "value": "Burbaloni Loliloli"
    },
    {
      "line": 51,
      "value": "Cacasito Satalito"
    },
    {
      "line": 52,
      "value": "Cachorrito Melonito"
    },
    {
      "line": 53,
      "value": "Cacto Hipopotamo"
    },
    {
      "line": 54,
      "value": "Candi Corni"
    },
    {
      "line": 55,
      "value": "Capi Taco"
    },
    {
      "line": 56,
      "value": "Capibaro Celestino"
    },
    {
      "line": 57,
      "value": "Cappuccino Assassino"
    },
    {
      "line": 58,
      "value": "Cappuccino Clownino"
    },
    {
      "line": 59,
      "value": "Caramello Filtrello"
    },
    {
      "line": 60,
      "value": "Carloo"
    },
    {
      "line": 61,
      "value": "Carrotini Brainini"
    },
    {
      "line": 62,
      "value": "Cavallo Virtuoso"
    },
    {
      "line": 63,
      "value": "Chef Crabracadabra"
    },
    {
      "line": 64,
      "value": "Chicken Zombie"
    },
    {
      "line": 65,
      "value": "Chihuanini Taconini"
    },
    {
      "line": 66,
      "value": "Chimpanzini Bananini"
    },
    {
      "line": 67,
      "value": "Chimpanzini Spiderini"
    },
    {
      "line": 68,
      "value": "Chocco Bunny"
    },
    {
      "line": 69,
      "value": "Chrismasmamat"
    },
    {
      "line": 70,
      "value": "Clickerino Crabo"
    },
    {
      "line": 71,
      "value": "Clovkur Kurkur"
    },
    {
      "line": 72,
      "value": "Co Co Co Sahur"
    },
    {
      "line": 73,
      "value": "Cobra Gelato"
    },
    {
      "line": 74,
      "value": "Cocoa Assassino"
    },
    {
      "line": 75,
      "value": "Cocofanto Elefanto"
    },
    {
      "line": 76,
      "value": "Cocosini Mama"
    },
    {
      "line": 77,
      "value": "Cocoteddy"
    },
    {
      "line": 78,
      "value": "Coffin Tung Tung Tung Sahur"
    },
    {
      "line": 79,
      "value": "Cola Cat"
    },
    {
      "line": 80,
      "value": "Corn Corn Corn Sahur"
    },
    {
      "line": 81,
      "value": "Crabbo Limonetta"
    },
    {
      "line": 82,
      "value": "Craburger"
    },
    {
      "line": 83,
      "value": "Cupcake Koala"
    },
    {
      "line": 84,
      "value": "Divino Platypio"
    },
    {
      "line": 85,
      "value": "Doi Doi Do"
    },
    {
      "line": 86,
      "value": "Dolphini Jetskini"
    },
    {
      "line": 87,
      "value": "Dragon Skeletonini"
    },
    {
      "line": 88,
      "value": "Dug dug dug"
    },
    {
      "line": 89,
      "value": "Dumborino Miracello"
    },
    {
      "line": 90,
      "value": "Eggdin Egg Egg Dun"
    },
    {
      "line": 91,
      "value": "Electro Quacko"
    },
    {
      "line": 92,
      "value": "Espresso Signora"
    },
    {
      "line": 93,
      "value": "Extinct Ballerina"
    },
    {
      "line": 94,
      "value": "Fangaro Lupino"
    },
    {
      "line": 95,
      "value": "Fizzy Soda"
    },
    {
      "line": 96,
      "value": "Flancito"
    },
    {
      "line": 97,
      "value": "Flipa Sandala"
    },
    {
      "line": 98,
      "value": "Flippo Marino"
    },
    {
      "line": 99,
      "value": "Fluriflura"
    },
    {
      "line": 100,
      "value": "Flying Dutchman"
    },
    {
      "line": 101,
      "value": "Frigo Camelo"
    },
    {
      "line": 102,
      "value": "Frio Ninja"
    },
    {
      "line": 103,
      "value": "Frogato Pirato"
    },
    {
      "line": 104,
      "value": "Frogo Elfo"
    },
    {
      "line": 105,
      "value": "Frostino Vampiro"
    },
    {
      "line": 106,
      "value": "Frullato Framingo"
    },
    {
      "line": 107,
      "value": "Futbolini Skatini"
    },
    {
      "line": 108,
      "value": "Ganganzelli Trulala"
    },
    {
      "line": 109,
      "value": "Gangster Footera"
    },
    {
      "line": 110,
      "value": "Gato Celesto"
    },
    {
      "line": 111,
      "value": "Gattatino Neonino"
    },
    {
      "line": 112,
      "value": "Gattatino Nyanino"
    },
    {
      "line": 113,
      "value": "Gattino Hydrantino"
    },
    {
      "line": 114,
      "value": "Gattito Tacoto"
    },
    {
      "line": 115,
      "value": "Gelatina Volatina"
    },
    {
      "line": 116,
      "value": "Gelato Lumacho"
    },
    {
      "line": 117,
      "value": "Ginger Globo"
    },
    {
      "line": 118,
      "value": "Girafa Celestre"
    },
    {
      "line": 119,
      "value": "Glorbo Fruttodrillo"
    },
    {
      "line": 120,
      "value": "Gold Elf"
    },
    {
      "line": 121,
      "value": "Gorillo Watermelondrillo"
    },
    {
      "line": 122,
      "value": "Granchiello Spiritell"
    },
    {
      "line": 123,
      "value": "Grim Cheese"
    },
    {
      "line": 124,
      "value": "Gub"
    },
    {
      "line": 125,
      "value": "Harpuccino"
    },
    {
      "line": 126,
      "value": "Hippo Golazo"
    },
    {
      "line": 127,
      "value": "Hippo Jacuzzo"
    },
    {
      "line": 128,
      "value": "Holy Arepa"
    },
    {
      "line": 129,
      "value": "Honey Honey Narwhal"
    },
    {
      "line": 130,
      "value": "Jacko Jack Jack"
    },
    {
      "line": 131,
      "value": "Jacko Spaventosa"
    },
    {
      "line": 132,
      "value": "Jingle Jingle Sahur"
    },
    {
      "line": 133,
      "value": "Karkerheart Luvkur"
    },
    {
      "line": 134,
      "value": "Koala Parabala"
    },
    {
      "line": 135,
      "value": "Krupuk Pagi Pagi"
    },
    {
      "line": 136,
      "value": "Las Capuchinas"
    },
    {
      "line": 137,
      "value": "Lavamanta"
    },
    {
      "line": 138,
      "value": "Lazy Ducky"
    },
    {
      "line": 139,
      "value": "Lemonita Splashita"
    },
    {
      "line": 140,
      "value": "Lerulerulerule"
    },
    {
      "line": 141,
      "value": "Lionel Cactuseli"
    },
    {
      "line": 142,
      "value": "Lionello Casarello"
    },
    {
      "line": 143,
      "value": "Lirilì Larilà"
    },
    {
      "line": 144,
      "value": "Los Bombinitos"
    },
    {
      "line": 145,
      "value": "Los Chihuaninis"
    },
    {
      "line": 146,
      "value": "Los Cornis"
    },
    {
      "line": 147,
      "value": "Los Crocodillitos"
    },
    {
      "line": 148,
      "value": "Los Gattitos"
    },
    {
      "line": 149,
      "value": "Los Noobinis"
    },
    {
      "line": 150,
      "value": "Los Orcalitos"
    },
    {
      "line": 151,
      "value": "Los Sigmas"
    },
    {
      "line": 152,
      "value": "Los Tipi Tacos"
    },
    {
      "line": 153,
      "value": "Los Treaters"
    },
    {
      "line": 154,
      "value": "Los Tungtungtungcitos"
    },
    {
      "line": 155,
      "value": "Lumaca Malefica"
    },
    {
      "line": 156,
      "value": "Luv Luv Luv"
    },
    {
      "line": 157,
      "value": "Magi Ribbitini"
    },
    {
      "line": 158,
      "value": "Malame Amarele"
    },
    {
      "line": 159,
      "value": "Mangolini Parrocini"
    },
    {
      "line": 160,
      "value": "Marino Submarino"
    },
    {
      "line": 161,
      "value": "Mastodontico Telepiedone"
    },
    {
      "line": 162,
      "value": "Medusini and Demonini"
    },
    {
      "line": 163,
      "value": "Money Money Man"
    },
    {
      "line": 164,
      "value": "Mortaruga"
    },
    {
      "line": 165,
      "value": "Mummelo Bandello"
    },
    {
      "line": 166,
      "value": "Mummio Rappitto"
    },
    {
      "line": 167,
      "value": "Mummy Ambalabu"
    },
    {
      "line": 168,
      "value": "Noo La Polizia"
    },
    {
      "line": 169,
      "value": "Noo my Candy"
    },
    {
      "line": 170,
      "value": "Noo my Eggs"
    },
    {
      "line": 171,
      "value": "Noo my Examen"
    },
    {
      "line": 172,
      "value": "Noo my Gold"
    },
    {
      "line": 173,
      "value": "Noo my Heart"
    },
    {
      "line": 174,
      "value": "Noo my Present"
    },
    {
      "line": 175,
      "value": "Noo my Resume"
    },
    {
      "line": 176,
      "value": "Noobini Pizzanini"
    },
    {
      "line": 177,
      "value": "Noobini Santanini"
    },
    {
      "line": 178,
      "value": "Odin Din Din Dun"
    },
    {
      "line": 179,
      "value": "Ombrello Topolino"
    },
    {
      "line": 180,
      "value": "Oni Oni Panda"
    },
    {
      "line": 181,
      "value": "Orangutini Ananassini"
    },
    {
      "line": 182,
      "value": "Orbi Mochi"
    },
    {
      "line": 183,
      "value": "Orcalero Orcala"
    },
    {
      "line": 184,
      "value": "Orcalita Orcala"
    },
    {
      "line": 185,
      "value": "Pakrahmatmamat"
    },
    {
      "line": 186,
      "value": "Pakrahmatmatina"
    },
    {
      "line": 187,
      "value": "Panda Popanda"
    },
    {
      "line": 188,
      "value": "Pandaccini Bananini"
    },
    {
      "line": 189,
      "value": "Pandanini Frostini"
    },
    {
      "line": 190,
      "value": "Patteo"
    },
    {
      "line": 191,
      "value": "Pelican Pachetto"
    },
    {
      "line": 192,
      "value": "Pengolino Nuvoletto"
    },
    {
      "line": 193,
      "value": "Penguin Tree"
    },
    {
      "line": 194,
      "value": "Penguino Cocosino"
    },
    {
      "line": 195,
      "value": "Penguino Pumpkino"
    },
    {
      "line": 196,
      "value": "Perochello Lemonchello"
    },
    {
      "line": 197,
      "value": "Peschito Machito"
    },
    {
      "line": 198,
      "value": "Pi Pi Watermelon"
    },
    {
      "line": 199,
      "value": "Piccione Macchina"
    },
    {
      "line": 200,
      "value": "Piccionetta Machina"
    },
    {
      "line": 201,
      "value": "Pin Pin Pengu"
    },
    {
      "line": 202,
      "value": "Pinealotto Fruttarino"
    },
    {
      "line": 203,
      "value": "Pineaplino"
    },
    {
      "line": 204,
      "value": "Pipi Avocado"
    },
    {
      "line": 205,
      "value": "Pipi Corni"
    },
    {
      "line": 206,
      "value": "Pipi Kiwi"
    },
    {
      "line": 207,
      "value": "Pipi Potato"
    },
    {
      "line": 208,
      "value": "Please my Present"
    },
    {
      "line": 209,
      "value": "Pop Pop Sahur"
    },
    {
      "line": 210,
      "value": "Pretzo Robo"
    },
    {
      "line": 211,
      "value": "Puffaball"
    },
    {
      "line": 212,
      "value": "Puffino Builderino"
    },
    {
      "line": 213,
      "value": "Qamar Camelamp"
    },
    {
      "line": 214,
      "value": "Quackalena"
    },
    {
      "line": 215,
      "value": "Quackula"
    },
    {
      "line": 216,
      "value": "Quivioli Ameleonni"
    },
    {
      "line": 217,
      "value": "Raccooni Jandelini"
    },
    {
      "line": 218,
      "value": "Ranito Pepito"
    },
    {
      "line": 219,
      "value": "Ref Ref Ref Sahur"
    },
    {
      "line": 220,
      "value": "Rexino Ramino"
    },
    {
      "line": 221,
      "value": "Rhino Toasterino"
    },
    {
      "line": 222,
      "value": "Robo Grafito"
    },
    {
      "line": 223,
      "value": "Rockarino Rockara"
    },
    {
      "line": 224,
      "value": "Rocketini Frostini"
    },
    {
      "line": 225,
      "value": "Salamino Penguino"
    },
    {
      "line": 226,
      "value": "Sammyni Spookyni"
    },
    {
      "line": 227,
      "value": "Sealo Regalo"
    },
    {
      "line": 228,
      "value": "Seraphino Gruyero"
    },
    {
      "line": 229,
      "value": "Sigma Boy"
    },
    {
      "line": 230,
      "value": "Sigma Girl"
    },
    {
      "line": 231,
      "value": "Sir Mangus"
    },
    {
      "line": 232,
      "value": "Skelly and Coffy"
    },
    {
      "line": 233,
      "value": "Ski Ski Skunki"
    },
    {
      "line": 234,
      "value": "Skull Skull Skull"
    },
    {
      "line": 235,
      "value": "Slushi Huski"
    },
    {
      "line": 236,
      "value": "Snailenzo"
    },
    {
      "line": 237,
      "value": "Spioniro Golubiro"
    },
    {
      "line": 238,
      "value": "Spongini Quackini"
    },
    {
      "line": 239,
      "value": "Squalanana"
    },
    {
      "line": 240,
      "value": "Statutino Libertino"
    },
    {
      "line": 241,
      "value": "Stoppo Luminino"
    },
    {
      "line": 242,
      "value": "Strawberrelli Flamingelli"
    },
    {
      "line": 243,
      "value": "Sundrilla Sundae"
    },
    {
      "line": 244,
      "value": "Sushi Inu"
    },
    {
      "line": 245,
      "value": "Svinina Bombardino"
    },
    {
      "line": 246,
      "value": "Ta Ta Ta Ta Sahur"
    },
    {
      "line": 247,
      "value": "Talpa Di Fero"
    },
    {
      "line": 248,
      "value": "Tartaragno"
    },
    {
      "line": 249,
      "value": "Tartaruga Cisterna"
    },
    {
      "line": 250,
      "value": "Te Te Te Sahur"
    },
    {
      "line": 251,
      "value": "Tenini Ballini"
    },
    {
      "line": 252,
      "value": "Tentacolo Tecnico"
    },
    {
      "line": 253,
      "value": "Ti Ti Ti Sahur"
    },
    {
      "line": 254,
      "value": "Tic Tic Ribbit"
    },
    {
      "line": 255,
      "value": "Tigrilini Watermelini"
    },
    {
      "line": 256,
      "value": "Tigroligre Frutonni"
    },
    {
      "line": 257,
      "value": "Tim Cheese"
    },
    {
      "line": 258,
      "value": "Tipi Topi Taco"
    },
    {
      "line": 259,
      "value": "To to to Sahur"
    },
    {
      "line": 260,
      "value": "Tob Tobi Tobi"
    },
    {
      "line": 261,
      "value": "Toiletto Focaccino"
    },
    {
      "line": 262,
      "value": "Tootini Shrimpini"
    },
    {
      "line": 263,
      "value": "Toro Españolo"
    },
    {
      "line": 264,
      "value": "Tortuginni Sandcastlini"
    },
    {
      "line": 265,
      "value": "Tosto Dino"
    },
    {
      "line": 266,
      "value": "Tracoducotulu Delapeladustuz"
    },
    {
      "line": 267,
      "value": "Tractoro Dinosauro"
    },
    {
      "line": 268,
      "value": "Tralalero Tralala"
    },
    {
      "line": 269,
      "value": "Tralalita Tralala"
    },
    {
      "line": 270,
      "value": "Tree Tree Tree Sahur"
    },
    {
      "line": 271,
      "value": "Trenostruzzo Turbo 3000"
    },
    {
      "line": 272,
      "value": "Trenotubo Axolotrico 9000"
    },
    {
      "line": 273,
      "value": "Tric Trac Baraboom"
    },
    {
      "line": 274,
      "value": "Trippi Troppi"
    },
    {
      "line": 275,
      "value": "Trippi Troppi Troppa Trippa"
    },
    {
      "line": 276,
      "value": "Trulimero Trulicina"
    },
    {
      "line": 277,
      "value": "Tukanno Bananno"
    },
    {
      "line": 278,
      "value": "Unclito Samito"
    },
    {
      "line": 279,
      "value": "Urubini Flamenguini"
    },
    {
      "line": 280,
      "value": "Vampi Ribbitini"
    },
    {
      "line": 281,
      "value": "Vampira Cappucina"
    },
    {
      "line": 282,
      "value": "Var Var Var"
    },
    {
      "line": 283,
      "value": "Wheelchair Granny"
    },
    {
      "line": 284,
      "value": "Wombo Rollo"
    },
    {
      "line": 285,
      "value": "Yess my Examen"
    },
    {
      "line": 286,
      "value": "Yess my Resume"
    },
    {
      "line": 287,
      "value": "Yeti Claus"
    },
    {
      "line": 288,
      "value": "Zebrino Pianino"
    },
    {
      "line": 289,
      "value": "Zibra Zubra Zibralini"
    },
    {
      "line": 290,
      "value": "Zombie Bowl"
    },
    {
      "line": 294,
      "value": "Alessio"
    },
    {
      "line": 294,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/90/Alessio.png"
    },
    {
      "line": 295,
      "value": "Anpali Babel"
    },
    {
      "line": 295,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6a/Anpali_Babel.png"
    },
    {
      "line": 296,
      "value": "Appelini"
    },
    {
      "line": 296,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/5a/Appelini.png"
    },
    {
      "line": 297,
      "value": "Aquanaut"
    },
    {
      "line": 297,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/86/Astronaut.png"
    },
    {
      "line": 298,
      "value": "Aquarino"
    },
    {
      "line": 298,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/17/Aquarino.png"
    },
    {
      "line": 299,
      "value": "Arca Bros"
    },
    {
      "line": 299,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8e/Arca_Bros.png"
    },
    {
      "line": 300,
      "value": "Astrolero Cervalero"
    },
    {
      "line": 300,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/bc/Astrolero_Cervalero.png"
    },
    {
      "line": 301,
      "value": "Avocadini Antilopini"
    },
    {
      "line": 301,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1a/Avocadini_Antilopini.png"
    },
    {
      "line": 302,
      "value": "Avocadini Guffo"
    },
    {
      "line": 302,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/74/Avocadini_Guffo_Default.png"
    },
    {
      "line": 303,
      "value": "Avocadorilla"
    },
    {
      "line": 303,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/85/Avocadorilla.png"
    },
    {
      "line": 304,
      "value": "Ballerina Cappuccina"
    },
    {
      "line": 304,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6c/Ballerina_Cappuccina.png"
    },
    {
      "line": 305,
      "value": "Ballerina Peppermintina"
    },
    {
      "line": 305,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8e/Ballerina_Peppermintina.png"
    },
    {
      "line": 306,
      "value": "Ballerino Lololo"
    },
    {
      "line": 306,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c9/Ballerinolololo.png"
    },
    {
      "line": 307,
      "value": "Bambini Crostini"
    },
    {
      "line": 307,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/90/Bambini_Crostini.png"
    },
    {
      "line": 308,
      "value": "Bambu Bambu Sahur"
    },
    {
      "line": 308,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/da/Bambu_sahur_full_rost.png"
    },
    {
      "line": 309,
      "value": "Bananita Dolphinita"
    },
    {
      "line": 309,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e4/Bananita_Dolphinita.png"
    },
    {
      "line": 310,
      "value": "Bananito Bandito"
    },
    {
      "line": 310,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d3/Bananito_Bandito_New.png"
    },
    {
      "line": 311,
      "value": "Bananito Skelito"
    },
    {
      "line": 311,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/71/Bananito_Skelito.png"
    },
    {
      "line": 312,
      "value": "Bandito Axolito"
    },
    {
      "line": 312,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/eb/Bandito_Axolito.png"
    },
    {
      "line": 313,
      "value": "Bandito Bobritto"
    },
    {
      "line": 313,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7e/Oi_Oi_Oi.png"
    },
    {
      "line": 314,
      "value": "Bat-in-the-Box"
    },
    {
      "line": 314,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c2/Bat-in-the-Box.png"
    },
    {
      "line": 315,
      "value": "Beavo Potto"
    },
    {
      "line": 315,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0e/Beavo_Potto.png"
    },
    {
      "line": 316,
      "value": "Bee Loco"
    },
    {
      "line": 316,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/41/Bee_Loco.png"
    },
    {
      "line": 317,
      "value": "Belula Beluga"
    },
    {
      "line": 317,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/56/Belulaa.png"
    },
    {
      "line": 318,
      "value": "Berenjello Angello"
    },
    {
      "line": 318,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2b/Berenjello_Angello.png"
    },
    {
      "line": 319,
      "value": "Blackhole Goat"
    },
    {
      "line": 319,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/77/Blackhole_goat.png"
    },
    {
      "line": 320,
      "value": "Blueberrinni Octopusini"
    },
    {
      "line": 320,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/81/Blueberrinni_Octopusini.png"
    },
    {
      "line": 321,
      "value": "Boba Panda"
    },
    {
      "line": 321,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/00/Panda.png"
    },
    {
      "line": 322,
      "value": "Bombardini Tortinii"
    },
    {
      "line": 322,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/44/Bombardini_Tortinii.png"
    },
    {
      "line": 323,
      "value": "Bombardiro Crocodilo"
    },
    {
      "line": 323,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/88/Bombardiro_Crocodilo.png"
    },
    {
      "line": 324,
      "value": "Bombardiro Vaccariro"
    },
    {
      "line": 324,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d0/Bombardiro_Vaccariro.png"
    },
    {
      "line": 325,
      "value": "Bombombini Gusini"
    },
    {
      "line": 325,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e0/Bombombini_Gusini.png"
    },
    {
      "line": 326,
      "value": "Boneca Ambalabu"
    },
    {
      "line": 326,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9c/Boneca_Ambalabu.png"
    },
    {
      "line": 327,
      "value": "Boo Boo Rocket"
    },
    {
      "line": 327,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f5/Boo_Boo_Rocket.png"
    },
    {
      "line": 328,
      "value": "Brasilini Berimbini"
    },
    {
      "line": 328,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/76/BrasiliniBerimbini.png"
    },
    {
      "line": 329,
      "value": "Brr Brr Patapim"
    },
    {
      "line": 329,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6d/Lil_wayne.png"
    },
    {
      "line": 330,
      "value": "Brr es Teh Patipum"
    },
    {
      "line": 330,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/30/Brr_es_Teh_Patipum.png"
    },
    {
      "line": 331,
      "value": "Brri Brri Bicus Dicus Bombicus"
    },
    {
      "line": 331,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4e/Berry_berry_bicus_dickus.png"
    },
    {
      "line": 332,
      "value": "Brutto Gialutto"
    },
    {
      "line": 332,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/64/Brutto_Gialutto_New.png"
    },
    {
      "line": 333,
      "value": "Bucketoro"
    },
    {
      "line": 333,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/52/Bucket.png"
    },
    {
      "line": 334,
      "value": "Buho de Fuego"
    },
    {
      "line": 334,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/99/Buho_De_Fuego.png"
    },
    {
      "line": 335,
      "value": "Buho de Noelo"
    },
    {
      "line": 335,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/68/Buho_De_Nuelo.png"
    },
    {
      "line": 336,
      "value": "Buho de Volto"
    },
    {
      "line": 336,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8b/Buho_de_Volto.png"
    },
    {
      "line": 337,
      "value": "Buho del Cielo"
    },
    {
      "line": 337,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8c/Buho_del_Cielo.png"
    },
    {
      "line": 338,
      "value": "Bulbito Bandito Traktorito"
    },
    {
      "line": 338,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/55/Bulbito_Bandito_Traktorito.png"
    },
    {
      "line": 339,
      "value": "Bunny Tralala"
    },
    {
      "line": 339,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/bc/Bunny_Tralala.png"
    },
    {
      "line": 340,
      "value": "Burbaloni Loliloli"
    },
    {
      "line": 340,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c6/Burbaloni_Loliloli.png"
    },
    {
      "line": 341,
      "value": "Cacasito Satalito"
    },
    {
      "line": 341,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/53/Cacasito_Satalito.png"
    },
    {
      "line": 342,
      "value": "Cachorrito Melonito"
    },
    {
      "line": 342,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ec/Cachorrito_Melonito.png"
    },
    {
      "line": 343,
      "value": "Cacto Hipopotamo"
    },
    {
      "line": 343,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/bf/Cacto_Hipopotamo.png"
    },
    {
      "line": 344,
      "value": "Candi Corni"
    },
    {
      "line": 344,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/59/CandiCorni.png"
    },
    {
      "line": 345,
      "value": "Capi Taco"
    },
    {
      "line": 345,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ac/Capi_Taco.png"
    },
    {
      "line": 346,
      "value": "Capibaro Celestino"
    },
    {
      "line": 346,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d8/Capibaro_Celestino.png"
    },
    {
      "line": 347,
      "value": "Cappuccino Assassino"
    },
    {
      "line": 347,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4e/Cappuccino_Assassino.png"
    },
    {
      "line": 348,
      "value": "Cappuccino Clownino"
    },
    {
      "line": 348,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/73/Cappuccinoclown.png"
    },
    {
      "line": 349,
      "value": "Caramello Filtrello"
    },
    {
      "line": 349,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/da/Caramello_Filtrello.png"
    },
    {
      "line": 350,
      "value": "Carloo"
    },
    {
      "line": 350,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ad/Mateo_fish.png"
    },
    {
      "line": 351,
      "value": "Carrotini Brainini"
    },
    {
      "line": 351,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/93/Carrotini_Brainini.png"
    },
    {
      "line": 352,
      "value": "Cavallo Virtuoso"
    },
    {
      "line": 352,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ca/Cavallo_Virtuoso.png"
    },
    {
      "line": 353,
      "value": "Chef Crabracadabra"
    },
    {
      "line": 353,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/26/Chef_Crabracadabra.png"
    },
    {
      "line": 354,
      "value": "Chicken Zombie"
    },
    {
      "line": 354,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c4/Chicken_Zombie.png"
    },
    {
      "line": 355,
      "value": "Chihuanini Taconini"
    },
    {
      "line": 355,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/83/Chihuanini_Taconini.webp"
    },
    {
      "line": 356,
      "value": "Chimpanzini Bananini"
    },
    {
      "line": 356,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0b/Default_Chimpanzini_Bananini.png"
    },
    {
      "line": 357,
      "value": "Chimpanzini Spiderini"
    },
    {
      "line": 357,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/25/Chimpanzini_Spiderini.png"
    },
    {
      "line": 358,
      "value": "Chocco Bunny"
    },
    {
      "line": 358,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/66/Chocco_Bunny.png"
    },
    {
      "line": 359,
      "value": "Chrismasmamat"
    },
    {
      "line": 359,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/82/Chrismasmatmamat.png"
    },
    {
      "line": 360,
      "value": "Clickerino Crabo"
    },
    {
      "line": 360,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9f/Clicker_Crabo.png"
    },
    {
      "line": 361,
      "value": "Clovkur Kurkur"
    },
    {
      "line": 361,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a9/Clovkur_Kurkur.png"
    },
    {
      "line": 362,
      "value": "Co Co Co Sahur"
    },
    {
      "line": 362,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c3/Co_Co_Co_Sahur.png"
    },
    {
      "line": 363,
      "value": "Cobra Gelato"
    },
    {
      "line": 363,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/24/Cobra_Gelato.png"
    },
    {
      "line": 364,
      "value": "Cocoa Assassino"
    },
    {
      "line": 364,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2b/Cocoa-Assassino.png"
    },
    {
      "line": 365,
      "value": "Cocofanto Elefanto"
    },
    {
      "line": 365,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d9/Cocofanto.png"
    },
    {
      "line": 366,
      "value": "Cocosini Mama"
    },
    {
      "line": 366,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ca/Cocosini_Mama.png"
    },
    {
      "line": 367,
      "value": "Cocoteddy"
    },
    {
      "line": 367,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/28/Cocoteddy.png"
    },
    {
      "line": 368,
      "value": "Coffin Tung Tung Tung Sahur"
    },
    {
      "line": 368,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/20/Coffin_Tung_Tung_Tung_Sahur.png"
    },
    {
      "line": 369,
      "value": "Cola Cat"
    },
    {
      "line": 369,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2e/Cola_Cat.png"
    },
    {
      "line": 370,
      "value": "Corn Corn Corn Sahur"
    },
    {
      "line": 370,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/06/CornSahur.png"
    },
    {
      "line": 371,
      "value": "Crabbo Limonetta"
    },
    {
      "line": 371,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ee/Crabbo-Limonetta.png"
    },
    {
      "line": 372,
      "value": "Craburger"
    },
    {
      "line": 372,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/26/Craburger.png"
    },
    {
      "line": 373,
      "value": "Cupcake Koala"
    },
    {
      "line": 373,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/58/Cupcake_Koala.png"
    },
    {
      "line": 374,
      "value": "Divino Platypio"
    },
    {
      "line": 374,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/16/Divino_Platypio.png"
    },
    {
      "line": 375,
      "value": "Doi Doi Do"
    },
    {
      "line": 375,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/83/DoiDoi.png"
    },
    {
      "line": 376,
      "value": "Dolphini Jetskini"
    },
    {
      "line": 376,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/69/Dolphini_Jetskini.png"
    },
    {
      "line": 377,
      "value": "Dragon Skeletonini"
    },
    {
      "line": 377,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/51/Dragon_Skeletonini.png"
    },
    {
      "line": 378,
      "value": "Dug dug dug"
    },
    {
      "line": 378,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/df/Dug_dug_dug.png"
    },
    {
      "line": 379,
      "value": "Dumborino Miracello"
    },
    {
      "line": 379,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fd/Dumborino_Miracello.png"
    },
    {
      "line": 380,
      "value": "Eggdin Egg Egg Dun"
    },
    {
      "line": 380,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1d/Eggdin_Egg_Egg_Dun.png"
    },
    {
      "line": 381,
      "value": "Electro Quacko"
    },
    {
      "line": 381,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/40/Electro_Quacko.png"
    },
    {
      "line": 382,
      "value": "Espresso Signora"
    },
    {
      "line": 382,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/48/Espresso_Signora.png"
    },
    {
      "line": 383,
      "value": "Extinct Ballerina"
    },
    {
      "line": 383,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/bf/ExtinctBallerina.png"
    },
    {
      "line": 384,
      "value": "Fangaro Lupino"
    },
    {
      "line": 384,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7c/Fangaro_Lupino.png"
    },
    {
      "line": 385,
      "value": "Fizzy Soda"
    },
    {
      "line": 385,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f3/Fizzy_Soda.png"
    },
    {
      "line": 386,
      "value": "Flancito"
    },
    {
      "line": 386,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/13/Flanc.png"
    },
    {
      "line": 387,
      "value": "Flipa Sandala"
    },
    {
      "line": 387,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a9/Flipa_Sandala.png"
    },
    {
      "line": 388,
      "value": "Flippo Marino"
    },
    {
      "line": 388,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/01/Flippo_Marino.png"
    },
    {
      "line": 389,
      "value": "Fluriflura"
    },
    {
      "line": 389,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/77/Fluriflura.png"
    },
    {
      "line": 390,
      "value": "Flying Dutchman"
    },
    {
      "line": 390,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/ba/Flying_Dutchman.png"
    },
    {
      "line": 391,
      "value": "Frigo Camelo"
    },
    {
      "line": 391,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/ff/Frigo_Camelo.png"
    },
    {
      "line": 392,
      "value": "Frio Ninja"
    },
    {
      "line": 392,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/03/Frio_Ninja.png"
    },
    {
      "line": 393,
      "value": "Frogato Pirato"
    },
    {
      "line": 393,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cc/Bigfrog.png"
    },
    {
      "line": 394,
      "value": "Frogo Elfo"
    },
    {
      "line": 394,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2d/Frogo_Elfo.png"
    },
    {
      "line": 395,
      "value": "Frostino Vampiro"
    },
    {
      "line": 395,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0c/Frostino_Vampiro.png"
    },
    {
      "line": 396,
      "value": "Frullato Framingo"
    },
    {
      "line": 396,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1c/Frullato_Framingo.png"
    },
    {
      "line": 397,
      "value": "Futbolini Skatini"
    },
    {
      "line": 397,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0e/Futbolini_Skatini.png"
    },
    {
      "line": 398,
      "value": "Ganganzelli Trulala"
    },
    {
      "line": 398,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b4/Ganganzelli_Trulala.png"
    },
    {
      "line": 399,
      "value": "Gangster Footera"
    },
    {
      "line": 399,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/73/Gangster_Footera.png"
    },
    {
      "line": 400,
      "value": "Gato Celesto"
    },
    {
      "line": 400,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a9/Gato_Celesto.png"
    },
    {
      "line": 401,
      "value": "Gattatino Neonino"
    },
    {
      "line": 401,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fd/Gattatino_Neonino.png"
    },
    {
      "line": 402,
      "value": "Gattatino Nyanino"
    },
    {
      "line": 402,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8e/Gattatino_Nyanino.png"
    },
    {
      "line": 403,
      "value": "Gattino Hydrantino"
    },
    {
      "line": 403,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/48/Gattino_Hydrantino.png"
    },
    {
      "line": 404,
      "value": "Gattito Tacoto"
    },
    {
      "line": 404,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8c/Gattito_Tacoto.png"
    },
    {
      "line": 405,
      "value": "Gelatina Volatina"
    },
    {
      "line": 405,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8b/Gelatina_Volatina.png"
    },
    {
      "line": 406,
      "value": "Gelato Lumacho"
    },
    {
      "line": 406,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ca/Gelato_Lumacho.png"
    },
    {
      "line": 407,
      "value": "Ginger Globo"
    },
    {
      "line": 407,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e0/Ginger_Globo.png"
    },
    {
      "line": 408,
      "value": "Girafa Celestre"
    },
    {
      "line": 408,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/3c/Girafa_Celestre.png"
    },
    {
      "line": 409,
      "value": "Glorbo Fruttodrillo"
    },
    {
      "line": 409,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/60/Glorbo_Fruttodrillo.png"
    },
    {
      "line": 410,
      "value": "Gold Elf"
    },
    {
      "line": 410,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0b/GoldElfBackground.png"
    },
    {
      "line": 411,
      "value": "Gorillo Watermelondrillo"
    },
    {
      "line": 411,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0d/Gorillo_Watermelondrillo.png"
    },
    {
      "line": 412,
      "value": "Granchiello Spiritell"
    },
    {
      "line": 412,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4c/Granchiello_Spiritell.png"
    },
    {
      "line": 413,
      "value": "Grim Cheese"
    },
    {
      "line": 413,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/72/Grim_Cheese.png"
    },
    {
      "line": 414,
      "value": "Gub"
    },
    {
      "line": 414,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7e/Gub.png"
    },
    {
      "line": 415,
      "value": "Harpuccino"
    },
    {
      "line": 415,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/55/Harpuccino.png"
    },
    {
      "line": 416,
      "value": "Hippo Golazo"
    },
    {
      "line": 416,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/df/Hippo_Golazo.png"
    },
    {
      "line": 417,
      "value": "Hippo Jacuzzo"
    },
    {
      "line": 417,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1a/Hippo_Jacuzzo.png"
    },
    {
      "line": 418,
      "value": "Holy Arepa"
    },
    {
      "line": 418,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c3/Holy_Arepa.png"
    },
    {
      "line": 419,
      "value": "Honey Honey Narwhal"
    },
    {
      "line": 419,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/80/Honey_Honey_Narwhal.png"
    },
    {
      "line": 420,
      "value": "Jacko Jack Jack"
    },
    {
      "line": 420,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1c/Jacko_Jack_Jack.png"
    },
    {
      "line": 421,
      "value": "Jacko Spaventosa"
    },
    {
      "line": 421,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/43/Jacko_Spaventosa.png"
    },
    {
      "line": 422,
      "value": "Jingle Jingle Sahur"
    },
    {
      "line": 422,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/06/JingleJingleSahur.png"
    },
    {
      "line": 423,
      "value": "Karkerheart Luvkur"
    },
    {
      "line": 423,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0e/Karkerheart_Luvkur.png"
    },
    {
      "line": 424,
      "value": "Koala Parabala"
    },
    {
      "line": 424,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/dd/Koala_Parabala.png"
    },
    {
      "line": 425,
      "value": "Krupuk Pagi Pagi"
    },
    {
      "line": 425,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c8/Krupuk_Pagi_Pagi.png"
    },
    {
      "line": 426,
      "value": "Las Capuchinas"
    },
    {
      "line": 426,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e7/Las_Capuchinas.png"
    },
    {
      "line": 427,
      "value": "Lavamanta"
    },
    {
      "line": 427,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d5/Lavamanta.png"
    },
    {
      "line": 428,
      "value": "Lazy Ducky"
    },
    {
      "line": 428,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ee/Lazy_Ducky.png"
    },
    {
      "line": 429,
      "value": "Lemonita Splashita"
    },
    {
      "line": 429,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/35/Lemon.png"
    },
    {
      "line": 430,
      "value": "Lerulerulerule"
    },
    {
      "line": 430,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/55/Image-removebg-preview_%287%29.png"
    },
    {
      "line": 431,
      "value": "Lionel Cactuseli"
    },
    {
      "line": 431,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/44/Lionel_Cactuseli.png"
    },
    {
      "line": 432,
      "value": "Lionello Casarello"
    },
    {
      "line": 432,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ae/Lionello_Casarello.png"
    },
    {
      "line": 433,
      "value": "Lirilì Larilà"
    },
    {
      "line": 433,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0f/Liril%C3%AC_Laril%C3%A0.png"
    },
    {
      "line": 434,
      "value": "Los Bombinitos"
    },
    {
      "line": 434,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c4/LosBombinitos.png"
    },
    {
      "line": 435,
      "value": "Los Chihuaninis"
    },
    {
      "line": 435,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/01/Los_Chihuaninis.png"
    },
    {
      "line": 436,
      "value": "Los Cornis"
    },
    {
      "line": 436,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9f/Los_Cornis.png"
    },
    {
      "line": 437,
      "value": "Los Crocodillitos"
    },
    {
      "line": 437,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/95/LosCrocodillitos.png"
    },
    {
      "line": 438,
      "value": "Los Gattitos"
    },
    {
      "line": 438,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/97/Los_Gattitos.png"
    },
    {
      "line": 439,
      "value": "Los Noobinis"
    },
    {
      "line": 439,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/13/Los_Noobinis.png"
    },
    {
      "line": 440,
      "value": "Los Orcalitos"
    },
    {
      "line": 440,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/27/Los_orcalitos.png"
    },
    {
      "line": 441,
      "value": "Los Sigmas"
    },
    {
      "line": 441,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/05/Los_Sigmas.png"
    },
    {
      "line": 442,
      "value": "Los Tipi Tacos"
    },
    {
      "line": 442,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/45/Los_Tipi_Tacos.png"
    },
    {
      "line": 443,
      "value": "Los Treaters"
    },
    {
      "line": 443,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a5/Los_Treaters.png"
    },
    {
      "line": 444,
      "value": "Los Tungtungtungcitos"
    },
    {
      "line": 444,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a0/Los_Tungtungtungcitos.png"
    },
    {
      "line": 445,
      "value": "Lumaca Malefica"
    },
    {
      "line": 445,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a1/Lumaca_Malefica.png"
    },
    {
      "line": 446,
      "value": "Luv Luv Luv"
    },
    {
      "line": 446,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9b/LuvLuvLuv.png"
    },
    {
      "line": 447,
      "value": "Magi Ribbitini"
    },
    {
      "line": 447,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/40/Magi_Ribbitini.png"
    },
    {
      "line": 448,
      "value": "Malame Amarele"
    },
    {
      "line": 448,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6c/Malame_Amarele.png"
    },
    {
      "line": 449,
      "value": "Mangolini Parrocini"
    },
    {
      "line": 449,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/94/Mangolini_Parrocini.png"
    },
    {
      "line": 450,
      "value": "Marino Submarino"
    },
    {
      "line": 450,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cd/Marino_Submarino.png"
    },
    {
      "line": 451,
      "value": "Mastodontico Telepiedone"
    },
    {
      "line": 451,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b0/Mastodontico_Telepiedone.png"
    },
    {
      "line": 452,
      "value": "Medusini and Demonini"
    },
    {
      "line": 452,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e2/Medusini.png"
    },
    {
      "line": 453,
      "value": "Money Money Man"
    },
    {
      "line": 453,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e3/Money_Money_Man.png"
    },
    {
      "line": 454,
      "value": "Mortaruga"
    },
    {
      "line": 454,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fd/Mortaruga.png"
    },
    {
      "line": 455,
      "value": "Mummelo Bandello"
    },
    {
      "line": 455,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/99/Mummelo_Bandello.png"
    },
    {
      "line": 456,
      "value": "Mummio Rappitto"
    },
    {
      "line": 456,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b2/Mummio_Rappitto.png"
    },
    {
      "line": 457,
      "value": "Mummy Ambalabu"
    },
    {
      "line": 457,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/ae/Mummy_Ambalabu.png"
    },
    {
      "line": 458,
      "value": "Noo La Polizia"
    },
    {
      "line": 458,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e6/Noo_La_Polizia.png"
    },
    {
      "line": 459,
      "value": "Noo my Candy"
    },
    {
      "line": 459,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/12/Noo_my_candy_transparent.png"
    },
    {
      "line": 460,
      "value": "Noo my Eggs"
    },
    {
      "line": 460,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/74/Noo_my_Eggs.png"
    },
    {
      "line": 461,
      "value": "Noo my Examen"
    },
    {
      "line": 461,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b9/Noo_My_Examen.png"
    },
    {
      "line": 462,
      "value": "Noo my Gold"
    },
    {
      "line": 462,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fa/Noo_my_Gold.png"
    },
    {
      "line": 463,
      "value": "Noo my Heart"
    },
    {
      "line": 463,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6a/Noo_my_Heart.png"
    },
    {
      "line": 464,
      "value": "Noo my Present"
    },
    {
      "line": 464,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/35/Noo_my_Present.png"
    },
    {
      "line": 465,
      "value": "Noo my Resume"
    },
    {
      "line": 465,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/3d/Noo_my_Resume.png"
    },
    {
      "line": 466,
      "value": "Noobini Pizzanini"
    },
    {
      "line": 466,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/85/New_Noobini_Pizzanini.png"
    },
    {
      "line": 467,
      "value": "Noobini Santanini"
    },
    {
      "line": 467,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ee/Noobini_Santanini.png"
    },
    {
      "line": 468,
      "value": "Odin Din Din Dun"
    },
    {
      "line": 468,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c5/Odin_Din_Din_Dun.png"
    },
    {
      "line": 469,
      "value": "Ombrello Topolino"
    },
    {
      "line": 469,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d2/Ombrello_Topolino.png"
    },
    {
      "line": 470,
      "value": "Oni Oni Panda"
    },
    {
      "line": 470,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f2/Oni_Oni_Panda.png"
    },
    {
      "line": 471,
      "value": "Orangutini Ananassini"
    },
    {
      "line": 471,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a7/Orangutini_Ananassini.png"
    },
    {
      "line": 472,
      "value": "Orbi Mochi"
    },
    {
      "line": 472,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b4/Orbi_Mochi.png"
    },
    {
      "line": 473,
      "value": "Orcalero Orcala"
    },
    {
      "line": 473,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d4/Orcalero_Orcala.png"
    },
    {
      "line": 474,
      "value": "Orcalita Orcala"
    },
    {
      "line": 474,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/20/Orcalita_Orcala.png"
    },
    {
      "line": 475,
      "value": "Pakrahmatmamat"
    },
    {
      "line": 475,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d9/Pakrahmatmamat.png"
    },
    {
      "line": 476,
      "value": "Pakrahmatmatina"
    },
    {
      "line": 476,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0e/Pakrahmatmatinanew.png"
    },
    {
      "line": 477,
      "value": "Panda Popanda"
    },
    {
      "line": 477,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f9/Panda_Popanda.png"
    },
    {
      "line": 478,
      "value": "Pandaccini Bananini"
    },
    {
      "line": 478,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/03/Pandaccini_Bananini.png"
    },
    {
      "line": 479,
      "value": "Pandanini Frostini"
    },
    {
      "line": 479,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/df/Pandanini_Frostini.png"
    },
    {
      "line": 480,
      "value": "Patteo"
    },
    {
      "line": 480,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2f/Patteo.png"
    },
    {
      "line": 481,
      "value": "Pelican Pachetto"
    },
    {
      "line": 481,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7a/Default_Pelican_Pachetto.png"
    },
    {
      "line": 482,
      "value": "Pengolino Nuvoletto"
    },
    {
      "line": 482,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ec/Pengolino_Nuvoletto.png"
    },
    {
      "line": 483,
      "value": "Penguin Tree"
    },
    {
      "line": 483,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/88/PenguinTree.png"
    },
    {
      "line": 484,
      "value": "Penguino Cocosino"
    },
    {
      "line": 484,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/6a/Penguino_Cocosino.png"
    },
    {
      "line": 485,
      "value": "Penguino Pumpkino"
    },
    {
      "line": 485,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a0/Penguino_Pumpkino.png"
    },
    {
      "line": 486,
      "value": "Perochello Lemonchello"
    },
    {
      "line": 486,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/13/Perochello_Lemonchello.png"
    },
    {
      "line": 487,
      "value": "Peschito Machito"
    },
    {
      "line": 487,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f2/Peschito_Machito.png"
    },
    {
      "line": 488,
      "value": "Pi Pi Watermelon"
    },
    {
      "line": 488,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/96/Pi_pi_watermelon.png"
    },
    {
      "line": 489,
      "value": "Piccione Macchina"
    },
    {
      "line": 489,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fc/Piccione_Macchina.png"
    },
    {
      "line": 490,
      "value": "Piccionetta Machina"
    },
    {
      "line": 490,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b0/PiccionettaMachina.png"
    },
    {
      "line": 491,
      "value": "Pin Pin Pengu"
    },
    {
      "line": 491,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ca/Pin_Pin_Pengu.png"
    },
    {
      "line": 492,
      "value": "Pinealotto Fruttarino"
    },
    {
      "line": 492,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/ba/Pintealotto.png"
    },
    {
      "line": 493,
      "value": "Pineaplino"
    },
    {
      "line": 493,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a0/Pineaplino.png"
    },
    {
      "line": 494,
      "value": "Pipi Avocado"
    },
    {
      "line": 494,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/91/Pipi_Avocado.png"
    },
    {
      "line": 495,
      "value": "Pipi Corni"
    },
    {
      "line": 495,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/53/PipiCorni.png"
    },
    {
      "line": 496,
      "value": "Pipi Kiwi"
    },
    {
      "line": 496,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/92/Pipi_Kiwi.png"
    },
    {
      "line": 497,
      "value": "Pipi Potato"
    },
    {
      "line": 497,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/15/Pipi_Potato.png"
    },
    {
      "line": 498,
      "value": "Please my Present"
    },
    {
      "line": 498,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/61/Please_my_Present.png"
    },
    {
      "line": 499,
      "value": "Pop Pop Sahur"
    },
    {
      "line": 499,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/05/Pop_Pop_Sahur.png"
    },
    {
      "line": 500,
      "value": "Pretzo Robo"
    },
    {
      "line": 500,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0d/Pretzo_Robo.png"
    },
    {
      "line": 501,
      "value": "Puffaball"
    },
    {
      "line": 501,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fb/Puffaball.png"
    },
    {
      "line": 502,
      "value": "Puffino Builderino"
    },
    {
      "line": 502,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/29/Puffino_Builderino.png"
    },
    {
      "line": 503,
      "value": "Qamar Camelamp"
    },
    {
      "line": 503,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ed/Qamar_Camelamp.png"
    },
    {
      "line": 504,
      "value": "Quackalena"
    },
    {
      "line": 504,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/89/Quackalena.png"
    },
    {
      "line": 505,
      "value": "Quackula"
    },
    {
      "line": 505,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/23/Quackula.png"
    },
    {
      "line": 506,
      "value": "Quivioli Ameleonni"
    },
    {
      "line": 506,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cd/Quivioli_Ameleonni.png"
    },
    {
      "line": 507,
      "value": "Raccooni Jandelini"
    },
    {
      "line": 507,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c0/Raccooni_Jandelini.png"
    },
    {
      "line": 508,
      "value": "Ranito Pepito"
    },
    {
      "line": 508,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/85/Ranito_Pepito.png"
    },
    {
      "line": 509,
      "value": "Ref Ref Ref Sahur"
    },
    {
      "line": 509,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/df/Ref_Ref_Ref_sahur.png"
    },
    {
      "line": 510,
      "value": "Rexino Ramino"
    },
    {
      "line": 510,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/21/Rexino_Ramino.png"
    },
    {
      "line": 511,
      "value": "Rhino Toasterino"
    },
    {
      "line": 511,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/76/Rhino_Toasterino.png"
    },
    {
      "line": 512,
      "value": "Robo Grafito"
    },
    {
      "line": 512,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f5/Robo_Grafito.png"
    },
    {
      "line": 513,
      "value": "Rockarino Rockara"
    },
    {
      "line": 513,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2e/Rockarino_Rockara.png"
    },
    {
      "line": 514,
      "value": "Rocketini Frostini"
    },
    {
      "line": 514,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/83/Rocketini_Frostini.png"
    },
    {
      "line": 515,
      "value": "Salamino Penguino"
    },
    {
      "line": 515,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f4/Salamino_Penguino.png"
    },
    {
      "line": 516,
      "value": "Sammyni Spookyni"
    },
    {
      "line": 516,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0f/Sammyni_Spookyni.png"
    },
    {
      "line": 517,
      "value": "Sealo Regalo"
    },
    {
      "line": 517,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a2/Sealo_Regalo.png"
    },
    {
      "line": 518,
      "value": "Seraphino Gruyero"
    },
    {
      "line": 518,
      "value": "https://static.wikia.nocookie.net/stealabr/images/6/64/Divine_Starfish.png"
    },
    {
      "line": 519,
      "value": "Sigma Boy"
    },
    {
      "line": 519,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/1d/Sigma_Boy.png"
    },
    {
      "line": 520,
      "value": "Sigma Girl"
    },
    {
      "line": 520,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/2a/Sigma_Girl.png"
    },
    {
      "line": 521,
      "value": "Sir Mangus"
    },
    {
      "line": 521,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/40/Sir_mangus.png"
    },
    {
      "line": 522,
      "value": "Skelly and Coffy"
    },
    {
      "line": 522,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7b/Skelly_and_Coffy.png"
    },
    {
      "line": 523,
      "value": "Ski Ski Skunki"
    },
    {
      "line": 523,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7e/Ski_Ski_Skunki.png"
    },
    {
      "line": 524,
      "value": "Skull Skull Skull"
    },
    {
      "line": 524,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9c/Skully.png"
    },
    {
      "line": 525,
      "value": "Slushi Huski"
    },
    {
      "line": 525,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9d/Slushi_Huski.png"
    },
    {
      "line": 526,
      "value": "Snailenzo"
    },
    {
      "line": 526,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/40/Snailenzo.png"
    },
    {
      "line": 527,
      "value": "Spioniro Golubiro"
    },
    {
      "line": 527,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/40/Weed.png"
    },
    {
      "line": 528,
      "value": "Spongini Quackini"
    },
    {
      "line": 528,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ec/Spongini_Quackini.png"
    },
    {
      "line": 529,
      "value": "Squalanana"
    },
    {
      "line": 529,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/05/Squalanana.png"
    },
    {
      "line": 530,
      "value": "Statutino Libertino"
    },
    {
      "line": 530,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/5e/Default_Statutino_Libertino.png"
    },
    {
      "line": 531,
      "value": "Stoppo Luminino"
    },
    {
      "line": 531,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b6/Stoppo_Luminino.png"
    },
    {
      "line": 532,
      "value": "Strawberrelli Flamingelli"
    },
    {
      "line": 532,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/21/Strawberrelli_Flamingelli.png"
    },
    {
      "line": 533,
      "value": "Sundrilla Sundae"
    },
    {
      "line": 533,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/4c/SundaeDrilla.png"
    },
    {
      "line": 534,
      "value": "Sushi Inu"
    },
    {
      "line": 534,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/5b/Sushi_Inu.png"
    },
    {
      "line": 535,
      "value": "Svinina Bombardino"
    },
    {
      "line": 535,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/45/Svinina_Bombardino.png"
    },
    {
      "line": 536,
      "value": "Ta Ta Ta Ta Sahur"
    },
    {
      "line": 536,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e2/Ta_Ta_Ta_Ta_Sahur.png"
    },
    {
      "line": 537,
      "value": "Talpa Di Fero"
    },
    {
      "line": 537,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b1/Talpa_Di_Fero.png"
    },
    {
      "line": 538,
      "value": "Tartaragno"
    },
    {
      "line": 538,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/de/Tartaragnoo.png"
    },
    {
      "line": 539,
      "value": "Tartaruga Cisterna"
    },
    {
      "line": 539,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7a/Tartaruga_Cisterna.png"
    },
    {
      "line": 540,
      "value": "Te Te Te Sahur"
    },
    {
      "line": 540,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/37/Te_Te_Te_Sahur.png"
    },
    {
      "line": 541,
      "value": "Tenini Ballini"
    },
    {
      "line": 541,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/45/Tenini_Ballini.png"
    },
    {
      "line": 542,
      "value": "Tentacolo Tecnico"
    },
    {
      "line": 542,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8d/Tentacolo_Tecnico.png"
    },
    {
      "line": 543,
      "value": "Ti Ti Ti Sahur"
    },
    {
      "line": 543,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a8/Ti_Ti_Ti_Sahur.png"
    },
    {
      "line": 544,
      "value": "Tic Tic Ribbit"
    },
    {
      "line": 544,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/53/TicTicRibbit.png"
    },
    {
      "line": 545,
      "value": "Tigrilini Watermelini"
    },
    {
      "line": 545,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/59/Tigrilini_Watermelini1.png"
    },
    {
      "line": 546,
      "value": "Tigroligre Frutonni"
    },
    {
      "line": 546,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/da/Default_Tigroligre_Frutonni.png"
    },
    {
      "line": 547,
      "value": "Tim Cheese"
    },
    {
      "line": 547,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/11/Tim_Cheese.png"
    },
    {
      "line": 548,
      "value": "Tipi Topi Taco"
    },
    {
      "line": 548,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/72/Tipi_Topi_Taco.png"
    },
    {
      "line": 549,
      "value": "To to to Sahur"
    },
    {
      "line": 549,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/e7/To_to_to_Sahur.png"
    },
    {
      "line": 550,
      "value": "Tob Tobi Tobi"
    },
    {
      "line": 550,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b0/Tob_Tobi_Tobi.png"
    },
    {
      "line": 551,
      "value": "Toiletto Focaccino"
    },
    {
      "line": 551,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b0/Toiletto_Focaccino.png"
    },
    {
      "line": 552,
      "value": "Tootini Shrimpini"
    },
    {
      "line": 552,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f7/TootiniShrimpini.png"
    },
    {
      "line": 553,
      "value": "Toro Españolo"
    },
    {
      "line": 553,
      "value": "https://static.wikia.nocookie.net/stealabr/images/1/14/Toro_Espa%C3%B1olo.png"
    },
    {
      "line": 554,
      "value": "Tortuginni Sandcastlini"
    },
    {
      "line": 554,
      "value": "https://static.wikia.nocookie.net/stealabr/images/e/ee/Tortuginni_Sandcastlini.png"
    },
    {
      "line": 555,
      "value": "Tosto Dino"
    },
    {
      "line": 555,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/cb/Tosto_Dino.png"
    },
    {
      "line": 556,
      "value": "Tracoducotulu Delapeladustuz"
    },
    {
      "line": 556,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b9/Tracoducotulu_Delapeladustuz.png"
    },
    {
      "line": 557,
      "value": "Tractoro Dinosauro"
    },
    {
      "line": 557,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f5/TractorDino.png"
    },
    {
      "line": 558,
      "value": "Tralalero Tralala"
    },
    {
      "line": 558,
      "value": "https://static.wikia.nocookie.net/stealabr/images/9/9b/Tralalero_Tralala.png"
    },
    {
      "line": 559,
      "value": "Tralalita Tralala"
    },
    {
      "line": 559,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f7/Default_Tralalita_Tralala.png"
    },
    {
      "line": 560,
      "value": "Tree Tree Tree Sahur"
    },
    {
      "line": 560,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/35/TreeTreeTreeSahur.png"
    },
    {
      "line": 561,
      "value": "Trenostruzzo Turbo 3000"
    },
    {
      "line": 561,
      "value": "https://static.wikia.nocookie.net/stealabr/images/3/30/Trenostruzzo_Turbo_3000.png"
    },
    {
      "line": 562,
      "value": "Trenotubo Axolotrico 9000"
    },
    {
      "line": 562,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/7b/Trenotubo_Axolotrico_9000.png"
    },
    {
      "line": 563,
      "value": "Tric Trac Baraboom"
    },
    {
      "line": 563,
      "value": "https://static.wikia.nocookie.net/stealabr/images/5/5a/Tric-Trac-Baraboom-5.png"
    },
    {
      "line": 564,
      "value": "Trippi Troppi"
    },
    {
      "line": 564,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/f0/Trippi_Troppi.png"
    },
    {
      "line": 565,
      "value": "Trippi Troppi Troppa Trippa"
    },
    {
      "line": 565,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a6/Trippi_Troppi_Troppa_Trippa.png"
    },
    {
      "line": 566,
      "value": "Trulimero Trulicina"
    },
    {
      "line": 566,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d3/Trulimero_Trulicina.png"
    },
    {
      "line": 567,
      "value": "Tukanno Bananno"
    },
    {
      "line": 567,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/87/Tukanno_Bananno.png"
    },
    {
      "line": 568,
      "value": "Unclito Samito"
    },
    {
      "line": 568,
      "value": "https://static.wikia.nocookie.net/stealabr/images/4/45/Unclito_Samito.png"
    },
    {
      "line": 569,
      "value": "Urubini Flamenguini"
    },
    {
      "line": 569,
      "value": "https://static.wikia.nocookie.net/stealabr/images/d/d3/Urubini_Flamenguini.png"
    },
    {
      "line": 570,
      "value": "Vampi Ribbitini"
    },
    {
      "line": 570,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/ca/Vampi_Ribbitini.png"
    },
    {
      "line": 571,
      "value": "Vampira Cappucina"
    },
    {
      "line": 571,
      "value": "https://static.wikia.nocookie.net/stealabr/images/8/8f/Vampira_Cappucina.png"
    },
    {
      "line": 572,
      "value": "Var Var Var"
    },
    {
      "line": 572,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0d/Var_Var_Var.png"
    },
    {
      "line": 573,
      "value": "Wheelchair Granny"
    },
    {
      "line": 573,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a2/Wheelchair_Granny.png"
    },
    {
      "line": 574,
      "value": "Wombo Rollo"
    },
    {
      "line": 574,
      "value": "https://static.wikia.nocookie.net/stealabr/images/7/74/Wombo_Rollo.png"
    },
    {
      "line": 575,
      "value": "Yess my Examen"
    },
    {
      "line": 575,
      "value": "https://static.wikia.nocookie.net/stealabr/images/b/b5/Yess_my_Examen.png"
    },
    {
      "line": 576,
      "value": "Yess my Resume"
    },
    {
      "line": 576,
      "value": "https://static.wikia.nocookie.net/stealabr/images/2/23/Yess_my_Resume.png"
    },
    {
      "line": 577,
      "value": "Yeti Claus"
    },
    {
      "line": 577,
      "value": "https://static.wikia.nocookie.net/stealabr/images/0/0e/Yeti_Claus.png"
    },
    {
      "line": 578,
      "value": "Zebrino Pianino"
    },
    {
      "line": 578,
      "value": "https://static.wikia.nocookie.net/stealabr/images/c/c1/Zebrino_Pianino.png"
    },
    {
      "line": 579,
      "value": "Zibra Zubra Zibralini"
    },
    {
      "line": 579,
      "value": "https://static.wikia.nocookie.net/stealabr/images/f/fc/Zibra_Zubra_Zibralini.png"
    },
    {
      "line": 580,
      "value": "Zombie Bowl"
    },
    {
      "line": 580,
      "value": "https://static.wikia.nocookie.net/stealabr/images/a/a2/Zombie_Bowl.png"
    }
  ]
}
```

### src/lib/cosmetics.ts

Imports: @/assets/base-skins/rose.png.asset.json (roseIcon); @/assets/base-skins/gingerbread.png.asset.json (gingerbreadIcon); @/assets/base-skins/halloween.png.asset.json (halloweenIcon); @/assets/base-skins/christmas.png.asset.json (christmasIcon); @/assets/base-skins/bunny-basket.png.asset.json (bunnyBasketIcon); @/assets/base-skins/summer.png.asset.json (summerIcon); @/assets/base-skins/pot-of-gold.png.asset.json (potOfGoldIcon); @/assets/base-skins/taco.png.asset.json (tacoIcon); @/assets/base-skins/octo.png.asset.json (octoIcon); @/assets/base-skins/valentines.png.asset.json (valentinesIcon); @/assets/base-skins/easter.png.asset.json (easterIcon); @/assets/base-skins/lucky.png.asset.json (luckyIcon); @/assets/base-skins/aquatic.png.asset.json (aquaticIcon); @/assets/base-skins/tralala.png.asset.json (tralalaIcon); @/assets/base-skins/bee-emperor.png.asset.json (beeEmperorIcon); @/assets/base-skins/honey-bee-base.png.asset.json (honeyBeeBaseIcon); @/assets/gears/santas-sleigh.png.asset.json (santasSleighIcon); @/assets/gears/cupids-wings.png.asset.json (cupidsWingsIcon); @/assets/gears/witchs-broom.png.asset.json (witchsBroomIcon); @/assets/gears/waverider.png.asset.json (waveriderIcon); @/assets/gears/yin-yang-slap.png.asset.json (yinYangSlapIcon); @/assets/gears/cursed-slap.png.asset.json (cursedSlapIcon); @/assets/gears/cyber-slap.png.asset.json (cyberSlapIcon); @/assets/gears/divine-slap.png.asset.json (divineSlapIcon); @/assets/gears/bloodmoon-slap.png.asset.json (bloodmoonSlapIcon); @/assets/gears/radioactive-slap.png.asset.json (radioactiveSlapIcon); @/assets/gears/rainbow-slap.png.asset.json (rainbowSlapIcon); @/assets/gears/rainbow-hammer.png.asset.json (rainbowHammerIcon); @/assets/gears/bloodmoon-hammer.png.asset.json (bloodmoonHammerIcon); @/assets/gears/radioactive-airstrike.png.asset.json (radioactiveAirstrikeIcon); @/assets/gears/yin-yang-lamp.png.asset.json (yinYangLampIcon); @/assets/gears/demons-head.png.asset.json (demonsHeadIcon); @/assets/gears/lava-slap.png.asset.json (lavaSlapIcon); @/assets/gears/lava-blaster.png.asset.json (lavaBlasterIcon); @/assets/gears/alien-slap.png.asset.json (alienSlapIcon); @/assets/gears/blackhole-bomb.png.asset.json (blackholeBombIcon); @/assets/gears/candy-sentry.webp.asset.json (candySentryIcon); @/assets/gears/phantom-slap.png.asset.json (phantomSlapIcon).

Exports: BASE_SKINS (line 42), GEARS (line 61), BASE_SKIN_ICONS (line 86), GEAR_ICONS (line 105).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@/assets/base-skins/rose.png.asset.json"
    },
    {
      "line": 2,
      "value": "@/assets/base-skins/gingerbread.png.asset.json"
    },
    {
      "line": 3,
      "value": "@/assets/base-skins/halloween.png.asset.json"
    },
    {
      "line": 4,
      "value": "@/assets/base-skins/christmas.png.asset.json"
    },
    {
      "line": 5,
      "value": "@/assets/base-skins/bunny-basket.png.asset.json"
    },
    {
      "line": 6,
      "value": "@/assets/base-skins/summer.png.asset.json"
    },
    {
      "line": 7,
      "value": "@/assets/base-skins/pot-of-gold.png.asset.json"
    },
    {
      "line": 8,
      "value": "@/assets/base-skins/taco.png.asset.json"
    },
    {
      "line": 9,
      "value": "@/assets/base-skins/octo.png.asset.json"
    },
    {
      "line": 10,
      "value": "@/assets/base-skins/valentines.png.asset.json"
    },
    {
      "line": 11,
      "value": "@/assets/base-skins/easter.png.asset.json"
    },
    {
      "line": 12,
      "value": "@/assets/base-skins/lucky.png.asset.json"
    },
    {
      "line": 13,
      "value": "@/assets/base-skins/aquatic.png.asset.json"
    },
    {
      "line": 14,
      "value": "@/assets/base-skins/tralala.png.asset.json"
    },
    {
      "line": 15,
      "value": "@/assets/base-skins/bee-emperor.png.asset.json"
    },
    {
      "line": 16,
      "value": "@/assets/base-skins/honey-bee-base.png.asset.json"
    },
    {
      "line": 17,
      "value": "@/assets/gears/santas-sleigh.png.asset.json"
    },
    {
      "line": 18,
      "value": "@/assets/gears/cupids-wings.png.asset.json"
    },
    {
      "line": 19,
      "value": "@/assets/gears/witchs-broom.png.asset.json"
    },
    {
      "line": 20,
      "value": "@/assets/gears/waverider.png.asset.json"
    },
    {
      "line": 21,
      "value": "@/assets/gears/yin-yang-slap.png.asset.json"
    },
    {
      "line": 22,
      "value": "@/assets/gears/cursed-slap.png.asset.json"
    },
    {
      "line": 23,
      "value": "@/assets/gears/cyber-slap.png.asset.json"
    },
    {
      "line": 24,
      "value": "@/assets/gears/divine-slap.png.asset.json"
    },
    {
      "line": 25,
      "value": "@/assets/gears/bloodmoon-slap.png.asset.json"
    },
    {
      "line": 26,
      "value": "@/assets/gears/radioactive-slap.png.asset.json"
    },
    {
      "line": 27,
      "value": "@/assets/gears/rainbow-slap.png.asset.json"
    },
    {
      "line": 28,
      "value": "@/assets/gears/rainbow-hammer.png.asset.json"
    },
    {
      "line": 29,
      "value": "@/assets/gears/bloodmoon-hammer.png.asset.json"
    },
    {
      "line": 30,
      "value": "@/assets/gears/radioactive-airstrike.png.asset.json"
    },
    {
      "line": 31,
      "value": "@/assets/gears/yin-yang-lamp.png.asset.json"
    },
    {
      "line": 32,
      "value": "@/assets/gears/demons-head.png.asset.json"
    },
    {
      "line": 33,
      "value": "@/assets/gears/lava-slap.png.asset.json"
    },
    {
      "line": 34,
      "value": "@/assets/gears/lava-blaster.png.asset.json"
    },
    {
      "line": 35,
      "value": "@/assets/gears/alien-slap.png.asset.json"
    },
    {
      "line": 36,
      "value": "@/assets/gears/blackhole-bomb.png.asset.json"
    },
    {
      "line": 37,
      "value": "@/assets/gears/candy-sentry.webp.asset.json"
    },
    {
      "line": 38,
      "value": "@/assets/gears/phantom-slap.png.asset.json"
    },
    {
      "line": 43,
      "value": "Rose"
    },
    {
      "line": 44,
      "value": "Gingerbread"
    },
    {
      "line": 45,
      "value": "Halloween"
    },
    {
      "line": 46,
      "value": "Christmas"
    },
    {
      "line": 47,
      "value": "Bunny Basket"
    },
    {
      "line": 48,
      "value": "Summer"
    },
    {
      "line": 49,
      "value": "Pot of Gold"
    },
    {
      "line": 50,
      "value": "Taco"
    },
    {
      "line": 51,
      "value": "Octo"
    },
    {
      "line": 52,
      "value": "Valentines"
    },
    {
      "line": 53,
      "value": "Easter"
    },
    {
      "line": 54,
      "value": "Lucky"
    },
    {
      "line": 55,
      "value": "Aquatic"
    },
    {
      "line": 56,
      "value": "Tralala"
    },
    {
      "line": 57,
      "value": "Bee Emperor"
    },
    {
      "line": 58,
      "value": "Honey Bee Base"
    },
    {
      "line": 62,
      "value": "Santa's Sleigh"
    },
    {
      "line": 63,
      "value": "Cupid's Wings"
    },
    {
      "line": 64,
      "value": "Witch's Broom"
    },
    {
      "line": 65,
      "value": "Waverider"
    },
    {
      "line": 66,
      "value": "Yin Yang Slap"
    },
    {
      "line": 67,
      "value": "Cursed Slap"
    },
    {
      "line": 68,
      "value": "Cyber Slap"
    },
    {
      "line": 69,
      "value": "Divine Slap"
    },
    {
      "line": 70,
      "value": "Bloodmoon Slap"
    },
    {
      "line": 71,
      "value": "Radioactive Slap"
    },
    {
      "line": 72,
      "value": "Rainbow Slap"
    },
    {
      "line": 73,
      "value": "Rainbow Hammer"
    },
    {
      "line": 74,
      "value": "Bloodmoon Hammer"
    },
    {
      "line": 75,
      "value": "Radioactive Airstrike"
    },
    {
      "line": 76,
      "value": "Yin Yang Lamp"
    },
    {
      "line": 77,
      "value": "Demon's Head"
    },
    {
      "line": 78,
      "value": "Lava Slap"
    },
    {
      "line": 79,
      "value": "Lava Blaster"
    },
    {
      "line": 80,
      "value": "Alien Slap"
    },
    {
      "line": 81,
      "value": "Blackhole Bomb"
    },
    {
      "line": 82,
      "value": "Candy Sentry"
    },
    {
      "line": 83,
      "value": "Phantom Slap"
    },
    {
      "line": 91,
      "value": "Bunny Basket"
    },
    {
      "line": 93,
      "value": "Pot of Gold"
    },
    {
      "line": 101,
      "value": "Bee Emperor"
    },
    {
      "line": 102,
      "value": "Honey Bee Base"
    },
    {
      "line": 106,
      "value": "Santa's Sleigh"
    },
    {
      "line": 107,
      "value": "Cupid's Wings"
    },
    {
      "line": 108,
      "value": "Witch's Broom"
    },
    {
      "line": 110,
      "value": "Yin Yang Slap"
    },
    {
      "line": 111,
      "value": "Cursed Slap"
    },
    {
      "line": 112,
      "value": "Cyber Slap"
    },
    {
      "line": 113,
      "value": "Divine Slap"
    },
    {
      "line": 114,
      "value": "Bloodmoon Slap"
    },
    {
      "line": 115,
      "value": "Radioactive Slap"
    },
    {
      "line": 116,
      "value": "Rainbow Slap"
    },
    {
      "line": 117,
      "value": "Rainbow Hammer"
    },
    {
      "line": 118,
      "value": "Bloodmoon Hammer"
    },
    {
      "line": 119,
      "value": "Radioactive Airstrike"
    },
    {
      "line": 120,
      "value": "Yin Yang Lamp"
    },
    {
      "line": 121,
      "value": "Demon's Head"
    },
    {
      "line": 122,
      "value": "Lava Slap"
    },
    {
      "line": 123,
      "value": "Lava Blaster"
    },
    {
      "line": 124,
      "value": "Alien Slap"
    },
    {
      "line": 125,
      "value": "Blackhole Bomb"
    },
    {
      "line": 126,
      "value": "Candy Sentry"
    },
    {
      "line": 127,
      "value": "Phantom Slap"
    }
  ]
}
```

### src/lib/discordAuth.server.ts

Imports: node:crypto ({ createHash, createHmac, randomBytes, timingSafeEqual }).

Exports: discordConfigured (line 22), publicOrigin (line 31), newState (line 58), checkState (line 63), authorizeUrl (line 90), exchangeCode (line 102), createSessionToken (line 146), readSessionToken (line 153).

Declared functions:
- Line 16: env(name: string) → string
- Line 22: discordConfigured() → boolean
- Line 31: publicOrigin(request: Request, url: URL) → string
- Line 42: key() → Buffer
- Line 46: mac(data: string) → string
- Line 50: equal(a: string, b: string) → boolean
- Line 58: newState() → string
- Line 63: checkState(state: string | null) → boolean
- Line 76: avatarUrl(id: string, hash: string | null) → string
- Line 90: authorizeUrl(redirectUri: string, state: string) → string
- Line 102: exchangeCode(code: string, redirectUri: string) → Promise<DiscordProfile>
- Line 146: createSessionToken(profile: DiscordProfile) → string
- Line 153: readSessionToken(token: string) → DiscordProfile | null

Environment names: DISCORD_CLIENT_ID, DISCORD_CLIENT_SECRET, DISCORD_SESSION_SECRET.

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 3,
      "value": "node:crypto"
    },
    {
      "line": 5,
      "value": "https://discord.com/api/v10"
    },
    {
      "line": 6,
      "value": "identify"
    },
    {
      "line": 24,
      "value": "DISCORD_CLIENT_ID"
    },
    {
      "line": 25,
      "value": "DISCORD_CLIENT_SECRET"
    },
    {
      "line": 26,
      "value": "DISCORD_SESSION_SECRET"
    },
    {
      "line": 32,
      "value": "localhost"
    },
    {
      "line": 32,
      "value": "127.0.0.1"
    },
    {
      "line": 33,
      "value": "x-forwarded-host"
    },
    {
      "line": 35,
      "value": "x-forwarded-proto"
    },
    {
      "line": 35,
      "value": "https"
    },
    {
      "line": 36,
      "value": ","
    },
    {
      "line": 43,
      "value": "sha256"
    },
    {
      "line": 43,
      "value": "DISCORD_SESSION_SECRET"
    },
    {
      "line": 47,
      "value": "sha256"
    },
    {
      "line": 47,
      "value": "base64url"
    },
    {
      "line": 59,
      "value": "hex"
    },
    {
      "line": 65,
      "value": "."
    },
    {
      "line": 78,
      "value": "a_"
    },
    {
      "line": 78,
      "value": "gif"
    },
    {
      "line": 78,
      "value": "png"
    },
    {
      "line": 92,
      "value": "DISCORD_CLIENT_ID"
    },
    {
      "line": 93,
      "value": "consent"
    },
    {
      "line": 95,
      "value": "code"
    },
    {
      "line": 104,
      "value": "DISCORD_CLIENT_ID"
    },
    {
      "line": 105,
      "value": "DISCORD_CLIENT_SECRET"
    },
    {
      "line": 106,
      "value": "authorization_code"
    },
    {
      "line": 112,
      "value": "POST"
    },
    {
      "line": 114,
      "value": "Content-Type"
    },
    {
      "line": 114,
      "value": "application/x-www-form-urlencoded"
    },
    {
      "line": 115,
      "value": "application/json"
    },
    {
      "line": 120,
      "value": ""
    },
    {
      "line": 124,
      "value": "Discord returned no access token"
    },
    {
      "line": 127,
      "value": "application/json"
    },
    {
      "line": 136,
      "value": "Discord returned no user id"
    },
    {
      "line": 140,
      "value": "discord user"
    },
    {
      "line": 141,
      "value": "discord user"
    },
    {
      "line": 149,
      "value": "base64url"
    },
    {
      "line": 155,
      "value": "."
    },
    {
      "line": 166,
      "value": "base64url"
    },
    {
      "line": 166,
      "value": "utf8"
    },
    {
      "line": 168,
      "value": "number"
    },
    {
      "line": 171,
      "value": "discord user"
    },
    {
      "line": 172,
      "value": "discord user"
    },
    {
      "line": 173,
      "value": ""
    }
  ]
}
```

### src/lib/externalObf.functions.ts

Imports: @tanstack/react-start ({ createServerFn }).

Exports: obfuscateMoonwareFn (line 39).

Declared functions:
- Line 5: mwStats() → Promise<{ tokensLeft: number; maxTokens: number }>
- Line 11: mwPurge() → Promise<number>
- Line 24: mwUpload(script: string) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-start"
    },
    {
      "line": 3,
      "value": "https://moonware-obfuscator-fanz.onrender.com"
    },
    {
      "line": 18,
      "value": "DELETE"
    },
    {
      "line": 26,
      "value": "POST"
    },
    {
      "line": 27,
      "value": "Content-Type"
    },
    {
      "line": 27,
      "value": "application/json"
    },
    {
      "line": 39,
      "value": "POST"
    },
    {
      "line": 41,
      "value": ""
    },
    {
      "line": 42,
      "value": "Script required"
    },
    {
      "line": 43,
      "value": "Script too large"
    },
    {
      "line": 61,
      "value": "Moonware upload failed"
    }
  ]
}
```

### src/lib/hits.test.ts

Imports: vitest ({ describe, expect, it }); ./hits ({ qualifiesAsHit }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "vitest"
    },
    {
      "line": 3,
      "value": "./hits"
    },
    {
      "line": 5,
      "value": "hit threshold"
    },
    {
      "line": 6,
      "value": "shows brainrots at exactly 100M/s"
    },
    {
      "line": 7,
      "value": "hides brainrots below 100M/s"
    }
  ]
}
```

### src/lib/hits.ts

Imports: .

Exports: HIT_MIN_VALUE (line 2), qualifiesAsHit (line 4), formatGen (line 8).

Declared functions:
- Line 4: qualifiesAsHit(value: number) → boolean
- Line 8: formatGen(v: number) → string

### src/lib/leaderboard.functions.ts

Imports: @tanstack/react-start ({ createServerFn }).

Exports: getLeaderboard (line 25).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-start"
    },
    {
      "line": 25,
      "value": "GET"
    },
    {
      "line": 26,
      "value": "@/integrations/supabase/client.server"
    },
    {
      "line": 29,
      "value": "hits"
    },
    {
      "line": 30,
      "value": "id,owner_id,hitter_name,hitter_avatar,top_brainrot,top_value,created_at"
    },
    {
      "line": 31,
      "value": "owner_id"
    },
    {
      "line": 31,
      "value": "d:%"
    },
    {
      "line": 32,
      "value": "created_at"
    },
    {
      "line": 34,
      "value": "logger_keys"
    },
    {
      "line": 34,
      "value": "owner_id,discord_name,discord_avatar"
    },
    {
      "line": 34,
      "value": "owner_id"
    },
    {
      "line": 34,
      "value": "d:%"
    },
    {
      "line": 45,
      "value": "Anonymous"
    },
    {
      "line": 65,
      "value": "Unknown"
    }
  ]
}
```

### src/lib/localObf.ts

Imports: .

Exports: obfuscateLocal (line 101), luarmorLoader (line 108).

Declared functions:
- Line 6: randName(len = 8) → inferred
- Line 16: bytesOf(src: string) → number[]
- Line 22: slaxer(src: string) → string
- Line 36: agonix(src: string) → string
- Line 54: b64(bytes: number[]) → string
- Line 67: devtoollab(src: string) → string
- Line 101: obfuscateLocal(src: string, style: LocalObfStyle) → string
- Line 108: luarmorLoader(loaderUrl: string, body: string) → string

Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/lib/loggerKey.functions.ts

Imports: @tanstack/react-start ({ createServerFn }); zod ({ z }).

Exports: listLoggerKeys (line 32), createLoggerKey (line 53), updateLoggerKey (line 77), deleteLoggerKey (line 105).

Declared functions:
- Line 8: ownerOf(auth: string) → Promise<string>
- Line 17: newCode() → string
- Line 23: mask(url: string) → inferred
- Line 28: admin() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-start"
    },
    {
      "line": 2,
      "value": "zod"
    },
    {
      "line": 9,
      "value": "./discordAuth.server"
    },
    {
      "line": 10,
      "value": "."
    },
    {
      "line": 11,
      "value": "d:"
    },
    {
      "line": 12,
      "value": "Not signed in"
    },
    {
      "line": 13,
      "value": "node:crypto"
    },
    {
      "line": 14,
      "value": "x:"
    },
    {
      "line": 14,
      "value": "sha256"
    },
    {
      "line": 14,
      "value": "hex"
    },
    {
      "line": 18,
      "value": "ABCDEFGHJKLMNPQRSTUVWXYZ0123456789"
    },
    {
      "line": 20,
      "value": ""
    },
    {
      "line": 24,
      "value": "/"
    },
    {
      "line": 24,
      "value": ""
    },
    {
      "line": 25,
      "value": "discord.com/api/webhooks/…"
    },
    {
      "line": 29,
      "value": "@/integrations/supabase/client.server"
    },
    {
      "line": 32,
      "value": "POST"
    },
    {
      "line": 36,
      "value": "./discordAuth.server"
    },
    {
      "line": 37,
      "value": "."
    },
    {
      "line": 40,
      "value": "logger_keys"
    },
    {
      "line": 42,
      "value": "owner_id"
    },
    {
      "line": 45,
      "value": "logger_keys"
    },
    {
      "line": 46,
      "value": "code,label,webhook_url,created_at"
    },
    {
      "line": 47,
      "value": "owner_id"
    },
    {
      "line": 48,
      "value": "created_at"
    },
    {
      "line": 49,
      "value": "Couldn't load keys"
    },
    {
      "line": 53,
      "value": "POST"
    },
    {
      "line": 58,
      "value": "That isn't a valid Discord webhook link"
    },
    {
      "line": 61,
      "value": "./discordAuth.server"
    },
    {
      "line": 62,
      "value": "."
    },
    {
      "line": 64,
      "value": "logger_keys"
    },
    {
      "line": 68,
      "value": "Key"
    },
    {
      "line": 73,
      "value": "Couldn't create key"
    },
    {
      "line": 77,
      "value": "POST"
    },
    {
      "line": 92,
      "value": "That isn't a valid Discord webhook link"
    },
    {
      "line": 97,
      "value": "logger_keys"
    },
    {
      "line": 98,
      "value": "exact"
    },
    {
      "line": 99,
      "value": "code"
    },
    {
      "line": 100,
      "value": "owner_id"
    },
    {
      "line": 101,
      "value": "Couldn't update key"
    },
    {
      "line": 105,
      "value": "POST"
    },
    {
      "line": 109,
      "value": "logger_keys"
    },
    {
      "line": 109,
      "value": "code"
    },
    {
      "line": 109,
      "value": "owner_id"
    }
  ]
}
```

### src/lib/loggerKey.server.ts

Imports: .

Exports: encodeLoggerKey (line 22), decodeLoggerKey (line 33), WEBHOOK_RE (line 48).

Declared functions:
- Line 4: b64url(bytes: Uint8Array) → string
- Line 9: unb64url(s: string) → Uint8Array
- Line 15: getKey() → Promise<CryptoKey>
- Line 22: encodeLoggerKey(webhook: string) → Promise<string>
- Line 33: decodeLoggerKey(token: string) → Promise<string | null>

Environment names: DISCORD_SESSION_SECRET.

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 2,
      "value": "LOGGER_KEY_"
    },
    {
      "line": 5,
      "value": ""
    },
    {
      "line": 7,
      "value": "-"
    },
    {
      "line": 7,
      "value": "_"
    },
    {
      "line": 7,
      "value": ""
    },
    {
      "line": 10,
      "value": "+"
    },
    {
      "line": 10,
      "value": "/"
    },
    {
      "line": 10,
      "value": "==="
    },
    {
      "line": 16,
      "value": "DISCORD_SESSION_SECRET"
    },
    {
      "line": 17,
      "value": "Server secret missing"
    },
    {
      "line": 18,
      "value": "SHA-256"
    },
    {
      "line": 18,
      "value": "logger-key:"
    },
    {
      "line": 19,
      "value": "raw"
    },
    {
      "line": 19,
      "value": "AES-GCM"
    },
    {
      "line": 19,
      "value": "encrypt"
    },
    {
      "line": 19,
      "value": "decrypt"
    },
    {
      "line": 25,
      "value": "AES-GCM"
    },
    {
      "line": 38,
      "value": "AES-GCM"
    }
  ]
}
```

### src/lib/luaObf.ts

Imports: .

Exports: weakObfuscate (line 14), obfuscateWebhookLua (line 38).

Declared functions:
- Line 3: b64encode(s: string) → string
- Line 14: weakObfuscate(script: string) → string
- Line 38: obfuscateWebhookLua(url: string, varName: string) → string

Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/lib/owner.server.ts

Imports: .

Exports: ownerOf (line 2).

Declared functions:
- Line 2: ownerOf(auth: string) → Promise<string>

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 3,
      "value": "./discordAuth.server"
    },
    {
      "line": 4,
      "value": "."
    },
    {
      "line": 5,
      "value": "d:"
    },
    {
      "line": 6,
      "value": "Not signed in"
    },
    {
      "line": 7,
      "value": "node:crypto"
    },
    {
      "line": 8,
      "value": "x:"
    },
    {
      "line": 8,
      "value": "sha256"
    },
    {
      "line": 8,
      "value": "hex"
    }
  ]
}
```

### src/lib/ownerAuth.ts

Imports: .

Exports: ownerAuth (line 6), memberSince (line 23).

Declared functions:
- Line 6: ownerAuth() → string
- Line 23: memberSince(discordId: string) → Date | null

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 3,
      "value": "tradescam.v2.discordToken"
    },
    {
      "line": 4,
      "value": "tradescam.v2.deviceSecret"
    },
    {
      "line": 12,
      "value": "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789"
    },
    {
      "line": 13,
      "value": ""
    },
    {
      "line": 18,
      "value": ""
    }
  ]
}
```

### src/lib/paste.functions.ts

Imports: @tanstack/react-start ({ createServerFn }).

Exports: uploadPasteFn (line 108).

Declared functions:
- Line 5: toPastefy(content: string, title: string) → inferred
- Line 19: toPasteRs(content: string) → inferred
- Line 31: toSourceBin(content: string) → inferred
- Line 46: toLuarmor(content: string, title: string) → inferred
- Line 73: toGist(content: string, title: string) → inferred

Environment names: PASTEFY_API_KEY, GITHUB_PERSONAL_ACCESS_TOKEN.

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-start"
    },
    {
      "line": 3,
      "value": "pastefy"
    },
    {
      "line": 3,
      "value": "pasters"
    },
    {
      "line": 3,
      "value": "sourcebin"
    },
    {
      "line": 3,
      "value": "luarmor"
    },
    {
      "line": 3,
      "value": "gist"
    },
    {
      "line": 6,
      "value": "PASTEFY_API_KEY"
    },
    {
      "line": 7,
      "value": "https://pastefy.app/api/v2/paste"
    },
    {
      "line": 8,
      "value": "POST"
    },
    {
      "line": 9,
      "value": "Content-Type"
    },
    {
      "line": 9,
      "value": "application/json"
    },
    {
      "line": 9,
      "value": "application/json"
    },
    {
      "line": 10,
      "value": "UNLISTED"
    },
    {
      "line": 10,
      "value": "PASTE"
    },
    {
      "line": 15,
      "value": "Pastefy returned no id"
    },
    {
      "line": 20,
      "value": "https://paste.rs"
    },
    {
      "line": 21,
      "value": "POST"
    },
    {
      "line": 22,
      "value": "Content-Type"
    },
    {
      "line": 22,
      "value": "text/plain"
    },
    {
      "line": 27,
      "value": "Paste.rs returned no url"
    },
    {
      "line": 32,
      "value": "https://sourceb.in/api/bins"
    },
    {
      "line": 33,
      "value": "POST"
    },
    {
      "line": 34,
      "value": "Content-Type"
    },
    {
      "line": 34,
      "value": "application/json"
    },
    {
      "line": 34,
      "value": "application/json"
    },
    {
      "line": 39,
      "value": "SourceBin returned no key"
    },
    {
      "line": 43,
      "value": "https://c--0e6168b4-7db5-4bc2-92c5-fe0cd28acc4e-prod.lovable.cloud"
    },
    {
      "line": 47,
      "value": ""
    },
    {
      "line": 49,
      "value": "1"
    },
    {
      "line": 51,
      "value": "POST"
    },
    {
      "line": 53,
      "value": "apikey"
    },
    {
      "line": 54,
      "value": "Authorization"
    },
    {
      "line": 55,
      "value": "Content-Type"
    },
    {
      "line": 55,
      "value": "application/json"
    },
    {
      "line": 56,
      "value": "Prefer"
    },
    {
      "line": 56,
      "value": "return=minimal"
    },
    {
      "line": 62,
      "value": "lua"
    },
    {
      "line": 63,
      "value": "public"
    },
    {
      "line": 74,
      "value": "GITHUB_PERSONAL_ACCESS_TOKEN"
    },
    {
      "line": 75,
      "value": "GitHub token not configured"
    },
    {
      "line": 76,
      "value": "script"
    },
    {
      "line": 76,
      "value": "_"
    },
    {
      "line": 76,
      "value": "script"
    },
    {
      "line": 77,
      "value": "https://api.github.com/gists"
    },
    {
      "line": 78,
      "value": "POST"
    },
    {
      "line": 80,
      "value": "Accept"
    },
    {
      "line": 80,
      "value": "application/vnd.github+json"
    },
    {
      "line": 81,
      "value": "Authorization"
    },
    {
      "line": 82,
      "value": "X-GitHub-Api-Version"
    },
    {
      "line": 82,
      "value": "2022-11-28"
    },
    {
      "line": 83,
      "value": "User-Agent"
    },
    {
      "line": 83,
      "value": "lovable-loader"
    },
    {
      "line": 84,
      "value": "Content-Type"
    },
    {
      "line": 84,
      "value": "application/json"
    },
    {
      "line": 87,
      "value": "script"
    },
    {
      "line": 103,
      "value": "Gist returned no raw url"
    },
    {
      "line": 108,
      "value": "POST"
    },
    {
      "line": 110,
      "value": ""
    },
    {
      "line": 111,
      "value": "Content required"
    },
    {
      "line": 112,
      "value": "Content too large"
    },
    {
      "line": 114,
      "value": "pastefy"
    },
    {
      "line": 114,
      "value": "pasters"
    },
    {
      "line": 114,
      "value": "sourcebin"
    },
    {
      "line": 114,
      "value": "luarmor"
    },
    {
      "line": 114,
      "value": "gist"
    },
    {
      "line": 115,
      "value": "Invalid host"
    },
    {
      "line": 116,
      "value": "string"
    },
    {
      "line": 117,
      "value": "trade-scam"
    },
    {
      "line": 120,
      "value": "pasters"
    },
    {
      "line": 121,
      "value": "sourcebin"
    },
    {
      "line": 122,
      "value": "luarmor"
    },
    {
      "line": 123,
      "value": "pastefy"
    },
    {
      "line": 126,
      "value": "./owner.server"
    },
    {
      "line": 128,
      "value": "@/integrations/supabase/client.server"
    },
    {
      "line": 129,
      "value": "saved_scripts"
    },
    {
      "line": 134,
      "value": "save script failed"
    }
  ]
}
```

### src/lib/pastefy.functions.ts

Imports: @tanstack/react-start ({ createServerFn }).

Exports: uploadPastefyFn (line 3).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-start"
    },
    {
      "line": 3,
      "value": "POST"
    },
    {
      "line": 5,
      "value": ""
    },
    {
      "line": 6,
      "value": "Content required"
    },
    {
      "line": 7,
      "value": "Content too large"
    },
    {
      "line": 8,
      "value": "trade-scam"
    },
    {
      "line": 11,
      "value": "https://pastefy.app/api/v2/paste"
    },
    {
      "line": 12,
      "value": "POST"
    },
    {
      "line": 13,
      "value": "Content-Type"
    },
    {
      "line": 13,
      "value": "application/json"
    },
    {
      "line": 13,
      "value": "application/json"
    },
    {
      "line": 17,
      "value": "UNLISTED"
    },
    {
      "line": 18,
      "value": "PASTE"
    },
    {
      "line": 22,
      "value": ""
    },
    {
      "line": 23,
      "value": ""
    },
    {
      "line": 27,
      "value": "Pastefy returned no id"
    }
  ]
}
```

### src/lib/rarities.ts

Imports: .

Exports: RARITIES (line 2), BRAINROT_RARITY (line 4).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 2,
      "value": "OG"
    },
    {
      "line": 2,
      "value": "Secret"
    },
    {
      "line": 2,
      "value": "Brainrot God"
    },
    {
      "line": 2,
      "value": "Mythic"
    },
    {
      "line": 2,
      "value": "Legendary"
    },
    {
      "line": 2,
      "value": "Epic"
    },
    {
      "line": 2,
      "value": "Rare"
    },
    {
      "line": 2,
      "value": "Common"
    },
    {
      "line": 5,
      "value": "Puppetmaster"
    },
    {
      "line": 5,
      "value": "Secret"
    },
    {
      "line": 6,
      "value": "Scarino Crowino"
    },
    {
      "line": 6,
      "value": "Secret"
    },
    {
      "line": 7,
      "value": "Scorpi Inferni"
    },
    {
      "line": 7,
      "value": "Secret"
    },
    {
      "line": 8,
      "value": "Jacko Jakat"
    },
    {
      "line": 8,
      "value": "Secret"
    },
    {
      "line": 9,
      "value": "Spooky Kart"
    },
    {
      "line": 9,
      "value": "Secret"
    },
    {
      "line": 10,
      "value": "Skul Skuli Skuli"
    },
    {
      "line": 10,
      "value": "Brainrot God"
    },
    {
      "line": 11,
      "value": "Skooter Skelly"
    },
    {
      "line": 11,
      "value": "Secret"
    },
    {
      "line": 12,
      "value": "Money Money Cat"
    },
    {
      "line": 12,
      "value": "Secret"
    },
    {
      "line": 13,
      "value": "Fang Fang Draculang"
    },
    {
      "line": 13,
      "value": "Secret"
    },
    {
      "line": 14,
      "value": "Pum Pum Pum"
    },
    {
      "line": 14,
      "value": "Secret"
    },
    {
      "line": 15,
      "value": "Spooky Spooky Sahur"
    },
    {
      "line": 15,
      "value": "Secret"
    },
    {
      "line": 16,
      "value": "Spooketti Tualetti"
    },
    {
      "line": 16,
      "value": "Secret"
    },
    {
      "line": 17,
      "value": "1x1x1x1"
    },
    {
      "line": 17,
      "value": "Secret"
    },
    {
      "line": 18,
      "value": "25"
    },
    {
      "line": 18,
      "value": "Secret"
    },
    {
      "line": 19,
      "value": "4th Bros"
    },
    {
      "line": 19,
      "value": "Secret"
    },
    {
      "line": 20,
      "value": "67"
    },
    {
      "line": 20,
      "value": "Secret"
    },
    {
      "line": 21,
      "value": "Abyssaloco"
    },
    {
      "line": 21,
      "value": "Secret"
    },
    {
      "line": 22,
      "value": "Agarrini la Palini"
    },
    {
      "line": 22,
      "value": "Secret"
    },
    {
      "line": 23,
      "value": "Alessio"
    },
    {
      "line": 23,
      "value": "Brainrot God"
    },
    {
      "line": 24,
      "value": "Anpali Babel"
    },
    {
      "line": 24,
      "value": "Brainrot God"
    },
    {
      "line": 25,
      "value": "Antonio"
    },
    {
      "line": 25,
      "value": "Secret"
    },
    {
      "line": 26,
      "value": "Appelini"
    },
    {
      "line": 26,
      "value": "Brainrot God"
    },
    {
      "line": 27,
      "value": "Aquanaut"
    },
    {
      "line": 27,
      "value": "Brainrot God"
    },
    {
      "line": 28,
      "value": "Aquarino"
    },
    {
      "line": 28,
      "value": "Secret"
    },
    {
      "line": 29,
      "value": "Arca Bros"
    },
    {
      "line": 29,
      "value": "Secret"
    },
    {
      "line": 30,
      "value": "Arcadopus"
    },
    {
      "line": 30,
      "value": "Secret"
    },
    {
      "line": 31,
      "value": "Arcadragon"
    },
    {
      "line": 31,
      "value": "Secret"
    },
    {
      "line": 32,
      "value": "Astrolero Cervalero"
    },
    {
      "line": 32,
      "value": "Brainrot God"
    },
    {
      "line": 33,
      "value": "Avocadini Antilopini"
    },
    {
      "line": 33,
      "value": "Epic"
    },
    {
      "line": 34,
      "value": "Avocadini Guffo"
    },
    {
      "line": 34,
      "value": "Epic"
    },
    {
      "line": 35,
      "value": "Avocadorilla"
    },
    {
      "line": 35,
      "value": "Mythic"
    },
    {
      "line": 36,
      "value": "Bacuru and Egguru"
    },
    {
      "line": 36,
      "value": "Secret"
    },
    {
      "line": 37,
      "value": "Ballerina Cappuccina"
    },
    {
      "line": 37,
      "value": "Legendary"
    },
    {
      "line": 38,
      "value": "Ballerina Peppermintina"
    },
    {
      "line": 38,
      "value": "Brainrot God"
    },
    {
      "line": 39,
      "value": "Ballerino Lololo"
    },
    {
      "line": 39,
      "value": "Brainrot God"
    },
    {
      "line": 40,
      "value": "Bambini Crostini"
    },
    {
      "line": 40,
      "value": "Epic"
    },
    {
      "line": 41,
      "value": "Bambu Bambu Sahur"
    },
    {
      "line": 41,
      "value": "Brainrot God"
    },
    {
      "line": 42,
      "value": "Bananita Dolphinita"
    },
    {
      "line": 42,
      "value": "Epic"
    },
    {
      "line": 43,
      "value": "Bananito"
    },
    {
      "line": 43,
      "value": "Secret"
    },
    {
      "line": 44,
      "value": "Bananito Bandito"
    },
    {
      "line": 44,
      "value": "Mythic"
    },
    {
      "line": 45,
      "value": "Bananito Skelito"
    },
    {
      "line": 45,
      "value": "Secret"
    },
    {
      "line": 46,
      "value": "Bandito Axolito"
    },
    {
      "line": 46,
      "value": "Legendary"
    },
    {
      "line": 47,
      "value": "Bandito Bobritto"
    },
    {
      "line": 47,
      "value": "Rare"
    },
    {
      "line": 48,
      "value": "Baskito"
    },
    {
      "line": 48,
      "value": "Secret"
    },
    {
      "line": 49,
      "value": "Bat-in-the-Box"
    },
    {
      "line": 49,
      "value": "Secret"
    },
    {
      "line": 50,
      "value": "Bearito Cabinito"
    },
    {
      "line": 50,
      "value": "Secret"
    },
    {
      "line": 51,
      "value": "Beavo Potto"
    },
    {
      "line": 51,
      "value": "Brainrot God"
    },
    {
      "line": 52,
      "value": "Bee Loco"
    },
    {
      "line": 52,
      "value": "Mythic"
    },
    {
      "line": 53,
      "value": "Belula Beluga"
    },
    {
      "line": 53,
      "value": "Brainrot God"
    },
    {
      "line": 54,
      "value": "Berenjello Angello"
    },
    {
      "line": 54,
      "value": "Mythic"
    },
    {
      "line": 55,
      "value": "Berryno"
    },
    {
      "line": 55,
      "value": "Secret"
    },
    {
      "line": 56,
      "value": "Bisonte Giuppitere"
    },
    {
      "line": 56,
      "value": "Secret"
    },
    {
      "line": 57,
      "value": "Blackhole Goat"
    },
    {
      "line": 57,
      "value": "Secret"
    },
    {
      "line": 58,
      "value": "Blueberrinni Octopusini"
    },
    {
      "line": 58,
      "value": "Legendary"
    },
    {
      "line": 59,
      "value": "Boatito Auratito"
    },
    {
      "line": 59,
      "value": "Secret"
    },
    {
      "line": 60,
      "value": "Boba Panda"
    },
    {
      "line": 60,
      "value": "Brainrot God"
    },
    {
      "line": 61,
      "value": "Bombardini Tortinii"
    },
    {
      "line": 61,
      "value": "Brainrot God"
    },
    {
      "line": 62,
      "value": "Bombardiro Crocodilo"
    },
    {
      "line": 62,
      "value": "Mythic"
    },
    {
      "line": 63,
      "value": "Bombardiro Vaccariro"
    },
    {
      "line": 63,
      "value": "Secret"
    },
    {
      "line": 64,
      "value": "Bombombini Gusini"
    },
    {
      "line": 64,
      "value": "Mythic"
    },
    {
      "line": 65,
      "value": "Boneca Ambalabu"
    },
    {
      "line": 65,
      "value": "Rare"
    },
    {
      "line": 66,
      "value": "Boo Boo Rocket"
    },
    {
      "line": 66,
      "value": "Secret"
    },
    {
      "line": 67,
      "value": "Boppin Bunny"
    },
    {
      "line": 67,
      "value": "Secret"
    },
    {
      "line": 68,
      "value": "Brainrot God Lucky Block"
    },
    {
      "line": 68,
      "value": "Brainrot God"
    },
    {
      "line": 69,
      "value": "Brasilini Berimbini"
    },
    {
      "line": 69,
      "value": "Brainrot God"
    },
    {
      "line": 70,
      "value": "Brr Brr Patapim"
    },
    {
      "line": 70,
      "value": "Epic"
    },
    {
      "line": 71,
      "value": "Brr es Teh Patipum"
    },
    {
      "line": 71,
      "value": "Brainrot God"
    },
    {
      "line": 72,
      "value": "Brri Brri Bicus Dicus Bombicus"
    },
    {
      "line": 72,
      "value": "Epic"
    },
    {
      "line": 73,
      "value": "Brunito Marsito"
    },
    {
      "line": 73,
      "value": "Secret"
    },
    {
      "line": 74,
      "value": "Brutto Gialutto"
    },
    {
      "line": 74,
      "value": "Mythic"
    },
    {
      "line": 75,
      "value": "Bucketoro"
    },
    {
      "line": 75,
      "value": "Mythic"
    },
    {
      "line": 76,
      "value": "Bufalino Boomberino"
    },
    {
      "line": 76,
      "value": "Secret"
    },
    {
      "line": 77,
      "value": "Buho de Fuego"
    },
    {
      "line": 77,
      "value": "Legendary"
    },
    {
      "line": 78,
      "value": "Buho de Noelo"
    },
    {
      "line": 78,
      "value": "Brainrot God"
    },
    {
      "line": 79,
      "value": "Buho de Volto"
    },
    {
      "line": 79,
      "value": "Secret"
    },
    {
      "line": 80,
      "value": "Buho del Cielo"
    },
    {
      "line": 80,
      "value": "Legendary"
    },
    {
      "line": 81,
      "value": "Bulbito Bandito Traktorito"
    },
    {
      "line": 81,
      "value": "Brainrot God"
    },
    {
      "line": 82,
      "value": "Bumbatron"
    },
    {
      "line": 82,
      "value": "Secret"
    },
    {
      "line": 83,
      "value": "Bunito Bunito Spinito"
    },
    {
      "line": 83,
      "value": "Secret"
    },
    {
      "line": 84,
      "value": "Bunny Bunny Bunny Sahur"
    },
    {
      "line": 84,
      "value": "Secret"
    },
    {
      "line": 85,
      "value": "Bunny Tralala"
    },
    {
      "line": 85,
      "value": "Brainrot God"
    },
    {
      "line": 86,
      "value": "Bunny and Eggy"
    },
    {
      "line": 86,
      "value": "Secret"
    },
    {
      "line": 87,
      "value": "Bunnyman"
    },
    {
      "line": 87,
      "value": "Secret"
    },
    {
      "line": 88,
      "value": "Buntteo"
    },
    {
      "line": 88,
      "value": "Secret"
    },
    {
      "line": 89,
      "value": "Burbaloni Loliloli"
    },
    {
      "line": 89,
      "value": "Legendary"
    },
    {
      "line": 90,
      "value": "Burguro And Fryuro"
    },
    {
      "line": 90,
      "value": "Secret"
    },
    {
      "line": 91,
      "value": "Burrito Bandito"
    },
    {
      "line": 91,
      "value": "Secret"
    },
    {
      "line": 92,
      "value": "Burrito Bat"
    },
    {
      "line": 92,
      "value": "Secret"
    },
    {
      "line": 93,
      "value": "Cacasito Satalito"
    },
    {
      "line": 93,
      "value": "Brainrot God"
    },
    {
      "line": 94,
      "value": "Cachorrito Melonito"
    },
    {
      "line": 94,
      "value": "Mythic"
    },
    {
      "line": 95,
      "value": "Cacto Hipopotamo"
    },
    {
      "line": 95,
      "value": "Rare"
    },
    {
      "line": 96,
      "value": "Camera Ramena"
    },
    {
      "line": 96,
      "value": "Secret"
    },
    {
      "line": 97,
      "value": "Candi Corni"
    },
    {
      "line": 97,
      "value": "Brainrot God"
    },
    {
      "line": 98,
      "value": "Candini Fluffini"
    },
    {
      "line": 98,
      "value": "Secret"
    },
    {
      "line": 99,
      "value": "Cangurato Gelato"
    },
    {
      "line": 99,
      "value": "Secret"
    },
    {
      "line": 100,
      "value": "Capi Taco"
    },
    {
      "line": 100,
      "value": "Brainrot God"
    },
    {
      "line": 101,
      "value": "Capibaro Celestino"
    },
    {
      "line": 101,
      "value": "Secret"
    },
    {
      "line": 102,
      "value": "Capitano Americano"
    },
    {
      "line": 102,
      "value": "Secret"
    },
    {
      "line": 103,
      "value": "Capitano Gullini"
    },
    {
      "line": 103,
      "value": "Secret"
    },
    {
      "line": 104,
      "value": "Capitano Moby"
    },
    {
      "line": 104,
      "value": "Secret"
    },
    {
      "line": 105,
      "value": "Cappuccino Assassino"
    },
    {
      "line": 105,
      "value": "Epic"
    },
    {
      "line": 106,
      "value": "Cappuccino Clownino"
    },
    {
      "line": 106,
      "value": "Brainrot God"
    },
    {
      "line": 107,
      "value": "Caramello Filtrello"
    },
    {
      "line": 107,
      "value": "Legendary"
    },
    {
      "line": 108,
      "value": "Carloo"
    },
    {
      "line": 108,
      "value": "Mythic"
    },
    {
      "line": 109,
      "value": "Carrotini Brainini"
    },
    {
      "line": 109,
      "value": "Mythic"
    },
    {
      "line": 110,
      "value": "Cash or Card"
    },
    {
      "line": 110,
      "value": "Secret"
    },
    {
      "line": 111,
      "value": "Cavallo Virtuoso"
    },
    {
      "line": 111,
      "value": "Mythic"
    },
    {
      "line": 112,
      "value": "Caylusaurus"
    },
    {
      "line": 112,
      "value": "Secret"
    },
    {
      "line": 113,
      "value": "Celestial Pegasus"
    },
    {
      "line": 113,
      "value": "Secret"
    },
    {
      "line": 114,
      "value": "Celularcini Viciosini"
    },
    {
      "line": 114,
      "value": "Secret"
    },
    {
      "line": 115,
      "value": "Centrucci Nuclucci"
    },
    {
      "line": 115,
      "value": "Mythic"
    },
    {
      "line": 116,
      "value": "Cerberus"
    },
    {
      "line": 116,
      "value": "Secret"
    },
    {
      "line": 117,
      "value": "Chachechi"
    },
    {
      "line": 117,
      "value": "Secret"
    },
    {
      "line": 118,
      "value": "Chef Crabracadabra"
    },
    {
      "line": 118,
      "value": "Legendary"
    },
    {
      "line": 119,
      "value": "Chicken Zombie"
    },
    {
      "line": 119,
      "value": "Secret"
    },
    {
      "line": 120,
      "value": "Chicleteira Bicicleteira"
    },
    {
      "line": 120,
      "value": "Secret"
    },
    {
      "line": 121,
      "value": "Chicleteira Champeona"
    },
    {
      "line": 121,
      "value": "Secret"
    },
    {
      "line": 122,
      "value": "Chicleteira Cupideira"
    },
    {
      "line": 122,
      "value": "Secret"
    },
    {
      "line": 123,
      "value": "Chicleteira Noelteira"
    },
    {
      "line": 123,
      "value": "Secret"
    },
    {
      "line": 124,
      "value": "Chicleteira Surfeiteira"
    },
    {
      "line": 124,
      "value": "Secret"
    },
    {
      "line": 125,
      "value": "Chicleteirina Bicicleteirina"
    },
    {
      "line": 125,
      "value": "Secret"
    },
    {
      "line": 126,
      "value": "Chicli Chicla"
    },
    {
      "line": 126,
      "value": "Secret"
    },
    {
      "line": 127,
      "value": "Chihuanini Taconini"
    },
    {
      "line": 127,
      "value": "Brainrot God"
    },
    {
      "line": 128,
      "value": "Chill Puppy"
    },
    {
      "line": 128,
      "value": "Secret"
    },
    {
      "line": 129,
      "value": "Chillin Chili"
    },
    {
      "line": 129,
      "value": "Secret"
    },
    {
      "line": 130,
      "value": "Chimnino"
    },
    {
      "line": 130,
      "value": "Secret"
    },
    {
      "line": 131,
      "value": "Chimpanzini Bananini"
    },
    {
      "line": 131,
      "value": "Legendary"
    },
    {
      "line": 132,
      "value": "Chimpanzini Spiderini"
    },
    {
      "line": 132,
      "value": "Secret"
    },
    {
      "line": 133,
      "value": "Chipso and Queso"
    },
    {
      "line": 133,
      "value": "Secret"
    },
    {
      "line": 134,
      "value": "Chocco Bunny"
    },
    {
      "line": 134,
      "value": "Legendary"
    },
    {
      "line": 135,
      "value": "Chrismasmamat"
    },
    {
      "line": 135,
      "value": "Brainrot God"
    },
    {
      "line": 136,
      "value": "Churrito Bunnito"
    },
    {
      "line": 136,
      "value": "Secret"
    },
    {
      "line": 137,
      "value": "Cigno Fulgoro"
    },
    {
      "line": 137,
      "value": "Secret"
    },
    {
      "line": 138,
      "value": "Clickerino Crabo"
    },
    {
      "line": 138,
      "value": "Legendary"
    },
    {
      "line": 139,
      "value": "Cloverat Clapat"
    },
    {
      "line": 139,
      "value": "Secret"
    },
    {
      "line": 140,
      "value": "Clovkur Kurkur"
    },
    {
      "line": 140,
      "value": "Brainrot God"
    },
    {
      "line": 141,
      "value": "Co Co Co Sahur"
    },
    {
      "line": 141,
      "value": "Secret"
    },
    {
      "line": 142,
      "value": "Cobra Gelato"
    },
    {
      "line": 142,
      "value": "Secret"
    },
    {
      "line": 143,
      "value": "Coco and Mango"
    },
    {
      "line": 143,
      "value": "Secret"
    },
    {
      "line": 144,
      "value": "Cocoa Assassino"
    },
    {
      "line": 144,
      "value": "Brainrot God"
    },
    {
      "line": 145,
      "value": "Cocofanto Elefanto"
    },
    {
      "line": 145,
      "value": "Brainrot God"
    },
    {
      "line": 146,
      "value": "Cocosini Mama"
    },
    {
      "line": 146,
      "value": "Legendary"
    },
    {
      "line": 147,
      "value": "Cocoteddy"
    },
    {
      "line": 147,
      "value": "Mythic"
    },
    {
      "line": 148,
      "value": "Coffin Tung Tung Tung Sahur"
    },
    {
      "line": 148,
      "value": "Secret"
    },
    {
      "line": 149,
      "value": "Cola Cat"
    },
    {
      "line": 149,
      "value": "Secret"
    },
    {
      "line": 150,
      "value": "Combinasion (Disambiguation)"
    },
    {
      "line": 150,
      "value": "Secret"
    },
    {
      "line": 151,
      "value": "Conetto Morsetto"
    },
    {
      "line": 151,
      "value": "Secret"
    },
    {
      "line": 152,
      "value": "Cooki and Milki"
    },
    {
      "line": 152,
      "value": "Secret"
    },
    {
      "line": 153,
      "value": "Corn Corn Corn Sahur"
    },
    {
      "line": 153,
      "value": "Brainrot God"
    },
    {
      "line": 154,
      "value": "Crabbo Limonetta"
    },
    {
      "line": 154,
      "value": "Brainrot God"
    },
    {
      "line": 155,
      "value": "Craburger"
    },
    {
      "line": 155,
      "value": "Secret"
    },
    {
      "line": 156,
      "value": "Cuadramat and Pakrahmatmamat"
    },
    {
      "line": 156,
      "value": "Secret"
    },
    {
      "line": 157,
      "value": "Cupcake Koala"
    },
    {
      "line": 157,
      "value": "Rare"
    },
    {
      "line": 158,
      "value": "Cupid Cupid Sahur"
    },
    {
      "line": 158,
      "value": "Secret"
    },
    {
      "line": 159,
      "value": "Cupid Hotspot"
    },
    {
      "line": 159,
      "value": "Secret"
    },
    {
      "line": 160,
      "value": "DJ Panda"
    },
    {
      "line": 160,
      "value": "Secret"
    },
    {
      "line": 161,
      "value": "Deputy Leopard"
    },
    {
      "line": 161,
      "value": "Secret"
    },
    {
      "line": 162,
      "value": "Digi Narwhal"
    },
    {
      "line": 162,
      "value": "Secret"
    },
    {
      "line": 163,
      "value": "Divino Platypio"
    },
    {
      "line": 163,
      "value": "Brainrot God"
    },
    {
      "line": 164,
      "value": "Doi Doi Do"
    },
    {
      "line": 164,
      "value": "Epic"
    },
    {
      "line": 165,
      "value": "Dolphini Jetskini"
    },
    {
      "line": 165,
      "value": "Brainrot God"
    },
    {
      "line": 166,
      "value": "Donkeyturbo Express"
    },
    {
      "line": 166,
      "value": "Secret"
    },
    {
      "line": 167,
      "value": "Draculino"
    },
    {
      "line": 167,
      "value": "Secret"
    },
    {
      "line": 168,
      "value": "Dragon Aquanini"
    },
    {
      "line": 168,
      "value": "Secret"
    },
    {
      "line": 169,
      "value": "Dragon Cannelloni"
    },
    {
      "line": 169,
      "value": "Secret"
    },
    {
      "line": 170,
      "value": "Dragon Gingerini"
    },
    {
      "line": 170,
      "value": "Secret"
    },
    {
      "line": 171,
      "value": "Dragon Skeletonini"
    },
    {
      "line": 171,
      "value": "Secret"
    },
    {
      "line": 172,
      "value": "Dug dug dug"
    },
    {
      "line": 172,
      "value": "Secret"
    },
    {
      "line": 173,
      "value": "Duggy Bros"
    },
    {
      "line": 173,
      "value": "Secret"
    },
    {
      "line": 174,
      "value": "Dul Dul Dul"
    },
    {
      "line": 174,
      "value": "Secret"
    },
    {
      "line": 175,
      "value": "Dumborino Miracello"
    },
    {
      "line": 175,
      "value": "Brainrot God"
    },
    {
      "line": 176,
      "value": "Duo Brainrots"
    },
    {
      "line": 176,
      "value": "Secret"
    },
    {
      "line": 177,
      "value": "Easter Easter Easter Sahur"
    },
    {
      "line": 177,
      "value": "Secret"
    },
    {
      "line": 178,
      "value": "Eggdin Egg Egg Dun"
    },
    {
      "line": 178,
      "value": "Brainrot God"
    },
    {
      "line": 179,
      "value": "Eid Eid Eid Sahur"
    },
    {
      "line": 179,
      "value": "Secret"
    },
    {
      "line": 180,
      "value": "Electro Quacko"
    },
    {
      "line": 180,
      "value": "Legendary"
    },
    {
      "line": 181,
      "value": "Elefanto Frigo"
    },
    {
      "line": 181,
      "value": "Secret"
    },
    {
      "line": 182,
      "value": "Epic"
    },
    {
      "line": 182,
      "value": "Epic"
    },
    {
      "line": 183,
      "value": "Esok Goala"
    },
    {
      "line": 183,
      "value": "Secret"
    },
    {
      "line": 184,
      "value": "Esok Sekolah"
    },
    {
      "line": 184,
      "value": "Secret"
    },
    {
      "line": 185,
      "value": "Espresso Signora"
    },
    {
      "line": 185,
      "value": "Brainrot God"
    },
    {
      "line": 186,
      "value": "Eviledon"
    },
    {
      "line": 186,
      "value": "Secret"
    },
    {
      "line": 187,
      "value": "Examen Bros"
    },
    {
      "line": 187,
      "value": "Secret"
    },
    {
      "line": 188,
      "value": "Extinct Ballerina"
    },
    {
      "line": 188,
      "value": "Brainrot God"
    },
    {
      "line": 189,
      "value": "Extinct Matteo"
    },
    {
      "line": 189,
      "value": "Secret"
    },
    {
      "line": 190,
      "value": "Extinct Tralalero"
    },
    {
      "line": 190,
      "value": "Secret"
    },
    {
      "line": 191,
      "value": "Fangaro Lupino"
    },
    {
      "line": 191,
      "value": "Secret"
    },
    {
      "line": 192,
      "value": "Festive 67"
    },
    {
      "line": 192,
      "value": "Secret"
    },
    {
      "line": 193,
      "value": "Fishboard"
    },
    {
      "line": 193,
      "value": "Secret"
    },
    {
      "line": 194,
      "value": "Fishing Event"
    },
    {
      "line": 194,
      "value": "Secret"
    },
    {
      "line": 195,
      "value": "Fishino Clownino"
    },
    {
      "line": 195,
      "value": "Secret"
    },
    {
      "line": 196,
      "value": "Fizzy Soda"
    },
    {
      "line": 196,
      "value": "Mythic"
    },
    {
      "line": 197,
      "value": "Flancito"
    },
    {
      "line": 197,
      "value": "Secret"
    },
    {
      "line": 198,
      "value": "Flappin Clover"
    },
    {
      "line": 198,
      "value": "Secret"
    },
    {
      "line": 199,
      "value": "Flipa Sandala"
    },
    {
      "line": 199,
      "value": "Secret"
    },
    {
      "line": 200,
      "value": "Flippo Marino"
    },
    {
      "line": 200,
      "value": "Brainrot God"
    },
    {
      "line": 201,
      "value": "Fluriflura"
    },
    {
      "line": 201,
      "value": "Common"
    },
    {
      "line": 202,
      "value": "Flying Dutchman"
    },
    {
      "line": 202,
      "value": "Secret"
    },
    {
      "line": 203,
      "value": "Fortunu and Cashuru"
    },
    {
      "line": 203,
      "value": "Secret"
    },
    {
      "line": 204,
      "value": "Foxini Lanternini"
    },
    {
      "line": 204,
      "value": "Secret"
    },
    {
      "line": 205,
      "value": "Fragola La La La"
    },
    {
      "line": 205,
      "value": "Secret"
    },
    {
      "line": 206,
      "value": "Fragrama and Chocrama"
    },
    {
      "line": 206,
      "value": "Secret"
    },
    {
      "line": 207,
      "value": "Frankentteo"
    },
    {
      "line": 207,
      "value": "Secret"
    },
    {
      "line": 208,
      "value": "Frigo Camelo"
    },
    {
      "line": 208,
      "value": "Mythic"
    },
    {
      "line": 209,
      "value": "Frio Ninja"
    },
    {
      "line": 209,
      "value": "Brainrot God"
    },
    {
      "line": 210,
      "value": "Frogato Pirato"
    },
    {
      "line": 210,
      "value": "Epic"
    },
    {
      "line": 211,
      "value": "Frogo Elfo"
    },
    {
      "line": 211,
      "value": "Rare"
    },
    {
      "line": 212,
      "value": "Frostino Vampiro"
    },
    {
      "line": 212,
      "value": "Mythic"
    },
    {
      "line": 213,
      "value": "Frullato Framingo"
    },
    {
      "line": 213,
      "value": "Secret"
    },
    {
      "line": 214,
      "value": "Futbolini Skatini"
    },
    {
      "line": 214,
      "value": "Secret"
    },
    {
      "line": 215,
      "value": "GOAT"
    },
    {
      "line": 215,
      "value": "Secret"
    },
    {
      "line": 216,
      "value": "Ganganzelli Trulala"
    },
    {
      "line": 216,
      "value": "Mythic"
    },
    {
      "line": 217,
      "value": "Gangster Footera"
    },
    {
      "line": 217,
      "value": "Rare"
    },
    {
      "line": 218,
      "value": "Garama and Madundung"
    },
    {
      "line": 218,
      "value": "Secret"
    },
    {
      "line": 219,
      "value": "Gato Celesto"
    },
    {
      "line": 219,
      "value": "Epic"
    },
    {
      "line": 220,
      "value": "Gattatino Neonino"
    },
    {
      "line": 220,
      "value": "Brainrot God"
    },
    {
      "line": 221,
      "value": "Gattatino Nyanino"
    },
    {
      "line": 221,
      "value": "Brainrot God"
    },
    {
      "line": 222,
      "value": "Gattino Hydrantino"
    },
    {
      "line": 222,
      "value": "Secret"
    },
    {
      "line": 223,
      "value": "Gattito Tacoto"
    },
    {
      "line": 223,
      "value": "Brainrot God"
    },
    {
      "line": 224,
      "value": "Gelatina Volatina"
    },
    {
      "line": 224,
      "value": "Secret"
    },
    {
      "line": 225,
      "value": "Gelato Lumacho"
    },
    {
      "line": 225,
      "value": "Secret"
    },
    {
      "line": 226,
      "value": "Giftini Spyderini"
    },
    {
      "line": 226,
      "value": "Secret"
    },
    {
      "line": 227,
      "value": "Ginger Cisterna"
    },
    {
      "line": 227,
      "value": "Brainrot God"
    },
    {
      "line": 228,
      "value": "Ginger Gerat"
    },
    {
      "line": 228,
      "value": "Secret"
    },
    {
      "line": 229,
      "value": "Ginger Globo"
    },
    {
      "line": 229,
      "value": "Brainrot God"
    },
    {
      "line": 230,
      "value": "Girafa Celestre"
    },
    {
      "line": 230,
      "value": "Brainrot God"
    },
    {
      "line": 231,
      "value": "Girafini Raftini"
    },
    {
      "line": 231,
      "value": "Secret"
    },
    {
      "line": 232,
      "value": "Glaciator"
    },
    {
      "line": 232,
      "value": "Secret"
    },
    {
      "line": 233,
      "value": "Globa Steppa"
    },
    {
      "line": 233,
      "value": "Secret"
    },
    {
      "line": 234,
      "value": "Glorbo Fruttodrillo"
    },
    {
      "line": 234,
      "value": "Legendary"
    },
    {
      "line": 235,
      "value": "Gobblino Uniciclino"
    },
    {
      "line": 235,
      "value": "Secret"
    },
    {
      "line": 236,
      "value": "Gold Egg"
    },
    {
      "line": 236,
      "value": "Secret"
    },
    {
      "line": 237,
      "value": "Gold Elf"
    },
    {
      "line": 237,
      "value": "Secret"
    },
    {
      "line": 238,
      "value": "Gold Gold Gold"
    },
    {
      "line": 238,
      "value": "Secret"
    },
    {
      "line": 239,
      "value": "Gold and Diamond"
    },
    {
      "line": 239,
      "value": "Secret"
    },
    {
      "line": 240,
      "value": "Gorillo Subwoofero"
    },
    {
      "line": 240,
      "value": "Secret"
    },
    {
      "line": 241,
      "value": "Gorillo Watermelondrillo"
    },
    {
      "line": 241,
      "value": "Mythic"
    },
    {
      "line": 242,
      "value": "Grabatron"
    },
    {
      "line": 242,
      "value": "Secret"
    },
    {
      "line": 243,
      "value": "Graipuss Medussi"
    },
    {
      "line": 243,
      "value": "Secret"
    },
    {
      "line": 244,
      "value": "Granchiello Spiritell"
    },
    {
      "line": 244,
      "value": "Brainrot God"
    },
    {
      "line": 245,
      "value": "Granny"
    },
    {
      "line": 245,
      "value": "Secret"
    },
    {
      "line": 246,
      "value": "Griffin"
    },
    {
      "line": 246,
      "value": "Secret"
    },
    {
      "line": 247,
      "value": "Grim Cheese"
    },
    {
      "line": 247,
      "value": "Secret"
    },
    {
      "line": 248,
      "value": "Gub"
    },
    {
      "line": 248,
      "value": "Secret"
    },
    {
      "line": 249,
      "value": "Guerriro Digitale"
    },
    {
      "line": 249,
      "value": "Secret"
    },
    {
      "line": 250,
      "value": "Guest 666"
    },
    {
      "line": 250,
      "value": "Secret"
    },
    {
      "line": 251,
      "value": "Gym Bros"
    },
    {
      "line": 251,
      "value": "Secret"
    },
    {
      "line": 252,
      "value": "Harpuccino"
    },
    {
      "line": 252,
      "value": "Mythic"
    },
    {
      "line": 253,
      "value": "Headless Horseman"
    },
    {
      "line": 253,
      "value": "OG"
    },
    {
      "line": 254,
      "value": "Hippo Golazo"
    },
    {
      "line": 254,
      "value": "Secret"
    },
    {
      "line": 255,
      "value": "Hippo Jacuzzo"
    },
    {
      "line": 255,
      "value": "Brainrot God"
    },
    {
      "line": 256,
      "value": "Ho Ho Ho Sahur"
    },
    {
      "line": 256,
      "value": "Secret"
    },
    {
      "line": 257,
      "value": "Holy Arepa"
    },
    {
      "line": 257,
      "value": "Common"
    },
    {
      "line": 258,
      "value": "Honey Honey Bear"
    },
    {
      "line": 258,
      "value": "Secret"
    },
    {
      "line": 259,
      "value": "Honey Honey Narwhal"
    },
    {
      "line": 259,
      "value": "Secret"
    },
    {
      "line": 260,
      "value": "Hopilikalika Hopilikalako"
    },
    {
      "line": 260,
      "value": "Secret"
    },
    {
      "line": 261,
      "value": "Horegini Boom"
    },
    {
      "line": 261,
      "value": "Secret"
    },
    {
      "line": 262,
      "value": "Hydra Bunny"
    },
    {
      "line": 262,
      "value": "Secret"
    },
    {
      "line": 263,
      "value": "Hydra Dragon Cannelloni"
    },
    {
      "line": 263,
      "value": "Secret"
    },
    {
      "line": 264,
      "value": "Hydra Serpent"
    },
    {
      "line": 264,
      "value": "Secret"
    },
    {
      "line": 265,
      "value": "Ice Dragon"
    },
    {
      "line": 265,
      "value": "Secret"
    },
    {
      "line": 266,
      "value": "Jacko Jack Jack"
    },
    {
      "line": 266,
      "value": "Brainrot God"
    },
    {
      "line": 267,
      "value": "Jacko Spaventosa"
    },
    {
      "line": 267,
      "value": "Mythic"
    },
    {
      "line": 268,
      "value": "Jackorilla"
    },
    {
      "line": 268,
      "value": "Secret"
    },
    {
      "line": 269,
      "value": "Jelly Moby"
    },
    {
      "line": 269,
      "value": "Secret"
    },
    {
      "line": 270,
      "value": "Jingle Jingle Sahur"
    },
    {
      "line": 270,
      "value": "Mythic"
    },
    {
      "line": 271,
      "value": "Job Job Job Sahur"
    },
    {
      "line": 271,
      "value": "Secret"
    },
    {
      "line": 272,
      "value": "John Doe"
    },
    {
      "line": 272,
      "value": "Secret"
    },
    {
      "line": 273,
      "value": "John Pork"
    },
    {
      "line": 273,
      "value": "OG"
    },
    {
      "line": 274,
      "value": "Jolly Jolly Sahur"
    },
    {
      "line": 274,
      "value": "Secret"
    },
    {
      "line": 275,
      "value": "Kalika Bros"
    },
    {
      "line": 275,
      "value": "Secret"
    },
    {
      "line": 276,
      "value": "Karker Sahur"
    },
    {
      "line": 276,
      "value": "Secret"
    },
    {
      "line": 277,
      "value": "Karkerheart Luvkur"
    },
    {
      "line": 277,
      "value": "Brainrot God"
    },
    {
      "line": 278,
      "value": "Karkerkar Kurkur"
    },
    {
      "line": 278,
      "value": "Secret"
    },
    {
      "line": 279,
      "value": "Karkerkur Family"
    },
    {
      "line": 279,
      "value": "Secret"
    },
    {
      "line": 280,
      "value": "Ketchuru and Musturu"
    },
    {
      "line": 280,
      "value": "Secret"
    },
    {
      "line": 281,
      "value": "Ketupat Bros"
    },
    {
      "line": 281,
      "value": "Secret"
    },
    {
      "line": 282,
      "value": "Ketupat Kepat"
    },
    {
      "line": 282,
      "value": "Secret"
    },
    {
      "line": 283,
      "value": "Koala Parabala"
    },
    {
      "line": 283,
      "value": "Brainrot God"
    },
    {
      "line": 284,
      "value": "Kraken"
    },
    {
      "line": 284,
      "value": "Secret"
    },
    {
      "line": 285,
      "value": "Krupuk Pagi Pagi"
    },
    {
      "line": 285,
      "value": "Brainrot God"
    },
    {
      "line": 286,
      "value": "La Anniversary Grande"
    },
    {
      "line": 286,
      "value": "Secret"
    },
    {
      "line": 287,
      "value": "La Breakfast Combinasion"
    },
    {
      "line": 287,
      "value": "Secret"
    },
    {
      "line": 288,
      "value": "La Casa Boo"
    },
    {
      "line": 288,
      "value": "Secret"
    },
    {
      "line": 289,
      "value": "La Craft Machine"
    },
    {
      "line": 289,
      "value": "Secret"
    },
    {
      "line": 290,
      "value": "La Cucaracha"
    },
    {
      "line": 290,
      "value": "Secret"
    },
    {
      "line": 291,
      "value": "La Easter Grande"
    },
    {
      "line": 291,
      "value": "Secret"
    },
    {
      "line": 292,
      "value": "La Extinct Grande"
    },
    {
      "line": 292,
      "value": "Secret"
    },
    {
      "line": 293,
      "value": "La Food Combinasion"
    },
    {
      "line": 293,
      "value": "Secret"
    },
    {
      "line": 294,
      "value": "La Fuse Machine"
    },
    {
      "line": 294,
      "value": "Secret"
    },
    {
      "line": 295,
      "value": "La Ginger Sekolah"
    },
    {
      "line": 295,
      "value": "Secret"
    },
    {
      "line": 296,
      "value": "La Grande Combinasion"
    },
    {
      "line": 296,
      "value": "Secret"
    },
    {
      "line": 297,
      "value": "La Jolly Grande"
    },
    {
      "line": 297,
      "value": "Secret"
    },
    {
      "line": 298,
      "value": "La Karkerkar Combinasion"
    },
    {
      "line": 298,
      "value": "Secret"
    },
    {
      "line": 299,
      "value": "La Lucky Grande"
    },
    {
      "line": 299,
      "value": "Secret"
    },
    {
      "line": 300,
      "value": "La Romantic Grande"
    },
    {
      "line": 300,
      "value": "Secret"
    },
    {
      "line": 301,
      "value": "La Sahur Combinasion"
    },
    {
      "line": 301,
      "value": "Secret"
    },
    {
      "line": 302,
      "value": "La Secret Combinasion"
    },
    {
      "line": 302,
      "value": "Secret"
    },
    {
      "line": 303,
      "value": "La Spooky Grande"
    },
    {
      "line": 303,
      "value": "Secret"
    },
    {
      "line": 304,
      "value": "La Summer Grande"
    },
    {
      "line": 304,
      "value": "Secret"
    },
    {
      "line": 305,
      "value": "La Supreme Combinasion"
    },
    {
      "line": 305,
      "value": "Secret"
    },
    {
      "line": 306,
      "value": "La Taco Combinasion"
    },
    {
      "line": 306,
      "value": "Secret"
    },
    {
      "line": 307,
      "value": "La Vacca Jacko Linterino"
    },
    {
      "line": 307,
      "value": "Secret"
    },
    {
      "line": 308,
      "value": "La Vacca Lepre Lepreino"
    },
    {
      "line": 308,
      "value": "Secret"
    },
    {
      "line": 309,
      "value": "La Vacca Prese Presente"
    },
    {
      "line": 309,
      "value": "Secret"
    },
    {
      "line": 310,
      "value": "La Vacca Saturno Saturnita"
    },
    {
      "line": 310,
      "value": "Secret"
    },
    {
      "line": 311,
      "value": "Las Capuchinas"
    },
    {
      "line": 311,
      "value": "Brainrot God"
    },
    {
      "line": 312,
      "value": "Las Sis"
    },
    {
      "line": 312,
      "value": "Secret"
    },
    {
      "line": 313,
      "value": "Las Tralaleritas"
    },
    {
      "line": 313,
      "value": "Secret"
    },
    {
      "line": 314,
      "value": "Las Vaquitas Saturnitas"
    },
    {
      "line": 314,
      "value": "Secret"
    },
    {
      "line": 315,
      "value": "Lavadorito Spinito"
    },
    {
      "line": 315,
      "value": "Secret"
    },
    {
      "line": 316,
      "value": "Lavamanta"
    },
    {
      "line": 316,
      "value": "Secret"
    },
    {
      "line": 317,
      "value": "Lazy Ducky"
    },
    {
      "line": 317,
      "value": "Brainrot God"
    },
    {
      "line": 318,
      "value": "Legendary"
    },
    {
      "line": 318,
      "value": "Legendary"
    },
    {
      "line": 319,
      "value": "Lemonita Splashita"
    },
    {
      "line": 319,
      "value": "Brainrot God"
    },
    {
      "line": 320,
      "value": "Lerulerulerule"
    },
    {
      "line": 320,
      "value": "Mythic"
    },
    {
      "line": 321,
      "value": "Lionel Cactuseli"
    },
    {
      "line": 321,
      "value": "Legendary"
    },
    {
      "line": 322,
      "value": "Lionello Casarello"
    },
    {
      "line": 322,
      "value": "Secret"
    },
    {
      "line": 323,
      "value": "Lirilì Larilà"
    },
    {
      "line": 323,
      "value": "Common"
    },
    {
      "line": 324,
      "value": "List List List Sahur"
    },
    {
      "line": 324,
      "value": "Secret"
    },
    {
      "line": 325,
      "value": "Los 25"
    },
    {
      "line": 325,
      "value": "Secret"
    },
    {
      "line": 326,
      "value": "Los 67"
    },
    {
      "line": 326,
      "value": "Secret"
    },
    {
      "line": 327,
      "value": "Los Admins"
    },
    {
      "line": 327,
      "value": "Secret"
    },
    {
      "line": 328,
      "value": "Los Amigos"
    },
    {
      "line": 328,
      "value": "Secret"
    },
    {
      "line": 329,
      "value": "Los Bombinitos"
    },
    {
      "line": 329,
      "value": "Brainrot God"
    },
    {
      "line": 330,
      "value": "Los Bros"
    },
    {
      "line": 330,
      "value": "Secret"
    },
    {
      "line": 331,
      "value": "Los Bunitos"
    },
    {
      "line": 331,
      "value": "Secret"
    },
    {
      "line": 332,
      "value": "Los Burritos"
    },
    {
      "line": 332,
      "value": "Secret"
    },
    {
      "line": 333,
      "value": "Los Candies"
    },
    {
      "line": 333,
      "value": "Secret"
    },
    {
      "line": 334,
      "value": "Los Chicleteiras"
    },
    {
      "line": 334,
      "value": "Secret"
    },
    {
      "line": 335,
      "value": "Los Chihuaninis"
    },
    {
      "line": 335,
      "value": "Brainrot God"
    },
    {
      "line": 336,
      "value": "Los Chillis"
    },
    {
      "line": 336,
      "value": "Secret"
    },
    {
      "line": 337,
      "value": "Los Combinasionas"
    },
    {
      "line": 337,
      "value": "Secret"
    },
    {
      "line": 338,
      "value": "Los Cornis"
    },
    {
      "line": 338,
      "value": "Secret"
    },
    {
      "line": 339,
      "value": "Los Crocodillitos"
    },
    {
      "line": 339,
      "value": "Brainrot God"
    },
    {
      "line": 340,
      "value": "Los Cucarachas"
    },
    {
      "line": 340,
      "value": "Secret"
    },
    {
      "line": 341,
      "value": "Los Cupids"
    },
    {
      "line": 341,
      "value": "Secret"
    },
    {
      "line": 342,
      "value": "Los Dragons"
    },
    {
      "line": 342,
      "value": "Secret"
    },
    {
      "line": 343,
      "value": "Los Fruits"
    },
    {
      "line": 343,
      "value": "Secret"
    },
    {
      "line": 344,
      "value": "Los Gattitos"
    },
    {
      "line": 344,
      "value": "Brainrot God"
    },
    {
      "line": 345,
      "value": "Los Hackers"
    },
    {
      "line": 345,
      "value": "Secret"
    },
    {
      "line": 346,
      "value": "Los Hotspotsitos"
    },
    {
      "line": 346,
      "value": "Secret"
    },
    {
      "line": 347,
      "value": "Los Jobcitos"
    },
    {
      "line": 347,
      "value": "Secret"
    },
    {
      "line": 348,
      "value": "Los Jolly Combinasionas"
    },
    {
      "line": 348,
      "value": "Secret"
    },
    {
      "line": 349,
      "value": "Los Karkeritos"
    },
    {
      "line": 349,
      "value": "Secret"
    },
    {
      "line": 350,
      "value": "Los Mariachis"
    },
    {
      "line": 350,
      "value": "Secret"
    },
    {
      "line": 351,
      "value": "Los Matteos"
    },
    {
      "line": 351,
      "value": "Secret"
    },
    {
      "line": 352,
      "value": "Los Mi Gatitos"
    },
    {
      "line": 352,
      "value": "Secret"
    },
    {
      "line": 353,
      "value": "Los Mobilis"
    },
    {
      "line": 353,
      "value": "Secret"
    },
    {
      "line": 354,
      "value": "Los Noobinis"
    },
    {
      "line": 354,
      "value": "Mythic"
    },
    {
      "line": 355,
      "value": "Los Nooo My Hotspotsitos"
    },
    {
      "line": 355,
      "value": "Secret"
    },
    {
      "line": 356,
      "value": "Los Orcalitos"
    },
    {
      "line": 356,
      "value": "Brainrot God"
    },
    {
      "line": 357,
      "value": "Los Planitos"
    },
    {
      "line": 357,
      "value": "Secret"
    },
    {
      "line": 358,
      "value": "Los Primos"
    },
    {
      "line": 358,
      "value": "Secret"
    },
    {
      "line": 359,
      "value": "Los Puggies"
    },
    {
      "line": 359,
      "value": "Secret"
    },
    {
      "line": 360,
      "value": "Los Quesadillas"
    },
    {
      "line": 360,
      "value": "Secret"
    },
    {
      "line": 361,
      "value": "Los Secret Combinasionas"
    },
    {
      "line": 361,
      "value": "Secret"
    },
    {
      "line": 362,
      "value": "Los Sekolahs"
    },
    {
      "line": 362,
      "value": "Secret"
    },
    {
      "line": 363,
      "value": "Los Sigmas"
    },
    {
      "line": 363,
      "value": "Secret"
    },
    {
      "line": 364,
      "value": "Los Spaghettis"
    },
    {
      "line": 364,
      "value": "Secret"
    },
    {
      "line": 365,
      "value": "Los Spooky Combinasionas"
    },
    {
      "line": 365,
      "value": "Secret"
    },
    {
      "line": 366,
      "value": "Los Spyderinis"
    },
    {
      "line": 366,
      "value": "Secret"
    },
    {
      "line": 367,
      "value": "Los Sweethearts"
    },
    {
      "line": 367,
      "value": "Secret"
    },
    {
      "line": 368,
      "value": "Los Tacoritas"
    },
    {
      "line": 368,
      "value": "Secret"
    },
    {
      "line": 369,
      "value": "Los Tangcitos"
    },
    {
      "line": 369,
      "value": "Secret"
    },
    {
      "line": 370,
      "value": "Los Tictacs"
    },
    {
      "line": 370,
      "value": "Secret"
    },
    {
      "line": 371,
      "value": "Los Tipi Tacos"
    },
    {
      "line": 371,
      "value": "Brainrot God"
    },
    {
      "line": 372,
      "value": "Los Tortus"
    },
    {
      "line": 372,
      "value": "Secret"
    },
    {
      "line": 373,
      "value": "Los Tralaleritos"
    },
    {
      "line": 373,
      "value": "Secret"
    },
    {
      "line": 374,
      "value": "Los Treaters"
    },
    {
      "line": 374,
      "value": "Secret"
    },
    {
      "line": 375,
      "value": "Los Trios"
    },
    {
      "line": 375,
      "value": "Secret"
    },
    {
      "line": 376,
      "value": "Los Tungtungtungcitos"
    },
    {
      "line": 376,
      "value": "Brainrot God"
    },
    {
      "line": 377,
      "value": "Love Love Bear"
    },
    {
      "line": 377,
      "value": "Secret"
    },
    {
      "line": 378,
      "value": "Love Love Love Sahur"
    },
    {
      "line": 378,
      "value": "Secret"
    },
    {
      "line": 379,
      "value": "Lovin Rose"
    },
    {
      "line": 379,
      "value": "Secret"
    },
    {
      "line": 380,
      "value": "Luck Luck Luck Sahur"
    },
    {
      "line": 380,
      "value": "Secret"
    },
    {
      "line": 381,
      "value": "Lucky Blocks"
    },
    {
      "line": 381,
      "value": "Secret"
    },
    {
      "line": 382,
      "value": "Lumaca Malefica"
    },
    {
      "line": 382,
      "value": "Brainrot God"
    },
    {
      "line": 383,
      "value": "Luv Luv Luv"
    },
    {
      "line": 383,
      "value": "Brainrot God"
    },
    {
      "line": 384,
      "value": "Magi Ribbitini"
    },
    {
      "line": 384,
      "value": "Mythic"
    },
    {
      "line": 385,
      "value": "Malame Amarele"
    },
    {
      "line": 385,
      "value": "Epic"
    },
    {
      "line": 386,
      "value": "Mangolini Parrocini"
    },
    {
      "line": 386,
      "value": "Epic"
    },
    {
      "line": 387,
      "value": "Mariachi Corazoni"
    },
    {
      "line": 387,
      "value": "Secret"
    },
    {
      "line": 388,
      "value": "Marino Submarino"
    },
    {
      "line": 388,
      "value": "Secret"
    },
    {
      "line": 389,
      "value": "Mastodontico Telepiedone"
    },
    {
      "line": 389,
      "value": "Brainrot God"
    },
    {
      "line": 390,
      "value": "Matteo"
    },
    {
      "line": 390,
      "value": "Brainrot God"
    },
    {
      "line": 391,
      "value": "Medusini and Demonini"
    },
    {
      "line": 391,
      "value": "Secret"
    },
    {
      "line": 392,
      "value": "Meowl"
    },
    {
      "line": 392,
      "value": "OG"
    },
    {
      "line": 393,
      "value": "Mi Gatito"
    },
    {
      "line": 393,
      "value": "Secret"
    },
    {
      "line": 394,
      "value": "Mieteteira Bicicleteira"
    },
    {
      "line": 394,
      "value": "Secret"
    },
    {
      "line": 395,
      "value": "Moby Bros"
    },
    {
      "line": 395,
      "value": "Secret"
    },
    {
      "line": 396,
      "value": "Money Money Bros"
    },
    {
      "line": 396,
      "value": "Secret"
    },
    {
      "line": 397,
      "value": "Money Money Man"
    },
    {
      "line": 397,
      "value": "Brainrot God"
    },
    {
      "line": 398,
      "value": "Money Money Puggy"
    },
    {
      "line": 398,
      "value": "Secret"
    },
    {
      "line": 399,
      "value": "Money Money Reindeer"
    },
    {
      "line": 399,
      "value": "Secret"
    },
    {
      "line": 400,
      "value": "Mortaruga"
    },
    {
      "line": 400,
      "value": "Brainrot God"
    },
    {
      "line": 401,
      "value": "Motorino Bumbino"
    },
    {
      "line": 401,
      "value": "Secret"
    },
    {
      "line": 402,
      "value": "Mummelo Bandello"
    },
    {
      "line": 402,
      "value": "Brainrot God"
    },
    {
      "line": 403,
      "value": "Mummio Rappitto"
    },
    {
      "line": 403,
      "value": "Epic"
    },
    {
      "line": 404,
      "value": "Mummy Ambalabu"
    },
    {
      "line": 404,
      "value": "Brainrot God"
    },
    {
      "line": 405,
      "value": "Mythic Lucky Block"
    },
    {
      "line": 405,
      "value": "Mythic"
    },
    {
      "line": 406,
      "value": "Nacho Spyder"
    },
    {
      "line": 406,
      "value": "Secret"
    },
    {
      "line": 407,
      "value": "Nachorilla"
    },
    {
      "line": 407,
      "value": "Secret"
    },
    {
      "line": 408,
      "value": "Naughty Naughty"
    },
    {
      "line": 408,
      "value": "Secret"
    },
    {
      "line": 409,
      "value": "Noo La Polizia"
    },
    {
      "line": 409,
      "value": "Brainrot God"
    },
    {
      "line": 410,
      "value": "Noo my Candy"
    },
    {
      "line": 410,
      "value": "Secret"
    },
    {
      "line": 411,
      "value": "Noo my Eggs"
    },
    {
      "line": 411,
      "value": "Secret"
    },
    {
      "line": 412,
      "value": "Noo my Examen"
    },
    {
      "line": 412,
      "value": "Secret"
    },
    {
      "line": 413,
      "value": "Noo my Gold"
    },
    {
      "line": 413,
      "value": "Secret"
    },
    {
      "line": 414,
      "value": "Noo my Heart"
    },
    {
      "line": 414,
      "value": "Secret"
    },
    {
      "line": 415,
      "value": "Noo my Present"
    },
    {
      "line": 415,
      "value": "Secret"
    },
    {
      "line": 416,
      "value": "Noo my Resume"
    },
    {
      "line": 416,
      "value": "Secret"
    },
    {
      "line": 417,
      "value": "Noobini Pizzanini"
    },
    {
      "line": 417,
      "value": "Common"
    },
    {
      "line": 418,
      "value": "Noobini Santanini"
    },
    {
      "line": 418,
      "value": "Common"
    },
    {
      "line": 419,
      "value": "Noodle Noodle Poodle"
    },
    {
      "line": 419,
      "value": "Secret"
    },
    {
      "line": 420,
      "value": "Nooo My Hotspot"
    },
    {
      "line": 420,
      "value": "Secret"
    },
    {
      "line": 421,
      "value": "North Pole Event"
    },
    {
      "line": 421,
      "value": "Secret"
    },
    {
      "line": 422,
      "value": "Nuclearo Dinossauro"
    },
    {
      "line": 422,
      "value": "Secret"
    },
    {
      "line": 423,
      "value": "OG"
    },
    {
      "line": 423,
      "value": "OG"
    },
    {
      "line": 424,
      "value": "Octoball"
    },
    {
      "line": 424,
      "value": "Secret"
    },
    {
      "line": 425,
      "value": "Odin Din Din Dun"
    },
    {
      "line": 425,
      "value": "Brainrot God"
    },
    {
      "line": 426,
      "value": "Ombrello Topolino"
    },
    {
      "line": 426,
      "value": "Secret"
    },
    {
      "line": 427,
      "value": "Oni Oni Panda"
    },
    {
      "line": 427,
      "value": "Secret"
    },
    {
      "line": 428,
      "value": "Orangutini Ananassini"
    },
    {
      "line": 428,
      "value": "Mythic"
    },
    {
      "line": 429,
      "value": "Orbi Mochi"
    },
    {
      "line": 429,
      "value": "Secret"
    },
    {
      "line": 430,
      "value": "Orcaledon"
    },
    {
      "line": 430,
      "value": "Secret"
    },
    {
      "line": 431,
      "value": "Orcalero Orcala"
    },
    {
      "line": 431,
      "value": "Brainrot God"
    },
    {
      "line": 432,
      "value": "Orcalita Orcala"
    },
    {
      "line": 432,
      "value": "Brainrot God"
    },
    {
      "line": 433,
      "value": "Orchidox"
    },
    {
      "line": 433,
      "value": "Secret"
    },
    {
      "line": 434,
      "value": "Pakrahmatmamat"
    },
    {
      "line": 434,
      "value": "Brainrot God"
    },
    {
      "line": 435,
      "value": "Pakrahmatmatina"
    },
    {
      "line": 435,
      "value": "Brainrot God"
    },
    {
      "line": 436,
      "value": "Pancake and Syrup"
    },
    {
      "line": 436,
      "value": "Secret"
    },
    {
      "line": 437,
      "value": "Panda Popanda"
    },
    {
      "line": 437,
      "value": "Secret"
    },
    {
      "line": 438,
      "value": "Pandaccini Bananini"
    },
    {
      "line": 438,
      "value": "Legendary"
    },
    {
      "line": 439,
      "value": "Pandanini Frostini"
    },
    {
      "line": 439,
      "value": "Brainrot God"
    },
    {
      "line": 440,
      "value": "Paradiso Axolottino"
    },
    {
      "line": 440,
      "value": "Secret"
    },
    {
      "line": 441,
      "value": "Patteo"
    },
    {
      "line": 441,
      "value": "Brainrot God"
    },
    {
      "line": 442,
      "value": "Pelican Pachetto"
    },
    {
      "line": 442,
      "value": "Secret"
    },
    {
      "line": 443,
      "value": "Pengolino Nuvoletto"
    },
    {
      "line": 443,
      "value": "Rare"
    },
    {
      "line": 444,
      "value": "Penguin Tree"
    },
    {
      "line": 444,
      "value": "Epic"
    },
    {
      "line": 445,
      "value": "Penguino Cocosino"
    },
    {
      "line": 445,
      "value": "Epic"
    },
    {
      "line": 446,
      "value": "Penguino Pumpkino"
    },
    {
      "line": 446,
      "value": "Epic"
    },
    {
      "line": 447,
      "value": "Perochello Lemonchello"
    },
    {
      "line": 447,
      "value": "Epic"
    },
    {
      "line": 448,
      "value": "Perrito Burrito"
    },
    {
      "line": 448,
      "value": "Secret"
    },
    {
      "line": 449,
      "value": "Peschito Machito"
    },
    {
      "line": 449,
      "value": "Secret"
    },
    {
      "line": 450,
      "value": "Phoenix"
    },
    {
      "line": 450,
      "value": "Secret"
    },
    {
      "line": 451,
      "value": "Pi Pi Watermelon"
    },
    {
      "line": 451,
      "value": "Legendary"
    },
    {
      "line": 452,
      "value": "Piccione Macchina"
    },
    {
      "line": 452,
      "value": "Brainrot God"
    },
    {
      "line": 453,
      "value": "Piccionetta Machina"
    },
    {
      "line": 453,
      "value": "Brainrot God"
    },
    {
      "line": 454,
      "value": "Pin Pin Pengu"
    },
    {
      "line": 454,
      "value": "Secret"
    },
    {
      "line": 455,
      "value": "Pinealotto Fruttarino"
    },
    {
      "line": 455,
      "value": "Rare"
    },
    {
      "line": 456,
      "value": "Pineaplino"
    },
    {
      "line": 456,
      "value": "Brainrot God"
    },
    {
      "line": 457,
      "value": "Pipi Avocado"
    },
    {
      "line": 457,
      "value": "Rare"
    },
    {
      "line": 458,
      "value": "Pipi Corni"
    },
    {
      "line": 458,
      "value": "Common"
    },
    {
      "line": 459,
      "value": "Pipi Kiwi"
    },
    {
      "line": 459,
      "value": "Common"
    },
    {
      "line": 460,
      "value": "Pipi Potato"
    },
    {
      "line": 460,
      "value": "Legendary"
    },
    {
      "line": 461,
      "value": "Pirulitoita Bicicleteira"
    },
    {
      "line": 461,
      "value": "Secret"
    },
    {
      "line": 462,
      "value": "Pizza and Ranch"
    },
    {
      "line": 462,
      "value": "Secret"
    },
    {
      "line": 463,
      "value": "Plant Bros"
    },
    {
      "line": 463,
      "value": "Secret"
    },
    {
      "line": 464,
      "value": "Please my Present"
    },
    {
      "line": 464,
      "value": "Secret"
    },
    {
      "line": 465,
      "value": "Pogo Pogo Penguin"
    },
    {
      "line": 465,
      "value": "Secret"
    },
    {
      "line": 466,
      "value": "Polaroidini"
    },
    {
      "line": 466,
      "value": "Secret"
    },
    {
      "line": 467,
      "value": "Pop Pop Petalini"
    },
    {
      "line": 467,
      "value": "Secret"
    },
    {
      "line": 468,
      "value": "Pop Pop Sahur"
    },
    {
      "line": 468,
      "value": "Brainrot God"
    },
    {
      "line": 469,
      "value": "Popcuru and Fizzuru"
    },
    {
      "line": 469,
      "value": "Secret"
    },
    {
      "line": 470,
      "value": "Pot Hotspot"
    },
    {
      "line": 470,
      "value": "Secret"
    },
    {
      "line": 471,
      "value": "Pot Pumpkin"
    },
    {
      "line": 471,
      "value": "Secret"
    },
    {
      "line": 472,
      "value": "Pretzo Robo"
    },
    {
      "line": 472,
      "value": "Secret"
    },
    {
      "line": 473,
      "value": "Puffaball"
    },
    {
      "line": 473,
      "value": "Legendary"
    },
    {
      "line": 474,
      "value": "Puffino Builderino"
    },
    {
      "line": 474,
      "value": "Secret"
    },
    {
      "line": 475,
      "value": "Pumpkini Spyderini"
    },
    {
      "line": 475,
      "value": "Secret"
    },
    {
      "line": 476,
      "value": "Qamar Camelamp"
    },
    {
      "line": 476,
      "value": "Secret"
    },
    {
      "line": 477,
      "value": "Quackalena"
    },
    {
      "line": 477,
      "value": "Brainrot God"
    },
    {
      "line": 478,
      "value": "Quackini Snackini"
    },
    {
      "line": 478,
      "value": "Secret"
    },
    {
      "line": 479,
      "value": "Quackula"
    },
    {
      "line": 479,
      "value": "Legendary"
    },
    {
      "line": 480,
      "value": "Queen Bee"
    },
    {
      "line": 480,
      "value": "Secret"
    },
    {
      "line": 481,
      "value": "Quesadilla Crocodila"
    },
    {
      "line": 481,
      "value": "Secret"
    },
    {
      "line": 482,
      "value": "Quesadillo Vampiro"
    },
    {
      "line": 482,
      "value": "Secret"
    },
    {
      "line": 483,
      "value": "Quivioli Ameleonni"
    },
    {
      "line": 483,
      "value": "Legendary"
    },
    {
      "line": 484,
      "value": "Raccooni Jandelini"
    },
    {
      "line": 484,
      "value": "Common"
    },
    {
      "line": 485,
      "value": "Rang Ring Bus"
    },
    {
      "line": 485,
      "value": "Secret"
    },
    {
      "line": 486,
      "value": "Ranito Pepito"
    },
    {
      "line": 486,
      "value": "Secret"
    },
    {
      "line": 487,
      "value": "Rare"
    },
    {
      "line": 487,
      "value": "Rare"
    },
    {
      "line": 488,
      "value": "Ref Ref Ref Sahur"
    },
    {
      "line": 488,
      "value": "Secret"
    },
    {
      "line": 489,
      "value": "Reindeer Tralala"
    },
    {
      "line": 489,
      "value": "Secret"
    },
    {
      "line": 490,
      "value": "Reinito Sleighito"
    },
    {
      "line": 490,
      "value": "Secret"
    },
    {
      "line": 491,
      "value": "Rexino Ramino"
    },
    {
      "line": 491,
      "value": "Secret"
    },
    {
      "line": 492,
      "value": "Rhino Helicopterino"
    },
    {
      "line": 492,
      "value": "Mythic"
    },
    {
      "line": 493,
      "value": "Rhino Toasterino"
    },
    {
      "line": 493,
      "value": "Mythic"
    },
    {
      "line": 494,
      "value": "Rico Dinero"
    },
    {
      "line": 494,
      "value": "Secret"
    },
    {
      "line": 495,
      "value": "Robo Grafito"
    },
    {
      "line": 495,
      "value": "Brainrot God"
    },
    {
      "line": 496,
      "value": "Rocco Disco"
    },
    {
      "line": 496,
      "value": "Secret"
    },
    {
      "line": 497,
      "value": "Rockarino Rockara"
    },
    {
      "line": 497,
      "value": "Secret"
    },
    {
      "line": 498,
      "value": "Rocketini Frostini"
    },
    {
      "line": 498,
      "value": "Secret"
    },
    {
      "line": 499,
      "value": "Rosatops Triceratino"
    },
    {
      "line": 499,
      "value": "Secret"
    },
    {
      "line": 500,
      "value": "Rosetti Tualetti"
    },
    {
      "line": 500,
      "value": "Secret"
    },
    {
      "line": 501,
      "value": "Rosey and Teddy"
    },
    {
      "line": 501,
      "value": "Secret"
    },
    {
      "line": 502,
      "value": "Rubiko and Kubiko"
    },
    {
      "line": 502,
      "value": "Secret"
    },
    {
      "line": 503,
      "value": "Rubrikiko"
    },
    {
      "line": 503,
      "value": "Secret"
    },
    {
      "line": 504,
      "value": "S'more Serat"
    },
    {
      "line": 504,
      "value": "Secret"
    },
    {
      "line": 505,
      "value": "Salamino Penguino"
    },
    {
      "line": 505,
      "value": "Epic"
    },
    {
      "line": 506,
      "value": "Sammyni Cakini"
    },
    {
      "line": 506,
      "value": "Secret"
    },
    {
      "line": 507,
      "value": "Sammyni Fattini"
    },
    {
      "line": 507,
      "value": "Secret"
    },
    {
      "line": 508,
      "value": "Sammyni Spookyni"
    },
    {
      "line": 508,
      "value": "Secret"
    },
    {
      "line": 509,
      "value": "Sammyni Spyderini"
    },
    {
      "line": 509,
      "value": "Secret"
    },
    {
      "line": 510,
      "value": "Sammyni Truckini"
    },
    {
      "line": 510,
      "value": "Secret"
    },
    {
      "line": 511,
      "value": "Sand Sand Sand"
    },
    {
      "line": 511,
      "value": "Secret"
    },
    {
      "line": 512,
      "value": "Santa Hotspot"
    },
    {
      "line": 512,
      "value": "Secret"
    },
    {
      "line": 513,
      "value": "Santteo"
    },
    {
      "line": 513,
      "value": "Secret"
    },
    {
      "line": 514,
      "value": "Scorpino Coasterino"
    },
    {
      "line": 514,
      "value": "Secret"
    },
    {
      "line": 515,
      "value": "Sealo Regalo"
    },
    {
      "line": 515,
      "value": "Legendary"
    },
    {
      "line": 516,
      "value": "Secret"
    },
    {
      "line": 516,
      "value": "Secret"
    },
    {
      "line": 517,
      "value": "Secret Lucky Block"
    },
    {
      "line": 517,
      "value": "Secret"
    },
    {
      "line": 518,
      "value": "Serafinna Medusella"
    },
    {
      "line": 518,
      "value": "Secret"
    },
    {
      "line": 519,
      "value": "Seraphino Gruyero"
    },
    {
      "line": 519,
      "value": "Legendary"
    },
    {
      "line": 520,
      "value": "Sigma Boy"
    },
    {
      "line": 520,
      "value": "Legendary"
    },
    {
      "line": 521,
      "value": "Sigma Girl"
    },
    {
      "line": 521,
      "value": "Legendary"
    },
    {
      "line": 522,
      "value": "Signore Carapace"
    },
    {
      "line": 522,
      "value": "Secret"
    },
    {
      "line": 523,
      "value": "Sir Mangus"
    },
    {
      "line": 523,
      "value": "Secret"
    },
    {
      "line": 524,
      "value": "Skelly and Coffy"
    },
    {
      "line": 524,
      "value": "Secret"
    },
    {
      "line": 525,
      "value": "Ski Ski Skunki"
    },
    {
      "line": 525,
      "value": "Secret"
    },
    {
      "line": 526,
      "value": "Skibidi Toilet"
    },
    {
      "line": 526,
      "value": "OG"
    },
    {
      "line": 527,
      "value": "Skull Skull Skull"
    },
    {
      "line": 527,
      "value": "Brainrot God"
    },
    {
      "line": 528,
      "value": "Slushi Huski"
    },
    {
      "line": 528,
      "value": "Brainrot God"
    },
    {
      "line": 529,
      "value": "Smurf Cat"
    },
    {
      "line": 529,
      "value": "OG"
    },
    {
      "line": 530,
      "value": "Snailenzo"
    },
    {
      "line": 530,
      "value": "Brainrot God"
    },
    {
      "line": 531,
      "value": "Snailo Clovero"
    },
    {
      "line": 531,
      "value": "Secret"
    },
    {
      "line": 532,
      "value": "Spaghetti Tualetti"
    },
    {
      "line": 532,
      "value": "Secret"
    },
    {
      "line": 533,
      "value": "Spinny Hammy"
    },
    {
      "line": 533,
      "value": "Secret"
    },
    {
      "line": 534,
      "value": "Spioniro Golubiro"
    },
    {
      "line": 534,
      "value": "Mythic"
    },
    {
      "line": 535,
      "value": "Spongini Quackini"
    },
    {
      "line": 535,
      "value": "Mythic"
    },
    {
      "line": 536,
      "value": "Spooky and Pumpky"
    },
    {
      "line": 536,
      "value": "Secret"
    },
    {
      "line": 537,
      "value": "Spyder Elephant"
    },
    {
      "line": 537,
      "value": "OG"
    },
    {
      "line": 538,
      "value": "Squalanana"
    },
    {
      "line": 538,
      "value": "Brainrot God"
    },
    {
      "line": 539,
      "value": "Statutino Libertino"
    },
    {
      "line": 539,
      "value": "Brainrot God"
    },
    {
      "line": 540,
      "value": "Steakini Fattini"
    },
    {
      "line": 540,
      "value": "Secret"
    },
    {
      "line": 541,
      "value": "Stoppo Luminino"
    },
    {
      "line": 541,
      "value": "Mythic"
    },
    {
      "line": 542,
      "value": "Strawberrelli Flamingelli"
    },
    {
      "line": 542,
      "value": "Legendary"
    },
    {
      "line": 543,
      "value": "Strawberrita"
    },
    {
      "line": 543,
      "value": "Secret"
    },
    {
      "line": 544,
      "value": "Strawberry Elephant"
    },
    {
      "line": 544,
      "value": "OG"
    },
    {
      "line": 545,
      "value": "Sundrilla Sundae"
    },
    {
      "line": 545,
      "value": "Brainrot God"
    },
    {
      "line": 546,
      "value": "Sushi Inu"
    },
    {
      "line": 546,
      "value": "Secret"
    },
    {
      "line": 547,
      "value": "Svinina Bombardino"
    },
    {
      "line": 547,
      "value": "Common"
    },
    {
      "line": 548,
      "value": "Swag Soda"
    },
    {
      "line": 548,
      "value": "Secret"
    },
    {
      "line": 549,
      "value": "Swaggy Bros"
    },
    {
      "line": 549,
      "value": "Secret"
    },
    {
      "line": 550,
      "value": "Syrup Samurai"
    },
    {
      "line": 550,
      "value": "Secret"
    },
    {
      "line": 551,
      "value": "Ta Ta Ta Ta Sahur"
    },
    {
      "line": 551,
      "value": "Rare"
    },
    {
      "line": 552,
      "value": "Tacorillo Crocodillo"
    },
    {
      "line": 552,
      "value": "Secret"
    },
    {
      "line": 553,
      "value": "Tacorita Bicicleta"
    },
    {
      "line": 553,
      "value": "Secret"
    },
    {
      "line": 554,
      "value": "Tacoturbo Tacorito"
    },
    {
      "line": 554,
      "value": "Secret"
    },
    {
      "line": 555,
      "value": "Talpa Di Fero"
    },
    {
      "line": 555,
      "value": "Common"
    },
    {
      "line": 556,
      "value": "Tang Tang Keletang"
    },
    {
      "line": 556,
      "value": "Secret"
    },
    {
      "line": 557,
      "value": "Tartaragno"
    },
    {
      "line": 557,
      "value": "Common"
    },
    {
      "line": 558,
      "value": "Tartaruga Cisterna"
    },
    {
      "line": 558,
      "value": "Brainrot God"
    },
    {
      "line": 559,
      "value": "Te Te Te Sahur"
    },
    {
      "line": 559,
      "value": "Mythic"
    },
    {
      "line": 560,
      "value": "Telemorte"
    },
    {
      "line": 560,
      "value": "Secret"
    },
    {
      "line": 561,
      "value": "Tenini Ballini"
    },
    {
      "line": 561,
      "value": "Brainrot God"
    },
    {
      "line": 562,
      "value": "Tentacolo Tecnico"
    },
    {
      "line": 562,
      "value": "Brainrot God"
    },
    {
      "line": 563,
      "value": "Ti Ti Ti Sahur"
    },
    {
      "line": 563,
      "value": "Epic"
    },
    {
      "line": 564,
      "value": "Tic Tic Ribbit"
    },
    {
      "line": 564,
      "value": "Mythic"
    },
    {
      "line": 565,
      "value": "Tictac Sahur"
    },
    {
      "line": 565,
      "value": "Secret"
    },
    {
      "line": 566,
      "value": "Tigrilini Watermelini"
    },
    {
      "line": 566,
      "value": "Mythic"
    },
    {
      "line": 567,
      "value": "Tigroligre Frutonni"
    },
    {
      "line": 567,
      "value": "Brainrot God"
    },
    {
      "line": 568,
      "value": "Tim Cheese"
    },
    {
      "line": 568,
      "value": "Common"
    },
    {
      "line": 569,
      "value": "Tipi Topi Taco"
    },
    {
      "line": 569,
      "value": "Brainrot God"
    },
    {
      "line": 570,
      "value": "Tirilikalika Tirilikalako"
    },
    {
      "line": 570,
      "value": "Secret"
    },
    {
      "line": 571,
      "value": "To to to Sahur"
    },
    {
      "line": 571,
      "value": "Secret"
    },
    {
      "line": 572,
      "value": "Tob Tobi Tobi"
    },
    {
      "line": 572,
      "value": "Mythic"
    },
    {
      "line": 573,
      "value": "Toiletto Focaccino"
    },
    {
      "line": 573,
      "value": "Mythic"
    },
    {
      "line": 574,
      "value": "Tootini Shrimpini"
    },
    {
      "line": 574,
      "value": "Brainrot God"
    },
    {
      "line": 575,
      "value": "Toro Españolo"
    },
    {
      "line": 575,
      "value": "Secret"
    },
    {
      "line": 576,
      "value": "Torrtuginni Dragonfrutini"
    },
    {
      "line": 576,
      "value": "Secret"
    },
    {
      "line": 577,
      "value": "Tortuginni Sandcastlini"
    },
    {
      "line": 577,
      "value": "Brainrot God"
    },
    {
      "line": 578,
      "value": "Tosto Dino"
    },
    {
      "line": 578,
      "value": "Secret"
    },
    {
      "line": 579,
      "value": "Tracoducotulu Delapeladustuz"
    },
    {
      "line": 579,
      "value": "Mythic"
    },
    {
      "line": 580,
      "value": "Tractoro Dinosauro"
    },
    {
      "line": 580,
      "value": "Brainrot God"
    },
    {
      "line": 581,
      "value": "Tralaledon"
    },
    {
      "line": 581,
      "value": "Secret"
    },
    {
      "line": 582,
      "value": "Tralalero Tralala"
    },
    {
      "line": 582,
      "value": "Brainrot God"
    },
    {
      "line": 583,
      "value": "Tralalita Tralala"
    },
    {
      "line": 583,
      "value": "Brainrot God"
    },
    {
      "line": 584,
      "value": "Tree Tree Tree Sahur"
    },
    {
      "line": 584,
      "value": "Mythic"
    },
    {
      "line": 585,
      "value": "Trenostruzzo Turbo 3000"
    },
    {
      "line": 585,
      "value": "Brainrot God"
    },
    {
      "line": 586,
      "value": "Trenostruzzo Turbo 4000"
    },
    {
      "line": 586,
      "value": "Secret"
    },
    {
      "line": 587,
      "value": "Trenotubo Axolotrico 9000"
    },
    {
      "line": 587,
      "value": "Brainrot God"
    },
    {
      "line": 588,
      "value": "Tric Trac Baraboom"
    },
    {
      "line": 588,
      "value": "Rare"
    },
    {
      "line": 589,
      "value": "Trickolino"
    },
    {
      "line": 589,
      "value": "Secret"
    },
    {
      "line": 590,
      "value": "Triplito Tralaleritos"
    },
    {
      "line": 590,
      "value": "Secret"
    },
    {
      "line": 591,
      "value": "Trippi Troppi"
    },
    {
      "line": 591,
      "value": "Rare"
    },
    {
      "line": 592,
      "value": "Trippi Troppi Troppa Trippa"
    },
    {
      "line": 592,
      "value": "Brainrot God"
    },
    {
      "line": 593,
      "value": "Trulimero Trulicina"
    },
    {
      "line": 593,
      "value": "Epic"
    },
    {
      "line": 594,
      "value": "Tuff Toucan"
    },
    {
      "line": 594,
      "value": "Secret"
    },
    {
      "line": 595,
      "value": "Tukanno Bananno"
    },
    {
      "line": 595,
      "value": "Brainrot God"
    },
    {
      "line": 596,
      "value": "Tung Tung Tung Sahur"
    },
    {
      "line": 596,
      "value": "Secret"
    },
    {
      "line": 597,
      "value": "Unclito Samito"
    },
    {
      "line": 597,
      "value": "Brainrot God"
    },
    {
      "line": 598,
      "value": "Urubini Flamenguini"
    },
    {
      "line": 598,
      "value": "Brainrot God"
    },
    {
      "line": 599,
      "value": "Valentine's Brainrots"
    },
    {
      "line": 599,
      "value": "Secret"
    },
    {
      "line": 600,
      "value": "Vampi Ribbitini"
    },
    {
      "line": 600,
      "value": "Brainrot God"
    },
    {
      "line": 601,
      "value": "Vampira Cappucina"
    },
    {
      "line": 601,
      "value": "Brainrot God"
    },
    {
      "line": 602,
      "value": "Var Var Var"
    },
    {
      "line": 602,
      "value": "Secret"
    },
    {
      "line": 603,
      "value": "Ventoliero Pavonero"
    },
    {
      "line": 603,
      "value": "Secret"
    },
    {
      "line": 604,
      "value": "Venuspino"
    },
    {
      "line": 604,
      "value": "Secret"
    },
    {
      "line": 605,
      "value": "Vulturino Skeletono"
    },
    {
      "line": 605,
      "value": "Secret"
    },
    {
      "line": 606,
      "value": "W or L"
    },
    {
      "line": 606,
      "value": "Secret"
    },
    {
      "line": 607,
      "value": "Wheelchair Granny"
    },
    {
      "line": 607,
      "value": "Secret"
    },
    {
      "line": 608,
      "value": "Wombo Rollo"
    },
    {
      "line": 608,
      "value": "Epic"
    },
    {
      "line": 609,
      "value": "Yess my Examen"
    },
    {
      "line": 609,
      "value": "Secret"
    },
    {
      "line": 610,
      "value": "Yess my Resume"
    },
    {
      "line": 610,
      "value": "Secret"
    },
    {
      "line": 611,
      "value": "Yeti Claus"
    },
    {
      "line": 611,
      "value": "Brainrot God"
    },
    {
      "line": 612,
      "value": "Yetimatic"
    },
    {
      "line": 612,
      "value": "Secret"
    },
    {
      "line": 613,
      "value": "Zebrino Pianino"
    },
    {
      "line": 613,
      "value": "Secret"
    },
    {
      "line": 614,
      "value": "Zibra Zubra Zibralini"
    },
    {
      "line": 614,
      "value": "Mythic"
    },
    {
      "line": 615,
      "value": "Zombie Bowl"
    },
    {
      "line": 615,
      "value": "Secret"
    },
    {
      "line": 616,
      "value": "Zombie Tralala"
    },
    {
      "line": 616,
      "value": "Secret"
    }
  ]
}
```

### src/lib/roblox.functions.ts

Imports: @tanstack/react-start ({ createServerFn }).

Exports: resolveRobloxUser (line 64).

Declared functions:
- Line 3: fetchJson(url: string, init?: RequestInit) → Promise<unknown>
- Line 9: withRetry(fn: () => Promise<T>, attempts = 3) → Promise<T>
- Line 25: lookupId(username: string) → Promise<{ id: number; name: string; displayName: string } | null>
- Line 46: fetchAvatar(userId: number) → Promise<string>

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-start"
    },
    {
      "line": 19,
      "value": "Request failed"
    },
    {
      "line": 26,
      "value": "https://users.roblox.com"
    },
    {
      "line": 26,
      "value": "https://users.roproxy.com"
    },
    {
      "line": 31,
      "value": "POST"
    },
    {
      "line": 32,
      "value": "Content-Type"
    },
    {
      "line": 32,
      "value": "application/json"
    },
    {
      "line": 32,
      "value": "application/json"
    },
    {
      "line": 43,
      "value": "Roblox lookup unavailable, please retry"
    },
    {
      "line": 47,
      "value": "https://thumbnails.roblox.com"
    },
    {
      "line": 47,
      "value": "https://thumbnails.roproxy.com"
    },
    {
      "line": 61,
      "value": ""
    },
    {
      "line": 64,
      "value": "POST"
    },
    {
      "line": 66,
      "value": ""
    },
    {
      "line": 67,
      "value": "Username required"
    },
    {
      "line": 68,
      "value": "Invalid username format"
    }
  ]
}
```

### src/lib/scriptTemplate.ts

Imports: .

Exports: SCRIPT_TEMPLATE (line 1).


Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/lib/scriptTemplatePS.ts

Imports: .

Exports: SCRIPT_TEMPLATE_PS (line 1).


Operational/generated private-config literal contents intentionally not reproduced; names/imports remain inventoried.

### src/lib/scripts.functions.ts

Imports: @tanstack/react-start ({ createServerFn }); zod ({ z }).

Exports: listScripts (line 37), updateScript (line 51), deleteScript (line 80).

Declared functions:
- Line 7: admin() → inferred
- Line 11: ghHeaders() → inferred
- Line 23: pfHeaders() → inferred
- Line 29: getOwned(id: string, auth: string) → inferred

Environment names: GITHUB_PERSONAL_ACCESS_TOKEN, PASTEFY_API_KEY.

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-start"
    },
    {
      "line": 2,
      "value": "zod"
    },
    {
      "line": 8,
      "value": "@/integrations/supabase/client.server"
    },
    {
      "line": 12,
      "value": "GITHUB_PERSONAL_ACCESS_TOKEN"
    },
    {
      "line": 13,
      "value": "GitHub token not configured"
    },
    {
      "line": 15,
      "value": "application/vnd.github+json"
    },
    {
      "line": 17,
      "value": "X-GitHub-Api-Version"
    },
    {
      "line": 17,
      "value": "2022-11-28"
    },
    {
      "line": 18,
      "value": "User-Agent"
    },
    {
      "line": 18,
      "value": "lovable-loader"
    },
    {
      "line": 19,
      "value": "Content-Type"
    },
    {
      "line": 19,
      "value": "application/json"
    },
    {
      "line": 24,
      "value": "PASTEFY_API_KEY"
    },
    {
      "line": 25,
      "value": "Pastefy key not configured"
    },
    {
      "line": 26,
      "value": "Content-Type"
    },
    {
      "line": 26,
      "value": "application/json"
    },
    {
      "line": 26,
      "value": "application/json"
    },
    {
      "line": 30,
      "value": "./owner.server"
    },
    {
      "line": 32,
      "value": "saved_scripts"
    },
    {
      "line": 32,
      "value": "*"
    },
    {
      "line": 32,
      "value": "id"
    },
    {
      "line": 32,
      "value": "owner_id"
    },
    {
      "line": 33,
      "value": "Script not found"
    },
    {
      "line": 37,
      "value": "POST"
    },
    {
      "line": 40,
      "value": "./owner.server"
    },
    {
      "line": 43,
      "value": "saved_scripts"
    },
    {
      "line": 44,
      "value": "id,host,title,raw_url,view_url,content,created_at,updated_at"
    },
    {
      "line": 45,
      "value": "owner_id"
    },
    {
      "line": 46,
      "value": "updated_at"
    },
    {
      "line": 47,
      "value": "Couldn't load scripts"
    },
    {
      "line": 51,
      "value": "POST"
    },
    {
      "line": 58,
      "value": "gist"
    },
    {
      "line": 60,
      "value": "PATCH"
    },
    {
      "line": 62,
      "value": "script.lua"
    },
    {
      "line": 67,
      "value": "PUT"
    },
    {
      "line": 74,
      "value": "saved_scripts"
    },
    {
      "line": 76,
      "value": "id"
    },
    {
      "line": 80,
      "value": "POST"
    },
    {
      "line": 85,
      "value": "gist"
    },
    {
      "line": 85,
      "value": "DELETE"
    },
    {
      "line": 86,
      "value": "DELETE"
    },
    {
      "line": 88,
      "value": "remote delete failed"
    },
    {
      "line": 90,
      "value": "saved_scripts"
    },
    {
      "line": 90,
      "value": "id"
    }
  ]
}
```

### src/lib/theme.ts

Imports: .

Exports: THEMES (line 1), getTheme (line 10), applyTheme (line 20).

Declared functions:
- Line 10: getTheme() → ThemeId
- Line 20: applyTheme(t: ThemeId, save = true) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 2,
      "value": "aurora"
    },
    {
      "line": 2,
      "value": "Aurora"
    },
    {
      "line": 2,
      "value": "#0b1a26"
    },
    {
      "line": 2,
      "value": "#bdeef5"
    },
    {
      "line": 2,
      "value": "#5be3b5"
    },
    {
      "line": 3,
      "value": "solar"
    },
    {
      "line": 3,
      "value": "Solar"
    },
    {
      "line": 3,
      "value": "#2a160b"
    },
    {
      "line": 3,
      "value": "#ffb347"
    },
    {
      "line": 3,
      "value": "#ff6a2b"
    },
    {
      "line": 4,
      "value": "crimson"
    },
    {
      "line": 4,
      "value": "Crimson"
    },
    {
      "line": 4,
      "value": "#170808"
    },
    {
      "line": 4,
      "value": "#e0283a"
    },
    {
      "line": 4,
      "value": "#ff8a3d"
    },
    {
      "line": 5,
      "value": "void"
    },
    {
      "line": 5,
      "value": "Midnight Void"
    },
    {
      "line": 5,
      "value": "#0b0818"
    },
    {
      "line": 5,
      "value": "#a77bff"
    },
    {
      "line": 5,
      "value": "#6fc8ff"
    },
    {
      "line": 7,
      "value": "id"
    },
    {
      "line": 8,
      "value": "tradescam.v2.theme"
    },
    {
      "line": 17,
      "value": "aurora"
    }
  ]
}
```

### src/lib/utils.ts

Imports: clsx ({ clsx, type ClassValue }); tailwind-merge ({ twMerge }).

Exports: cn (line 4).

Declared functions:
- Line 4: cn(...inputs: ClassValue[]) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "clsx"
    },
    {
      "line": 2,
      "value": "tailwind-merge"
    }
  ]
}
```

### src/routeTree.gen.ts

Imports: ./routes/__root ({ Route as rootRouteImport }); ./routes/index ({ Route as IndexRouteImport }); ./routes/credits ({ Route as CreditsRouteImport }); ./routes/leaderboard ({ Route as LeaderboardRouteImport }); ./routes/profile ({ Route as ProfileRouteImport }); ./routes/ps ({ Route as PsRouteImport }); ./routes/scripts ({ Route as ScriptsRouteImport }); ./routes/api/public/hits/broadcast ({ Route as ApiPublicHitsBroadcastRouteImport }); ./routes/api/public/webhook/relay ({ Route as ApiPublicWebhookRelayRouteImport }); ./routes/api/public/auth/discord/callback ({ Route as ApiPublicAuthDiscordCallbackRouteImport }); ./routes/api/public/auth/discord/session ({ Route as ApiPublicAuthDiscordSessionRouteImport }); ./routes/api/public/auth/discord/start ({ Route as ApiPublicAuthDiscordStartRouteImport }); ./router.tsx (type { getRouter }); @tanstack/react-start (type { createStart }).

Exports: routeTree (line 274).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 11,
      "value": "./routes/__root"
    },
    {
      "line": 12,
      "value": "./routes/index"
    },
    {
      "line": 13,
      "value": "./routes/credits"
    },
    {
      "line": 14,
      "value": "./routes/leaderboard"
    },
    {
      "line": 15,
      "value": "./routes/profile"
    },
    {
      "line": 16,
      "value": "./routes/ps"
    },
    {
      "line": 17,
      "value": "./routes/scripts"
    },
    {
      "line": 18,
      "value": "./routes/api/public/hits/broadcast"
    },
    {
      "line": 19,
      "value": "./routes/api/public/webhook/relay"
    },
    {
      "line": 20,
      "value": "./routes/api/public/auth/discord/callback"
    },
    {
      "line": 21,
      "value": "./routes/api/public/auth/discord/session"
    },
    {
      "line": 22,
      "value": "./routes/api/public/auth/discord/start"
    },
    {
      "line": 25,
      "value": "/"
    },
    {
      "line": 26,
      "value": "/"
    },
    {
      "line": 30,
      "value": "/credits"
    },
    {
      "line": 31,
      "value": "/credits"
    },
    {
      "line": 35,
      "value": "/leaderboard"
    },
    {
      "line": 36,
      "value": "/leaderboard"
    },
    {
      "line": 40,
      "value": "/profile"
    },
    {
      "line": 41,
      "value": "/profile"
    },
    {
      "line": 45,
      "value": "/ps"
    },
    {
      "line": 46,
      "value": "/ps"
    },
    {
      "line": 50,
      "value": "/scripts"
    },
    {
      "line": 51,
      "value": "/scripts"
    },
    {
      "line": 55,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 56,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 60,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 61,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 66,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 67,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 72,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 73,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 78,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 79,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 84,
      "value": "/"
    },
    {
      "line": 85,
      "value": "/credits"
    },
    {
      "line": 86,
      "value": "/leaderboard"
    },
    {
      "line": 87,
      "value": "/profile"
    },
    {
      "line": 88,
      "value": "/ps"
    },
    {
      "line": 89,
      "value": "/scripts"
    },
    {
      "line": 90,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 91,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 92,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 93,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 94,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 97,
      "value": "/"
    },
    {
      "line": 98,
      "value": "/credits"
    },
    {
      "line": 99,
      "value": "/leaderboard"
    },
    {
      "line": 100,
      "value": "/profile"
    },
    {
      "line": 101,
      "value": "/ps"
    },
    {
      "line": 102,
      "value": "/scripts"
    },
    {
      "line": 103,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 104,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 105,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 106,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 107,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 111,
      "value": "/"
    },
    {
      "line": 112,
      "value": "/credits"
    },
    {
      "line": 113,
      "value": "/leaderboard"
    },
    {
      "line": 114,
      "value": "/profile"
    },
    {
      "line": 115,
      "value": "/ps"
    },
    {
      "line": 116,
      "value": "/scripts"
    },
    {
      "line": 117,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 118,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 119,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 120,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 121,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 126,
      "value": "/"
    },
    {
      "line": 127,
      "value": "/credits"
    },
    {
      "line": 128,
      "value": "/leaderboard"
    },
    {
      "line": 129,
      "value": "/profile"
    },
    {
      "line": 130,
      "value": "/ps"
    },
    {
      "line": 131,
      "value": "/scripts"
    },
    {
      "line": 132,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 133,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 134,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 135,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 136,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 139,
      "value": "/"
    },
    {
      "line": 140,
      "value": "/credits"
    },
    {
      "line": 141,
      "value": "/leaderboard"
    },
    {
      "line": 142,
      "value": "/profile"
    },
    {
      "line": 143,
      "value": "/ps"
    },
    {
      "line": 144,
      "value": "/scripts"
    },
    {
      "line": 145,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 146,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 147,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 148,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 149,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 151,
      "value": "__root__"
    },
    {
      "line": 152,
      "value": "/"
    },
    {
      "line": 153,
      "value": "/credits"
    },
    {
      "line": 154,
      "value": "/leaderboard"
    },
    {
      "line": 155,
      "value": "/profile"
    },
    {
      "line": 156,
      "value": "/ps"
    },
    {
      "line": 157,
      "value": "/scripts"
    },
    {
      "line": 158,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 159,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 160,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 161,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 162,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 179,
      "value": "@tanstack/react-router"
    },
    {
      "line": 181,
      "value": "/"
    },
    {
      "line": 182,
      "value": "/"
    },
    {
      "line": 183,
      "value": "/"
    },
    {
      "line": 184,
      "value": "/"
    },
    {
      "line": 188,
      "value": "/credits"
    },
    {
      "line": 189,
      "value": "/credits"
    },
    {
      "line": 190,
      "value": "/credits"
    },
    {
      "line": 191,
      "value": "/credits"
    },
    {
      "line": 195,
      "value": "/leaderboard"
    },
    {
      "line": 196,
      "value": "/leaderboard"
    },
    {
      "line": 197,
      "value": "/leaderboard"
    },
    {
      "line": 198,
      "value": "/leaderboard"
    },
    {
      "line": 202,
      "value": "/profile"
    },
    {
      "line": 203,
      "value": "/profile"
    },
    {
      "line": 204,
      "value": "/profile"
    },
    {
      "line": 205,
      "value": "/profile"
    },
    {
      "line": 209,
      "value": "/ps"
    },
    {
      "line": 210,
      "value": "/ps"
    },
    {
      "line": 211,
      "value": "/ps"
    },
    {
      "line": 212,
      "value": "/ps"
    },
    {
      "line": 216,
      "value": "/scripts"
    },
    {
      "line": 217,
      "value": "/scripts"
    },
    {
      "line": 218,
      "value": "/scripts"
    },
    {
      "line": 219,
      "value": "/scripts"
    },
    {
      "line": 223,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 224,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 225,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 226,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 230,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 231,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 232,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 233,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 237,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 238,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 239,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 240,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 244,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 245,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 246,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 247,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 251,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 252,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 253,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 254,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 278,
      "value": "./router.tsx"
    },
    {
      "line": 279,
      "value": "@tanstack/react-start"
    },
    {
      "line": 280,
      "value": "@tanstack/react-start"
    }
  ]
}
```

### src/router.tsx

Imports: @tanstack/react-router ({ createRouter, useRouter, type ErrorComponentProps }); ./routeTree.gen ({ routeTree }).

Exports: getRouter (line 57).

Declared functions:
- Line 4: DefaultErrorComponent({ error, reset }: ErrorComponentProps) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 26,
      "text": "Something went wrong"
    },
    {
      "line": 28,
      "text": "An unexpected error occurred. Please try again."
    },
    {
      "line": 43,
      "text": "Try again"
    },
    {
      "line": 49,
      "text": "Go home"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "./routeTree.gen"
    },
    {
      "line": 8,
      "value": "flex min-h-screen items-center justify-center bg-background px-4"
    },
    {
      "line": 9,
      "value": "max-w-md text-center"
    },
    {
      "line": 10,
      "value": "mx-auto mb-6 flex h-16 w-16 items-center justify-center rounded-full bg-destructive/10"
    },
    {
      "line": 12,
      "value": "http://www.w3.org/2000/svg"
    },
    {
      "line": 13,
      "value": "h-8 w-8 text-destructive"
    },
    {
      "line": 14,
      "value": "none"
    },
    {
      "line": 15,
      "value": "0 0 24 24"
    },
    {
      "line": 16,
      "value": "currentColor"
    },
    {
      "line": 20,
      "value": "round"
    },
    {
      "line": 21,
      "value": "round"
    },
    {
      "line": 22,
      "value": "M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126ZM12 15.75h.007v.008H12v-.008Z"
    },
    {
      "line": 26,
      "value": "text-2xl font-bold tracking-tight text-foreground"
    },
    {
      "line": 27,
      "value": "mt-2 text-sm text-muted-foreground"
    },
    {
      "line": 31,
      "value": "mt-4 max-h-40 overflow-auto rounded-md bg-muted p-3 text-left font-mono text-xs text-destructive"
    },
    {
      "line": 35,
      "value": "mt-6 flex items-center justify-center gap-3"
    },
    {
      "line": 41,
      "value": "inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90"
    },
    {
      "line": 46,
      "value": "/"
    },
    {
      "line": 47,
      "value": "inline-flex items-center justify-center rounded-md border border-input bg-background px-4 py-2 text-sm font-medium text-foreground transition-colors hover:bg-accent"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 8,
      "name": "className",
      "value": "\"flex min-h-screen items-center justify-center bg-background px-4\""
    },
    {
      "line": 9,
      "name": "className",
      "value": "\"max-w-md text-center\""
    },
    {
      "line": 10,
      "name": "className",
      "value": "\"mx-auto mb-6 flex h-16 w-16 items-center justify-center rounded-full bg-destructive/10\""
    },
    {
      "line": 12,
      "name": "xmlns",
      "value": "\"http://www.w3.org/2000/svg\""
    },
    {
      "line": 13,
      "name": "className",
      "value": "\"h-8 w-8 text-destructive\""
    },
    {
      "line": 14,
      "name": "fill",
      "value": "\"none\""
    },
    {
      "line": 15,
      "name": "viewBox",
      "value": "\"0 0 24 24\""
    },
    {
      "line": 16,
      "name": "stroke",
      "value": "\"currentColor\""
    },
    {
      "line": 17,
      "name": "strokeWidth",
      "value": "{2}"
    },
    {
      "line": 20,
      "name": "strokeLinecap",
      "value": "\"round\""
    },
    {
      "line": 21,
      "name": "strokeLinejoin",
      "value": "\"round\""
    },
    {
      "line": 22,
      "name": "d",
      "value": "\"M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126ZM12 15.75h.007v.008H12v-.008Z\""
    },
    {
      "line": 26,
      "name": "className",
      "value": "\"text-2xl font-bold tracking-tight text-foreground\""
    },
    {
      "line": 27,
      "name": "className",
      "value": "\"mt-2 text-sm text-muted-foreground\""
    },
    {
      "line": 31,
      "name": "className",
      "value": "\"mt-4 max-h-40 overflow-auto rounded-md bg-muted p-3 text-left font-mono text-xs text-destructive\""
    },
    {
      "line": 35,
      "name": "className",
      "value": "\"mt-6 flex items-center justify-center gap-3\""
    },
    {
      "line": 41,
      "name": "className",
      "value": "\"inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90\""
    },
    {
      "line": 46,
      "name": "href",
      "value": "\"/\""
    },
    {
      "line": 47,
      "name": "className",
      "value": "\"inline-flex items-center justify-center rounded-md border border-input bg-background px-4 py-2 text-sm font-medium text-foreground transition-colors hover:bg-accent\""
    }
  ],
  "events": [
    {
      "line": 37,
      "name": "onClick",
      "value": "{() => {\n              router.invalidate();\n              reset();\n            }}"
    }
  ]
}
```

### src/routes/__root.tsx

Imports: @tanstack/react-router ({ Outlet, Link, createRootRoute, HeadContent, Scripts }); react ({ useEffect }); @/components/DiscordAuth ({ DiscordGate }); @/components/NavDock ({ NavDock }); @/components/Tutorial ({ Tutorial }); @/lib/theme ({ applyTheme, getTheme }); ../styles.css?url (appCss).

Exports: Route (line 33).

Declared functions:
- Line 11: NotFoundComponent() → inferred
- Line 64: RootShell({ children }: { children: React.ReactNode }) → inferred
- Line 78: RootComponent() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 15,
      "text": "404"
    },
    {
      "line": 16,
      "text": "Page not found"
    },
    {
      "line": 18,
      "text": "The page you're looking for doesn't exist or has been moved."
    },
    {
      "line": 25,
      "text": "Go home"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@/components/DiscordAuth"
    },
    {
      "line": 5,
      "value": "@/components/NavDock"
    },
    {
      "line": 6,
      "value": "@/components/Tutorial"
    },
    {
      "line": 7,
      "value": "@/lib/theme"
    },
    {
      "line": 9,
      "value": "../styles.css?url"
    },
    {
      "line": 13,
      "value": "flex min-h-screen items-center justify-center bg-background px-4"
    },
    {
      "line": 14,
      "value": "max-w-md text-center"
    },
    {
      "line": 15,
      "value": "text-7xl font-bold text-foreground"
    },
    {
      "line": 16,
      "value": "mt-4 text-xl font-semibold text-foreground"
    },
    {
      "line": 17,
      "value": "mt-2 text-sm text-muted-foreground"
    },
    {
      "line": 20,
      "value": "mt-6"
    },
    {
      "line": 22,
      "value": "/"
    },
    {
      "line": 23,
      "value": "inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90"
    },
    {
      "line": 36,
      "value": "utf-8"
    },
    {
      "line": 37,
      "value": "viewport"
    },
    {
      "line": 37,
      "value": "width=device-width, initial-scale=1"
    },
    {
      "line": 38,
      "value": "K2 LOGGER"
    },
    {
      "line": 39,
      "value": "description"
    },
    {
      "line": 39,
      "value": "K2 LOGGER — your workspace."
    },
    {
      "line": 40,
      "value": "author"
    },
    {
      "line": 40,
      "value": "Boa Hub"
    },
    {
      "line": 41,
      "value": "og:title"
    },
    {
      "line": 41,
      "value": "K2 LOGGER"
    },
    {
      "line": 42,
      "value": "og:description"
    },
    {
      "line": 42,
      "value": "K2 LOGGER — your workspace."
    },
    {
      "line": 43,
      "value": "og:type"
    },
    {
      "line": 43,
      "value": "website"
    },
    {
      "line": 44,
      "value": "twitter:card"
    },
    {
      "line": 44,
      "value": "summary"
    },
    {
      "line": 45,
      "value": "twitter:site"
    },
    {
      "line": 45,
      "value": "@Lovable"
    },
    {
      "line": 46,
      "value": "twitter:title"
    },
    {
      "line": 46,
      "value": "K2 LOGGER"
    },
    {
      "line": 47,
      "value": "twitter:description"
    },
    {
      "line": 47,
      "value": "K2 LOGGER — your workspace."
    },
    {
      "line": 50,
      "value": "preconnect"
    },
    {
      "line": 50,
      "value": "https://fonts.googleapis.com"
    },
    {
      "line": 51,
      "value": "preconnect"
    },
    {
      "line": 51,
      "value": "https://fonts.gstatic.com"
    },
    {
      "line": 51,
      "value": "anonymous"
    },
    {
      "line": 52,
      "value": "stylesheet"
    },
    {
      "line": 52,
      "value": "https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;600;700&family=Orbitron:wght@500;700;900&family=Rajdhani:wght@500;600;700&family=Cinzel:wght@600;800&family=Bebas+Neue&family=Barlow+Condensed:wght@500;600;700&family=Audiowide&family=Outfit:wght@300;400;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,600;1,700&display=swap"
    },
    {
      "line": 54,
      "value": "stylesheet"
    },
    {
      "line": 66,
      "value": "en"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 13,
      "name": "className",
      "value": "\"flex min-h-screen items-center justify-center bg-background px-4\""
    },
    {
      "line": 14,
      "name": "className",
      "value": "\"max-w-md text-center\""
    },
    {
      "line": 15,
      "name": "className",
      "value": "\"text-7xl font-bold text-foreground\""
    },
    {
      "line": 16,
      "name": "className",
      "value": "\"mt-4 text-xl font-semibold text-foreground\""
    },
    {
      "line": 17,
      "name": "className",
      "value": "\"mt-2 text-sm text-muted-foreground\""
    },
    {
      "line": 20,
      "name": "className",
      "value": "\"mt-6\""
    },
    {
      "line": 22,
      "name": "to",
      "value": "\"/\""
    },
    {
      "line": 23,
      "name": "className",
      "value": "\"inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90\""
    },
    {
      "line": 66,
      "name": "lang",
      "value": "\"en\""
    }
  ],
  "events": []
}
```

### src/routes/api/public/auth/discord/callback.ts

Imports: @tanstack/react-router ({ createFileRoute }); @/lib/discordAuth.server ({
  checkState,
  createSessionToken,
  discordConfigured,
  exchangeCode,
  publicOrigin,
}).

Exports: Route (line 32).

Declared functions:
- Line 10: page(bodyHtml: string, script: string) → Response
- Line 24: fail(message: string) → Response

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 8,
      "value": "@/lib/discordAuth.server"
    },
    {
      "line": 20,
      "value": "Content-Type"
    },
    {
      "line": 20,
      "value": "text/html; charset=utf-8"
    },
    {
      "line": 20,
      "value": "Cache-Control"
    },
    {
      "line": 20,
      "value": "no-store"
    },
    {
      "line": 26,
      "value": "&amp;"
    },
    {
      "line": 27,
      "value": "&lt;"
    },
    {
      "line": 28,
      "value": "&gt;"
    },
    {
      "line": 29,
      "value": "void 0"
    },
    {
      "line": 32,
      "value": "/api/public/auth/discord/callback"
    },
    {
      "line": 36,
      "value": "Discord sign-in isn't set up on this site yet."
    },
    {
      "line": 40,
      "value": "code"
    },
    {
      "line": 41,
      "value": "state"
    },
    {
      "line": 42,
      "value": "error"
    },
    {
      "line": 44,
      "value": "Discord said no to that request."
    },
    {
      "line": 45,
      "value": "Discord didn't send a sign-in code."
    },
    {
      "line": 46,
      "value": "That sign-in link expired. Open it again and retry."
    },
    {
      "line": 54,
      "value": "Discord sign-in failed."
    },
    {
      "line": 69,
      "value": "<h1>Finishing sign-in…</h1><p>Hang tight.</p>"
    }
  ]
}
```

### src/routes/api/public/auth/discord/session.ts

Imports: @tanstack/react-router ({ createFileRoute }); @/lib/discordAuth.server ({ discordConfigured, readSessionToken }).

Exports: Route (line 4).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "@/lib/discordAuth.server"
    },
    {
      "line": 4,
      "value": "/api/public/auth/discord/session"
    },
    {
      "line": 8,
      "value": "authorization"
    },
    {
      "line": 8,
      "value": ""
    },
    {
      "line": 9,
      "value": "Bearer "
    },
    {
      "line": 9,
      "value": ""
    },
    {
      "line": 13,
      "value": "Cache-Control"
    },
    {
      "line": 13,
      "value": "no-store"
    }
  ]
}
```

### src/routes/api/public/auth/discord/start.ts

Imports: @tanstack/react-router ({ createFileRoute }); @/lib/discordAuth.server ({ authorizeUrl, discordConfigured, newState, publicOrigin }).

Exports: Route (line 20).

Declared functions:
- Line 4: errorPage(message: string) → Response

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "@/lib/discordAuth.server"
    },
    {
      "line": 6,
      "value": "&amp;"
    },
    {
      "line": 7,
      "value": "&lt;"
    },
    {
      "line": 8,
      "value": "&gt;"
    },
    {
      "line": 16,
      "value": "Content-Type"
    },
    {
      "line": 16,
      "value": "text/html; charset=utf-8"
    },
    {
      "line": 16,
      "value": "Cache-Control"
    },
    {
      "line": 16,
      "value": "no-store"
    },
    {
      "line": 20,
      "value": "/api/public/auth/discord/start"
    },
    {
      "line": 26,
      "value": "Discord sign-in isn't set up on this site yet. Add the Discord client ID and secret, then try again."
    },
    {
      "line": 35,
      "value": "Cache-Control"
    },
    {
      "line": 35,
      "value": "no-store"
    },
    {
      "line": 38,
      "value": "Could not start Discord sign-in."
    }
  ]
}
```

### src/routes/api/public/hits/broadcast.ts

Imports: @tanstack/react-router ({ createFileRoute }); zod ({ z }).

Exports: Route (line 22).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "zod"
    },
    {
      "line": 5,
      "value": "Access-Control-Allow-Origin"
    },
    {
      "line": 5,
      "value": "*"
    },
    {
      "line": 6,
      "value": "Access-Control-Allow-Methods"
    },
    {
      "line": 6,
      "value": "POST, OPTIONS"
    },
    {
      "line": 7,
      "value": "Access-Control-Allow-Headers"
    },
    {
      "line": 7,
      "value": "Content-Type, X-Logger-Key"
    },
    {
      "line": 22,
      "value": "/api/public/hits/broadcast"
    },
    {
      "line": 27,
      "value": "x-logger-key"
    },
    {
      "line": 27,
      "value": ""
    },
    {
      "line": 29,
      "value": "Invalid logger key"
    },
    {
      "line": 31,
      "value": "@/integrations/supabase/client.server"
    },
    {
      "line": 33,
      "value": "logger_keys"
    },
    {
      "line": 34,
      "value": "owner_id,discord_name,discord_avatar"
    },
    {
      "line": 35,
      "value": "code"
    },
    {
      "line": 37,
      "value": "Invalid logger key"
    },
    {
      "line": 43,
      "value": "Invalid body"
    },
    {
      "line": 45,
      "value": "@/lib/brainrots"
    },
    {
      "line": 46,
      "value": "Unknown"
    },
    {
      "line": 51,
      "value": "None"
    },
    {
      "line": 51,
      "value": ""
    },
    {
      "line": 51,
      "value": ""
    },
    {
      "line": 52,
      "value": ", "
    },
    {
      "line": 54,
      "value": "hits"
    },
    {
      "line": 57,
      "value": "Anonymous"
    }
  ]
}
```

### src/routes/api/public/webhook/relay.ts

Imports: @tanstack/react-router ({ createFileRoute }); zod ({ z }).

Exports: Route (line 17).


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "zod"
    },
    {
      "line": 5,
      "value": "Access-Control-Allow-Origin"
    },
    {
      "line": 5,
      "value": "*"
    },
    {
      "line": 6,
      "value": "Access-Control-Allow-Methods"
    },
    {
      "line": 6,
      "value": "POST, OPTIONS"
    },
    {
      "line": 7,
      "value": "Access-Control-Allow-Headers"
    },
    {
      "line": 7,
      "value": "Content-Type, X-Logger-Key"
    },
    {
      "line": 17,
      "value": "/api/public/webhook/relay"
    },
    {
      "line": 22,
      "value": "@/lib/loggerKey.server"
    },
    {
      "line": 23,
      "value": "x-logger-key"
    },
    {
      "line": 23,
      "value": ""
    },
    {
      "line": 26,
      "value": "@/integrations/supabase/client.server"
    },
    {
      "line": 27,
      "value": "logger_keys"
    },
    {
      "line": 27,
      "value": "webhook_url"
    },
    {
      "line": 27,
      "value": "code"
    },
    {
      "line": 33,
      "value": "Invalid logger key"
    },
    {
      "line": 39,
      "value": "Invalid body"
    },
    {
      "line": 42,
      "value": "POST"
    },
    {
      "line": 43,
      "value": "Content-Type"
    },
    {
      "line": 43,
      "value": "application/json"
    }
  ]
}
```

### src/routes/credits.tsx

Imports: @tanstack/react-router ({ createFileRoute }); @/assets/credits-bg.mp4.asset.json (bg); @/assets/owner-avatar.webp.asset.json (avatar).

Exports: Route (line 6).

Declared functions:
- Line 20: CreditsPage() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 27,
      "text": "K2 LOGGER"
    },
    {
      "line": 28,
      "text": "Credits"
    },
    {
      "line": 29,
      "text": "The person behind K2 LOGGER."
    },
    {
      "line": 37,
      "text": "test"
    },
    {
      "line": 38,
      "text": "@test.omg"
    },
    {
      "line": 40,
      "text": "Owner/Developer"
    },
    {
      "line": 48,
      "text": "Join Discord ↗"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 3,
      "value": "@/assets/credits-bg.mp4.asset.json"
    },
    {
      "line": 4,
      "value": "@/assets/owner-avatar.webp.asset.json"
    },
    {
      "line": 6,
      "value": "/credits"
    },
    {
      "line": 9,
      "value": "Credits — K2 LOGGER"
    },
    {
      "line": 10,
      "value": "description"
    },
    {
      "line": 10,
      "value": "Meet test, Owner/Developer of K2 LOGGER."
    },
    {
      "line": 11,
      "value": "og:title"
    },
    {
      "line": 11,
      "value": "Credits — K2 LOGGER"
    },
    {
      "line": 12,
      "value": "og:description"
    },
    {
      "line": 12,
      "value": "Meet test, Owner/Developer of K2 LOGGER."
    },
    {
      "line": 13,
      "value": "og:type"
    },
    {
      "line": 13,
      "value": "website"
    },
    {
      "line": 14,
      "value": "twitter:card"
    },
    {
      "line": 14,
      "value": "summary"
    },
    {
      "line": 22,
      "value": "relative min-h-screen overflow-hidden bg-background text-foreground"
    },
    {
      "line": 23,
      "value": "true"
    },
    {
      "line": 23,
      "value": "pointer-events-none fixed inset-0 h-full w-full object-cover opacity-60 motion-reduce:hidden"
    },
    {
      "line": 24,
      "value": "pointer-events-none fixed inset-0 bg-background/70"
    },
    {
      "line": 24,
      "value": "true"
    },
    {
      "line": 26,
      "value": "relative z-10 mx-auto max-w-3xl px-4 pb-20 pt-28 text-center"
    },
    {
      "line": 27,
      "value": "theme-display text-lg font-bold text-primary"
    },
    {
      "line": 28,
      "value": "theme-display mt-3 text-4xl font-bold sm:text-5xl"
    },
    {
      "line": 29,
      "value": "mt-3 text-sm text-muted-foreground"
    },
    {
      "line": 31,
      "value": "mx-auto mt-10 max-w-sm overflow-hidden rounded-lg border border-border bg-card text-card-foreground backdrop-blur-xl"
    },
    {
      "line": 32,
      "value": "relative h-28 overflow-hidden border-b border-border"
    },
    {
      "line": 32,
      "value": "true"
    },
    {
      "line": 33,
      "value": "h-full w-full object-cover motion-reduce:hidden"
    },
    {
      "line": 35,
      "value": "relative z-10 -mt-12 px-6 pb-7"
    },
    {
      "line": 36,
      "value": "test"
    },
    {
      "line": 36,
      "value": "mx-auto h-26 w-26 rounded-full border-4 border-card bg-background object-cover ring-2 ring-primary"
    },
    {
      "line": 37,
      "value": "theme-display mt-4 text-3xl font-semibold"
    },
    {
      "line": 38,
      "value": "mt-1 text-sm text-muted-foreground"
    },
    {
      "line": 39,
      "value": "mt-4 inline-block text-xs font-bold text-primary"
    },
    {
      "line": 43,
      "value": "https://discord.gg/bxjXucMVqB"
    },
    {
      "line": 44,
      "value": "_blank"
    },
    {
      "line": 45,
      "value": "noopener noreferrer"
    },
    {
      "line": 46,
      "value": "mt-6 block rounded-md bg-primary px-4 py-3 text-sm font-bold text-primary-foreground transition-colors hover:bg-primary/90 focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-ring"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 22,
      "name": "className",
      "value": "\"relative min-h-screen overflow-hidden bg-background text-foreground\""
    },
    {
      "line": 23,
      "name": "src",
      "value": "{bg.url}"
    },
    {
      "line": 23,
      "name": "autoPlay",
      "value": ""
    },
    {
      "line": 23,
      "name": "muted",
      "value": ""
    },
    {
      "line": 23,
      "name": "loop",
      "value": ""
    },
    {
      "line": 23,
      "name": "playsInline",
      "value": ""
    },
    {
      "line": 23,
      "name": "aria-hidden",
      "value": "\"true\""
    },
    {
      "line": 23,
      "name": "className",
      "value": "\"pointer-events-none fixed inset-0 h-full w-full object-cover opacity-60 motion-reduce:hidden\""
    },
    {
      "line": 24,
      "name": "className",
      "value": "\"pointer-events-none fixed inset-0 bg-background/70\""
    },
    {
      "line": 24,
      "name": "aria-hidden",
      "value": "\"true\""
    },
    {
      "line": 26,
      "name": "className",
      "value": "\"relative z-10 mx-auto max-w-3xl px-4 pb-20 pt-28 text-center\""
    },
    {
      "line": 27,
      "name": "className",
      "value": "\"theme-display text-lg font-bold text-primary\""
    },
    {
      "line": 28,
      "name": "className",
      "value": "\"theme-display mt-3 text-4xl font-bold sm:text-5xl\""
    },
    {
      "line": 29,
      "name": "className",
      "value": "\"mt-3 text-sm text-muted-foreground\""
    },
    {
      "line": 31,
      "name": "className",
      "value": "\"mx-auto mt-10 max-w-sm overflow-hidden rounded-lg border border-border bg-card text-card-foreground backdrop-blur-xl\""
    },
    {
      "line": 32,
      "name": "className",
      "value": "\"relative h-28 overflow-hidden border-b border-border\""
    },
    {
      "line": 32,
      "name": "aria-hidden",
      "value": "\"true\""
    },
    {
      "line": 33,
      "name": "src",
      "value": "{bg.url}"
    },
    {
      "line": 33,
      "name": "autoPlay",
      "value": ""
    },
    {
      "line": 33,
      "name": "muted",
      "value": ""
    },
    {
      "line": 33,
      "name": "loop",
      "value": ""
    },
    {
      "line": 33,
      "name": "playsInline",
      "value": ""
    },
    {
      "line": 33,
      "name": "className",
      "value": "\"h-full w-full object-cover motion-reduce:hidden\""
    },
    {
      "line": 35,
      "name": "className",
      "value": "\"relative z-10 -mt-12 px-6 pb-7\""
    },
    {
      "line": 36,
      "name": "src",
      "value": "{avatar.url}"
    },
    {
      "line": 36,
      "name": "alt",
      "value": "\"test\""
    },
    {
      "line": 36,
      "name": "width",
      "value": "{104}"
    },
    {
      "line": 36,
      "name": "height",
      "value": "{104}"
    },
    {
      "line": 36,
      "name": "className",
      "value": "\"mx-auto h-26 w-26 rounded-full border-4 border-card bg-background object-cover ring-2 ring-primary\""
    },
    {
      "line": 37,
      "name": "className",
      "value": "\"theme-display mt-4 text-3xl font-semibold\""
    },
    {
      "line": 38,
      "name": "className",
      "value": "\"mt-1 text-sm text-muted-foreground\""
    },
    {
      "line": 39,
      "name": "className",
      "value": "\"mt-4 inline-block text-xs font-bold text-primary\""
    },
    {
      "line": 43,
      "name": "href",
      "value": "\"https://discord.gg/bxjXucMVqB\""
    },
    {
      "line": 44,
      "name": "target",
      "value": "\"_blank\""
    },
    {
      "line": 45,
      "name": "rel",
      "value": "\"noopener noreferrer\""
    },
    {
      "line": 46,
      "name": "className",
      "value": "\"mt-6 block rounded-md bg-primary px-4 py-3 text-sm font-bold text-primary-foreground transition-colors hover:bg-primary/90 focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-ring\""
    }
  ],
  "events": []
}
```

### src/routes/index.tsx

Imports: @tanstack/react-router ({ createFileRoute }); react ({ useCallback, useEffect, useRef, useState }); @tanstack/react-start ({ useServerFn }); @/lib/brainrots ({ BRAINROTS, BRAINROT_GEN, VISUALS, type Visual }); @/lib/brainrotIcons ({ BRAINROT_ICONS }); @/lib/cosmetics ({ BASE_SKINS, GEARS, BASE_SKIN_ICONS, GEAR_ICONS }); @/components/CosmeticIcon ({ CosmeticIcon }); @/components/TargetPicker ({ TargetPicker }); @/components/FxButton ({ FxButton }); @/components/SwapCtl ({ SwapCtl }); @/components/StarField ({ StarField }); @/components/Intro ({ Intro }); @/components/AuroraBackdrop ({ AuroraBackdrop }); @/lib/scriptTemplate ({ SCRIPT_TEMPLATE }); @/lib/roblox.functions ({ resolveRobloxUser }); @/lib/paste.functions ({ uploadPasteFn, type PasteHost }); @/lib/externalObf.functions ({ obfuscateMoonwareFn }); @/lib/localObf ({ obfuscateLocal }); @/lib/luaObf ({ obfuscateWebhookLua }); @/lib/loggerKey.functions ({ createLoggerKey, deleteLoggerKey, listLoggerKeys }); @/lib/ownerAuth ({ ownerAuth }).

Exports: Route (line 48).

Declared functions:
- Line 64: usePersistedState(key: string, initial: T) → [T, (v: T | ((p: T) => T)) => void]
- Line 94: Index() → inferred
- Line 108: App() → inferred
- Line 138: makeKey() → inferred
- Line 261: toggleItem(name: string) → inferred
- Line 265: selectByThreshold(min: number) → inferred
- Line 272: selectAllActive() → inferred
- Line 277: addCustomBrainrot() → inferred
- Line 287: clearSelected() → inferred
- Line 301: luaArrayLines(items: string[]) → string
- Line 304: luaMapLines(items: string[]) → string
- Line 310: generate() → inferred
- Line 398: copyOutput() → inferred
- Line 838: ToggleRow({ label, desc, checked, onChange }: { label: string; desc: string; checked: boolean; onChange: (v: boolean) => void }) → inferred
- Line 866: AutoAcceptPanel() → inferred
- Line 870: copy() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 418,
      "text": "✦"
    },
    {
      "line": 419,
      "text": "K2 LOGGER"
    },
    {
      "line": 420,
      "text": "non dualhooked"
    },
    {
      "line": 452,
      "text": "#"
    },
    {
      "line": 463,
      "text": "ID"
    },
    {
      "line": 478,
      "text": "?"
    },
    {
      "line": 490,
      "text": "Searching…"
    },
    {
      "line": 494,
      "text": "ID"
    },
    {
      "line": 504,
      "text": "Secret Key"
    },
    {
      "line": 512,
      "text": "— Select a saved key —"
    },
    {
      "line": 528,
      "text": "Delete"
    },
    {
      "line": 565,
      "text": "Targets"
    },
    {
      "line": 595,
      "text": "Open ›"
    },
    {
      "line": 618,
      "text": "Add"
    },
    {
      "line": 625,
      "text": "of"
    },
    {
      "line": 625,
      "text": "selected"
    },
    {
      "line": 626,
      "text": "·"
    },
    {
      "line": 632,
      "text": "Visual"
    },
    {
      "line": 640,
      "text": "more visuals"
    },
    {
      "line": 691,
      "text": "Auto Upload"
    },
    {
      "line": 692,
      "text": "Webhook auto-obfuscated"
    },
    {
      "line": 724,
      "text": "Tap the active one again to skip uploading"
    },
    {
      "line": 730,
      "text": "Obfuscator"
    },
    {
      "line": 731,
      "text": "Runs on-site"
    },
    {
      "line": 748,
      "text": "Tap the active one again to skip obfuscation"
    },
    {
      "line": 766,
      "text": "✦"
    },
    {
      "line": 779,
      "text": "Output"
    },
    {
      "line": 796,
      "text": "Ways to Promote"
    },
    {
      "line": 797,
      "text": "Best methods: TikTok &amp; Scriptblox."
    },
    {
      "line": 799,
      "text": "Scriptblox"
    },
    {
      "line": 801,
      "text": "scriptblox.com"
    },
    {
      "line": 802,
      "text": "Open ↗"
    },
    {
      "line": 806,
      "text": "TikTok examples"
    },
    {
      "line": 825,
      "text": "K2 LOGGER · non dualhooked"
    },
    {
      "line": 827,
      "text": "Owner/Developer: test (@test.omg) ·"
    },
    {
      "line": 829,
      "text": "Join Discord"
    },
    {
      "line": 880,
      "text": "Auto Accept"
    },
    {
      "line": 881,
      "text": "Copy and run this script to enable auto accept."
    },
    {
      "line": 884,
      "text": "Script"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 4,
      "value": "@tanstack/react-start"
    },
    {
      "line": 5,
      "value": "@/lib/brainrots"
    },
    {
      "line": 6,
      "value": "@/lib/brainrotIcons"
    },
    {
      "line": 7,
      "value": "@/lib/cosmetics"
    },
    {
      "line": 8,
      "value": "@/components/CosmeticIcon"
    },
    {
      "line": 9,
      "value": "@/components/TargetPicker"
    },
    {
      "line": 10,
      "value": "@/components/FxButton"
    },
    {
      "line": 11,
      "value": "@/components/SwapCtl"
    },
    {
      "line": 13,
      "value": "@/components/StarField"
    },
    {
      "line": 14,
      "value": "@/components/Intro"
    },
    {
      "line": 15,
      "value": "@/components/AuroraBackdrop"
    },
    {
      "line": 16,
      "value": "@/lib/scriptTemplate"
    },
    {
      "line": 17,
      "value": "@/lib/roblox.functions"
    },
    {
      "line": 18,
      "value": "@/lib/paste.functions"
    },
    {
      "line": 19,
      "value": "@/lib/externalObf.functions"
    },
    {
      "line": 20,
      "value": "@/lib/localObf"
    },
    {
      "line": 22,
      "value": "@/lib/luaObf"
    },
    {
      "line": 23,
      "value": "@/lib/loggerKey.functions"
    },
    {
      "line": 24,
      "value": "@/lib/ownerAuth"
    },
    {
      "line": 27,
      "value": "Pastefy"
    },
    {
      "line": 28,
      "value": "Paste.rs"
    },
    {
      "line": 29,
      "value": "SourceBin"
    },
    {
      "line": 30,
      "value": "Luarmor"
    },
    {
      "line": 31,
      "value": "GitHub Gist"
    },
    {
      "line": 34,
      "value": "moonware"
    },
    {
      "line": 34,
      "value": "agonix"
    },
    {
      "line": 34,
      "value": "devtoollab"
    },
    {
      "line": 37,
      "value": "moonware"
    },
    {
      "line": 37,
      "value": "Moonware"
    },
    {
      "line": 38,
      "value": "agonix"
    },
    {
      "line": 38,
      "value": "Agonix"
    },
    {
      "line": 39,
      "value": "devtoollab"
    },
    {
      "line": 39,
      "value": "DevToolLab"
    },
    {
      "line": 48,
      "value": "/"
    },
    {
      "line": 52,
      "value": "K2 LOGGER — Script Generator"
    },
    {
      "line": 53,
      "value": "description"
    },
    {
      "line": 53,
      "value": "K2 LOGGER — script generator."
    },
    {
      "line": 54,
      "value": "og:title"
    },
    {
      "line": 54,
      "value": "K2 LOGGER — Script Generator"
    },
    {
      "line": 55,
      "value": "og:description"
    },
    {
      "line": 55,
      "value": "K2 LOGGER — script generator."
    },
    {
      "line": 56,
      "value": "og:type"
    },
    {
      "line": 56,
      "value": "website"
    },
    {
      "line": 57,
      "value": "twitter:card"
    },
    {
      "line": 57,
      "value": "summary"
    },
    {
      "line": 62,
      "value": "tradescam.v2."
    },
    {
      "line": 88,
      "value": "https://www.tiktok.com/@nahsy55"
    },
    {
      "line": 89,
      "value": "https://www.tiktok.com/@easy.boa7"
    },
    {
      "line": 98,
      "value": "idle"
    },
    {
      "line": 98,
      "value": "loading"
    },
    {
      "line": 98,
      "value": "ok"
    },
    {
      "line": 98,
      "value": "error"
    },
    {
      "line": 99,
      "value": "Brainrots"
    },
    {
      "line": 99,
      "value": "Base Skins"
    },
    {
      "line": 99,
      "value": "Gears"
    },
    {
      "line": 100,
      "value": "Brainrots"
    },
    {
      "line": 100,
      "value": "Base Skins"
    },
    {
      "line": 100,
      "value": "Gears"
    },
    {
      "line": 102,
      "value": "Custom"
    },
    {
      "line": 102,
      "value": "Custom"
    },
    {
      "line": 102,
      "value": "RNG Luck"
    },
    {
      "line": 103,
      "value": "Dupe"
    },
    {
      "line": 103,
      "value": "Dupe"
    },
    {
      "line": 103,
      "value": "Free Admin Panel"
    },
    {
      "line": 104,
      "value": "Freeze Trade"
    },
    {
      "line": 104,
      "value": "Freeze Trade"
    },
    {
      "line": 104,
      "value": "Script Hub"
    },
    {
      "line": 105,
      "value": "Duels"
    },
    {
      "line": 105,
      "value": "Duels"
    },
    {
      "line": 105,
      "value": "Code Sniper"
    },
    {
      "line": 109,
      "value": "username"
    },
    {
      "line": 109,
      "value": ""
    },
    {
      "line": 110,
      "value": "idMode"
    },
    {
      "line": 111,
      "value": "manualId"
    },
    {
      "line": 111,
      "value": ""
    },
    {
      "line": 112,
      "value": ""
    },
    {
      "line": 113,
      "value": ""
    },
    {
      "line": 114,
      "value": ""
    },
    {
      "line": 115,
      "value": "idle"
    },
    {
      "line": 116,
      "value": ""
    },
    {
      "line": 118,
      "value": "webhook"
    },
    {
      "line": 118,
      "value": ""
    },
    {
      "line": 120,
      "value": "activeLoggerKey"
    },
    {
      "line": 120,
      "value": ""
    },
    {
      "line": 121,
      "value": ""
    },
    {
      "line": 123,
      "value": ""
    },
    {
      "line": 140,
      "value": ""
    },
    {
      "line": 146,
      "value": ""
    },
    {
      "line": 147,
      "value": ""
    },
    {
      "line": 149,
      "value": "Couldn't create key"
    },
    {
      "line": 154,
      "value": "selected"
    },
    {
      "line": 156,
      "value": "skins"
    },
    {
      "line": 157,
      "value": "gears"
    },
    {
      "line": 158,
      "value": ""
    },
    {
      "line": 159,
      "value": ""
    },
    {
      "line": 160,
      "value": ""
    },
    {
      "line": 161,
      "value": "category"
    },
    {
      "line": 161,
      "value": "Brainrots"
    },
    {
      "line": 164,
      "value": "visual"
    },
    {
      "line": 164,
      "value": "Custom"
    },
    {
      "line": 165,
      "value": "swapAll"
    },
    {
      "line": 168,
      "value": "customLoadstring"
    },
    {
      "line": 168,
      "value": ""
    },
    {
      "line": 169,
      "value": "allInOne"
    },
    {
      "line": 170,
      "value": "antiLeave"
    },
    {
      "line": 172,
      "value": "uploadHost"
    },
    {
      "line": 172,
      "value": "pastefy"
    },
    {
      "line": 175,
      "value": "obfuscator"
    },
    {
      "line": 175,
      "value": "moonware"
    },
    {
      "line": 179,
      "value": "gistName"
    },
    {
      "line": 179,
      "value": "trade-scam"
    },
    {
      "line": 182,
      "value": ""
    },
    {
      "line": 184,
      "value": ""
    },
    {
      "line": 187,
      "value": "main"
    },
    {
      "line": 187,
      "value": "promote"
    },
    {
      "line": 187,
      "value": "autoaccept"
    },
    {
      "line": 188,
      "value": "tab"
    },
    {
      "line": 188,
      "value": "main"
    },
    {
      "line": 190,
      "value": "main"
    },
    {
      "line": 190,
      "value": "Main"
    },
    {
      "line": 191,
      "value": "promote"
    },
    {
      "line": 191,
      "value": "Promote"
    },
    {
      "line": 192,
      "value": "autoaccept"
    },
    {
      "line": 192,
      "value": "Auto Accept"
    },
    {
      "line": 201,
      "value": ""
    },
    {
      "line": 202,
      "value": ""
    },
    {
      "line": 202,
      "value": ""
    },
    {
      "line": 202,
      "value": "idle"
    },
    {
      "line": 202,
      "value": ""
    },
    {
      "line": 207,
      "value": ""
    },
    {
      "line": 207,
      "value": ""
    },
    {
      "line": 207,
      "value": ""
    },
    {
      "line": 207,
      "value": "idle"
    },
    {
      "line": 207,
      "value": ""
    },
    {
      "line": 215,
      "value": "ok"
    },
    {
      "line": 215,
      "value": ""
    },
    {
      "line": 217,
      "value": ""
    },
    {
      "line": 217,
      "value": ""
    },
    {
      "line": 217,
      "value": ""
    },
    {
      "line": 218,
      "value": "error"
    },
    {
      "line": 218,
      "value": "Username not found"
    },
    {
      "line": 223,
      "value": "loading"
    },
    {
      "line": 223,
      "value": ""
    },
    {
      "line": 230,
      "value": ""
    },
    {
      "line": 230,
      "value": ""
    },
    {
      "line": 230,
      "value": ""
    },
    {
      "line": 231,
      "value": "error"
    },
    {
      "line": 231,
      "value": "Username not found"
    },
    {
      "line": 236,
      "value": "ok"
    },
    {
      "line": 239,
      "value": "error"
    },
    {
      "line": 240,
      "value": "Lookup failed, retry"
    },
    {
      "line": 241,
      "value": ""
    },
    {
      "line": 241,
      "value": ""
    },
    {
      "line": 241,
      "value": ""
    },
    {
      "line": 247,
      "value": "Brainrots"
    },
    {
      "line": 247,
      "value": "Base Skins"
    },
    {
      "line": 248,
      "value": "Brainrots"
    },
    {
      "line": 248,
      "value": "Base Skins"
    },
    {
      "line": 249,
      "value": "Brainrots"
    },
    {
      "line": 249,
      "value": "Base Skins"
    },
    {
      "line": 252,
      "value": "Brainrots"
    },
    {
      "line": 252,
      "value": "Base Skins"
    },
    {
      "line": 258,
      "value": ""
    },
    {
      "line": 267,
      "value": "Brainrots"
    },
    {
      "line": 281,
      "value": ""
    },
    {
      "line": 283,
      "value": ""
    },
    {
      "line": 302,
      "value": "\\\""
    },
    {
      "line": 302,
      "value": ""
    },
    {
      "line": 302,
      "value": ","
    },
    {
      "line": 302,
      "value": "\n"
    },
    {
      "line": 306,
      "value": "\\\""
    },
    {
      "line": 306,
      "value": ""
    },
    {
      "line": 306,
      "value": ","
    },
    {
      "line": 307,
      "value": "\n"
    },
    {
      "line": 312,
      "value": "Assembling script…"
    },
    {
      "line": 313,
      "value": ""
    },
    {
      "line": 316,
      "value": "webhook here"
    },
    {
      "line": 317,
      "value": "0"
    },
    {
      "line": 318,
      "value": "Headless Horseman"
    },
    {
      "line": 325,
      "value": "Freeze Trade"
    },
    {
      "line": 326,
      "value": "Dupe"
    },
    {
      "line": 327,
      "value": "Duels"
    },
    {
      "line": 328,
      "value": "Custom"
    },
    {
      "line": 337,
      "value": "genv.GOOD_WEBHOOK"
    },
    {
      "line": 346,
      "value": ""
    },
    {
      "line": 347,
      "value": ""
    },
    {
      "line": 349,
      "value": "Webhook encoded ✓"
    },
    {
      "line": 352,
      "value": "moonware"
    },
    {
      "line": 352,
      "value": "Moonware"
    },
    {
      "line": 353,
      "value": "agonix"
    },
    {
      "line": 353,
      "value": "Agonix"
    },
    {
      "line": 354,
      "value": "devtoollab"
    },
    {
      "line": 354,
      "value": "DevToolLab"
    },
    {
      "line": 355,
      "value": "Moonware"
    },
    {
      "line": 360,
      "value": "moonware"
    },
    {
      "line": 363,
      "value": ""
    },
    {
      "line": 363,
      "value": "s"
    },
    {
      "line": 363,
      "value": ""
    },
    {
      "line": 367,
      "value": "Obfuscated via Moonware"
    },
    {
      "line": 380,
      "value": "Pastefy"
    },
    {
      "line": 383,
      "value": "gist"
    },
    {
      "line": 383,
      "value": "trade-scam"
    },
    {
      "line": 383,
      "value": "trade-scam"
    },
    {
      "line": 395,
      "value": "Uploaded"
    },
    {
      "line": 395,
      "value": "Obfuscated"
    },
    {
      "line": 395,
      "value": "failed"
    },
    {
      "line": 395,
      "value": "Script ready ✓"
    },
    {
      "line": 411,
      "value": "relative min-h-screen"
    },
    {
      "line": 416,
      "value": "logger-shell relative z-10 mx-auto max-w-3xl px-4 pb-10 pt-24 md:pb-14"
    },
    {
      "line": 417,
      "value": "site-header mb-8 text-center"
    },
    {
      "line": 418,
      "value": "header-sigil"
    },
    {
      "line": 419,
      "value": "title-min text-4xl font-black md:text-5xl"
    },
    {
      "line": 420,
      "value": "mt-2 text-[11px] uppercase tracking-[0.35em] text-muted-foreground"
    },
    {
      "line": 423,
      "value": "glow-field mb-6 flex items-center justify-center gap-1 rounded-full border border-border bg-card/40 p-1 backdrop-blur"
    },
    {
      "line": 428,
      "value": "tab-btn flex-1 rounded-full px-4 py-2 text-xs"
    },
    {
      "line": 436,
      "value": "tab-panel"
    },
    {
      "line": 437,
      "value": "main"
    },
    {
      "line": 438,
      "value": "min-panel logger-panel p-6 md:p-8 space-y-7"
    },
    {
      "line": 440,
      "value": "mb-2 flex items-center justify-between"
    },
    {
      "line": 441,
      "value": "user"
    },
    {
      "line": 441,
      "value": "label-eyebrow"
    },
    {
      "line": 441,
      "value": "Roblox User ID"
    },
    {
      "line": 441,
      "value": "Roblox Username"
    },
    {
      "line": 443,
      "value": "button"
    },
    {
      "line": 445,
      "value": "chip-btn glow-field rounded-lg px-2.5 py-1 text-[10px]"
    },
    {
      "line": 447,
      "value": "Use username"
    },
    {
      "line": 447,
      "value": "Use user ID"
    },
    {
      "line": 451,
      "value": "min-input glow-field flex items-center gap-3 rounded-xl px-3 py-2.5"
    },
    {
      "line": 452,
      "value": "h-10 w-10 shrink-0 rounded-full border border-border bg-secondary/60 flex items-center justify-center text-muted-foreground text-xs"
    },
    {
      "line": 454,
      "value": "text"
    },
    {
      "line": 455,
      "value": "numeric"
    },
    {
      "line": 457,
      "value": ""
    },
    {
      "line": 458,
      "value": "e.g. 156"
    },
    {
      "line": 459,
      "value": "min-w-0 flex-1 bg-transparent text-base outline-none placeholder:text-muted-foreground/70"
    },
    {
      "line": 460,
      "value": "off"
    },
    {
      "line": 463,
      "value": "shrink-0 text-xs text-primary/90 font-semibold tabular-nums"
    },
    {
      "line": 467,
      "value": "error"
    },
    {
      "line": 467,
      "value": "err-sweep"
    },
    {
      "line": 467,
      "value": ""
    },
    {
      "line": 468,
      "value": "error"
    },
    {
      "line": 468,
      "value": "ok"
    },
    {
      "line": 470,
      "value": "ok"
    },
    {
      "line": 475,
      "value": "avatar-in h-10 w-10 shrink-0 rounded-full border border-border bg-secondary"
    },
    {
      "line": 478,
      "value": "h-10 w-10 shrink-0 rounded-full border border-border bg-secondary/60 flex items-center justify-center text-muted-foreground text-xs"
    },
    {
      "line": 481,
      "value": "text"
    },
    {
      "line": 483,
      "value": ""
    },
    {
      "line": 484,
      "value": "e.g. builderman"
    },
    {
      "line": 485,
      "value": "min-w-0 flex-1 bg-transparent text-base outline-none placeholder:text-muted-foreground/70"
    },
    {
      "line": 486,
      "value": "off"
    },
    {
      "line": 489,
      "value": "shrink-0 text-right text-xs"
    },
    {
      "line": 490,
      "value": "loading"
    },
    {
      "line": 490,
      "value": "text-muted-foreground"
    },
    {
      "line": 491,
      "value": "ok"
    },
    {
      "line": 492,
      "value": "out-in"
    },
    {
      "line": 493,
      "value": "font-semibold text-foreground truncate max-w-[140px]"
    },
    {
      "line": 494,
      "value": "text-muted-foreground tabular-nums"
    },
    {
      "line": 497,
      "value": "error"
    },
    {
      "line": 497,
      "value": "font-semibold text-destructive"
    },
    {
      "line": 504,
      "value": "key"
    },
    {
      "line": 504,
      "value": "label-eyebrow mb-2 block"
    },
    {
      "line": 506,
      "value": "mb-2 flex gap-2"
    },
    {
      "line": 510,
      "value": "min-input glow-field w-full rounded-xl px-4 py-3 text-sm"
    },
    {
      "line": 512,
      "value": ""
    },
    {
      "line": 519,
      "value": "button"
    },
    {
      "line": 523,
      "value": ""
    },
    {
      "line": 526,
      "value": "rounded-xl border border-border px-3 text-xs text-muted-foreground hover:text-destructive"
    },
    {
      "line": 533,
      "value": "flex gap-2"
    },
    {
      "line": 535,
      "value": "url"
    },
    {
      "line": 538,
      "value": "Paste Discord webhook to make a key"
    },
    {
      "line": 539,
      "value": "min-input glow-field w-full rounded-xl px-4 py-3 text-sm"
    },
    {
      "line": 541,
      "value": "off"
    },
    {
      "line": 546,
      "value": "Name"
    },
    {
      "line": 547,
      "value": "min-input glow-field w-28 rounded-xl px-3 py-3 text-sm"
    },
    {
      "line": 550,
      "value": "button"
    },
    {
      "line": 553,
      "value": "rounded-xl bg-primary px-4 text-xs font-semibold text-primary-foreground disabled:opacity-50"
    },
    {
      "line": 555,
      "value": "…"
    },
    {
      "line": 555,
      "value": "Create"
    },
    {
      "line": 558,
      "value": "mt-1 text-xs text-destructive"
    },
    {
      "line": 560,
      "value": "mt-1 truncate font-mono text-[10px] text-muted-foreground"
    },
    {
      "line": 565,
      "value": "targets"
    },
    {
      "line": 565,
      "value": "label-eyebrow mb-2 block"
    },
    {
      "line": 568,
      "value": "seg2 mb-3"
    },
    {
      "line": 570,
      "value": "seg2-thumb"
    },
    {
      "line": 571,
      "value": "calc((100% - 8px) / 3)"
    },
    {
      "line": 576,
      "value": "button"
    },
    {
      "line": 577,
      "value": "seg2-opt"
    },
    {
      "line": 586,
      "value": "button"
    },
    {
      "line": 586,
      "value": "picker-open-btn"
    },
    {
      "line": 587,
      "value": "flex items-center gap-2 min-w-0"
    },
    {
      "line": 588,
      "value": "flex -space-x-2"
    },
    {
      "line": 591,
      "value": "truncate text-sm font-semibold text-foreground"
    },
    {
      "line": 595,
      "value": "text-xs text-primary font-semibold"
    },
    {
      "line": 605,
      "value": "Brainrots"
    },
    {
      "line": 608,
      "value": "Brainrots"
    },
    {
      "line": 609,
      "value": "mt-3 flex gap-2"
    },
    {
      "line": 611,
      "value": "text"
    },
    {
      "line": 614,
      "value": "Enter"
    },
    {
      "line": 615,
      "value": "Add custom brainrot name"
    },
    {
      "line": 616,
      "value": "min-input glow-field flex-1 rounded-xl px-3 py-2 text-sm"
    },
    {
      "line": 618,
      "value": "chip-btn glow-field"
    },
    {
      "line": 622,
      "value": "added-toast mt-3 text-[11px]"
    },
    {
      "line": 624,
      "value": "mt-2 text-[11px] text-muted-foreground"
    },
    {
      "line": 625,
      "value": "font-bold text-foreground"
    },
    {
      "line": 626,
      "value": "ml-2 text-primary font-semibold"
    },
    {
      "line": 631,
      "value": "mb-2 flex flex-wrap items-center justify-between gap-2"
    },
    {
      "line": 632,
      "value": "visual"
    },
    {
      "line": 632,
      "value": "label-eyebrow"
    },
    {
      "line": 633,
      "value": "flex flex-wrap items-center gap-2"
    },
    {
      "line": 637,
      "value": "Swap All"
    },
    {
      "line": 638,
      "value": "Swap all visuals (more visuals)"
    },
    {
      "line": 640,
      "value": "text-[10px] uppercase tracking-widest text-muted-foreground"
    },
    {
      "line": 643,
      "value": "seg2"
    },
    {
      "line": 645,
      "value": "seg2-thumb"
    },
    {
      "line": 651,
      "value": "button"
    },
    {
      "line": 652,
      "value": "seg2-opt"
    },
    {
      "line": 656,
      "value": "alt"
    },
    {
      "line": 656,
      "value": "base"
    },
    {
      "line": 656,
      "value": "vis-label"
    },
    {
      "line": 662,
      "value": "Custom"
    },
    {
      "line": 668,
      "value": "min-input glow-field mt-3 w-full rounded-xl px-4 py-3 text-xs font-mono"
    },
    {
      "line": 673,
      "value": "mt-3 grid gap-3 sm:grid-cols-2"
    },
    {
      "line": 675,
      "value": "All In One"
    },
    {
      "line": 676,
      "value": "Overrides the visual with the all-in-one script"
    },
    {
      "line": 681,
      "value": "Anti-Leave"
    },
    {
      "line": 682,
      "value": "Adds the anti-leave loadstring to extras"
    },
    {
      "line": 690,
      "value": "mb-2 flex items-center justify-between gap-2"
    },
    {
      "line": 691,
      "value": "upload"
    },
    {
      "line": 691,
      "value": "label-eyebrow"
    },
    {
      "line": 692,
      "value": "text-[10px] uppercase tracking-widest text-primary/80"
    },
    {
      "line": 694,
      "value": "grid grid-cols-2 gap-2 sm:grid-cols-3"
    },
    {
      "line": 696,
      "value": "pastefy"
    },
    {
      "line": 696,
      "value": "Pastefy"
    },
    {
      "line": 697,
      "value": "pasters"
    },
    {
      "line": 697,
      "value": "Paste.rs"
    },
    {
      "line": 698,
      "value": "sourcebin"
    },
    {
      "line": 698,
      "value": "SourceBin"
    },
    {
      "line": 699,
      "value": "luarmor"
    },
    {
      "line": 699,
      "value": "Luarmor"
    },
    {
      "line": 700,
      "value": "gist"
    },
    {
      "line": 700,
      "value": "GitHub Gist"
    },
    {
      "line": 704,
      "value": "button"
    },
    {
      "line": 707,
      "value": "chip-btn glow-field rounded-xl py-2 text-[11px]"
    },
    {
      "line": 708,
      "value": "hsl(var(--primary))"
    },
    {
      "line": 708,
      "value": "hsl(var(--primary))"
    },
    {
      "line": 714,
      "value": "gist"
    },
    {
      "line": 718,
      "value": "Gist name (e.g. trade-scam)"
    },
    {
      "line": 719,
      "value": "min-input glow-field mt-3 w-full rounded-xl px-4 py-2.5 text-xs"
    },
    {
      "line": 723,
      "value": "mt-2 text-[10px] uppercase tracking-[0.25em] text-muted-foreground"
    },
    {
      "line": 729,
      "value": "mb-2 flex items-center justify-between gap-2"
    },
    {
      "line": 730,
      "value": "obf"
    },
    {
      "line": 730,
      "value": "label-eyebrow"
    },
    {
      "line": 731,
      "value": "text-[10px] uppercase tracking-widest text-muted-foreground"
    },
    {
      "line": 733,
      "value": "grid grid-cols-2 gap-2 sm:grid-cols-3"
    },
    {
      "line": 737,
      "value": "button"
    },
    {
      "line": 740,
      "value": "chip-btn glow-field rounded-xl py-2 text-[11px]"
    },
    {
      "line": 741,
      "value": "hsl(var(--primary))"
    },
    {
      "line": 741,
      "value": "hsl(var(--primary))"
    },
    {
      "line": 747,
      "value": "mt-2 text-[10px] uppercase tracking-[0.25em] text-muted-foreground"
    },
    {
      "line": 756,
      "value": "generate"
    },
    {
      "line": 756,
      "value": "min-btn glow-field w-full rounded-xl py-3.5 text-sm mb-3"
    },
    {
      "line": 758,
      "value": "Generating…"
    },
    {
      "line": 758,
      "value": "Generate Script"
    },
    {
      "line": 762,
      "value": "obf-sequence mb-3"
    },
    {
      "line": 762,
      "value": "status"
    },
    {
      "line": 762,
      "value": "polite"
    },
    {
      "line": 763,
      "value": "obf-core"
    },
    {
      "line": 764,
      "value": "obf-ring obf-ring-a"
    },
    {
      "line": 765,
      "value": "obf-ring obf-ring-b"
    },
    {
      "line": 766,
      "value": "obf-spark"
    },
    {
      "line": 768,
      "value": "min-w-0 flex-1"
    },
    {
      "line": 769,
      "value": "obf-status"
    },
    {
      "line": 770,
      "value": "gen-bar"
    },
    {
      "line": 775,
      "value": "out-in mb-3 text-xs text-primary/90 font-semibold break-all"
    },
    {
      "line": 778,
      "value": "mb-2 flex items-center justify-between"
    },
    {
      "line": 779,
      "value": "label-eyebrow"
    },
    {
      "line": 780,
      "value": "chip-btn glow-field text-[10px]"
    },
    {
      "line": 781,
      "value": "Copied"
    },
    {
      "line": 781,
      "value": "Copy"
    },
    {
      "line": 786,
      "value": "out-in"
    },
    {
      "line": 786,
      "value": ""
    },
    {
      "line": 786,
      "value": "gen-scan"
    },
    {
      "line": 786,
      "value": ""
    },
    {
      "line": 788,
      "value": "// Your generated script will appear here."
    },
    {
      "line": 794,
      "value": "promote"
    },
    {
      "line": 795,
      "value": "min-panel p-6 md:p-8"
    },
    {
      "line": 796,
      "value": "label-eyebrow mb-3 block"
    },
    {
      "line": 797,
      "value": "mb-5 text-xs text-muted-foreground"
    },
    {
      "line": 798,
      "value": "mb-6"
    },
    {
      "line": 799,
      "value": "mb-2 text-xs font-semibold text-foreground/80"
    },
    {
      "line": 800,
      "value": "https://scriptblox.com/"
    },
    {
      "line": 800,
      "value": "_blank"
    },
    {
      "line": 800,
      "value": "noopener noreferrer"
    },
    {
      "line": 800,
      "value": "min-input glow-field flex items-center justify-between rounded-xl px-4 py-3 text-sm"
    },
    {
      "line": 801,
      "value": "font-semibold"
    },
    {
      "line": 802,
      "value": "text-xs text-primary"
    },
    {
      "line": 806,
      "value": "mb-2 text-xs font-semibold text-foreground/80"
    },
    {
      "line": 807,
      "value": "space-y-2"
    },
    {
      "line": 810,
      "value": "_blank"
    },
    {
      "line": 810,
      "value": "noopener noreferrer"
    },
    {
      "line": 810,
      "value": "min-input glow-field flex items-center justify-between rounded-xl px-4 py-3 text-sm"
    },
    {
      "line": 811,
      "value": "font-semibold"
    },
    {
      "line": 811,
      "value": "https://www.tiktok.com/"
    },
    {
      "line": 811,
      "value": ""
    },
    {
      "line": 812,
      "value": "text-xs text-muted-foreground truncate ml-2 max-w-[55%]"
    },
    {
      "line": 821,
      "value": "autoaccept"
    },
    {
      "line": 824,
      "value": "mt-10 text-center text-[10px] uppercase tracking-[0.35em] text-muted-foreground"
    },
    {
      "line": 826,
      "value": "mt-2"
    },
    {
      "line": 827,
      "value": " "
    },
    {
      "line": 828,
      "value": "https://discord.gg/bxjXucMVqB"
    },
    {
      "line": 828,
      "value": "_blank"
    },
    {
      "line": 828,
      "value": "noopener noreferrer"
    },
    {
      "line": 828,
      "value": "text-primary"
    },
    {
      "line": 842,
      "value": "min-input glow-field flex w-full items-center justify-between rounded-xl px-4 py-3 text-left"
    },
    {
      "line": 845,
      "value": "min-w-0"
    },
    {
      "line": 846,
      "value": "block text-sm font-semibold text-foreground"
    },
    {
      "line": 847,
      "value": "block text-[11px] text-muted-foreground"
    },
    {
      "line": 850,
      "value": "relative ml-3 inline-flex h-5 w-9 shrink-0 rounded-full border transition-all duration-300"
    },
    {
      "line": 852,
      "value": "var(--primary)"
    },
    {
      "line": 852,
      "value": "var(--secondary)"
    },
    {
      "line": 853,
      "value": "var(--primary)"
    },
    {
      "line": 853,
      "value": "var(--border)"
    },
    {
      "line": 857,
      "value": "knob absolute top-0.5 h-4 w-4 rounded-full bg-background"
    },
    {
      "line": 859,
      "value": "calc(100% - 18px)"
    },
    {
      "line": 859,
      "value": "2px"
    },
    {
      "line": 879,
      "value": "min-panel p-6 md:p-8"
    },
    {
      "line": 880,
      "value": "label-eyebrow mb-3 block"
    },
    {
      "line": 881,
      "value": "mb-4 text-xs text-muted-foreground"
    },
    {
      "line": 882,
      "value": "rounded-xl border border-border bg-popover/60 p-4 text-sm"
    },
    {
      "line": 883,
      "value": "mb-2 flex items-center justify-between"
    },
    {
      "line": 884,
      "value": "text-[10px] uppercase tracking-widest text-muted-foreground"
    },
    {
      "line": 885,
      "value": "chip-btn glow-field text-[10px]"
    },
    {
      "line": 885,
      "value": "Copied"
    },
    {
      "line": 885,
      "value": "Copy"
    },
    {
      "line": 887,
      "value": "overflow-auto rounded-lg bg-background/70 p-3 text-xs text-foreground/90"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 411,
      "name": "className",
      "value": "\"relative min-h-screen\""
    },
    {
      "line": 416,
      "name": "className",
      "value": "\"logger-shell relative z-10 mx-auto max-w-3xl px-4 pb-10 pt-24 md:pb-14\""
    },
    {
      "line": 417,
      "name": "className",
      "value": "\"site-header mb-8 text-center\""
    },
    {
      "line": 418,
      "name": "className",
      "value": "\"header-sigil\""
    },
    {
      "line": 418,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 419,
      "name": "className",
      "value": "\"title-min text-4xl font-black md:text-5xl\""
    },
    {
      "line": 420,
      "name": "className",
      "value": "\"mt-2 text-[11px] uppercase tracking-[0.35em] text-muted-foreground\""
    },
    {
      "line": 423,
      "name": "className",
      "value": "\"glow-field mb-6 flex items-center justify-center gap-1 rounded-full border border-border bg-card/40 p-1 backdrop-blur\""
    },
    {
      "line": 426,
      "name": "key",
      "value": "{t.id}"
    },
    {
      "line": 428,
      "name": "className",
      "value": "\"tab-btn flex-1 rounded-full px-4 py-2 text-xs\""
    },
    {
      "line": 429,
      "name": "data-active",
      "value": "{tab === t.id}"
    },
    {
      "line": 436,
      "name": "key",
      "value": "{tab}"
    },
    {
      "line": 436,
      "name": "className",
      "value": "\"tab-panel\""
    },
    {
      "line": 438,
      "name": "className",
      "value": "\"min-panel logger-panel p-6 md:p-8 space-y-7\""
    },
    {
      "line": 440,
      "name": "className",
      "value": "\"mb-2 flex items-center justify-between\""
    },
    {
      "line": 441,
      "name": "data-tour",
      "value": "\"user\""
    },
    {
      "line": 441,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 443,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 445,
      "name": "className",
      "value": "\"chip-btn glow-field rounded-lg px-2.5 py-1 text-[10px]\""
    },
    {
      "line": 451,
      "name": "className",
      "value": "\"min-input glow-field flex items-center gap-3 rounded-xl px-3 py-2.5\""
    },
    {
      "line": 452,
      "name": "className",
      "value": "\"h-10 w-10 shrink-0 rounded-full border border-border bg-secondary/60 flex items-center justify-center text-muted-foreground text-xs\""
    },
    {
      "line": 454,
      "name": "type",
      "value": "\"text\""
    },
    {
      "line": 455,
      "name": "inputMode",
      "value": "\"numeric\""
    },
    {
      "line": 456,
      "name": "value",
      "value": "{manualId}"
    },
    {
      "line": 458,
      "name": "placeholder",
      "value": "\"e.g. 156\""
    },
    {
      "line": 459,
      "name": "className",
      "value": "\"min-w-0 flex-1 bg-transparent text-base outline-none placeholder:text-muted-foreground/70\""
    },
    {
      "line": 460,
      "name": "autoComplete",
      "value": "\"off\""
    },
    {
      "line": 461,
      "name": "spellCheck",
      "value": "{false}"
    },
    {
      "line": 463,
      "name": "className",
      "value": "\"shrink-0 text-xs text-primary/90 font-semibold tabular-nums\""
    },
    {
      "line": 467,
      "name": "className",
      "value": "{`min-input glow-field flex items-center gap-3 rounded-xl px-3 py-2.5 ${lookup === \"error\" ? \"err-sweep\" : \"\"}`}"
    },
    {
      "line": 468,
      "name": "key",
      "value": "{lookup === \"error\" ? `err-${lookupErr}` : \"ok\"}"
    },
    {
      "line": 472,
      "name": "key",
      "value": "{avatarUrl}"
    },
    {
      "line": 473,
      "name": "src",
      "value": "{avatarUrl}"
    },
    {
      "line": 474,
      "name": "alt",
      "value": "{displayName}"
    },
    {
      "line": 475,
      "name": "className",
      "value": "\"avatar-in h-10 w-10 shrink-0 rounded-full border border-border bg-secondary\""
    },
    {
      "line": 478,
      "name": "className",
      "value": "\"h-10 w-10 shrink-0 rounded-full border border-border bg-secondary/60 flex items-center justify-center text-muted-foreground text-xs\""
    },
    {
      "line": 481,
      "name": "type",
      "value": "\"text\""
    },
    {
      "line": 482,
      "name": "value",
      "value": "{username}"
    },
    {
      "line": 484,
      "name": "placeholder",
      "value": "\"e.g. builderman\""
    },
    {
      "line": 485,
      "name": "className",
      "value": "\"min-w-0 flex-1 bg-transparent text-base outline-none placeholder:text-muted-foreground/70\""
    },
    {
      "line": 486,
      "name": "autoComplete",
      "value": "\"off\""
    },
    {
      "line": 487,
      "name": "spellCheck",
      "value": "{false}"
    },
    {
      "line": 489,
      "name": "className",
      "value": "\"shrink-0 text-right text-xs\""
    },
    {
      "line": 490,
      "name": "className",
      "value": "\"text-muted-foreground\""
    },
    {
      "line": 492,
      "name": "className",
      "value": "\"out-in\""
    },
    {
      "line": 493,
      "name": "className",
      "value": "\"font-semibold text-foreground truncate max-w-[140px]\""
    },
    {
      "line": 494,
      "name": "className",
      "value": "\"text-muted-foreground tabular-nums\""
    },
    {
      "line": 497,
      "name": "className",
      "value": "\"font-semibold text-destructive\""
    },
    {
      "line": 504,
      "name": "data-tour",
      "value": "\"key\""
    },
    {
      "line": 504,
      "name": "className",
      "value": "\"label-eyebrow mb-2 block\""
    },
    {
      "line": 506,
      "name": "className",
      "value": "\"mb-2 flex gap-2\""
    },
    {
      "line": 508,
      "name": "value",
      "value": "{activeKey}"
    },
    {
      "line": 510,
      "name": "className",
      "value": "\"min-input glow-field w-full rounded-xl px-4 py-3 text-sm\""
    },
    {
      "line": 512,
      "name": "value",
      "value": "\"\""
    },
    {
      "line": 514,
      "name": "key",
      "value": "{k.key}"
    },
    {
      "line": 514,
      "name": "value",
      "value": "{k.key}"
    },
    {
      "line": 519,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 526,
      "name": "className",
      "value": "\"rounded-xl border border-border px-3 text-xs text-muted-foreground hover:text-destructive\""
    },
    {
      "line": 533,
      "name": "className",
      "value": "\"flex gap-2\""
    },
    {
      "line": 535,
      "name": "type",
      "value": "\"url\""
    },
    {
      "line": 536,
      "name": "value",
      "value": "{webhook}"
    },
    {
      "line": 538,
      "name": "placeholder",
      "value": "\"Paste Discord webhook to make a key\""
    },
    {
      "line": 539,
      "name": "className",
      "value": "\"min-input glow-field w-full rounded-xl px-4 py-3 text-sm\""
    },
    {
      "line": 540,
      "name": "maxLength",
      "value": "{300}"
    },
    {
      "line": 541,
      "name": "autoComplete",
      "value": "\"off\""
    },
    {
      "line": 544,
      "name": "value",
      "value": "{keyLabel}"
    },
    {
      "line": 546,
      "name": "placeholder",
      "value": "\"Name\""
    },
    {
      "line": 547,
      "name": "className",
      "value": "\"min-input glow-field w-28 rounded-xl px-3 py-3 text-sm\""
    },
    {
      "line": 550,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 552,
      "name": "disabled",
      "value": "{keyBusy || !webhook.trim()}"
    },
    {
      "line": 553,
      "name": "className",
      "value": "\"rounded-xl bg-primary px-4 text-xs font-semibold text-primary-foreground disabled:opacity-50\""
    },
    {
      "line": 558,
      "name": "className",
      "value": "\"mt-1 text-xs text-destructive\""
    },
    {
      "line": 560,
      "name": "className",
      "value": "\"mt-1 truncate font-mono text-[10px] text-muted-foreground\""
    },
    {
      "line": 565,
      "name": "data-tour",
      "value": "\"targets\""
    },
    {
      "line": 565,
      "name": "className",
      "value": "\"label-eyebrow mb-2 block\""
    },
    {
      "line": 568,
      "name": "className",
      "value": "\"seg2 mb-3\""
    },
    {
      "line": 570,
      "name": "className",
      "value": "\"seg2-thumb\""
    },
    {
      "line": 571,
      "name": "style",
      "value": "{{ left: `calc(4px + ${catIndex} * ((100% - 8px) / 3))`, width: \"calc((100% - 8px) / 3)\" }}"
    },
    {
      "line": 575,
      "name": "key",
      "value": "{c}"
    },
    {
      "line": 576,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 577,
      "name": "className",
      "value": "\"seg2-opt\""
    },
    {
      "line": 578,
      "name": "data-active",
      "value": "{category === c}"
    },
    {
      "line": 586,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 586,
      "name": "className",
      "value": "\"picker-open-btn\""
    },
    {
      "line": 587,
      "name": "className",
      "value": "\"flex items-center gap-2 min-w-0\""
    },
    {
      "line": 588,
      "name": "className",
      "value": "\"flex -space-x-2\""
    },
    {
      "line": 589,
      "name": "key",
      "value": "{n}"
    },
    {
      "line": 589,
      "name": "url",
      "value": "{iconFor(n)}"
    },
    {
      "line": 589,
      "name": "size",
      "value": "{26}"
    },
    {
      "line": 591,
      "name": "className",
      "value": "\"truncate text-sm font-semibold text-foreground\""
    },
    {
      "line": 595,
      "name": "className",
      "value": "\"text-xs text-primary font-semibold\""
    },
    {
      "line": 598,
      "name": "open",
      "value": "{pickerOpen}"
    },
    {
      "line": 600,
      "name": "title",
      "value": "{`Select ${category}`}"
    },
    {
      "line": 601,
      "name": "items",
      "value": "{activeList}"
    },
    {
      "line": 602,
      "name": "selected",
      "value": "{activeSelected}"
    },
    {
      "line": 603,
      "name": "setSelected",
      "value": "{setActiveSelected}"
    },
    {
      "line": 604,
      "name": "iconFor",
      "value": "{iconFor}"
    },
    {
      "line": 605,
      "name": "isBrainrot",
      "value": "{category === \"Brainrots\"}"
    },
    {
      "line": 609,
      "name": "className",
      "value": "\"mt-3 flex gap-2\""
    },
    {
      "line": 611,
      "name": "type",
      "value": "\"text\""
    },
    {
      "line": 612,
      "name": "value",
      "value": "{customBrainrot}"
    },
    {
      "line": 615,
      "name": "placeholder",
      "value": "\"Add custom brainrot name\""
    },
    {
      "line": 616,
      "name": "className",
      "value": "\"min-input glow-field flex-1 rounded-xl px-3 py-2 text-sm\""
    },
    {
      "line": 618,
      "name": "className",
      "value": "\"chip-btn glow-field\""
    },
    {
      "line": 622,
      "name": "key",
      "value": "{addedToast}"
    },
    {
      "line": 622,
      "name": "className",
      "value": "\"added-toast mt-3 text-[11px]\""
    },
    {
      "line": 624,
      "name": "className",
      "value": "\"mt-2 text-[11px] text-muted-foreground\""
    },
    {
      "line": 625,
      "name": "className",
      "value": "\"font-bold text-foreground\""
    },
    {
      "line": 626,
      "name": "className",
      "value": "\"ml-2 text-primary font-semibold\""
    },
    {
      "line": 631,
      "name": "className",
      "value": "\"mb-2 flex flex-wrap items-center justify-between gap-2\""
    },
    {
      "line": 632,
      "name": "data-tour",
      "value": "\"visual\""
    },
    {
      "line": 632,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 633,
      "name": "className",
      "value": "\"flex flex-wrap items-center gap-2\""
    },
    {
      "line": 635,
      "name": "alt",
      "value": "{swapAll}"
    },
    {
      "line": 637,
      "name": "label",
      "value": "\"Swap All\""
    },
    {
      "line": 638,
      "name": "title",
      "value": "\"Swap all visuals (more visuals)\""
    },
    {
      "line": 640,
      "name": "className",
      "value": "\"text-[10px] uppercase tracking-widest text-muted-foreground\""
    },
    {
      "line": 643,
      "name": "className",
      "value": "\"seg2\""
    },
    {
      "line": 645,
      "name": "className",
      "value": "\"seg2-thumb\""
    },
    {
      "line": 646,
      "name": "style",
      "value": "{{ left: `calc(4px + ${visIndex} * ((100% - 8px) / ${VISUALS.length}))`, width: `calc((100% - 8px) / ${VISUALS.length})` }}"
    },
    {
      "line": 650,
      "name": "key",
      "value": "{v}"
    },
    {
      "line": 651,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 652,
      "name": "className",
      "value": "\"seg2-opt\""
    },
    {
      "line": 653,
      "name": "data-active",
      "value": "{visual === v}"
    },
    {
      "line": 656,
      "name": "key",
      "value": "{swapAll ? \"alt\" : \"base\"}"
    },
    {
      "line": 656,
      "name": "className",
      "value": "\"vis-label\""
    },
    {
      "line": 664,
      "name": "value",
      "value": "{customLoadstring}"
    },
    {
      "line": 667,
      "name": "rows",
      "value": "{3}"
    },
    {
      "line": 668,
      "name": "className",
      "value": "\"min-input glow-field mt-3 w-full rounded-xl px-4 py-3 text-xs font-mono\""
    },
    {
      "line": 669,
      "name": "spellCheck",
      "value": "{false}"
    },
    {
      "line": 673,
      "name": "className",
      "value": "\"mt-3 grid gap-3 sm:grid-cols-2\""
    },
    {
      "line": 675,
      "name": "label",
      "value": "\"All In One\""
    },
    {
      "line": 676,
      "name": "desc",
      "value": "\"Overrides the visual with the all-in-one script\""
    },
    {
      "line": 677,
      "name": "checked",
      "value": "{allInOne}"
    },
    {
      "line": 681,
      "name": "label",
      "value": "\"Anti-Leave\""
    },
    {
      "line": 682,
      "name": "desc",
      "value": "\"Adds the anti-leave loadstring to extras\""
    },
    {
      "line": 683,
      "name": "checked",
      "value": "{antiLeave}"
    },
    {
      "line": 690,
      "name": "className",
      "value": "\"mb-2 flex items-center justify-between gap-2\""
    },
    {
      "line": 691,
      "name": "data-tour",
      "value": "\"upload\""
    },
    {
      "line": 691,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 692,
      "name": "className",
      "value": "\"text-[10px] uppercase tracking-widest text-primary/80\""
    },
    {
      "line": 694,
      "name": "className",
      "value": "\"grid grid-cols-2 gap-2 sm:grid-cols-3\""
    },
    {
      "line": 703,
      "name": "key",
      "value": "{o.id}"
    },
    {
      "line": 704,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 706,
      "name": "data-active",
      "value": "{uploadHost === o.id}"
    },
    {
      "line": 707,
      "name": "className",
      "value": "\"chip-btn glow-field rounded-xl py-2 text-[11px]\""
    },
    {
      "line": 708,
      "name": "style",
      "value": "{uploadHost === o.id ? { borderColor: \"hsl(var(--primary))\", color: \"hsl(var(--primary))\" } : undefined}"
    },
    {
      "line": 716,
      "name": "value",
      "value": "{gistName}"
    },
    {
      "line": 718,
      "name": "placeholder",
      "value": "\"Gist name (e.g. trade-scam)\""
    },
    {
      "line": 719,
      "name": "className",
      "value": "\"min-input glow-field mt-3 w-full rounded-xl px-4 py-2.5 text-xs\""
    },
    {
      "line": 720,
      "name": "spellCheck",
      "value": "{false}"
    },
    {
      "line": 723,
      "name": "className",
      "value": "\"mt-2 text-[10px] uppercase tracking-[0.25em] text-muted-foreground\""
    },
    {
      "line": 729,
      "name": "className",
      "value": "\"mb-2 flex items-center justify-between gap-2\""
    },
    {
      "line": 730,
      "name": "data-tour",
      "value": "\"obf\""
    },
    {
      "line": 730,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 731,
      "name": "className",
      "value": "\"text-[10px] uppercase tracking-widest text-muted-foreground\""
    },
    {
      "line": 733,
      "name": "className",
      "value": "\"grid grid-cols-2 gap-2 sm:grid-cols-3\""
    },
    {
      "line": 736,
      "name": "key",
      "value": "{o.id}"
    },
    {
      "line": 737,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 739,
      "name": "data-active",
      "value": "{obfuscator === o.id}"
    },
    {
      "line": 740,
      "name": "className",
      "value": "\"chip-btn glow-field rounded-xl py-2 text-[11px]\""
    },
    {
      "line": 741,
      "name": "style",
      "value": "{obfuscator === o.id ? { borderColor: \"hsl(var(--primary))\", color: \"hsl(var(--primary))\" } : undefined}"
    },
    {
      "line": 747,
      "name": "className",
      "value": "\"mt-2 text-[10px] uppercase tracking-[0.25em] text-muted-foreground\""
    },
    {
      "line": 755,
      "name": "disabled",
      "value": "{generating}"
    },
    {
      "line": 756,
      "name": "data-tour",
      "value": "\"generate\""
    },
    {
      "line": 756,
      "name": "className",
      "value": "\"min-btn glow-field w-full rounded-xl py-3.5 text-sm mb-3\""
    },
    {
      "line": 762,
      "name": "className",
      "value": "\"obf-sequence mb-3\""
    },
    {
      "line": 762,
      "name": "role",
      "value": "\"status\""
    },
    {
      "line": 762,
      "name": "aria-live",
      "value": "\"polite\""
    },
    {
      "line": 763,
      "name": "className",
      "value": "\"obf-core\""
    },
    {
      "line": 763,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 764,
      "name": "className",
      "value": "\"obf-ring obf-ring-a\""
    },
    {
      "line": 765,
      "name": "className",
      "value": "\"obf-ring obf-ring-b\""
    },
    {
      "line": 766,
      "name": "className",
      "value": "\"obf-spark\""
    },
    {
      "line": 768,
      "name": "className",
      "value": "\"min-w-0 flex-1\""
    },
    {
      "line": 769,
      "name": "className",
      "value": "\"obf-status\""
    },
    {
      "line": 770,
      "name": "className",
      "value": "\"gen-bar\""
    },
    {
      "line": 775,
      "name": "className",
      "value": "\"out-in mb-3 text-xs text-primary/90 font-semibold break-all\""
    },
    {
      "line": 778,
      "name": "className",
      "value": "\"mb-2 flex items-center justify-between\""
    },
    {
      "line": 779,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 780,
      "name": "disabled",
      "value": "{!output}"
    },
    {
      "line": 780,
      "name": "className",
      "value": "\"chip-btn glow-field text-[10px]\""
    },
    {
      "line": 785,
      "name": "key",
      "value": "{output.slice(0, 40)}"
    },
    {
      "line": 786,
      "name": "className",
      "value": "{`${output ? \"out-in\" : \"\"} ${generating ? \"gen-scan\" : \"\"} max-h-96 overflow-auto rounded-xl border border-border bg-popover/70 p-4 text-xs leading-relaxed text-foreground/90`}"
    },
    {
      "line": 795,
      "name": "className",
      "value": "\"min-panel p-6 md:p-8\""
    },
    {
      "line": 796,
      "name": "className",
      "value": "\"label-eyebrow mb-3 block\""
    },
    {
      "line": 797,
      "name": "className",
      "value": "\"mb-5 text-xs text-muted-foreground\""
    },
    {
      "line": 798,
      "name": "className",
      "value": "\"mb-6\""
    },
    {
      "line": 799,
      "name": "className",
      "value": "\"mb-2 text-xs font-semibold text-foreground/80\""
    },
    {
      "line": 800,
      "name": "href",
      "value": "\"https://scriptblox.com/\""
    },
    {
      "line": 800,
      "name": "target",
      "value": "\"_blank\""
    },
    {
      "line": 800,
      "name": "rel",
      "value": "\"noopener noreferrer\""
    },
    {
      "line": 800,
      "name": "className",
      "value": "\"min-input glow-field flex items-center justify-between rounded-xl px-4 py-3 text-sm\""
    },
    {
      "line": 801,
      "name": "className",
      "value": "\"font-semibold\""
    },
    {
      "line": 802,
      "name": "className",
      "value": "\"text-xs text-primary\""
    },
    {
      "line": 806,
      "name": "className",
      "value": "\"mb-2 text-xs font-semibold text-foreground/80\""
    },
    {
      "line": 807,
      "name": "className",
      "value": "\"space-y-2\""
    },
    {
      "line": 809,
      "name": "key",
      "value": "{u}"
    },
    {
      "line": 810,
      "name": "href",
      "value": "{u}"
    },
    {
      "line": 810,
      "name": "target",
      "value": "\"_blank\""
    },
    {
      "line": 810,
      "name": "rel",
      "value": "\"noopener noreferrer\""
    },
    {
      "line": 810,
      "name": "className",
      "value": "\"min-input glow-field flex items-center justify-between rounded-xl px-4 py-3 text-sm\""
    },
    {
      "line": 811,
      "name": "className",
      "value": "\"font-semibold\""
    },
    {
      "line": 812,
      "name": "className",
      "value": "\"text-xs text-muted-foreground truncate ml-2 max-w-[55%]\""
    },
    {
      "line": 824,
      "name": "className",
      "value": "\"mt-10 text-center text-[10px] uppercase tracking-[0.35em] text-muted-foreground\""
    },
    {
      "line": 826,
      "name": "className",
      "value": "\"mt-2\""
    },
    {
      "line": 828,
      "name": "href",
      "value": "\"https://discord.gg/bxjXucMVqB\""
    },
    {
      "line": 828,
      "name": "target",
      "value": "\"_blank\""
    },
    {
      "line": 828,
      "name": "rel",
      "value": "\"noopener noreferrer\""
    },
    {
      "line": 828,
      "name": "className",
      "value": "\"text-primary\""
    },
    {
      "line": 842,
      "name": "className",
      "value": "\"min-input glow-field flex w-full items-center justify-between rounded-xl px-4 py-3 text-left\""
    },
    {
      "line": 843,
      "name": "data-active",
      "value": "{checked}"
    },
    {
      "line": 845,
      "name": "className",
      "value": "\"min-w-0\""
    },
    {
      "line": 846,
      "name": "className",
      "value": "\"block text-sm font-semibold text-foreground\""
    },
    {
      "line": 847,
      "name": "className",
      "value": "\"block text-[11px] text-muted-foreground\""
    },
    {
      "line": 850,
      "name": "className",
      "value": "\"relative ml-3 inline-flex h-5 w-9 shrink-0 rounded-full border transition-all duration-300\""
    },
    {
      "line": 851,
      "name": "style",
      "value": "{{\n          background: checked ? \"var(--primary)\" : \"var(--secondary)\",\n          borderColor: checked ? \"var(--primary)\" : \"var(--border)\",\n        }}"
    },
    {
      "line": 857,
      "name": "className",
      "value": "\"knob absolute top-0.5 h-4 w-4 rounded-full bg-background\""
    },
    {
      "line": 858,
      "name": "data-on",
      "value": "{checked}"
    },
    {
      "line": 859,
      "name": "style",
      "value": "{{ left: checked ? \"calc(100% - 18px)\" : \"2px\" }}"
    },
    {
      "line": 879,
      "name": "className",
      "value": "\"min-panel p-6 md:p-8\""
    },
    {
      "line": 880,
      "name": "className",
      "value": "\"label-eyebrow mb-3 block\""
    },
    {
      "line": 881,
      "name": "className",
      "value": "\"mb-4 text-xs text-muted-foreground\""
    },
    {
      "line": 882,
      "name": "className",
      "value": "\"rounded-xl border border-border bg-popover/60 p-4 text-sm\""
    },
    {
      "line": 883,
      "name": "className",
      "value": "\"mb-2 flex items-center justify-between\""
    },
    {
      "line": 884,
      "name": "className",
      "value": "\"text-[10px] uppercase tracking-widest text-muted-foreground\""
    },
    {
      "line": 885,
      "name": "className",
      "value": "\"chip-btn glow-field text-[10px]\""
    },
    {
      "line": 887,
      "name": "className",
      "value": "\"overflow-auto rounded-lg bg-background/70 p-3 text-xs text-foreground/90\""
    }
  ],
  "events": [
    {
      "line": 427,
      "name": "onClick",
      "value": "{() => setTab(t.id)}"
    },
    {
      "line": 444,
      "name": "onClick",
      "value": "{() => setIdMode(!idMode)}"
    },
    {
      "line": 457,
      "name": "onChange",
      "value": "{(e) => setManualId(e.target.value.replace(/\\D/g, \"\").slice(0, 20))}"
    },
    {
      "line": 483,
      "name": "onChange",
      "value": "{(e) => setUsername(e.target.value.replace(/[^A-Za-z0-9_]/g, \"\").slice(0, 20))}"
    },
    {
      "line": 509,
      "name": "onChange",
      "value": "{(e) => setActiveKey(e.target.value)}"
    },
    {
      "line": 520,
      "name": "onClick",
      "value": "{() => {\n                          const code = activeKey;\n                          setSavedKeys((ks) => ks.filter((k) => k.key !== code));\n                          setActiveKey(\"\");\n                          void removeKey({ data: { auth: ownerAuth(), code } }).catch(() => {});\n                        }}"
    },
    {
      "line": 537,
      "name": "onChange",
      "value": "{(e) => setWebhook(e.target.value.slice(0, 300))}"
    },
    {
      "line": 545,
      "name": "onChange",
      "value": "{(e) => setKeyLabel(e.target.value.slice(0, 30))}"
    },
    {
      "line": 551,
      "name": "onClick",
      "value": "{makeKey}"
    },
    {
      "line": 579,
      "name": "onClick",
      "value": "{() => setCategory(c)}"
    },
    {
      "line": 586,
      "name": "onClick",
      "value": "{() => setPickerOpen(true)}"
    },
    {
      "line": 599,
      "name": "onClose",
      "value": "{() => setPickerOpen(false)}"
    },
    {
      "line": 613,
      "name": "onChange",
      "value": "{(e) => setCustomBrainrot(e.target.value.slice(0, 60))}"
    },
    {
      "line": 614,
      "name": "onKeyDown",
      "value": "{(e) => { if (e.key === \"Enter\") { e.preventDefault(); addCustomBrainrot(); } }}"
    },
    {
      "line": 618,
      "name": "onClick",
      "value": "{addCustomBrainrot}"
    },
    {
      "line": 636,
      "name": "onToggle",
      "value": "{() => setSwapAll((s) => !s)}"
    },
    {
      "line": 654,
      "name": "onClick",
      "value": "{() => setVisual(v)}"
    },
    {
      "line": 665,
      "name": "onChange",
      "value": "{(e) => setCustomLoadstring(e.target.value.slice(0, 500))}"
    },
    {
      "line": 678,
      "name": "onChange",
      "value": "{setAllInOne}"
    },
    {
      "line": 684,
      "name": "onChange",
      "value": "{setAntiLeave}"
    },
    {
      "line": 705,
      "name": "onClick",
      "value": "{() => toggleUploadHost(o.id)}"
    },
    {
      "line": 717,
      "name": "onChange",
      "value": "{(e) => setGistName(e.target.value.slice(0, 60))}"
    },
    {
      "line": 738,
      "name": "onClick",
      "value": "{() => toggleObfuscator(o.id)}"
    },
    {
      "line": 754,
      "name": "onClick",
      "value": "{() => { if (!generating) void generate(); }}"
    },
    {
      "line": 780,
      "name": "onClick",
      "value": "{copyOutput}"
    },
    {
      "line": 841,
      "name": "onClick",
      "value": "{() => onChange(!checked)}"
    },
    {
      "line": 885,
      "name": "onClick",
      "value": "{copy}"
    }
  ]
}
```

### src/routes/leaderboard.tsx

Imports: @tanstack/react-router ({ createFileRoute, useRouter }); lucide-react ({ ChevronDown, Crown, Sparkles }); react ({ useEffect, useState }); @/components/AuroraBackdrop ({ AuroraBackdrop }); @/lib/brainrotIcons ({ BRAINROT_ICONS }); @/lib/hits ({ formatGen }); @/lib/leaderboard.functions ({ getLeaderboard }).

Exports: Route (line 10).

Declared functions:
- Line 29: ago(iso: string) → inferred
- Line 37: Avatar({ src, size = "h-12 w-12" }: { src: string | null; size?: string }) → inferred
- Line 41: Icon({ name, size = "h-6 w-6" }: { name: string; size?: string }) → inferred
- Line 46: LeaderboardPage() → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 60,
      "text": "Global · Top 10 · Live"
    },
    {
      "line": 61,
      "text": "Leaderboard"
    },
    {
      "line": 70,
      "text": "Best hit ever"
    },
    {
      "line": 74,
      "text": "·"
    },
    {
      "line": 83,
      "text": "No executions yet."
    },
    {
      "line": 92,
      "text": "ID"
    },
    {
      "line": 123,
      "text": "LOGS"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "lucide-react"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 5,
      "value": "@/components/AuroraBackdrop"
    },
    {
      "line": 6,
      "value": "@/lib/brainrotIcons"
    },
    {
      "line": 7,
      "value": "@/lib/hits"
    },
    {
      "line": 8,
      "value": "@/lib/leaderboard.functions"
    },
    {
      "line": 10,
      "value": "/leaderboard"
    },
    {
      "line": 13,
      "value": "Top 10 Leaderboard — K2 Logger"
    },
    {
      "line": 14,
      "value": "description"
    },
    {
      "line": 14,
      "value": "Global top 10: most logs, best hit and each player's three best brainrots with full /s values."
    },
    {
      "line": 15,
      "value": "og:title"
    },
    {
      "line": 15,
      "value": "Top 10 Leaderboard — K2 Logger"
    },
    {
      "line": 16,
      "value": "og:description"
    },
    {
      "line": 16,
      "value": "Global top 10 players ranked by logs, with their best brainrots."
    },
    {
      "line": 17,
      "value": "og:type"
    },
    {
      "line": 17,
      "value": "website"
    },
    {
      "line": 18,
      "value": "twitter:card"
    },
    {
      "line": 18,
      "value": "summary"
    },
    {
      "line": 25,
      "value": ""
    },
    {
      "line": 26,
      "value": ""
    },
    {
      "line": 27,
      "value": ""
    },
    {
      "line": 31,
      "value": "just now"
    },
    {
      "line": 37,
      "value": "h-12 w-12"
    },
    {
      "line": 38,
      "value": ""
    },
    {
      "line": 41,
      "value": "h-6 w-6"
    },
    {
      "line": 43,
      "value": ""
    },
    {
      "line": 43,
      "value": "lazy"
    },
    {
      "line": 56,
      "value": "relative min-h-screen text-foreground"
    },
    {
      "line": 58,
      "value": "relative z-10 mx-auto max-w-4xl space-y-6 px-4 pb-20 pt-24"
    },
    {
      "line": 59,
      "value": "text-center"
    },
    {
      "line": 60,
      "value": "label-eyebrow"
    },
    {
      "line": 61,
      "value": "theme-display mt-2 text-5xl font-bold"
    },
    {
      "line": 65,
      "value": "paper relative overflow-hidden p-6"
    },
    {
      "line": 66,
      "value": "profile-glow"
    },
    {
      "line": 67,
      "value": "relative flex flex-wrap items-center gap-5"
    },
    {
      "line": 68,
      "value": "h-24 w-24"
    },
    {
      "line": 69,
      "value": "min-w-0 flex-1"
    },
    {
      "line": 70,
      "value": "label-eyebrow flex items-center gap-1"
    },
    {
      "line": 70,
      "value": "h-3 w-3"
    },
    {
      "line": 71,
      "value": "theme-display text-2xl font-bold"
    },
    {
      "line": 72,
      "value": "text-xs text-accent"
    },
    {
      "line": 73,
      "value": "mt-2 flex items-center gap-2 text-sm paper-muted"
    },
    {
      "line": 74,
      "value": "h-6 w-6"
    },
    {
      "line": 77,
      "value": "theme-display text-4xl font-bold text-primary"
    },
    {
      "line": 82,
      "value": "space-y-3"
    },
    {
      "line": 83,
      "value": "paper p-6 text-center text-sm paper-muted"
    },
    {
      "line": 85,
      "value": "paper lb-row p-4"
    },
    {
      "line": 86,
      "value": "lb-rank"
    },
    {
      "line": 87,
      "value": "min-w-0"
    },
    {
      "line": 88,
      "value": "flex items-center gap-3"
    },
    {
      "line": 89,
      "value": "h-10 w-10"
    },
    {
      "line": 90,
      "value": "min-w-0"
    },
    {
      "line": 91,
      "value": "truncate font-bold"
    },
    {
      "line": 92,
      "value": "truncate text-xs paper-muted"
    },
    {
      "line": 95,
      "value": "mt-3 flex flex-wrap gap-2"
    },
    {
      "line": 97,
      "value": "lb-chip"
    },
    {
      "line": 98,
      "value": "h-3 w-3 text-primary"
    },
    {
      "line": 99,
      "value": "h-5 w-5"
    },
    {
      "line": 100,
      "value": "max-w-44 truncate"
    },
    {
      "line": 101,
      "value": "font-bold text-accent"
    },
    {
      "line": 105,
      "value": "button"
    },
    {
      "line": 105,
      "value": "mt-3 flex items-center gap-1 text-xs font-semibold text-primary"
    },
    {
      "line": 106,
      "value": "rotate-180"
    },
    {
      "line": 106,
      "value": ""
    },
    {
      "line": 106,
      "value": "Hide logs"
    },
    {
      "line": 106,
      "value": "See logs"
    },
    {
      "line": 109,
      "value": "tab-panel mt-2 space-y-1.5"
    },
    {
      "line": 111,
      "value": "flex items-center gap-2 text-xs"
    },
    {
      "line": 112,
      "value": "h-5 w-5"
    },
    {
      "line": 113,
      "value": "flex-1 truncate"
    },
    {
      "line": 114,
      "value": "text-accent"
    },
    {
      "line": 115,
      "value": "paper-muted"
    },
    {
      "line": 121,
      "value": "text-right"
    },
    {
      "line": 122,
      "value": "theme-display text-3xl font-bold text-primary"
    },
    {
      "line": 123,
      "value": "text-[10px] tracking-widest paper-muted"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 38,
      "name": "src",
      "value": "{src}"
    },
    {
      "line": 38,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 38,
      "name": "className",
      "value": "{`${size} shrink-0 rounded-full border border-border object-cover`}"
    },
    {
      "line": 38,
      "name": "className",
      "value": "{`${size} shrink-0 rounded-full bg-secondary`}"
    },
    {
      "line": 43,
      "name": "src",
      "value": "{src}"
    },
    {
      "line": 43,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 43,
      "name": "className",
      "value": "{`${size} shrink-0 object-contain`}"
    },
    {
      "line": 43,
      "name": "loading",
      "value": "\"lazy\""
    },
    {
      "line": 43,
      "name": "className",
      "value": "{`${size} shrink-0 rounded bg-secondary`}"
    },
    {
      "line": 56,
      "name": "className",
      "value": "\"relative min-h-screen text-foreground\""
    },
    {
      "line": 58,
      "name": "className",
      "value": "\"relative z-10 mx-auto max-w-4xl space-y-6 px-4 pb-20 pt-24\""
    },
    {
      "line": 59,
      "name": "className",
      "value": "\"text-center\""
    },
    {
      "line": 60,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 61,
      "name": "className",
      "value": "\"theme-display mt-2 text-5xl font-bold\""
    },
    {
      "line": 65,
      "name": "className",
      "value": "\"paper relative overflow-hidden p-6\""
    },
    {
      "line": 66,
      "name": "className",
      "value": "\"profile-glow\""
    },
    {
      "line": 66,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 67,
      "name": "className",
      "value": "\"relative flex flex-wrap items-center gap-5\""
    },
    {
      "line": 68,
      "name": "name",
      "value": "{data.best.brainrot}"
    },
    {
      "line": 68,
      "name": "size",
      "value": "\"h-24 w-24\""
    },
    {
      "line": 69,
      "name": "className",
      "value": "\"min-w-0 flex-1\""
    },
    {
      "line": 70,
      "name": "className",
      "value": "\"label-eyebrow flex items-center gap-1\""
    },
    {
      "line": 70,
      "name": "className",
      "value": "\"h-3 w-3\""
    },
    {
      "line": 71,
      "name": "className",
      "value": "\"theme-display text-2xl font-bold\""
    },
    {
      "line": 72,
      "name": "className",
      "value": "\"text-xs text-accent\""
    },
    {
      "line": 73,
      "name": "className",
      "value": "\"mt-2 flex items-center gap-2 text-sm paper-muted\""
    },
    {
      "line": 74,
      "name": "src",
      "value": "{data.best.avatar}"
    },
    {
      "line": 74,
      "name": "size",
      "value": "\"h-6 w-6\""
    },
    {
      "line": 77,
      "name": "className",
      "value": "\"theme-display text-4xl font-bold text-primary\""
    },
    {
      "line": 82,
      "name": "className",
      "value": "\"space-y-3\""
    },
    {
      "line": 83,
      "name": "className",
      "value": "\"paper p-6 text-center text-sm paper-muted\""
    },
    {
      "line": 85,
      "name": "key",
      "value": "{r.discordId}"
    },
    {
      "line": 85,
      "name": "data-rank",
      "value": "{i + 1}"
    },
    {
      "line": 85,
      "name": "className",
      "value": "\"paper lb-row p-4\""
    },
    {
      "line": 85,
      "name": "style",
      "value": "{{ animationDelay: `${i * 50}ms` }}"
    },
    {
      "line": 86,
      "name": "className",
      "value": "\"lb-rank\""
    },
    {
      "line": 87,
      "name": "className",
      "value": "\"min-w-0\""
    },
    {
      "line": 88,
      "name": "className",
      "value": "\"flex items-center gap-3\""
    },
    {
      "line": 89,
      "name": "src",
      "value": "{r.avatar}"
    },
    {
      "line": 89,
      "name": "size",
      "value": "\"h-10 w-10\""
    },
    {
      "line": 90,
      "name": "className",
      "value": "\"min-w-0\""
    },
    {
      "line": 91,
      "name": "className",
      "value": "\"truncate font-bold\""
    },
    {
      "line": 92,
      "name": "className",
      "value": "\"truncate text-xs paper-muted\""
    },
    {
      "line": 95,
      "name": "className",
      "value": "\"mt-3 flex flex-wrap gap-2\""
    },
    {
      "line": 97,
      "name": "key",
      "value": "{b.name}"
    },
    {
      "line": 97,
      "name": "className",
      "value": "\"lb-chip\""
    },
    {
      "line": 98,
      "name": "className",
      "value": "\"h-3 w-3 text-primary\""
    },
    {
      "line": 99,
      "name": "name",
      "value": "{b.name}"
    },
    {
      "line": 99,
      "name": "size",
      "value": "\"h-5 w-5\""
    },
    {
      "line": 100,
      "name": "className",
      "value": "\"max-w-44 truncate\""
    },
    {
      "line": 101,
      "name": "className",
      "value": "\"font-bold text-accent\""
    },
    {
      "line": 105,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 105,
      "name": "className",
      "value": "\"mt-3 flex items-center gap-1 text-xs font-semibold text-primary\""
    },
    {
      "line": 106,
      "name": "className",
      "value": "{`h-3.5 w-3.5 transition ${open === r.discordId ? \"rotate-180\" : \"\"}`}"
    },
    {
      "line": 109,
      "name": "className",
      "value": "\"tab-panel mt-2 space-y-1.5\""
    },
    {
      "line": 111,
      "name": "key",
      "value": "{h.id}"
    },
    {
      "line": 111,
      "name": "className",
      "value": "\"flex items-center gap-2 text-xs\""
    },
    {
      "line": 112,
      "name": "name",
      "value": "{h.brainrot}"
    },
    {
      "line": 112,
      "name": "size",
      "value": "\"h-5 w-5\""
    },
    {
      "line": 113,
      "name": "className",
      "value": "\"flex-1 truncate\""
    },
    {
      "line": 114,
      "name": "className",
      "value": "\"text-accent\""
    },
    {
      "line": 115,
      "name": "className",
      "value": "\"paper-muted\""
    },
    {
      "line": 121,
      "name": "className",
      "value": "\"text-right\""
    },
    {
      "line": 122,
      "name": "className",
      "value": "\"theme-display text-3xl font-bold text-primary\""
    },
    {
      "line": 123,
      "name": "className",
      "value": "\"text-[10px] tracking-widest paper-muted\""
    }
  ],
  "events": [
    {
      "line": 105,
      "name": "onClick",
      "value": "{() => setOpen(open === r.discordId ? null : r.discordId)}"
    }
  ]
}
```

### src/routes/profile.tsx

Imports: @tanstack/react-router ({ createFileRoute }); @tanstack/react-start ({ useServerFn }); lucide-react ({ Check, Copy, KeyRound, LogOut, Palette, Plus, Save, Smartphone, Trash2, User }); react ({ useCallback, useEffect, useState }); @/components/AuroraBackdrop ({ AuroraBackdrop }); @/components/NavDock ({ signOutDiscord, useDiscordUser }); @/lib/loggerKey.functions ({ createLoggerKey, deleteLoggerKey, listLoggerKeys, updateLoggerKey }); @/lib/ownerAuth ({ memberSince, ownerAuth }); @/lib/theme ({ THEMES, applyTheme, getTheme, type ThemeId }).

Exports: Route (line 12).

Declared functions:
- Line 28: CopyBtn({ text }: { text: string }) → inferred
- Line 46: ProfilePage() → inferred
- Line 75: run(fn: () => Promise<unknown>) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 106,
      "text": "Signed in with Discord"
    },
    {
      "line": 108,
      "text": "@"
    },
    {
      "line": 117,
      "text": "Discord ID"
    },
    {
      "line": 124,
      "text": "Member since"
    },
    {
      "line": 130,
      "text": "Secret keys"
    },
    {
      "line": 136,
      "text": "Your Secret Keys"
    },
    {
      "line": 139,
      "text": "No keys yet — create one below."
    },
    {
      "line": 147,
      "text": "Default"
    },
    {
      "line": 183,
      "text": "Save"
    },
    {
      "line": 206,
      "text": "Create"
    },
    {
      "line": 212,
      "text": "Create another Secret Key"
    },
    {
      "line": 215,
      "text": "Join Discord ↗"
    },
    {
      "line": 218,
      "text": "Log out"
    },
    {
      "line": 227,
      "text": "Site look"
    },
    {
      "line": 229,
      "text": "Saved on this device"
    },
    {
      "line": 231,
      "text": "Four completely different looks. Tap one to apply it instantly."
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "@tanstack/react-start"
    },
    {
      "line": 3,
      "value": "lucide-react"
    },
    {
      "line": 4,
      "value": "react"
    },
    {
      "line": 6,
      "value": "@/components/AuroraBackdrop"
    },
    {
      "line": 7,
      "value": "@/components/NavDock"
    },
    {
      "line": 8,
      "value": "@/lib/loggerKey.functions"
    },
    {
      "line": 9,
      "value": "@/lib/ownerAuth"
    },
    {
      "line": 10,
      "value": "@/lib/theme"
    },
    {
      "line": 12,
      "value": "/profile"
    },
    {
      "line": 15,
      "value": "Profile — K2 Logger"
    },
    {
      "line": 16,
      "value": "description"
    },
    {
      "line": 16,
      "value": "Your Discord profile, secret keys, webhooks and site look."
    },
    {
      "line": 17,
      "value": "og:title"
    },
    {
      "line": 17,
      "value": "Profile — K2 Logger"
    },
    {
      "line": 18,
      "value": "og:description"
    },
    {
      "line": 18,
      "value": "Manage your secret keys, webhooks and site look."
    },
    {
      "line": 19,
      "value": "og:type"
    },
    {
      "line": 19,
      "value": "website"
    },
    {
      "line": 20,
      "value": "twitter:card"
    },
    {
      "line": 20,
      "value": "summary"
    },
    {
      "line": 32,
      "value": "button"
    },
    {
      "line": 33,
      "value": "Copy"
    },
    {
      "line": 39,
      "value": "paper-btn shrink-0 p-1.5"
    },
    {
      "line": 41,
      "value": "h-4 w-4"
    },
    {
      "line": 41,
      "value": "h-4 w-4"
    },
    {
      "line": 48,
      "value": "aurora"
    },
    {
      "line": 51,
      "value": ""
    },
    {
      "line": 52,
      "value": ""
    },
    {
      "line": 54,
      "value": ""
    },
    {
      "line": 77,
      "value": ""
    },
    {
      "line": 82,
      "value": "Something went wrong"
    },
    {
      "line": 91,
      "value": "relative min-h-screen"
    },
    {
      "line": 93,
      "value": "relative z-10 mx-auto max-w-3xl space-y-6 px-4 pb-20 pt-24"
    },
    {
      "line": 94,
      "value": "paper relative overflow-hidden"
    },
    {
      "line": 95,
      "value": "profile-glow"
    },
    {
      "line": 96,
      "value": "relative px-6 pb-6 pt-8"
    },
    {
      "line": 97,
      "value": "flex flex-col items-center gap-4 text-center sm:flex-row sm:text-left"
    },
    {
      "line": 98,
      "value": "profile-ring"
    },
    {
      "line": 100,
      "value": ""
    },
    {
      "line": 100,
      "value": "h-24 w-24 rounded-full object-cover"
    },
    {
      "line": 102,
      "value": "h-24 w-24 rounded-full bg-secondary"
    },
    {
      "line": 105,
      "value": "min-w-0 flex-1"
    },
    {
      "line": 106,
      "value": "label-eyebrow"
    },
    {
      "line": 107,
      "value": "theme-display truncate text-3xl font-bold"
    },
    {
      "line": 107,
      "value": "…"
    },
    {
      "line": 108,
      "value": "text-sm paper-muted"
    },
    {
      "line": 108,
      "value": ""
    },
    {
      "line": 110,
      "value": "paper-orange inline-flex items-center gap-1 rounded-full px-3 py-1 text-xs font-bold"
    },
    {
      "line": 111,
      "value": "h-3 w-3"
    },
    {
      "line": 111,
      "value": "test.omg"
    },
    {
      "line": 111,
      "value": "Owner/Developer"
    },
    {
      "line": 111,
      "value": "Member"
    },
    {
      "line": 115,
      "value": "mt-6 grid gap-3 sm:grid-cols-3"
    },
    {
      "line": 116,
      "value": "paper p-4 shadow-none"
    },
    {
      "line": 117,
      "value": "text-[11px] font-bold uppercase tracking-widest paper-muted"
    },
    {
      "line": 118,
      "value": "mt-2 flex items-center justify-between gap-2"
    },
    {
      "line": 119,
      "value": "truncate font-bold"
    },
    {
      "line": 119,
      "value": "—"
    },
    {
      "line": 123,
      "value": "paper p-4 shadow-none"
    },
    {
      "line": 124,
      "value": "text-[11px] font-bold uppercase tracking-widest paper-muted"
    },
    {
      "line": 125,
      "value": "mt-2 font-bold"
    },
    {
      "line": 126,
      "value": "numeric"
    },
    {
      "line": 126,
      "value": "long"
    },
    {
      "line": 126,
      "value": "numeric"
    },
    {
      "line": 126,
      "value": "—"
    },
    {
      "line": 129,
      "value": "paper p-4 shadow-none"
    },
    {
      "line": 130,
      "value": "text-[11px] font-bold uppercase tracking-widest paper-muted"
    },
    {
      "line": 131,
      "value": "mt-2 font-bold"
    },
    {
      "line": 135,
      "value": "mt-8 mb-3 flex items-center gap-2 font-bold"
    },
    {
      "line": 136,
      "value": "h-4 w-4 text-primary"
    },
    {
      "line": 138,
      "value": "space-y-3"
    },
    {
      "line": 139,
      "value": "text-sm paper-muted"
    },
    {
      "line": 141,
      "value": "paper p-4 shadow-none"
    },
    {
      "line": 142,
      "value": "flex items-center justify-between gap-2"
    },
    {
      "line": 143,
      "value": "flex items-center gap-2 text-sm font-bold paper-muted"
    },
    {
      "line": 144,
      "value": "h-4 w-4"
    },
    {
      "line": 146,
      "value": "flex items-center gap-2"
    },
    {
      "line": 147,
      "value": "paper-btn paper-mint px-3 py-0.5 text-xs font-bold shadow-none"
    },
    {
      "line": 149,
      "value": "button"
    },
    {
      "line": 150,
      "value": "Delete key"
    },
    {
      "line": 155,
      "value": "paper-btn p-1.5"
    },
    {
      "line": 157,
      "value": "h-4 w-4"
    },
    {
      "line": 161,
      "value": "paper-soft mt-3 flex items-center justify-between gap-2 px-4 py-3"
    },
    {
      "line": 162,
      "value": "font-mono text-sm"
    },
    {
      "line": 165,
      "value": "mt-3 flex gap-2"
    },
    {
      "line": 167,
      "value": ""
    },
    {
      "line": 169,
      "value": "https://discord.com/api/webhooks/…"
    },
    {
      "line": 170,
      "value": "paper-input w-full min-w-0 px-3 py-2 text-sm outline-none"
    },
    {
      "line": 173,
      "value": "button"
    },
    {
      "line": 174,
      "value": ""
    },
    {
      "line": 177,
      "value": ""
    },
    {
      "line": 178,
      "value": ""
    },
    {
      "line": 181,
      "value": "paper-btn paper-orange flex shrink-0 items-center gap-1 px-4 text-sm font-bold disabled:opacity-50"
    },
    {
      "line": 183,
      "value": "h-4 w-4"
    },
    {
      "line": 190,
      "value": "paper flex flex-wrap gap-2 p-4 shadow-none"
    },
    {
      "line": 191,
      "value": "Key name"
    },
    {
      "line": 191,
      "value": "paper-input w-32 px-3 py-2 text-sm outline-none"
    },
    {
      "line": 192,
      "value": "Discord webhook"
    },
    {
      "line": 192,
      "value": "paper-input min-w-0 flex-1 px-3 py-2 text-sm outline-none"
    },
    {
      "line": 194,
      "value": "button"
    },
    {
      "line": 199,
      "value": ""
    },
    {
      "line": 200,
      "value": ""
    },
    {
      "line": 204,
      "value": "paper-btn paper-orange px-4 text-sm font-bold disabled:opacity-50"
    },
    {
      "line": 210,
      "value": "text-sm text-destructive"
    },
    {
      "line": 211,
      "value": "button"
    },
    {
      "line": 211,
      "value": "paper-btn flex w-full items-center justify-center gap-2 py-2.5 text-sm font-bold"
    },
    {
      "line": 212,
      "value": "h-4 w-4"
    },
    {
      "line": 214,
      "value": "https://discord.gg/bxjXucMVqB"
    },
    {
      "line": 214,
      "value": "_blank"
    },
    {
      "line": 214,
      "value": "noopener noreferrer"
    },
    {
      "line": 214,
      "value": "paper-btn paper-yellow flex w-full items-center justify-center gap-2 py-2.5 text-sm font-bold"
    },
    {
      "line": 217,
      "value": "button"
    },
    {
      "line": 217,
      "value": "paper-btn paper-pink flex w-full items-center justify-center gap-2 py-2.5 text-sm font-bold"
    },
    {
      "line": 218,
      "value": "h-4 w-4"
    },
    {
      "line": 224,
      "value": "paper p-6"
    },
    {
      "line": 225,
      "value": "flex items-center justify-between"
    },
    {
      "line": 226,
      "value": "flex items-center gap-3 text-lg font-bold"
    },
    {
      "line": 227,
      "value": "paper-btn paper-yellow p-1.5 shadow-none"
    },
    {
      "line": 227,
      "value": "h-4 w-4"
    },
    {
      "line": 229,
      "value": "flex items-center gap-1 text-xs paper-muted"
    },
    {
      "line": 229,
      "value": "h-3 w-3"
    },
    {
      "line": 231,
      "value": "mt-2 text-sm paper-muted"
    },
    {
      "line": 232,
      "value": "mt-4 grid grid-cols-2 gap-3 sm:grid-cols-4"
    },
    {
      "line": 236,
      "value": "button"
    },
    {
      "line": 241,
      "value": "paper-orange"
    },
    {
      "line": 241,
      "value": ""
    },
    {
      "line": 243,
      "value": "mb-2 flex gap-1"
    },
    {
      "line": 245,
      "value": "h-5 w-5 rounded-full border border-border"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 32,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 33,
      "name": "aria-label",
      "value": "\"Copy\""
    },
    {
      "line": 39,
      "name": "className",
      "value": "\"paper-btn shrink-0 p-1.5\""
    },
    {
      "line": 41,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 41,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 91,
      "name": "className",
      "value": "\"relative min-h-screen\""
    },
    {
      "line": 93,
      "name": "className",
      "value": "\"relative z-10 mx-auto max-w-3xl space-y-6 px-4 pb-20 pt-24\""
    },
    {
      "line": 94,
      "name": "className",
      "value": "\"paper relative overflow-hidden\""
    },
    {
      "line": 95,
      "name": "className",
      "value": "\"profile-glow\""
    },
    {
      "line": 95,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 96,
      "name": "className",
      "value": "\"relative px-6 pb-6 pt-8\""
    },
    {
      "line": 97,
      "name": "className",
      "value": "\"flex flex-col items-center gap-4 text-center sm:flex-row sm:text-left\""
    },
    {
      "line": 98,
      "name": "className",
      "value": "\"profile-ring\""
    },
    {
      "line": 100,
      "name": "src",
      "value": "{user.avatarUrl}"
    },
    {
      "line": 100,
      "name": "alt",
      "value": "\"\""
    },
    {
      "line": 100,
      "name": "className",
      "value": "\"h-24 w-24 rounded-full object-cover\""
    },
    {
      "line": 102,
      "name": "className",
      "value": "\"h-24 w-24 rounded-full bg-secondary\""
    },
    {
      "line": 105,
      "name": "className",
      "value": "\"min-w-0 flex-1\""
    },
    {
      "line": 106,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 107,
      "name": "className",
      "value": "\"theme-display truncate text-3xl font-bold\""
    },
    {
      "line": 108,
      "name": "className",
      "value": "\"text-sm paper-muted\""
    },
    {
      "line": 110,
      "name": "className",
      "value": "\"paper-orange inline-flex items-center gap-1 rounded-full px-3 py-1 text-xs font-bold\""
    },
    {
      "line": 111,
      "name": "className",
      "value": "\"h-3 w-3\""
    },
    {
      "line": 115,
      "name": "className",
      "value": "\"mt-6 grid gap-3 sm:grid-cols-3\""
    },
    {
      "line": 116,
      "name": "className",
      "value": "\"paper p-4 shadow-none\""
    },
    {
      "line": 117,
      "name": "className",
      "value": "\"text-[11px] font-bold uppercase tracking-widest paper-muted\""
    },
    {
      "line": 118,
      "name": "className",
      "value": "\"mt-2 flex items-center justify-between gap-2\""
    },
    {
      "line": 119,
      "name": "className",
      "value": "\"truncate font-bold\""
    },
    {
      "line": 120,
      "name": "text",
      "value": "{user.id}"
    },
    {
      "line": 123,
      "name": "className",
      "value": "\"paper p-4 shadow-none\""
    },
    {
      "line": 124,
      "name": "className",
      "value": "\"text-[11px] font-bold uppercase tracking-widest paper-muted\""
    },
    {
      "line": 125,
      "name": "className",
      "value": "\"mt-2 font-bold\""
    },
    {
      "line": 129,
      "name": "className",
      "value": "\"paper p-4 shadow-none\""
    },
    {
      "line": 130,
      "name": "className",
      "value": "\"text-[11px] font-bold uppercase tracking-widest paper-muted\""
    },
    {
      "line": 131,
      "name": "className",
      "value": "\"mt-2 font-bold\""
    },
    {
      "line": 135,
      "name": "className",
      "value": "\"mt-8 mb-3 flex items-center gap-2 font-bold\""
    },
    {
      "line": 136,
      "name": "className",
      "value": "\"h-4 w-4 text-primary\""
    },
    {
      "line": 138,
      "name": "className",
      "value": "\"space-y-3\""
    },
    {
      "line": 139,
      "name": "className",
      "value": "\"text-sm paper-muted\""
    },
    {
      "line": 141,
      "name": "key",
      "value": "{k.code}"
    },
    {
      "line": 141,
      "name": "className",
      "value": "\"paper p-4 shadow-none\""
    },
    {
      "line": 142,
      "name": "className",
      "value": "\"flex items-center justify-between gap-2\""
    },
    {
      "line": 143,
      "name": "className",
      "value": "\"flex items-center gap-2 text-sm font-bold paper-muted\""
    },
    {
      "line": 144,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 146,
      "name": "className",
      "value": "\"flex items-center gap-2\""
    },
    {
      "line": 147,
      "name": "className",
      "value": "\"paper-btn paper-mint px-3 py-0.5 text-xs font-bold shadow-none\""
    },
    {
      "line": 149,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 150,
      "name": "aria-label",
      "value": "\"Delete key\""
    },
    {
      "line": 155,
      "name": "className",
      "value": "\"paper-btn p-1.5\""
    },
    {
      "line": 157,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 161,
      "name": "className",
      "value": "\"paper-soft mt-3 flex items-center justify-between gap-2 px-4 py-3\""
    },
    {
      "line": 162,
      "name": "className",
      "value": "\"font-mono text-sm\""
    },
    {
      "line": 163,
      "name": "text",
      "value": "{k.code}"
    },
    {
      "line": 165,
      "name": "className",
      "value": "\"mt-3 flex gap-2\""
    },
    {
      "line": 167,
      "name": "value",
      "value": "{drafts[k.code] ?? \"\"}"
    },
    {
      "line": 169,
      "name": "placeholder",
      "value": "{k.webhook || \"https://discord.com/api/webhooks/…\"}"
    },
    {
      "line": 170,
      "name": "className",
      "value": "\"paper-input w-full min-w-0 px-3 py-2 text-sm outline-none\""
    },
    {
      "line": 173,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 174,
      "name": "disabled",
      "value": "{busy || !(drafts[k.code] ?? \"\").trim()}"
    },
    {
      "line": 181,
      "name": "className",
      "value": "\"paper-btn paper-orange flex shrink-0 items-center gap-1 px-4 text-sm font-bold disabled:opacity-50\""
    },
    {
      "line": 183,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 190,
      "name": "className",
      "value": "\"paper flex flex-wrap gap-2 p-4 shadow-none\""
    },
    {
      "line": 191,
      "name": "value",
      "value": "{newLabel}"
    },
    {
      "line": 191,
      "name": "placeholder",
      "value": "\"Key name\""
    },
    {
      "line": 191,
      "name": "className",
      "value": "\"paper-input w-32 px-3 py-2 text-sm outline-none\""
    },
    {
      "line": 192,
      "name": "value",
      "value": "{newHook}"
    },
    {
      "line": 192,
      "name": "placeholder",
      "value": "\"Discord webhook\""
    },
    {
      "line": 192,
      "name": "className",
      "value": "\"paper-input min-w-0 flex-1 px-3 py-2 text-sm outline-none\""
    },
    {
      "line": 194,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 195,
      "name": "disabled",
      "value": "{busy || !newHook.trim()}"
    },
    {
      "line": 204,
      "name": "className",
      "value": "\"paper-btn paper-orange px-4 text-sm font-bold disabled:opacity-50\""
    },
    {
      "line": 210,
      "name": "className",
      "value": "\"text-sm text-destructive\""
    },
    {
      "line": 211,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 211,
      "name": "className",
      "value": "\"paper-btn flex w-full items-center justify-center gap-2 py-2.5 text-sm font-bold\""
    },
    {
      "line": 212,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 214,
      "name": "href",
      "value": "\"https://discord.gg/bxjXucMVqB\""
    },
    {
      "line": 214,
      "name": "target",
      "value": "\"_blank\""
    },
    {
      "line": 214,
      "name": "rel",
      "value": "\"noopener noreferrer\""
    },
    {
      "line": 214,
      "name": "className",
      "value": "\"paper-btn paper-yellow flex w-full items-center justify-center gap-2 py-2.5 text-sm font-bold\""
    },
    {
      "line": 217,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 217,
      "name": "className",
      "value": "\"paper-btn paper-pink flex w-full items-center justify-center gap-2 py-2.5 text-sm font-bold\""
    },
    {
      "line": 218,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 224,
      "name": "className",
      "value": "\"paper p-6\""
    },
    {
      "line": 225,
      "name": "className",
      "value": "\"flex items-center justify-between\""
    },
    {
      "line": 226,
      "name": "className",
      "value": "\"flex items-center gap-3 text-lg font-bold\""
    },
    {
      "line": 227,
      "name": "className",
      "value": "\"paper-btn paper-yellow p-1.5 shadow-none\""
    },
    {
      "line": 227,
      "name": "className",
      "value": "\"h-4 w-4\""
    },
    {
      "line": 229,
      "name": "className",
      "value": "\"flex items-center gap-1 text-xs paper-muted\""
    },
    {
      "line": 229,
      "name": "className",
      "value": "\"h-3 w-3\""
    },
    {
      "line": 231,
      "name": "className",
      "value": "\"mt-2 text-sm paper-muted\""
    },
    {
      "line": 232,
      "name": "className",
      "value": "\"mt-4 grid grid-cols-2 gap-3 sm:grid-cols-4\""
    },
    {
      "line": 235,
      "name": "key",
      "value": "{t.id}"
    },
    {
      "line": 236,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 241,
      "name": "className",
      "value": "{`paper-btn p-3 text-left text-sm font-bold ${theme === t.id ? \"paper-orange\" : \"\"}`}"
    },
    {
      "line": 243,
      "name": "className",
      "value": "\"mb-2 flex gap-1\""
    },
    {
      "line": 245,
      "name": "key",
      "value": "{c}"
    },
    {
      "line": 245,
      "name": "className",
      "value": "\"h-5 w-5 rounded-full border border-border\""
    },
    {
      "line": 245,
      "name": "style",
      "value": "{{ background: c }}"
    }
  ],
  "events": [
    {
      "line": 34,
      "name": "onClick",
      "value": "{() => {\n        void navigator.clipboard.writeText(text);\n        setOk(true);\n        setTimeout(() => setOk(false), 1200);\n      }}"
    },
    {
      "line": 151,
      "name": "onClick",
      "value": "{() => {\n                          if (confirm(`Delete ${k.label}? Scripts using it will stop sending.`))\n                            void run(() => remove({ data: { auth: ownerAuth(), code: k.code } }));\n                        }}"
    },
    {
      "line": 168,
      "name": "onChange",
      "value": "{(e) => setDrafts({ ...drafts, [k.code]: e.target.value.slice(0, 300) })}"
    },
    {
      "line": 175,
      "name": "onClick",
      "value": "{() =>\n                        run(async () => {\n                          await update({ data: { auth: ownerAuth(), code: k.code, webhook: (drafts[k.code] ?? \"\").trim() } });\n                          setDrafts({ ...drafts, [k.code]: \"\" });\n                        })\n                      }"
    },
    {
      "line": 191,
      "name": "onChange",
      "value": "{(e) => setNewLabel(e.target.value.slice(0, 30))}"
    },
    {
      "line": 192,
      "name": "onChange",
      "value": "{(e) => setNewHook(e.target.value.slice(0, 300))}"
    },
    {
      "line": 196,
      "name": "onClick",
      "value": "{() =>\n                      run(async () => {\n                        await create({ data: { auth: ownerAuth(), webhook: newHook.trim(), label: newLabel.trim() || `Secret Key ${keys.length + 1}` } });\n                        setNewHook(\"\");\n                        setNewLabel(\"\");\n                        setAdding(false);\n                      })\n                    }"
    },
    {
      "line": 211,
      "name": "onClick",
      "value": "{() => setAdding(!adding)}"
    },
    {
      "line": 217,
      "name": "onClick",
      "value": "{signOutDiscord}"
    },
    {
      "line": 237,
      "name": "onClick",
      "value": "{() => {\n                  setTheme(t.id);\n                  applyTheme(t.id);\n                }}"
    }
  ]
}
```

### src/routes/ps.tsx

Imports: @tanstack/react-router ({ createFileRoute }); @/components/TargetPicker ({ TargetPicker }); @/components/CosmeticIcon ({ CosmeticIcon }); @/lib/brainrotIcons ({ BRAINROT_ICONS }); react ({ useCallback, useEffect, useRef, useState }); @tanstack/react-start ({ useServerFn }); @/lib/brainrots ({ BRAINROTS, BRAINROT_GEN, VISUALS, type Visual }); @/components/BrainrotIcon ({ BrainrotIcon }); @/components/FxButton ({ FxButton }); @/components/SwapCtl ({ SwapCtl }); @/lib/luaObf ({ weakObfuscate, obfuscateWebhookLua }); @/components/StarField ({ StarField }); @/components/AuroraBackdrop ({ AuroraBackdrop }); @/lib/scriptTemplatePS ({ SCRIPT_TEMPLATE_PS }); @/lib/pastefy.functions ({ uploadPastefyFn }).

Exports: Route (line 17).

Declared functions:
- Line 33: usePersistedState(key: string, initial: T) → [T, (v: T | ((p: T) => T)) => void]
- Line 54: PSLogger() → inferred
- Line 85: toggleItem(name: string) → inferred
- Line 88: selectByThreshold(min: number) → inferred
- Line 93: selectAll() → inferred
- Line 97: addCustomBrainrot() → inferred
- Line 105: clearSelected() → inferred
- Line 119: luaMapLines(items: string[]) → string
- Line 125: generate() → inferred
- Line 188: copyOutput() → inferred
- Line 399: ToggleRow({ label, desc, checked, onChange }: { label: string; desc: string; checked: boolean; onChange: (v: boolean) => void }) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 206,
      "text": "✦"
    },
    {
      "line": 207,
      "text": "PS Logger"
    },
    {
      "line": 208,
      "text": "private server scanner"
    },
    {
      "line": 213,
      "text": "Discord Webhook"
    },
    {
      "line": 226,
      "text": "Target Brainrots"
    },
    {
      "line": 237,
      "text": "Open ›"
    },
    {
      "line": 259,
      "text": "Add"
    },
    {
      "line": 265,
      "text": "of"
    },
    {
      "line": 265,
      "text": "selected"
    },
    {
      "line": 266,
      "text": "·"
    },
    {
      "line": 272,
      "text": "Visual"
    },
    {
      "line": 333,
      "text": "Post-Process"
    },
    {
      "line": 377,
      "text": "Output"
    },
    {
      "line": 392,
      "text": "PS Logger · K2 LOGGER"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "@/components/TargetPicker"
    },
    {
      "line": 3,
      "value": "@/components/CosmeticIcon"
    },
    {
      "line": 4,
      "value": "@/lib/brainrotIcons"
    },
    {
      "line": 5,
      "value": "react"
    },
    {
      "line": 6,
      "value": "@tanstack/react-start"
    },
    {
      "line": 7,
      "value": "@/lib/brainrots"
    },
    {
      "line": 8,
      "value": "@/components/BrainrotIcon"
    },
    {
      "line": 9,
      "value": "@/components/FxButton"
    },
    {
      "line": 10,
      "value": "@/components/SwapCtl"
    },
    {
      "line": 11,
      "value": "@/lib/luaObf"
    },
    {
      "line": 12,
      "value": "@/components/StarField"
    },
    {
      "line": 13,
      "value": "@/components/AuroraBackdrop"
    },
    {
      "line": 14,
      "value": "@/lib/scriptTemplatePS"
    },
    {
      "line": 15,
      "value": "@/lib/pastefy.functions"
    },
    {
      "line": 17,
      "value": "/ps"
    },
    {
      "line": 21,
      "value": "PS Logger — K2 LOGGER"
    },
    {
      "line": 22,
      "value": "description"
    },
    {
      "line": 22,
      "value": "PS Logger — private server link scanner script generator."
    },
    {
      "line": 23,
      "value": "og:title"
    },
    {
      "line": 23,
      "value": "PS Logger — K2 LOGGER"
    },
    {
      "line": 24,
      "value": "og:description"
    },
    {
      "line": 24,
      "value": "PS Logger — private server link scanner script generator."
    },
    {
      "line": 25,
      "value": "og:type"
    },
    {
      "line": 25,
      "value": "website"
    },
    {
      "line": 26,
      "value": "twitter:card"
    },
    {
      "line": 26,
      "value": "summary"
    },
    {
      "line": 31,
      "value": "tradescam.ps.v1."
    },
    {
      "line": 55,
      "value": "webhook"
    },
    {
      "line": 55,
      "value": ""
    },
    {
      "line": 56,
      "value": "selected"
    },
    {
      "line": 57,
      "value": ""
    },
    {
      "line": 58,
      "value": ""
    },
    {
      "line": 59,
      "value": ""
    },
    {
      "line": 63,
      "value": "visual"
    },
    {
      "line": 63,
      "value": "Custom"
    },
    {
      "line": 64,
      "value": "freeze"
    },
    {
      "line": 64,
      "value": "scripthub"
    },
    {
      "line": 64,
      "value": "freezeMode"
    },
    {
      "line": 64,
      "value": "freeze"
    },
    {
      "line": 65,
      "value": "duels"
    },
    {
      "line": 65,
      "value": "sniper"
    },
    {
      "line": 65,
      "value": "duelsMode"
    },
    {
      "line": 65,
      "value": "duels"
    },
    {
      "line": 66,
      "value": "customLoadstring"
    },
    {
      "line": 66,
      "value": ""
    },
    {
      "line": 67,
      "value": "allInOne"
    },
    {
      "line": 69,
      "value": "obfuscateAll"
    },
    {
      "line": 70,
      "value": "both"
    },
    {
      "line": 70,
      "value": "webhook"
    },
    {
      "line": 70,
      "value": "obfMode"
    },
    {
      "line": 70,
      "value": "both"
    },
    {
      "line": 71,
      "value": "autoPastefy"
    },
    {
      "line": 73,
      "value": ""
    },
    {
      "line": 75,
      "value": ""
    },
    {
      "line": 82,
      "value": ""
    },
    {
      "line": 101,
      "value": ""
    },
    {
      "line": 103,
      "value": ""
    },
    {
      "line": 121,
      "value": "\\\""
    },
    {
      "line": 121,
      "value": ""
    },
    {
      "line": 121,
      "value": ","
    },
    {
      "line": 122,
      "value": "\n"
    },
    {
      "line": 127,
      "value": "Assembling script…"
    },
    {
      "line": 128,
      "value": ""
    },
    {
      "line": 131,
      "value": "webhook here"
    },
    {
      "line": 132,
      "value": "Headless Horseman"
    },
    {
      "line": 134,
      "value": "scripthub"
    },
    {
      "line": 137,
      "value": "sniper"
    },
    {
      "line": 141,
      "value": "Freeze Trade"
    },
    {
      "line": 142,
      "value": "Dupe"
    },
    {
      "line": 143,
      "value": "Duels"
    },
    {
      "line": 144,
      "value": "Custom"
    },
    {
      "line": 151,
      "value": "\\\\"
    },
    {
      "line": 151,
      "value": "\\\""
    },
    {
      "line": 153,
      "value": "local WEBHOOK_URL"
    },
    {
      "line": 160,
      "value": ""
    },
    {
      "line": 162,
      "value": "both"
    },
    {
      "line": 163,
      "value": "Encoding script…"
    },
    {
      "line": 166,
      "value": "Script encoded ✓"
    },
    {
      "line": 168,
      "value": "Webhook encoded ✓"
    },
    {
      "line": 172,
      "value": " · Uploading…"
    },
    {
      "line": 172,
      "value": "Uploading to Pastefy…"
    },
    {
      "line": 174,
      "value": "ps-logger"
    },
    {
      "line": 178,
      "value": "Pastefy failed"
    },
    {
      "line": 185,
      "value": "Pastefy"
    },
    {
      "line": 185,
      "value": "Script ready ✓"
    },
    {
      "line": 200,
      "value": "relative min-h-screen"
    },
    {
      "line": 204,
      "value": "logger-shell relative z-10 mx-auto max-w-3xl px-4 pb-10 pt-24 md:pb-14"
    },
    {
      "line": 205,
      "value": "site-header mb-8 text-center"
    },
    {
      "line": 206,
      "value": "header-sigil"
    },
    {
      "line": 207,
      "value": "title-min text-4xl font-black md:text-5xl"
    },
    {
      "line": 208,
      "value": "mt-2 text-[11px] uppercase tracking-[0.35em] text-muted-foreground"
    },
    {
      "line": 211,
      "value": "min-panel logger-panel p-6 md:p-8 space-y-7"
    },
    {
      "line": 213,
      "value": "label-eyebrow mb-2 block"
    },
    {
      "line": 215,
      "value": "url"
    },
    {
      "line": 218,
      "value": "https://discord.com/api/webhooks/..."
    },
    {
      "line": 219,
      "value": "min-input glow-field w-full rounded-xl px-4 py-3 text-sm"
    },
    {
      "line": 221,
      "value": "off"
    },
    {
      "line": 226,
      "value": "label-eyebrow mb-2 block"
    },
    {
      "line": 228,
      "value": "button"
    },
    {
      "line": 228,
      "value": "picker-open-btn"
    },
    {
      "line": 229,
      "value": "flex items-center gap-2 min-w-0"
    },
    {
      "line": 230,
      "value": "flex -space-x-2"
    },
    {
      "line": 233,
      "value": "truncate text-sm font-semibold text-foreground"
    },
    {
      "line": 234,
      "value": "Select Brainrots"
    },
    {
      "line": 237,
      "value": "text-xs text-primary font-semibold"
    },
    {
      "line": 242,
      "value": "Select Brainrots"
    },
    {
      "line": 250,
      "value": "mt-3 flex gap-2"
    },
    {
      "line": 252,
      "value": "text"
    },
    {
      "line": 255,
      "value": "Enter"
    },
    {
      "line": 256,
      "value": "Add custom brainrot name"
    },
    {
      "line": 257,
      "value": "min-input glow-field flex-1 rounded-xl px-3 py-2 text-sm"
    },
    {
      "line": 259,
      "value": "chip-btn glow-field"
    },
    {
      "line": 262,
      "value": "added-toast mt-3 text-[11px]"
    },
    {
      "line": 264,
      "value": "mt-2 text-[11px] text-muted-foreground"
    },
    {
      "line": 265,
      "value": "font-bold text-foreground"
    },
    {
      "line": 266,
      "value": "ml-2 text-primary font-semibold"
    },
    {
      "line": 271,
      "value": "mb-2 flex flex-wrap items-center justify-between gap-2"
    },
    {
      "line": 272,
      "value": "label-eyebrow"
    },
    {
      "line": 273,
      "value": "flex flex-wrap items-center gap-2"
    },
    {
      "line": 275,
      "value": "scripthub"
    },
    {
      "line": 276,
      "value": "freeze"
    },
    {
      "line": 276,
      "value": "scripthub"
    },
    {
      "line": 276,
      "value": "freeze"
    },
    {
      "line": 277,
      "value": "scripthub"
    },
    {
      "line": 277,
      "value": "Script Hub"
    },
    {
      "line": 277,
      "value": "Freeze Trade"
    },
    {
      "line": 278,
      "value": "Swap Freeze Trade / Script Hub"
    },
    {
      "line": 281,
      "value": "sniper"
    },
    {
      "line": 282,
      "value": "duels"
    },
    {
      "line": 282,
      "value": "sniper"
    },
    {
      "line": 282,
      "value": "duels"
    },
    {
      "line": 283,
      "value": "sniper"
    },
    {
      "line": 283,
      "value": "Code Sniper"
    },
    {
      "line": 283,
      "value": "Duels"
    },
    {
      "line": 284,
      "value": "Swap Duels / Code Sniper"
    },
    {
      "line": 288,
      "value": "seg2"
    },
    {
      "line": 290,
      "value": "seg2-thumb"
    },
    {
      "line": 296,
      "value": "button"
    },
    {
      "line": 297,
      "value": "seg2-opt"
    },
    {
      "line": 301,
      "value": "Freeze Trade"
    },
    {
      "line": 302,
      "value": "scripthub"
    },
    {
      "line": 302,
      "value": "Script Hub"
    },
    {
      "line": 302,
      "value": "Freeze Trade"
    },
    {
      "line": 303,
      "value": "Duels"
    },
    {
      "line": 304,
      "value": "sniper"
    },
    {
      "line": 304,
      "value": "Code Sniper"
    },
    {
      "line": 304,
      "value": "Duels"
    },
    {
      "line": 310,
      "value": "Custom"
    },
    {
      "line": 316,
      "value": "min-input glow-field mt-3 w-full rounded-xl px-4 py-3 text-xs font-mono"
    },
    {
      "line": 321,
      "value": "mt-3"
    },
    {
      "line": 323,
      "value": "All In One"
    },
    {
      "line": 324,
      "value": "Overrides the visual with the all-in-one script"
    },
    {
      "line": 332,
      "value": "mb-2 flex flex-wrap items-center justify-between gap-2"
    },
    {
      "line": 333,
      "value": "label-eyebrow"
    },
    {
      "line": 335,
      "value": "webhook"
    },
    {
      "line": 336,
      "value": "both"
    },
    {
      "line": 336,
      "value": "webhook"
    },
    {
      "line": 336,
      "value": "both"
    },
    {
      "line": 337,
      "value": "webhook"
    },
    {
      "line": 337,
      "value": "Webhook Only"
    },
    {
      "line": 337,
      "value": "Webhook & Script"
    },
    {
      "line": 338,
      "value": "Swap obfuscation scope"
    },
    {
      "line": 341,
      "value": "grid gap-3 sm:grid-cols-2"
    },
    {
      "line": 343,
      "value": "webhook"
    },
    {
      "line": 343,
      "value": "Obfuscate Webhook Only"
    },
    {
      "line": 343,
      "value": "Obfuscate Webhook & Script"
    },
    {
      "line": 344,
      "value": "webhook"
    },
    {
      "line": 344,
      "value": "Encodes only the webhook URL"
    },
    {
      "line": 344,
      "value": "Encodes the webhook and the whole script"
    },
    {
      "line": 349,
      "value": "Auto Upload to Pastefy"
    },
    {
      "line": 350,
      "value": "Wraps output in loadstring format"
    },
    {
      "line": 361,
      "value": "min-btn glow-field w-full rounded-xl py-3.5 text-sm mb-3"
    },
    {
      "line": 363,
      "value": "Generating…"
    },
    {
      "line": 363,
      "value": "Generate Script"
    },
    {
      "line": 367,
      "value": "mb-3 space-y-2"
    },
    {
      "line": 368,
      "value": "gen-bar"
    },
    {
      "line": 369,
      "value": "text-[10px] uppercase tracking-[0.3em] text-muted-foreground"
    },
    {
      "line": 373,
      "value": "out-in mb-3 text-xs text-primary/90 font-semibold break-all"
    },
    {
      "line": 376,
      "value": "mb-2 flex items-center justify-between"
    },
    {
      "line": 377,
      "value": "label-eyebrow"
    },
    {
      "line": 378,
      "value": "chip-btn glow-field text-[10px]"
    },
    {
      "line": 379,
      "value": "Copied"
    },
    {
      "line": 379,
      "value": "Copy"
    },
    {
      "line": 384,
      "value": "out-in"
    },
    {
      "line": 384,
      "value": ""
    },
    {
      "line": 384,
      "value": "gen-scan"
    },
    {
      "line": 384,
      "value": ""
    },
    {
      "line": 386,
      "value": "// Your generated PS Logger script will appear here."
    },
    {
      "line": 391,
      "value": "mt-10 text-center text-[10px] uppercase tracking-[0.35em] text-muted-foreground"
    },
    {
      "line": 403,
      "value": "min-input glow-field flex w-full items-center justify-between rounded-xl px-4 py-3 text-left"
    },
    {
      "line": 406,
      "value": "min-w-0"
    },
    {
      "line": 407,
      "value": "block text-sm font-semibold text-foreground"
    },
    {
      "line": 408,
      "value": "block text-[11px] text-muted-foreground"
    },
    {
      "line": 411,
      "value": "relative ml-3 inline-flex h-5 w-9 shrink-0 rounded-full border transition-all duration-300"
    },
    {
      "line": 413,
      "value": "var(--primary)"
    },
    {
      "line": 413,
      "value": "var(--secondary)"
    },
    {
      "line": 414,
      "value": "var(--primary)"
    },
    {
      "line": 414,
      "value": "var(--border)"
    },
    {
      "line": 418,
      "value": "knob absolute top-0.5 h-4 w-4 rounded-full bg-background"
    },
    {
      "line": 420,
      "value": "calc(100% - 18px)"
    },
    {
      "line": 420,
      "value": "2px"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 200,
      "name": "className",
      "value": "\"relative min-h-screen\""
    },
    {
      "line": 204,
      "name": "className",
      "value": "\"logger-shell relative z-10 mx-auto max-w-3xl px-4 pb-10 pt-24 md:pb-14\""
    },
    {
      "line": 205,
      "name": "className",
      "value": "\"site-header mb-8 text-center\""
    },
    {
      "line": 206,
      "name": "className",
      "value": "\"header-sigil\""
    },
    {
      "line": 206,
      "name": "aria-hidden",
      "value": ""
    },
    {
      "line": 207,
      "name": "className",
      "value": "\"title-min text-4xl font-black md:text-5xl\""
    },
    {
      "line": 208,
      "name": "className",
      "value": "\"mt-2 text-[11px] uppercase tracking-[0.35em] text-muted-foreground\""
    },
    {
      "line": 211,
      "name": "className",
      "value": "\"min-panel logger-panel p-6 md:p-8 space-y-7\""
    },
    {
      "line": 213,
      "name": "className",
      "value": "\"label-eyebrow mb-2 block\""
    },
    {
      "line": 215,
      "name": "type",
      "value": "\"url\""
    },
    {
      "line": 216,
      "name": "value",
      "value": "{webhook}"
    },
    {
      "line": 218,
      "name": "placeholder",
      "value": "\"https://discord.com/api/webhooks/...\""
    },
    {
      "line": 219,
      "name": "className",
      "value": "\"min-input glow-field w-full rounded-xl px-4 py-3 text-sm\""
    },
    {
      "line": 220,
      "name": "maxLength",
      "value": "{300}"
    },
    {
      "line": 221,
      "name": "autoComplete",
      "value": "\"off\""
    },
    {
      "line": 226,
      "name": "className",
      "value": "\"label-eyebrow mb-2 block\""
    },
    {
      "line": 228,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 228,
      "name": "className",
      "value": "\"picker-open-btn\""
    },
    {
      "line": 229,
      "name": "className",
      "value": "\"flex items-center gap-2 min-w-0\""
    },
    {
      "line": 230,
      "name": "className",
      "value": "\"flex -space-x-2\""
    },
    {
      "line": 231,
      "name": "key",
      "value": "{n}"
    },
    {
      "line": 231,
      "name": "url",
      "value": "{BRAINROT_ICONS[n]}"
    },
    {
      "line": 231,
      "name": "size",
      "value": "{26}"
    },
    {
      "line": 233,
      "name": "className",
      "value": "\"truncate text-sm font-semibold text-foreground\""
    },
    {
      "line": 237,
      "name": "className",
      "value": "\"text-xs text-primary font-semibold\""
    },
    {
      "line": 240,
      "name": "open",
      "value": "{pickerOpen}"
    },
    {
      "line": 242,
      "name": "title",
      "value": "\"Select Brainrots\""
    },
    {
      "line": 243,
      "name": "items",
      "value": "{BRAINROTS}"
    },
    {
      "line": 244,
      "name": "selected",
      "value": "{selected}"
    },
    {
      "line": 245,
      "name": "setSelected",
      "value": "{setSelected}"
    },
    {
      "line": 246,
      "name": "iconFor",
      "value": "{(n) => BRAINROT_ICONS[n]}"
    },
    {
      "line": 247,
      "name": "isBrainrot",
      "value": ""
    },
    {
      "line": 250,
      "name": "className",
      "value": "\"mt-3 flex gap-2\""
    },
    {
      "line": 252,
      "name": "type",
      "value": "\"text\""
    },
    {
      "line": 253,
      "name": "value",
      "value": "{customBrainrot}"
    },
    {
      "line": 256,
      "name": "placeholder",
      "value": "\"Add custom brainrot name\""
    },
    {
      "line": 257,
      "name": "className",
      "value": "\"min-input glow-field flex-1 rounded-xl px-3 py-2 text-sm\""
    },
    {
      "line": 259,
      "name": "className",
      "value": "\"chip-btn glow-field\""
    },
    {
      "line": 262,
      "name": "key",
      "value": "{addedToast}"
    },
    {
      "line": 262,
      "name": "className",
      "value": "\"added-toast mt-3 text-[11px]\""
    },
    {
      "line": 264,
      "name": "className",
      "value": "\"mt-2 text-[11px] text-muted-foreground\""
    },
    {
      "line": 265,
      "name": "className",
      "value": "\"font-bold text-foreground\""
    },
    {
      "line": 266,
      "name": "className",
      "value": "\"ml-2 text-primary font-semibold\""
    },
    {
      "line": 271,
      "name": "className",
      "value": "\"mb-2 flex flex-wrap items-center justify-between gap-2\""
    },
    {
      "line": 272,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 273,
      "name": "className",
      "value": "\"flex flex-wrap items-center gap-2\""
    },
    {
      "line": 275,
      "name": "alt",
      "value": "{freezeMode === \"scripthub\"}"
    },
    {
      "line": 277,
      "name": "label",
      "value": "{freezeMode === \"scripthub\" ? \"Script Hub\" : \"Freeze Trade\"}"
    },
    {
      "line": 278,
      "name": "title",
      "value": "\"Swap Freeze Trade / Script Hub\""
    },
    {
      "line": 281,
      "name": "alt",
      "value": "{duelsMode === \"sniper\"}"
    },
    {
      "line": 283,
      "name": "label",
      "value": "{duelsMode === \"sniper\" ? \"Code Sniper\" : \"Duels\"}"
    },
    {
      "line": 284,
      "name": "title",
      "value": "\"Swap Duels / Code Sniper\""
    },
    {
      "line": 288,
      "name": "className",
      "value": "\"seg2\""
    },
    {
      "line": 290,
      "name": "className",
      "value": "\"seg2-thumb\""
    },
    {
      "line": 291,
      "name": "style",
      "value": "{{ left: `calc(4px + ${visIndex} * ((100% - 8px) / ${VISUALS.length}))`, width: `calc((100% - 8px) / ${VISUALS.length})` }}"
    },
    {
      "line": 295,
      "name": "key",
      "value": "{v}"
    },
    {
      "line": 296,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 297,
      "name": "className",
      "value": "\"seg2-opt\""
    },
    {
      "line": 298,
      "name": "data-active",
      "value": "{visual === v}"
    },
    {
      "line": 312,
      "name": "value",
      "value": "{customLoadstring}"
    },
    {
      "line": 315,
      "name": "rows",
      "value": "{3}"
    },
    {
      "line": 316,
      "name": "className",
      "value": "\"min-input glow-field mt-3 w-full rounded-xl px-4 py-3 text-xs font-mono\""
    },
    {
      "line": 317,
      "name": "spellCheck",
      "value": "{false}"
    },
    {
      "line": 321,
      "name": "className",
      "value": "\"mt-3\""
    },
    {
      "line": 323,
      "name": "label",
      "value": "\"All In One\""
    },
    {
      "line": 324,
      "name": "desc",
      "value": "\"Overrides the visual with the all-in-one script\""
    },
    {
      "line": 325,
      "name": "checked",
      "value": "{allInOne}"
    },
    {
      "line": 332,
      "name": "className",
      "value": "\"mb-2 flex flex-wrap items-center justify-between gap-2\""
    },
    {
      "line": 333,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 335,
      "name": "alt",
      "value": "{obfMode === \"webhook\"}"
    },
    {
      "line": 337,
      "name": "label",
      "value": "{obfMode === \"webhook\" ? \"Webhook Only\" : \"Webhook & Script\"}"
    },
    {
      "line": 338,
      "name": "title",
      "value": "\"Swap obfuscation scope\""
    },
    {
      "line": 341,
      "name": "className",
      "value": "\"grid gap-3 sm:grid-cols-2\""
    },
    {
      "line": 343,
      "name": "label",
      "value": "{obfMode === \"webhook\" ? \"Obfuscate Webhook Only\" : \"Obfuscate Webhook & Script\"}"
    },
    {
      "line": 344,
      "name": "desc",
      "value": "{obfMode === \"webhook\" ? \"Encodes only the webhook URL\" : \"Encodes the webhook and the whole script\"}"
    },
    {
      "line": 345,
      "name": "checked",
      "value": "{obfuscate}"
    },
    {
      "line": 349,
      "name": "label",
      "value": "\"Auto Upload to Pastefy\""
    },
    {
      "line": 350,
      "name": "desc",
      "value": "\"Wraps output in loadstring format\""
    },
    {
      "line": 351,
      "name": "checked",
      "value": "{autoPastefy}"
    },
    {
      "line": 360,
      "name": "disabled",
      "value": "{generating}"
    },
    {
      "line": 361,
      "name": "className",
      "value": "\"min-btn glow-field w-full rounded-xl py-3.5 text-sm mb-3\""
    },
    {
      "line": 367,
      "name": "className",
      "value": "\"mb-3 space-y-2\""
    },
    {
      "line": 368,
      "name": "className",
      "value": "\"gen-bar\""
    },
    {
      "line": 369,
      "name": "className",
      "value": "\"text-[10px] uppercase tracking-[0.3em] text-muted-foreground\""
    },
    {
      "line": 373,
      "name": "className",
      "value": "\"out-in mb-3 text-xs text-primary/90 font-semibold break-all\""
    },
    {
      "line": 376,
      "name": "className",
      "value": "\"mb-2 flex items-center justify-between\""
    },
    {
      "line": 377,
      "name": "className",
      "value": "\"label-eyebrow\""
    },
    {
      "line": 378,
      "name": "disabled",
      "value": "{!output}"
    },
    {
      "line": 378,
      "name": "className",
      "value": "\"chip-btn glow-field text-[10px]\""
    },
    {
      "line": 383,
      "name": "key",
      "value": "{output.slice(0, 40)}"
    },
    {
      "line": 384,
      "name": "className",
      "value": "{`${output ? \"out-in\" : \"\"} ${generating ? \"gen-scan\" : \"\"} max-h-96 overflow-auto rounded-xl border border-border bg-popover/70 p-4 text-xs leading-relaxed text-foreground/90`}"
    },
    {
      "line": 391,
      "name": "className",
      "value": "\"mt-10 text-center text-[10px] uppercase tracking-[0.35em] text-muted-foreground\""
    },
    {
      "line": 403,
      "name": "className",
      "value": "\"min-input glow-field flex w-full items-center justify-between rounded-xl px-4 py-3 text-left\""
    },
    {
      "line": 404,
      "name": "data-active",
      "value": "{checked}"
    },
    {
      "line": 406,
      "name": "className",
      "value": "\"min-w-0\""
    },
    {
      "line": 407,
      "name": "className",
      "value": "\"block text-sm font-semibold text-foreground\""
    },
    {
      "line": 408,
      "name": "className",
      "value": "\"block text-[11px] text-muted-foreground\""
    },
    {
      "line": 411,
      "name": "className",
      "value": "\"relative ml-3 inline-flex h-5 w-9 shrink-0 rounded-full border transition-all duration-300\""
    },
    {
      "line": 412,
      "name": "style",
      "value": "{{\n          background: checked ? \"var(--primary)\" : \"var(--secondary)\",\n          borderColor: checked ? \"var(--primary)\" : \"var(--border)\",\n        }}"
    },
    {
      "line": 418,
      "name": "className",
      "value": "\"knob absolute top-0.5 h-4 w-4 rounded-full bg-background\""
    },
    {
      "line": 419,
      "name": "data-on",
      "value": "{checked}"
    },
    {
      "line": 420,
      "name": "style",
      "value": "{{ left: checked ? \"calc(100% - 18px)\" : \"2px\" }}"
    }
  ],
  "events": [
    {
      "line": 217,
      "name": "onChange",
      "value": "{(e) => setWebhook(e.target.value.slice(0, 300))}"
    },
    {
      "line": 228,
      "name": "onClick",
      "value": "{() => setPickerOpen(true)}"
    },
    {
      "line": 241,
      "name": "onClose",
      "value": "{() => setPickerOpen(false)}"
    },
    {
      "line": 254,
      "name": "onChange",
      "value": "{(e) => setCustomBrainrot(e.target.value.slice(0, 60))}"
    },
    {
      "line": 255,
      "name": "onKeyDown",
      "value": "{(e) => { if (e.key === \"Enter\") { e.preventDefault(); addCustomBrainrot(); } }}"
    },
    {
      "line": 259,
      "name": "onClick",
      "value": "{addCustomBrainrot}"
    },
    {
      "line": 276,
      "name": "onToggle",
      "value": "{() => setFreezeMode((m) => (m === \"freeze\" ? \"scripthub\" : \"freeze\"))}"
    },
    {
      "line": 282,
      "name": "onToggle",
      "value": "{() => setDuelsMode((m) => (m === \"duels\" ? \"sniper\" : \"duels\"))}"
    },
    {
      "line": 299,
      "name": "onClick",
      "value": "{() => setVisual(v)}"
    },
    {
      "line": 313,
      "name": "onChange",
      "value": "{(e) => setCustomLoadstring(e.target.value.slice(0, 500))}"
    },
    {
      "line": 326,
      "name": "onChange",
      "value": "{setAllInOne}"
    },
    {
      "line": 336,
      "name": "onToggle",
      "value": "{() => setObfMode((m) => (m === \"both\" ? \"webhook\" : \"both\"))}"
    },
    {
      "line": 346,
      "name": "onChange",
      "value": "{setObfuscate}"
    },
    {
      "line": 352,
      "name": "onChange",
      "value": "{setAutoPastefy}"
    },
    {
      "line": 359,
      "name": "onClick",
      "value": "{() => { if (!generating) void generate(); }}"
    },
    {
      "line": 378,
      "name": "onClick",
      "value": "{copyOutput}"
    },
    {
      "line": 402,
      "name": "onClick",
      "value": "{() => onChange(!checked)}"
    }
  ]
}
```

### src/routes/scripts.tsx

Imports: @tanstack/react-router ({ createFileRoute }); @tanstack/react-start ({ useServerFn }); react ({ useCallback, useEffect, useState }); @/components/AuroraBackdrop ({ AuroraBackdrop }); @/lib/ownerAuth ({ ownerAuth }); @/lib/scripts.functions ({ deleteScript, listScripts, updateScript }).

Exports: Route (line 9).

Declared functions:
- Line 33: ScriptsPage() → inferred
- Line 61: run(fn: () => Promise<unknown>, ok: string) → inferred

Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [
    {
      "line": 87,
      "text": "Scripts"
    },
    {
      "line": 89,
      "text": "Scripts you upload with GitHub Gist or Pastefy save here. Edits update the same link."
    },
    {
      "line": 110,
      "text": "Loading…"
    },
    {
      "line": 113,
      "text": "No scripts yet. Generate one with GitHub Gist or Pastefy selected."
    },
    {
      "line": 127,
      "text": "Updated"
    },
    {
      "line": 132,
      "text": "Copy raw"
    },
    {
      "line": 139,
      "text": "Copy loadstring"
    },
    {
      "line": 142,
      "text": "View ↗"
    },
    {
      "line": 165,
      "text": "Delete"
    }
  ],
  "string_literals": [
    {
      "line": 1,
      "value": "@tanstack/react-router"
    },
    {
      "line": 2,
      "value": "@tanstack/react-start"
    },
    {
      "line": 3,
      "value": "react"
    },
    {
      "line": 5,
      "value": "@/components/AuroraBackdrop"
    },
    {
      "line": 6,
      "value": "@/lib/ownerAuth"
    },
    {
      "line": 7,
      "value": "@/lib/scripts.functions"
    },
    {
      "line": 9,
      "value": "/scripts"
    },
    {
      "line": 12,
      "value": "Scripts — K2 LOGGER"
    },
    {
      "line": 13,
      "value": "description"
    },
    {
      "line": 13,
      "value": "Your saved GitHub Gist and Pastefy scripts. Edit them live."
    },
    {
      "line": 14,
      "value": "og:title"
    },
    {
      "line": 14,
      "value": "Scripts — K2 LOGGER"
    },
    {
      "line": 15,
      "value": "og:description"
    },
    {
      "line": 15,
      "value": "View and edit your uploaded loader scripts."
    },
    {
      "line": 16,
      "value": "og:type"
    },
    {
      "line": 16,
      "value": "website"
    },
    {
      "line": 17,
      "value": "twitter:card"
    },
    {
      "line": 17,
      "value": "summary"
    },
    {
      "line": 35,
      "value": "all"
    },
    {
      "line": 35,
      "value": "gist"
    },
    {
      "line": 35,
      "value": "pastefy"
    },
    {
      "line": 35,
      "value": "all"
    },
    {
      "line": 37,
      "value": ""
    },
    {
      "line": 38,
      "value": ""
    },
    {
      "line": 40,
      "value": ""
    },
    {
      "line": 51,
      "value": "Couldn't load"
    },
    {
      "line": 63,
      "value": ""
    },
    {
      "line": 69,
      "value": "Something went wrong"
    },
    {
      "line": 77,
      "value": "Copied"
    },
    {
      "line": 80,
      "value": "all"
    },
    {
      "line": 83,
      "value": "relative min-h-screen"
    },
    {
      "line": 86,
      "value": "relative z-10 mx-auto max-w-3xl space-y-6 px-4 pb-20 pt-24"
    },
    {
      "line": 87,
      "value": "title-min text-center text-4xl font-black"
    },
    {
      "line": 88,
      "value": "text-center text-sm text-muted-foreground"
    },
    {
      "line": 92,
      "value": "flex justify-center gap-2"
    },
    {
      "line": 93,
      "value": "all"
    },
    {
      "line": 93,
      "value": "gist"
    },
    {
      "line": 93,
      "value": "pastefy"
    },
    {
      "line": 96,
      "value": "button"
    },
    {
      "line": 99,
      "value": "border-primary bg-primary/20 text-primary"
    },
    {
      "line": 99,
      "value": "border-border text-muted-foreground"
    },
    {
      "line": 102,
      "value": "all"
    },
    {
      "line": 102,
      "value": "All"
    },
    {
      "line": 102,
      "value": "gist"
    },
    {
      "line": 102,
      "value": "GitHub Gist"
    },
    {
      "line": 102,
      "value": "Pastefy"
    },
    {
      "line": 107,
      "value": "text-center text-xs text-primary"
    },
    {
      "line": 109,
      "value": "space-y-3"
    },
    {
      "line": 110,
      "value": "text-center text-sm text-muted-foreground"
    },
    {
      "line": 112,
      "value": "rounded-3xl border border-border bg-card p-6 text-center text-sm text-muted-foreground backdrop-blur"
    },
    {
      "line": 117,
      "value": "rounded-3xl border border-border bg-card p-5 backdrop-blur"
    },
    {
      "line": 118,
      "value": "flex flex-wrap items-center justify-between gap-3"
    },
    {
      "line": 119,
      "value": "min-w-0"
    },
    {
      "line": 120,
      "value": "flex items-center gap-2"
    },
    {
      "line": 121,
      "value": "rounded-full border border-primary/50 px-2 py-0.5 text-[10px] font-bold uppercase text-primary"
    },
    {
      "line": 122,
      "value": "gist"
    },
    {
      "line": 122,
      "value": "Gist"
    },
    {
      "line": 122,
      "value": "Pastefy"
    },
    {
      "line": 124,
      "value": "truncate font-bold"
    },
    {
      "line": 126,
      "value": "mt-1 text-xs text-muted-foreground"
    },
    {
      "line": 130,
      "value": "flex flex-wrap gap-1"
    },
    {
      "line": 131,
      "value": "button"
    },
    {
      "line": 131,
      "value": "rounded-xl border border-border px-3 py-1.5 text-xs"
    },
    {
      "line": 135,
      "value": "button"
    },
    {
      "line": 137,
      "value": "rounded-xl border border-border px-3 py-1.5 text-xs"
    },
    {
      "line": 141,
      "value": "_blank"
    },
    {
      "line": 141,
      "value": "noreferrer"
    },
    {
      "line": 141,
      "value": "rounded-xl border border-border px-3 py-1.5 text-xs"
    },
    {
      "line": 145,
      "value": "button"
    },
    {
      "line": 152,
      "value": "rounded-xl border border-primary/60 px-3 py-1.5 text-xs text-primary"
    },
    {
      "line": 154,
      "value": "Close"
    },
    {
      "line": 154,
      "value": "Edit"
    },
    {
      "line": 157,
      "value": "button"
    },
    {
      "line": 160,
      "value": "Delete this script from the host too?"
    },
    {
      "line": 161,
      "value": "Deleted"
    },
    {
      "line": 163,
      "value": "rounded-xl border border-border px-3 py-1.5 text-xs text-muted-foreground hover:text-destructive"
    },
    {
      "line": 170,
      "value": "mt-4 space-y-2"
    },
    {
      "line": 174,
      "value": "min-input glow-field w-full rounded-xl px-3 py-2 text-sm"
    },
    {
      "line": 175,
      "value": "Name"
    },
    {
      "line": 181,
      "value": "min-input glow-field h-72 w-full rounded-xl px-3 py-2 font-mono text-xs"
    },
    {
      "line": 184,
      "value": "button"
    },
    {
      "line": 190,
      "value": "Saved — same link, new code"
    },
    {
      "line": 192,
      "value": "rounded-xl bg-primary px-5 py-2 text-xs font-semibold text-primary-foreground disabled:opacity-50"
    },
    {
      "line": 194,
      "value": "Saving…"
    },
    {
      "line": 194,
      "value": "Save changes"
    }
  ]
}
```

Exact JSX styling/attributes and safe event wiring:

```json
{
  "attributes": [
    {
      "line": 83,
      "name": "className",
      "value": "\"relative min-h-screen\""
    },
    {
      "line": 86,
      "name": "className",
      "value": "\"relative z-10 mx-auto max-w-3xl space-y-6 px-4 pb-20 pt-24\""
    },
    {
      "line": 87,
      "name": "className",
      "value": "\"title-min text-center text-4xl font-black\""
    },
    {
      "line": 88,
      "name": "className",
      "value": "\"text-center text-sm text-muted-foreground\""
    },
    {
      "line": 92,
      "name": "className",
      "value": "\"flex justify-center gap-2\""
    },
    {
      "line": 95,
      "name": "key",
      "value": "{t}"
    },
    {
      "line": 96,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 98,
      "name": "className",
      "value": "{`rounded-full border px-4 py-1.5 text-xs font-semibold uppercase tracking-wider ${\n                tab === t ? \"border-primary bg-primary/20 text-primary\" : \"border-border text-muted-foreground\"\n              }`}"
    },
    {
      "line": 107,
      "name": "className",
      "value": "\"text-center text-xs text-primary\""
    },
    {
      "line": 109,
      "name": "className",
      "value": "\"space-y-3\""
    },
    {
      "line": 110,
      "name": "className",
      "value": "\"text-center text-sm text-muted-foreground\""
    },
    {
      "line": 112,
      "name": "className",
      "value": "\"rounded-3xl border border-border bg-card p-6 text-center text-sm text-muted-foreground backdrop-blur\""
    },
    {
      "line": 117,
      "name": "key",
      "value": "{s.id}"
    },
    {
      "line": 117,
      "name": "className",
      "value": "\"rounded-3xl border border-border bg-card p-5 backdrop-blur\""
    },
    {
      "line": 118,
      "name": "className",
      "value": "\"flex flex-wrap items-center justify-between gap-3\""
    },
    {
      "line": 119,
      "name": "className",
      "value": "\"min-w-0\""
    },
    {
      "line": 120,
      "name": "className",
      "value": "\"flex items-center gap-2\""
    },
    {
      "line": 121,
      "name": "className",
      "value": "\"rounded-full border border-primary/50 px-2 py-0.5 text-[10px] font-bold uppercase text-primary\""
    },
    {
      "line": 124,
      "name": "className",
      "value": "\"truncate font-bold\""
    },
    {
      "line": 126,
      "name": "className",
      "value": "\"mt-1 text-xs text-muted-foreground\""
    },
    {
      "line": 130,
      "name": "className",
      "value": "\"flex flex-wrap gap-1\""
    },
    {
      "line": 131,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 131,
      "name": "className",
      "value": "\"rounded-xl border border-border px-3 py-1.5 text-xs\""
    },
    {
      "line": 135,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 137,
      "name": "className",
      "value": "\"rounded-xl border border-border px-3 py-1.5 text-xs\""
    },
    {
      "line": 141,
      "name": "href",
      "value": "{s.view_url}"
    },
    {
      "line": 141,
      "name": "target",
      "value": "\"_blank\""
    },
    {
      "line": 141,
      "name": "rel",
      "value": "\"noreferrer\""
    },
    {
      "line": 141,
      "name": "className",
      "value": "\"rounded-xl border border-border px-3 py-1.5 text-xs\""
    },
    {
      "line": 145,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 152,
      "name": "className",
      "value": "\"rounded-xl border border-primary/60 px-3 py-1.5 text-xs text-primary\""
    },
    {
      "line": 157,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 158,
      "name": "disabled",
      "value": "{busy}"
    },
    {
      "line": 163,
      "name": "className",
      "value": "\"rounded-xl border border-border px-3 py-1.5 text-xs text-muted-foreground hover:text-destructive\""
    },
    {
      "line": 170,
      "name": "className",
      "value": "\"mt-4 space-y-2\""
    },
    {
      "line": 172,
      "name": "value",
      "value": "{title}"
    },
    {
      "line": 174,
      "name": "className",
      "value": "\"min-input glow-field w-full rounded-xl px-3 py-2 text-sm\""
    },
    {
      "line": 175,
      "name": "placeholder",
      "value": "\"Name\""
    },
    {
      "line": 178,
      "name": "value",
      "value": "{draft}"
    },
    {
      "line": 180,
      "name": "spellCheck",
      "value": "{false}"
    },
    {
      "line": 181,
      "name": "className",
      "value": "\"min-input glow-field h-72 w-full rounded-xl px-3 py-2 font-mono text-xs\""
    },
    {
      "line": 184,
      "name": "type",
      "value": "\"button\""
    },
    {
      "line": 185,
      "name": "disabled",
      "value": "{busy || !draft.trim()}"
    },
    {
      "line": 192,
      "name": "className",
      "value": "\"rounded-xl bg-primary px-5 py-2 text-xs font-semibold text-primary-foreground disabled:opacity-50\""
    }
  ],
  "events": [
    {
      "line": 97,
      "name": "onClick",
      "value": "{() => setTab(t)}"
    },
    {
      "line": 131,
      "name": "onClick",
      "value": "{() => copy(s.raw_url)}"
    },
    {
      "line": 146,
      "name": "onClick",
      "value": "{() => {\n                      if (open === s.id) return setOpen(null);\n                      setOpen(s.id);\n                      setDraft(s.content);\n                      setTitle(s.title);\n                    }}"
    },
    {
      "line": 159,
      "name": "onClick",
      "value": "{() => {\n                      if (confirm(\"Delete this script from the host too?\"))\n                        void run(() => remove({ data: { auth: ownerAuth(), id: s.id } }), \"Deleted\");\n                    }}"
    },
    {
      "line": 173,
      "name": "onChange",
      "value": "{(e) => setTitle(e.target.value.slice(0, 100))}"
    },
    {
      "line": 179,
      "name": "onChange",
      "value": "{(e) => setDraft(e.target.value)}"
    },
    {
      "line": 186,
      "name": "onClick",
      "value": "{() =>\n                      void run(async () => {\n                        await update({ data: { auth: ownerAuth(), id: s.id, content: draft, title: title.trim() } });\n                        setOpen(null);\n                      }, \"Saved — same link, new code\")\n                    }"
    }
  ]
}
```

### vite.config.ts

Imports: @lovable.dev/vite-tanstack-config ({ defineConfig }).

Exports: .


Exact static JSX text and safe short literals (code identifiers and UI strings, not all visibly rendered):

```json
{
  "jsx_text": [],
  "string_literals": [
    {
      "line": 7,
      "value": "@lovable.dev/vite-tanstack-config"
    }
  ]
}
```

## Appendix C. Complete existing catalog

| Brainrot | gen (millions/s) | Income/s | Rarity | Icon reference |
|---|---:|---:|---|---|
| Strawberry Elephant | 750 | 750000000 | OG | https://static.wikia.nocookie.net/stealabr/images/7/7b/Strawberry_Elephant.png |
| Headless Horseman | 600 | 600000000 | OG | /__l5e/assets-v1/845bee18-4fdb-4d29-873a-dde75839c724/headless_horseman.webp |
| Meowl | 600 | 600000000 | OG | https://static.wikia.nocookie.net/stealabr/images/6/62/Meowl.png |
| John Pork | 500 | 500000000 | OG | https://static.wikia.nocookie.net/stealabr/images/d/d2/John_Pork.png |
| Skibidi Toilet | 450 | 450000000 | OG | https://static.wikia.nocookie.net/stealabr/images/a/a7/Default_Skibidi_Toilet.png |
| Los Dragons | 425 | 425000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/43/Los_Dragons.png |
| Phoenix | 425 | 425000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c1/Phoenix.png |
| Griffin | 400 | 400000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f8/Griffin.png |
| Dragon Aquanini | 375 | 375000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0c/Dragon_aquanini_but_high_graphism.png |
| Dragon Gingerini | 350 | 350000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a6/Dragon_Gingerini.png |
| Dragon Skeletonini | 325 | 325000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/51/Dragon_Skeletonini.png |
| Hydra Dragon Cannelloni | 300 | 300000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/ee/Hydra_Dragon_Cannelloni.png |
| Plant Bros | 300 | 300000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9f/Plant_Bros.png |
| Signore Carapace | 275 | 275000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/4a/Default_Signore_Carapace.png |
| Arca Bros | 250 | 250000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8e/Arca_Bros.png |
| Dragon Cannelloni | 250 | 250000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a5/Dragon_Cannelloni.png |
| Love Love Bear | 225 | 225000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/bf/Love_Love_Bear.png |
| Moby Bros | 225 | 225000000 | Secret | /__l5e/assets-v1/5f069756-8ba4-45ea-b70f-257645f7cbc3/moby_bros.png |
| Hydra Serpent | 220 | 220000000 | Secret | /__l5e/assets-v1/3f330a93-0394-448f-9744-a6bf38df7366/hydra_serpent.png |
| Arcadragon | 215 | 215000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/47/Arcadragon_Brainrot.png |
| Digi Narwhal | 200 | 200000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7f/Digi_Narwhal.png |
| Kraken | 200 | 200000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d3/Kraken.png |
| La Supreme Combinasion | 200 | 200000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c8/La_Supreme_Combinasion.png |
| Elefanto Frigo | 185 | 185000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/4b/Elefanto_Frigo.png |
| Hydra Bunny | 185 | 185000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0b/Hydra_Bunny.png |
| Medusini and Demonini | 180 | 180000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/41/Medusini_and_Demonini.png |
| Puppetmaster | 177.5 | 177500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/aa/Puppetmaster.png |
| Celestial Pegasus | 175 | 175000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/ce/Celestial_Pegasus.png |
| Cerberus | 175 | 175000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/45/Cerberus.png |
| Jelly Moby | 175 | 175000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/ad/Jelly_Moby.png |
| Venuspino | 175 | 175000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0c/Venuspino.png |
| Bumbatron | 172.5 | 172500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/03/Bumbatron.png |
| Bunny and Eggy | 170 | 170000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/65/Bunny_and_Eggy.png |
| Popcuru and Fizzuru | 170 | 170000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/82/Popcuru_and_Fizzuru.png |
| La Breakfast Combinasion | 165 | 165000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c8/La_Breakfast_Combinasion.png |
| Rosey and Teddy | 165 | 165000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9b/Rosey_and_Teddy.png |
| Capitano Moby | 160 | 160000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/be/Capitano_Moby.png |
| Cola Cat | 160 | 160000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/2e/Cola_Cat.png |
| Cooki and Milki | 155 | 155000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/96/Cooki_and_Milki.png |
| Orchidox | 155 | 155000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/57/Orchidox.png |
| Skelly and Coffy | 155 | 155000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7b/Skelly_and_Coffy.png |
| Burguro And Fryuro | 150 | 150000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/ef/Burguro_And_Fryuro.png |
| Los Secret Combinasionas | 150 | 150000000 | Secret | /__l5e/assets-v1/93111d8f-4f43-49d7-b52c-eeafab159e3e/los_secret_combinasionas.png |
| Ketupat Bros | 145 | 145000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/4d/Ketupat_Bros.png |
| Reinito Sleighito | 140 | 140000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/ca/Reinito_Sleighito.png |
| Scarino Crowino | 135 | 135000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/85/Scarino_Crowino.png |
| Fortunu and Cashuru | 130 | 130000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/ab/Fortunu_and_Cashuru.png |
| Los Amigos | 130 | 130000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/01/Los_Amigos.png |
| Pizza and Ranch | 130 | 130000000 | Secret | /__l5e/assets-v1/abb81e79-dcfc-4c3e-8785-8fcdaa283052/pizza_and_ranch.png |
| Antonio | 125 | 125000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f0/Antonio.png |
| La Secret Combinasion | 125 | 125000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1c/La_Secret_Combinasion.png |
| Pancake and Syrup | 125 | 125000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/56/Pancake_and_Syrup.png |
| Draculino | 120 | 120000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cd/Draculino.png |
| Fishino Clownino | 120 | 120000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d6/Fishino_Clownino.png |
| Foxini Lanternini | 115 | 115000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/41/Foxini_Lanternini.png |
| Kalika Bros | 115 | 115000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f3/Kalika_Bros.png |
| Los Sekolahs | 110 | 110000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b8/Los_Sekolahs.png |
| Sammyni Truckini | 110 | 110000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/76/Sammyni_Truckini.png |
| Cash or Card | 100 | 100000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/39/Cash_or_Card_New.png |
| Fragrama and Chocrama | 100 | 100000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/56/Fragrama.png |
| La Casa Boo | 100 | 100000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8c/La_Casa_Boo.png |
| La Fuse Machine | 95 | 95000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/ae/La_Fuse_Machine.png |
| Los Admins | 95 | 95000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d8/Los_Admins.png |
| Flying Dutchman | 92.5 | 92500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/ba/Flying_Dutchman.png |
| Duggy Bros | 90 | 90000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/69/Duggy_Bros.png |
| La Food Combinasion | 90 | 90000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/28/La_Food_Combinasion.png |
| Yetimatic | 87.5 | 87500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/ea/Yetimatic.png |
| Gold and Diamond | 85 | 85000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/26/Gold_and_Diamond.png |
| S'more Serat | 85 | 85000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/96/S%27more_Serat.png |
| Sammyni Cakini | 85 | 85000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1f/Sammyni_Cakini.png |
| Boppin Bunny | 80 | 80000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/bc/Boppin_Bunny.png |
| Sammyni Spookyni | 80 | 80000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0f/Sammyni_Spookyni.png |
| Spooky and Pumpky | 80 | 80000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/3e/Spooky_and_Pumpky.png |
| Cangurato Gelato | 77.5 | 77500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b1/Cangurato_Gelato.png |
| Cobra Gelato | 77.5 | 77500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/24/Cobra_Gelato.png |
| Spooketti Tualetti | 77.5 | 77500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/fb/Ohno.png |
| Scorpi Inferni | 76 | 76000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/4b/Scorpi_Inferni.png |
| Ginger Gerat | 75 | 75000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/be/Ginger_gerat.png |
| La Craft Machine | 75 | 75000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/71/La_Craft_Machine.png |
| La Ginger Sekolah | 75 | 75000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/6b/La_Ginger_Sekolah.png |
| Los Chillis | 75 | 75000000 | Secret | /__l5e/assets-v1/5a07e65e-9501-445a-a9ca-ee94b1925374/los_chillis.png |
| Los Hackers | 75 | 75000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/91/Los_Hackers.png |
| Bearito Cabinito | 72.5 | 72500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/6e/Bearito_Cabinito.png |
| Capitano Americano | 72.5 | 72500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/43/Capitano_Americano.png |
| Rubiko and Kubiko | 72.5 | 72500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/13/Rubiko_and_Kubiko.png |
| Examen Bros | 70 | 70000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/ca/Examen_Bros.png |
| Los Spaghettis | 70 | 70000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/33/Los_Spaghettis.png |
| Rubrikiko | 70 | 70000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9f/Rubrikiko.png |
| Sammyni Fattini | 70 | 70000000 | Secret | /__l5e/assets-v1/28bf50fc-6475-4c60-ad10-c33be12e905f/sammyni_fattini.png |
| Festive 67 | 67 | 67000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/2a/Festive_67.png |
| Panda Popanda | 67 | 67000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f9/Panda_Popanda.png |
| Guest 666 | 66.6 | 66599999.99999999 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/05/Guest_666.png |
| Quackini Snackini | 65 | 65000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1d/Quackini_Snackini.png |
| Queen Bee | 65 | 65000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f0/Queen_Bee.png |
| Ventoliero Pavonero | 65 | 65000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e5/Pavoneroventoliero.png |
| Grabatron | 62.5 | 62500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/31/Grabatron.png |
| Pop Pop Petalini | 62.5 | 62500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d6/Pop_Pop_Petalini.png |
| Cloverat Clapat | 60 | 60000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/fd/Cloverat_Clapat.png |
| La Summer Grande | 60 | 60000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/la_summer_grande.png |
| Los Tictacs | 60 | 60000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a7/Los_Tictacs.png |
| Spaghetti Tualetti | 60 | 60000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/ce/Spaghetti_Tualetti.png |
| Lionello Casarello | 58.5 | 58500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/ae/Lionello_Casarello.png |
| Candini Fluffini | 57.5 | 57500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/81/Candini_Fluffini.png |
| Caylusaurus | 55 | 55000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/30/Caylusaurus.png |
| Hopilikalika Hopilikalako | 55 | 55000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7f/Hopilikalika_Hopilikalako.png |
| La Easter Grande | 55 | 55000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/2e/Easter_La_Grande.png |
| Polaroidini | 55 | 55000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/76/Polaroidini.png |
| Steakini Fattini | 55 | 55000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9e/Steakini_Fattini.png |
| Pretzo Robo | 52.5 | 52500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0d/Pretzo_Robo.png |
| Garama and Madundung | 50 | 50000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/ee/Garamadundung.png |
| La Anniversary Grande | 50 | 50000000 | Secret | /__l5e/assets-v1/38be8e97-52a5-46e8-a957-cbbe552d0c9f/la_anniversary_grande.png |
| Nacho Spyder | 50 | 50000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/36/Nacho_Spyder.png |
| Rosetti Tualetti | 50 | 50000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f8/Rossetti_Tualetti.png |
| Chicli Chicla | 47.5 | 47500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/14/Default_Chicli_Chicla.png |
| Nachorilla | 47.5 | 47500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/2c/Nachorilla.png |
| Scorpino Coasterino | 47.5 | 47500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/88/Scorpino_Coasterino.png |
| Money Money Bros | 47 | 47000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8e/Money_Money_Bros.png |
| Orbi Mochi | 46 | 46000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b4/Orbi_Mochi.png |
| Spooky Spooky Sahur | 46 | 46000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d0/Headshoulderkneesandtoes.png |
| Gold Gold Gold | 45 | 45000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/25/Gold_Gold_Gold.png |
| Jolly Jolly Sahur | 45 | 45000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f1/JollyJollySahur.png |
| Lavadorito Spinito | 45 | 45000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/lavadorito_spinito.png |
| Gym Bros | 42.5 | 42500000 | Secret | https://loggercreate.xyz/brainrot-thumbs/gym_bros.png |
| Ketchuru and Musturu | 42.5 | 42500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/14/Ketchuru.png |
| Los Tangcitos | 42.5 | 42500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/50/Los_Tangcitos.png |
| Rico Dinero | 42.5 | 42500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/3b/Rico_Dinero.png |
| Tirilikalika Tirilikalako | 42.5 | 42500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1f/Tirilikalika_Tirilikalako.png |
| Jacko Jakat | 41 | 41000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8f/Jacko_Jakat.png |
| La Lucky Grande | 40 | 40000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/55/La_Lucky_Grande.png |
| La Romantic Grande | 40 | 40000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/06/La_Romantic_Grande.png |
| Los Puggies | 40 | 40000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c8/LosPuggies2.png |
| Orcaledon | 40 | 40000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/6d/OrcaledonTest1.png |
| Swaggy Bros | 40 | 40000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/85/Swaggy_Bros.png |
| Boo Boo Rocket | 37.5 | 37500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f5/Boo_Boo_Rocket.png |
| Tictac Sahur | 37.5 | 37500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/6f/Time_moving_slow.png |
| Dug Dug Dug | 35 | 35000000 | — | https://static.wikia.nocookie.net/stealabr/images/d/df/Dug_dug_dug.png |
| Ketupat Kepat | 35 | 35000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/ac/KetupatKepat.png |
| La Taco Combinasion | 35 | 35000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e4/La_Taco_Combinasion.png |
| Coco and Mango | 33.5 | 33500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e6/Coco_and_Mango.png |
| Tang Tang Keletang | 33.5 | 33500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/55/Tang_Tang_Keletang.png |
| Abyssaloco | 33.3 | 33299999.999999996 | Secret | https://loggercreate.xyz/brainrot-thumbs/abyssaloco.png |
| Esok Goala | 32.5 | 32500000 | Secret | https://loggercreate.xyz/brainrot-thumbs/esok_goala.png |
| Fragola La La La | 32.5 | 32500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/aa/Fragola_La_La_La.png |
| Lovin Rose | 32.5 | 32500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/22/Lovin_Rose.png |
| Noo my Examen | 32.5 | 32500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b9/Noo_My_Examen.png |
| Noo my examine | 32.5 | 32500000 | — | https://static.wikia.nocookie.net/stealabr/images/b/b9/Noo_My_Examen.png |
| Noo my Resume | 32.5 | 32500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/3d/Noo_my_Resume.png |
| Bufalino Boomberino | 32 | 32000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/32/Bufalino_Boomberino.png |
| Honey Honey Bear | 32 | 32000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/73/Honey_Honey_Bear.png |
| Los Tacoritas | 32 | 32000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cb/Los_Tacoritas.png |
| Eviledon | 31.5 | 31500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/72/Eviledon.png |
| Los Primos | 31 | 31000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/fa/Los_Primos.png |
| Puffino Builderino | 31 | 31000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/29/Puffino_Builderino.png |
| Pum Pum Pum | 31 | 31000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/da/Pumpumpum.png |
| Esok Sekolah | 30 | 30000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1e/Esok_Sekolah.png |
| La Jolly Grande | 30 | 30000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c6/La_Jolly_Grande.png |
| Los Cupids | 30 | 30000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c4/Los_Cupids.png |
| Los Mariachis | 30 | 30000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f8/Los_Mariachis.png |
| Sand Sand Sand | 30 | 30000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/sand_sand_sand.png |
| W or L | 30 | 30000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/28/Win_Or_Lose.png |
| Lavamanta | 28.5 | 28500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d5/Lavamanta.png |
| Globa Steppa | 27.5 | 27500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1c/Default_Globa_Steppa.png |
| Gobblino Uniciclino | 27.5 | 27500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c5/Gobblino_Uniciclino.png |
| Noodle Noodle Poodle | 27.5 | 27500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f1/Noodle_Noodle_Poodle.png |
| Tralaledon | 27.5 | 27500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/34/Tralaledon.png |
| Oni Oni Panda | 27 | 27000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f2/Oni_Oni_Panda.png |
| Tosto Dino | 27 | 27000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cb/Tosto_Dino.png |
| Mieteteira Bicicleteira | 26 | 26000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/86/Mieteteira_Bicicleteira.png |
| Tacoturbo Tacorito | 26 | 26000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a3/Tacoturbo_Tacorito.png |
| Tuff Toucan | 26 | 26000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/3e/TuffToucan.png |
| Chillin Chili | 25 | 25000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/70/Chilin_Chili.png |
| Chipso and Queso | 25 | 25000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f8/Chipsoqueso.png |
| Money Money Reindeer | 25 | 25000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/95/Money_Money_Reindeer.png |
| Fang Fang Draculang | 24.5 | 24500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/ef/Fang_Fang_Draculang.png |
| La Spooky Grande | 24.5 | 24500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0a/La_Spooky_Grande.png |
| Bacuru and Egguru | 24 | 24000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b5/Bacuru_and_Egguru.png |
| Los Bros | 24 | 24000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/los_bros.png |
| La Extinct Grande | 23.5 | 23500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cd/La_Extinct_Grande.png |
| Los Candies | 23 | 23000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/2a/Los_Candies.png |
| Los Fruits | 23 | 23000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/los_fruits.png |
| Bat-in-the-Box | 22.5 | 22500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c2/Bat-in-the-Box.png |
| Celularcini Viciosini | 22.5 | 22500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a2/Celularcini_Viciosini.png |
| Los 67 | 22.5 | 22500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c1/Los_67.png |
| Capitano Gullini | 22 | 22000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/capitano_gullini.png |
| Los Mobilis | 22 | 22000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/27/Losmobil.png |
| Churrito Bunnito | 21 | 21000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/05/Churrito_Bunnito.png |
| Money Money Puggy | 21 | 21000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d6/Money_Money_Puggy.png |
| Cigno Fulgoro | 20 | 20000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f7/Cigno_Fulgoro.png |
| Frullato Framingo | 20 | 20000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1c/Frullato_Framingo.png |
| Los Hotspotsitos | 20 | 20000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/69/Loshotspotsitos.png |
| Los Jolly Combinasionas | 20 | 20000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7b/Los_jollycombos.png |
| Los Spooky Combinasionas | 20 | 20000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/88/Los_Spooky_Combinasionas.png |
| Chicleteira Champeona | 19 | 19000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0e/Chicleteira_Champeona.png |
| Peschito Machito | 19 | 19000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f2/Peschito_Machito.png |
| Los Planitos | 18.5 | 18500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/83/Los_Planitos.png |
| Snailo Clovero | 18.5 | 18500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/ae/Snailo_Clovero.png |
| Deputy Leopard | 18 | 18000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/95/Deputy_Leopard.png |
| Girafini Raftini | 18 | 18000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/girafini_raftini.png |
| Chicleteira Cupideira | 17.5 | 17500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/6f/Chicleteira_Cupideira.png |
| DJ Panda | 17.5 | 17500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/38/DJ_Panda.png |
| Las Sis | 17.5 | 17500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e8/Las_Sis.png |
| Camera Ramena | 17 | 17000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/camera_ramena.png |
| Spinny Hammy | 17 | 17000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cb/Spinny_Hammy.png |
| Los Sweethearts | 16.5 | 16500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a3/Los_Sweethearts.png |
| Motorino Bumbino | 16.5 | 16500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/18/Motorino_Bumbino.png |
| Tacorita Bicicleta | 16.5 | 16500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9d/Tacorita_Bicicleta.png |
| Baskito | 16 | 16000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e6/Baskito.png |
| Chicleteira Surfeiteira | 16 | 16000000 | Secret | https://loggercreate.xyz/brainrot-thumbs/chicleteira_surfeiteira.png |
| Bananito | 15 | 15000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7e/Bananito.png |
| Chicleteira Noelteira | 15 | 15000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b3/Noel.png |
| Los Combinasionas | 15 | 15000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f6/Los_Combinasionas.png |
| Nuclearo Dinossauro | 15 | 15000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b5/Nuclearo_Dinossauro.png |
| Gattino Hydrantino | 14.5 | 14500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/48/Gattino_Hydrantino.png |
| Money Money Cat | 14.5 | 14500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/27/Money_Money_Cat.png |
| Chimnino | 14 | 14000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c5/Chimnino.png |
| Noo My Gold | 13.5 | 13500000 | — | https://loggercreate.xyz/brainrot-thumbs/noo_my_gold.png |
| Noo My Heart | 13 | 13000000 | — | https://loggercreate.xyz/brainrot-thumbs/noo_my_heart.png |
| Spooky Kart | 13 | 13000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/30/Mutated_Spooky_Kart.png |
| Swag Soda | 13 | 13000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9f/Swag_Soda.png |
| Mariachi Corazoni | 12.5 | 12500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/33/Mariachi_Corazoni.png |
| Pogo Pogo Penguin | 12.5 | 12500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/ef/Pogo_Pogo_Penguin.png |
| Tacorillo Crocodillo | 12.5 | 12500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b9/Tacorillo_Crocodillo.png |
| Conetto Morsetto | 10 | 10000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/55/Conetto_Morsetto.png |
| La Grande Combinasion | 10 | 10000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b2/La_Grande_Combinasion.png |
| Los 25 | 10 | 10000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/19/Los_25.png |
| Bananito Skelito | 8.5 | 8500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/71/Bananito_Skelito.png |
| Los Burritos | 8.5 | 8500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/36/Los_Burritos.png |
| Sushi Inu | 8 | 8000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/5b/Sushi_Inu.png |
| 67 | 7.5 | 7500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/30/67.png |
| Donkeyturbo Express | 7.5 | 7500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9a/DonkeyturboExpress.png |
| John Doe | 7.5 | 7500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/33/John_Doe.png |
| Sir Mangus | 7.5 | 7500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/40/Sir_mangus.png |
| Zebrino Pianino | 7.25 | 7250000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c1/Zebrino_Pianino.png |
| Fangaro Lupino | 7.2 | 7200000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7c/Fangaro_Lupino.png |
| Burrito Bat | 7 | 7000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/3c/Burrito_Bat.png |
| Los Chicleteiras | 7 | 7000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9b/Los_Chicleteiras.png |
| Noo my Eggs | 7 | 7000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/74/Noo_my_Eggs.png |
| Syrup Samurai | 6.7 | 6700000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7c/Syrup_Samurai.png |
| Los Mi Gatitos | 6.5 | 6500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/57/Los_Mi_Gatitos.png |
| Ombrello Topolino | 6.5 | 6500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d2/Ombrello_Topolino.png |
| Strawberrita | 6.5 | 6500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a5/Strawberrita.png |
| Flipa Sandala | 6 | 6000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a9/Flipa_Sandala.png |
| Noo my Present | 6 | 6000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/35/Noo_my_Present.png |
| Rang Ring Bus | 6 | 6000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/01/Rang_Ring_Bus.png |
| Chicken Zombie | 5.5 | 5500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c4/Chicken_Zombie.png |
| Los Nooo My Hotspotsitos | 5.5 | 5500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cb/LosNooMyHotspotsitos.png |
| Serafinna Medusella | 5.5 | 5500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/2d/Serafinna_Medusella.png |
| Var Var Var | 5.5 | 5500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0d/Var_Var_Var.png |
| Arcadopus | 5 | 5000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/37/Arcadopus.png |
| Gub | 5 | 5000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7e/Gub.png |
| Noo My Candy | 5 | 5000000 | — | https://static.wikia.nocookie.net/stealabr/images/1/12/Noo_my_candy_transparent.png |
| Futbolini Skatini | 4.5 | 4500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0e/Futbolini_Skatini.png |
| Los Quesadillas | 4.5 | 4500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a8/Los_Quesadillas.png |
| Zombie Bowl | 4.5 | 4500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a2/Zombie_Bowl.png |
| Aquarino | 4.2 | 4200000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/17/Aquarino.png |
| Los Bunitos | 4.2 | 4200000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/6a/Los_Bunitos.png |
| Burrito Bandito | 4 | 4000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f4/Burrito_Bandito.png |
| Chicleteirina Bicicleteirina | 4 | 4000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/83/Chicleteirina_Bicicleteirina.png |
| Chill Puppy | 4 | 4000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e0/Chill_Puppy.png |
| Granny | 4 | 4000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/92/Granny_Brainrot.png |
| 4th Bros | 3.75 | 3750000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/06/4th_Bros.png |
| Flancito | 3.75 | 3750000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/13/Flanc.png |
| Luck Luck Luck Sahur | 3.75 | 3750000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c4/Luck_Luck_Luck_Sahur.png |
| Marino Submarino | 3.6 | 3600000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cd/Marino_Submarino.png |
| Brunito Marsito | 3.5 | 3500000 | Secret | — |
| Chicleteira Bicicleteira | 3.5 | 3500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/ad/Default_Chicleteira_Bicicleteira.png |
| Cupid Hotspot | 3.5 | 3500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e4/Cupid_Hotspot.png |
| Eid Eid Eid Sahur | 3.5 | 3500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1c/Eid_Eid_Eid_Sahur.png |
| Quesadillo Vampiro | 3.5 | 3500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/3c/Quesadillo_Vampiro.png |
| Qamar Camelamp | 3.3 | 3300000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/ed/Qamar_Camelamp.png |
| Ho Ho Ho Sahur | 3.2 | 3200000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/5e/HoHoHoSahur.png |
| Mi Gatito | 3.2 | 3200000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7e/Mi_Gatito.png |
| Octoball | 3.2 | 3200000 | Secret | https://loggercreate.xyz/brainrot-thumbs/octoball.png |
| Cupid Cupid Sahur | 3.1 | 3100000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/89/Cupid_Cupid_Sahur.png |
| Los Cornis | 3.1 | 3100000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9f/Los_Cornis.png |
| Rosatops Triceratino | 3.1 | 3100000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/18/Rosatrops_Triceratino.png |
| Bunito Bunito Spinito | 3 | 3000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f7/Bunito_Bunito_Spinito.png |
| Naughty Naughty | 3 | 3000000 | Secret | — |
| Pot Pumpkin | 3 | 3000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cb/Pot_Pumpkin.png |
| Quesadilla Crocodila | 3 | 3000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e4/Quesadilla_Crocodila.png |
| Rockarino Rockara | 3 | 3000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/2e/Rockarino_Rockara.png |
| Rocketini Frostini | 3 | 3000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/83/Rocketini_Frostini.png |
| Buho de Volto | 2.75 | 2750000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8b/Buho_de_Volto.png |
| Horegini Boom | 2.75 | 2750000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8b/Horegini_Boom.png |
| Ref Ref Ref Sahur | 2.7 | 2700000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/df/Ref_Ref_Ref_sahur.png |
| Rexino Ramino | 2.6 | 2600000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/21/Rexino_Ramino.png |
| Santa Hotspot | 2.6 | 2600000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/4d/Santa_Hotspot.png |
| Skooter Skelly | 2.6 | 2600000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/01/Skooter_Skelly.png |
| 25 | 2.5 | 2500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a9/25.png |
| Glaciator | 2.5 | 2500000 | Secret | https://loggercreate.xyz/brainrot-thumbs/glaciator.png |
| Pirulitoita Bicicleteira | 2.5 | 2500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8a/Pirulitoita_Bicicleteira.png |
| Pot Hotspot | 2.5 | 2500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/4b/Pot_Hotspot.png |
| Gelatina Volatina | 2.4 | 2400000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8b/Gelatina_Volatina.png |
| Los Sigmas | 2.3 | 2300000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/05/Los_Sigmas.png |
| Pin Pin Pengu | 2.3 | 2300000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/ca/Pin_Pin_Pengu.png |
| Bunny Bunny Bunny Sahur | 2.25 | 2250000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7f/Bunny_Bunny_Bunny_Sahur.png |
| To To To Sahur | 2.25 | 2250000 | — | https://static.wikia.nocookie.net/stealabr/images/e/e7/To_to_to_Sahur.png |
| Toro Españolo | 2.25 | 2250000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/14/Toro_Espa%C3%B1olo.png |
| Yess my Resume | 2.1 | 2100000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/23/Yess_my_Resume.png |
| La Sahur Combinasion | 2 | 2000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c8/La_Sahur_Combinasion.png |
| List List List Sahur | 2 | 2000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d6/List_List_List_Sahur.png |
| Telemorte | 2 | 2000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/20/Telemorte.png |
| Pelican Pachetto | 1.75 | 1750000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7a/Default_Pelican_Pachetto.png |
| Capibaro Celestino | 1.7 | 1700000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d8/Capibaro_Celestino.png |
| Co Co Co Sahur | 1.7 | 1700000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c3/Co_Co_Co_Sahur.png |
| Grim Cheese | 1.6 | 1600000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/72/Grim_Cheese.png |
| Ski Ski Skunki | 1.6 | 1600000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7e/Ski_Ski_Skunki.png |
| Berryno | 1.5 | 1500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/64/Berryno.png |
| Bunnyman | 1.5 | 1500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/6b/Bunnyman.png |
| Los Jobcitos | 1.5 | 1500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0e/Los_Jobcitos.png |
| Nooo My Hotspot | 1.5 | 1500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/97/NoMyHotspot.png |
| Tung Tung Tung Sahur | 1.5 | 1500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e3/Tung_Tung_Tung_Sahur.png |
| Cuadramat and Pakrahmatmamat | 1.4 | 1400000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/86/Cuadramat_and_Pakrahmatmamat.png |
| Gelato Lumacho | 1.4 | 1400000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/ca/Gelato_Lumacho.png |
| Craburger | 1.3 | 1300000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/26/Craburger.png |
| Please my Present | 1.3 | 1300000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/61/Please_my_Present.png |
| Easter Easter Easter Sahur | 1.25 | 1250000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/66/Easter_Easter_Easter_Sahur.png |
| Hippo Golazo | 1.25 | 1250000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/df/Hippo_Golazo.png |
| Los Cucarachas | 1.25 | 1250000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a5/Los_Cucarachas.png |
| Los Treaters | 1.2 | 1200000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a5/Los_Treaters.png |
| 1x1x1x1 | 1.1 | 1100000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7b/1x1x1x1.png |
| La Vacca Lepre Lepreino | 1.1 | 1100000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c1/La_Vacca_Lepre_Lepreino.png |
| Bombardiro Vaccariro | 1 | 1000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d0/Bombardiro_Vaccariro.png |
| Graipuss Medussi | 1 | 1000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/55/Graipuss_Medussi.png |
| Love Love Love Sahur | 1 | 1000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0a/Love_Love_Love_Sahur.png |
| Perrito Burrito | 1 | 1000000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e2/Perrito_Burrito.png |
| Giftini Spyderini | 0.9999 | 999900 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a8/Giftini_Spyderini.png |
| GOAT | 0.95 | 950000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7b/GOAT.png |
| Honey Honey Narwhal | 0.95 | 950000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/80/Honey_Honey_Narwhal.png |
| Ranito Pepito | 0.95 | 950000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/85/Ranito_Pepito.png |
| Paradiso Axolottino | 0.9 | 900000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c1/Paradiso_Axolottino.png |
| Trickolino | 0.9 | 900000 | Secret | — |
| Triplito Tralaleritos | 0.875 | 875000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9b/Triplito_Tralaleritos.png |
| Buntteo | 0.85 | 850000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d1/Buntteo.png |
| La Vacca Jacko Linterino | 0.85 | 850000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/af/La_Vacca_Jacko_Linterino.png |
| Fishboard | 0.825 | 825000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/da/Fishboard.png |
| Santteo | 0.8 | 800000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/c8/Santteo.png |
| Las Vaquitas Saturnitas | 0.75 | 750000 | Secret | — |
| Los Karkeritos | 0.75 | 750000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/ce/Los_Karkeritos.png |
| Karker Sahur | 0.725 | 725000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/14/Karker_Sahur.png |
| Frankentteo | 0.7 | 700000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/60/Frankentteo.png |
| Job Job Job Sahur | 0.7 | 700000 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/ad/Job_Job_Job_Sahur.png |
| Los Trios | 0.7 | 700000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/f1/Los_Trios.png |
| Las Tralaleritas | 0.65 | 650000 | Secret | https://static.wikia.nocookie.net/stealabr/images/c/cb/Las_Tralalaleritas.png |
| Pumpkini Spyderini | 0.65 | 650000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0d/PumpkiniSpyderini.png |
| Rocco Disco | 0.65 | 650000 | Secret | https://static.wikia.nocookie.net/stealabr/images/5/55/Rocco_Discoooooo.png |
| Extinct Matteo | 0.625 | 625000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/63/Extinct_Matteo.png |
| La Karkerkar Combinasion | 0.6 | 600000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b7/La_Karkerkar_Combinasion.png |
| La Vacca Prese Presente | 0.6 | 600000 | Secret | — |
| Reindeer Tralala | 0.6 | 600000 | Secret | — |
| Yess my Examen | 0.575 | 575000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/b5/Yess_my_Examen.png |
| Guerriro Digitale | 0.55 | 550000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7c/Guerriro_Digitale.png |
| Boatito Auratito | 0.525 | 525000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9e/Boatito_Auratito.png |
| Los Tortus | 0.5 | 500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/9/9a/Los_Tortus.png |
| Los Tralaleritos | 0.5 | 500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0f/Los_Tralaleritos.png |
| Vulturino Skeletono | 0.5 | 500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/e0/Vulturino.png |
| Zombie Tralala | 0.5 | 500000 | Secret | https://static.wikia.nocookie.net/stealabr/images/6/62/ZombieTralala.png |
| La Cucaracha | 0.475 | 475000 | Secret | https://static.wikia.nocookie.net/stealabr/images/4/46/La_Cucaracha.png |
| Extinct Tralalero | 0.45 | 450000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/fb/Extinct_Tralalero.png |
| Agarrini la Palini | 0.425 | 425000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/de/Agarrini_la_Palini.png |
| Los Spyderinis | 0.425 | 425000 | Secret | https://static.wikia.nocookie.net/stealabr/images/f/ff/Los_Spyderinis.png |
| Blackhole Goat | 0.4 | 400000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/77/Blackhole_goat.png |
| Chachechi | 0.4 | 400000 | Secret | https://static.wikia.nocookie.net/stealabr/images/b/bb/Chachechi.png |
| Dul Dul Dul | 0.375 | 375000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/82/Dul_Dul_Dul.png |
| Chimpanzini Spiderini | 0.35 | 350000 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/25/Chimpanzini_Spiderini.png |
| Torrtuginni Dragonfrutini | 0.35 | 350000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7f/Torrtuginni_Dragonfrutini.png |
| Trenostruzzo Turbo 4000 | 0.335 | 335000 | Secret | https://static.wikia.nocookie.net/stealabr/images/7/7f/Trenostruzzo_Turbo_4000.png |
| Bisonte Giuppitere | 0.325 | 325000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1d/Bisonte_Giuppitere_normal.png |
| Karkerkar Kurkur | 0.325 | 325000 | Secret | https://static.wikia.nocookie.net/stealabr/images/d/d9/Karkerkar_kurkur.png |
| La Vacca Saturno Saturnita | 0.325 | 325000 | Secret | https://static.wikia.nocookie.net/stealabr/images/e/ec/La_Vacca_Saturno_Saturnita.png |
| Los Matteos | 0.325 | 325000 | Secret | https://static.wikia.nocookie.net/stealabr/images/8/8a/LosMatteos.png |
| Sammyni Spyderini | 0.325 | 325000 | Secret | https://static.wikia.nocookie.net/stealabr/images/1/1f/Sammyni_Spyderini.png |
| Mortaruga | 0.324 | 324000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/f/fd/Mortaruga.png |
| Slushi Huski | 0.3225 | 322500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/9/9d/Slushi_Huski.png |
| Candi Corni | 0.321 | 321000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/5/59/CandiCorni.png |
| Tenini Ballini | 0.32 | 320000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/4/45/Tenini_Ballini.png |
| Robo Grafito | 0.3175 | 317500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/f/f5/Robo_Grafito.png |
| Tortuginni Sandcastlini | 0.3175 | 317500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/e/ee/Tortuginni_Sandcastlini.png |
| Flippo Marino | 0.316 | 316000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/01/Flippo_Marino.png |
| Beavo Potto | 0.315 | 315000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/0e/Beavo_Potto.png |
| Dumborino Miracello | 0.315 | 315000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/f/fd/Dumborino_Miracello.png |
| Jackorilla | 0.315 | 315000 | Secret | https://static.wikia.nocookie.net/stealabr/images/3/32/Jackorilla.png |
| Eggdin Egg Egg Dun | 0.31 | 310000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/1/1d/Eggdin_Egg_Egg_Dun.png |
| Clovkur Kurkur | 0.305 | 305000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/a/a9/Clovkur_Kurkur.png |
| Appelini | 0.3 | 300000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/5/5a/Appelini.png |
| Skul Skuli Skuli | 0.3 | 300000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/2/2a/Skul_Skuli_Skuli.png |
| Karkerheart Luvkur | 0.2975 | 297500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/0e/Karkerheart_Luvkur.png |
| Pop Pop Sahur | 0.295 | 295000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/05/Pop_Pop_Sahur.png |
| Dolphini Jetskini | 0.2945 | 294500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/6/69/Dolphini_Jetskini.png |
| Pandanini Frostini | 0.294 | 294000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/d/df/Pandanini_Frostini.png |
| Ginger Cisterna | 0.2935 | 293500 | Brainrot God | — |
| Tentacolo Tecnico | 0.2925 | 292500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/8d/Tentacolo_Tecnico.png |
| Cocoa Assassino | 0.291 | 291000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/2/2b/Cocoa-Assassino.png |
| Belula Beluga | 0.29 | 290000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/5/56/Belulaa.png |
| Krupuk Pagi Pagi | 0.29 | 290000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/c/c8/Krupuk_Pagi_Pagi.png |
| Skull Skull Skull | 0.29 | 290000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/9/9c/Skully.png |
| Patteo | 0.2875 | 287500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/2/2f/Patteo.png |
| Brasilini Berimbini | 0.285 | 285000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/7/76/BrasiliniBerimbini.png |
| Cappuccino Clownino | 0.285 | 285000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/7/73/Cappuccinoclown.png |
| Mummelo Bandello | 0.285 | 285000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/9/99/Mummelo_Bandello.png |
| Hippo Jacuzzo | 0.2825 | 282500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/1/1a/Hippo_Jacuzzo.png |
| Luv Luv Luv | 0.2825 | 282500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/9/9b/LuvLuvLuv.png |
| Anpali Babel | 0.28 | 280000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/6/6a/Anpali_Babel.png |
| Astrolero Cervalero | 0.28 | 280000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/b/bc/Astrolero_Cervalero.png |
| Lemonita Splashita | 0.28 | 280000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/3/35/Lemon.png |
| Noo La Polizia | 0.28 | 280000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/e/e6/Noo_La_Polizia.png |
| Chrismasmamat | 0.2775 | 277500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/82/Chrismasmatmamat.png |
| Bambu Bambu Sahur | 0.275 | 275000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/d/da/Bambu_sahur_full_rost.png |
| Los Gattitos | 0.275 | 275000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/9/97/Los_Gattitos.png |
| Mastodontico Telepiedone | 0.275 | 275000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/b/b0/Mastodontico_Telepiedone.png |
| Boba Panda | 0.27 | 270000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/00/Panda.png |
| Bunny Tralala | 0.27 | 270000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/b/bc/Bunny_Tralala.png |
| Piccionetta Machina | 0.27 | 270000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/b/b0/PiccionettaMachina.png |
| Buho de Noelo | 0.2675 | 267500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/6/68/Buho_De_Nuelo.png |
| Frio Ninja | 0.265 | 265000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/03/Frio_Ninja.png |
| Lumaca Malefica | 0.265 | 265000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/a/a1/Lumaca_Malefica.png |
| Quackalena | 0.265 | 265000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/89/Quackalena.png |
| Granchiello Spiritell | 0.26 | 260000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/4/4c/Granchiello_Spiritell.png |
| Los Tipi Tacos | 0.26 | 260000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/4/45/Los_Tipi_Tacos.png |
| Tootini Shrimpini | 0.26 | 260000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/f/f7/TootiniShrimpini.png |
| Ginger Globo | 0.2575 | 257500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/e/e0/Ginger_Globo.png |
| Yeti Claus | 0.2575 | 257500 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/0e/Yeti_Claus.png |
| Lazy Ducky | 0.255 | 255000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/e/ee/Lazy_Ducky.png |
| Trenotubo Axolotrico 9000 | 0.255 | 255000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/7/7b/Trenotubo_Axolotrico_9000.png |
| Corn Corn Corn Sahur | 0.25 | 250000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/06/CornSahur.png |
| Mummy Ambalabu | 0.25 | 250000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/a/ae/Mummy_Ambalabu.png |
| Snailenzo | 0.25 | 250000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/4/40/Snailenzo.png |
| Squalanana | 0.25 | 250000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/05/Squalanana.png |
| Tartaruga Cisterna | 0.25 | 250000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/7/7a/Tartaruga_Cisterna.png |
| Aquanaut | 0.245 | 245000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/86/Astronaut.png |
| Cacasito Satalito | 0.24 | 240000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/5/53/Cacasito_Satalito.png |
| Orcalita Orcala | 0.24 | 240000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/2/20/Orcalita_Orcala.png |
| Crabbo Limonetta | 0.235 | 235000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/e/ee/Crabbo-Limonetta.png |
| Los Orcalitos | 0.235 | 235000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/2/27/Los_orcalitos.png |
| Tractoro Dinosauro | 0.23 | 230000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/f/f5/TractorDino.png |
| Bombardini Tortinii | 0.225 | 225000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/4/44/Bombardini_Tortinii.png |
| Brr es Teh Patipum | 0.225 | 225000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/3/30/Brr_es_Teh_Patipum.png |
| Pakrahmatmatina | 0.225 | 225000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/0e/Pakrahmatmatinanew.png |
| Piccione Macchina | 0.225 | 225000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/f/fc/Piccione_Macchina.png |
| Los Bombinitos | 0.22 | 220000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/c/c4/LosBombinitos.png |
| Ballerina Peppermintina | 0.215 | 215000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/8e/Ballerina_Peppermintina.png |
| Pakrahmatmamat | 0.215 | 215000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/d/d9/Pakrahmatmamat.png |
| Los Tungtungtungcitos | 0.21 | 210000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/a/a0/Los_Tungtungtungcitos.png |
| Bulbito Bandito Traktorito | 0.205 | 205000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/5/55/Bulbito_Bandito_Traktorito.png |
| Ballerino Lololo | 0.2 | 200000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/c/c9/Ballerinolololo.png |
| Koala Parabala | 0.2 | 200000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/d/dd/Koala_Parabala.png |
| Pineaplino | 0.2 | 200000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/a/a0/Pineaplino.png |
| Las Capuchinas | 0.185 | 185000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/e/e7/Las_Capuchinas.png |
| Vampi Ribbitini | 0.185 | 185000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/c/ca/Vampi_Ribbitini.png |
| Sundrilla Sundae | 0.18 | 180000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/4/4c/SundaeDrilla.png |
| Trippi Troppi Troppa Trippa | 0.175 | 175000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/a/a6/Trippi_Troppi_Troppa_Trippa.png |
| Gattito Tacoto | 0.165 | 165000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/8c/Gattito_Tacoto.png |
| Divino Platypio | 0.16 | 160000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/1/16/Divino_Platypio.png |
| Los Chihuaninis | 0.16 | 160000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/0/01/Los_Chihuaninis.png |
| Capi Taco | 0.155 | 155000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/a/ac/Capi_Taco.png |
| Jacko Jack Jack | 0.15 | 150000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/1/1c/Jacko_Jack_Jack.png |
| Trenostruzzo Turbo 3000 | 0.15 | 150000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/3/30/Trenostruzzo_Turbo_3000.png |
| Urubini Flamenguini | 0.15 | 150000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/d/d3/Urubini_Flamenguini.png |
| Extinct Ballerina | 0.125 | 125000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/b/bf/ExtinctBallerina.png |
| Vampira Cappucina | 0.125 | 125000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/8f/Vampira_Cappucina.png |
| Orcalero Orcala | 0.1 | 100000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/d/d4/Orcalero_Orcala.png |
| Tralalita Tralala | 0.1 | 100000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/f/f7/Default_Tralalita_Tralala.png |
| Tukanno Bananno | 0.1 | 100000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/87/Tukanno_Bananno.png |
| Alessio | 0.085 | 85000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/9/90/Alessio.png |
| Odin Din Din Dun | 0.075 | 75000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/c/c5/Odin_Din_Din_Dun.png |
| Statutino Libertino | 0.075 | 75000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/5/5e/Default_Statutino_Libertino.png |
| Tipi Topi Taco | 0.075 | 75000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/7/72/Tipi_Topi_Taco.png |
| Unclito Samito | 0.075 | 75000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/4/45/Unclito_Samito.png |
| Espresso Signora | 0.07 | 70000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/4/48/Espresso_Signora.png |
| Money Money Man | 0.065 | 65000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/e/e3/Money_Money_Man.png |
| Tigroligre Frutonni | 0.06 | 60000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/d/da/Default_Tigroligre_Frutonni.png |
| Los Crocodillitos | 0.055 | 55000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/9/95/LosCrocodillitos.png |
| Tralalero Tralala | 0.05 | 50000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/9/9b/Tralalero_Tralala.png |
| Chihuanini Taconini | 0.045 | 45000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/83/Chihuanini_Taconini.webp |
| Gattatino Neonino | 0.035 | 35000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/f/fd/Gattatino_Neonino.png |
| Gattatino Nyanino | 0.035 | 35000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/8/8e/Gattatino_Nyanino.png |
| Girafa Celestre | 0.02 | 20000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/3/3c/Girafa_Celestre.png |
| Cocofanto Elefanto | 0.019 | 19000 | Brainrot God | https://static.wikia.nocookie.net/stealabr/images/d/d9/Cocofanto.png |
| Tic Tic Ribbit | 0.01875 | 18750 | Mythic | https://static.wikia.nocookie.net/stealabr/images/5/53/TicTicRibbit.png |
| Bucketoro | 0.01825 | 18250 | Mythic | https://static.wikia.nocookie.net/stealabr/images/5/52/Bucket.png |
| Berenjello Angello | 0.018 | 18000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/2/2b/Berenjello_Angello.png |
| Frostino Vampiro | 0.0175 | 17500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/0/0c/Frostino_Vampiro.png |
| Fizzy Soda | 0.01725 | 17250 | Mythic | https://static.wikia.nocookie.net/stealabr/images/f/f3/Fizzy_Soda.png |
| Tree Tree Tree Sahur | 0.017 | 17000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/3/35/TreeTreeTreeSahur.png |
| Bananito Bandito | 0.0165 | 16500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/d/d3/Bananito_Bandito_New.png |
| Jacko Spaventosa | 0.01625 | 16250 | Mythic | https://static.wikia.nocookie.net/stealabr/images/4/43/Jacko_Spaventosa.png |
| Toiletto Focaccino | 0.016 | 16000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/b/b0/Toiletto_Focaccino.png |
| Centrucci Nuclucci | 0.0155 | 15500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/6/6e/Centrucci_Nuclucci.png |
| Carrotini Brainini | 0.015 | 15000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/9/93/Carrotini_Brainini.png |
| Cocoteddy | 0.015 | 15000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/2/28/Cocoteddy.png |
| Harpuccino | 0.014 | 14000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/5/55/Harpuccino.png |
| Bee Loco | 0.0135 | 13500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/4/41/Bee_Loco.png |
| Carloo | 0.0135 | 13500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/a/ad/Mateo_fish.png |
| Cachorrito Melonito | 0.013 | 13000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/e/ec/Cachorrito_Melonito.png |
| Spongini Quackini | 0.013 | 13000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/e/ec/Spongini_Quackini.png |
| Los Noobinis | 0.0125 | 12500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/1/13/Los_Noobinis.png |
| Jingle Jingle Sahur | 0.01225 | 12250 | Mythic | https://static.wikia.nocookie.net/stealabr/images/0/06/JingleJingleSahur.png |
| Tracoducotulu Delapeladustuz | 0.012 | 12000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/b/b9/Tracoducotulu_Delapeladustuz.png |
| Magi Ribbitini | 0.0115 | 11500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/4/40/Magi_Ribbitini.png |
| Rhino Helicopterino | 0.011 | 11000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/1/10/Rhino_Helicopterino.png |
| Te Te Te Sahur | 0.0095 | 9500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/3/37/Te_Te_Te_Sahur.png |
| Ganganzelli Trulala | 0.009 | 9000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/b/b4/Ganganzelli_Trulala.png |
| Lerulerulerule | 0.00875 | 8750 | Mythic | https://static.wikia.nocookie.net/stealabr/images/5/55/Image-removebg-preview_%287%29.png |
| Tob Tobi Tobi | 0.0085 | 8500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/b/b0/Tob_Tobi_Tobi.png |
| Gorillo Watermelondrillo | 0.008 | 8000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/0/0d/Gorillo_Watermelondrillo.png |
| Stoppo Luminino | 0.008 | 8000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/b/b6/Stoppo_Luminino.png |
| Gorillo Subwoofero | 0.0077 | 7700 | Secret | — |
| Cavallo Virtuoso | 0.0075 | 7500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/c/ca/Cavallo_Virtuoso.png |
| Avocadorilla | 0.007 | 7000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/8/85/Avocadorilla.png |
| Tigrilini Watermelini | 0.0065 | 6500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/5/59/Tigrilini_Watermelini1.png |
| Zibra Zubra Zibralini | 0.006 | 6000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/f/fc/Zibra_Zubra_Zibralini.png |
| Bombombini Gusini | 0.005 | 5000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/e/e0/Bombombini_Gusini.png |
| Spioniro Golubiro | 0.0035 | 3500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/4/40/Weed.png |
| Brutto Gialutto | 0.003 | 3000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/6/64/Brutto_Gialutto_New.png |
| Bombardiro Crocodilo | 0.0025 | 2500 | Mythic | https://static.wikia.nocookie.net/stealabr/images/8/88/Bombardiro_Crocodilo.png |
| Rhino Toasterino | 0.00215 | 2150 | Mythic | https://static.wikia.nocookie.net/stealabr/images/7/76/Rhino_Toasterino.png |
| Orangutini Ananassini | 0.0021 | 2100 | Mythic | https://static.wikia.nocookie.net/stealabr/images/a/a7/Orangutini_Ananassini.png |
| Frigo Camelo | 0.002 | 2000 | Mythic | https://static.wikia.nocookie.net/stealabr/images/f/ff/Frigo_Camelo.png |
| Seraphino Gruyero | 0.0019 | 1900 | Legendary | https://static.wikia.nocookie.net/stealabr/images/6/64/Divine_Starfish.png |
| Buho de Fuego | 0.00185 | 1850 | Legendary | https://static.wikia.nocookie.net/stealabr/images/9/99/Buho_De_Fuego.png |
| Electro Quacko | 0.00185 | 1850 | Legendary | https://static.wikia.nocookie.net/stealabr/images/4/40/Electro_Quacko.png |
| Sealo Regalo | 0.001825 | 1825 | Legendary | https://static.wikia.nocookie.net/stealabr/images/a/a2/Sealo_Regalo.png |
| Sigma Girl | 0.0018 | 1800 | Legendary | https://static.wikia.nocookie.net/stealabr/images/2/2a/Sigma_Girl.png |
| Puffaball | 0.0015 | 1500 | Legendary | https://static.wikia.nocookie.net/stealabr/images/f/fb/Puffaball.png |
| Chocco Bunny | 0.0014 | 1400 | Legendary | https://static.wikia.nocookie.net/stealabr/images/6/66/Chocco_Bunny.png |
| Buho del Cielo | 0.00135 | 1350 | Legendary | https://static.wikia.nocookie.net/stealabr/images/8/8c/Buho_del_Cielo.png |
| Sigma Boy | 0.00135 | 1350 | Legendary | https://static.wikia.nocookie.net/stealabr/images/1/1d/Sigma_Boy.png |
| Pi Pi Watermelon | 0.0013 | 1300 | Legendary | https://static.wikia.nocookie.net/stealabr/images/9/96/Pi_pi_watermelon.png |
| Quackula | 0.001275 | 1275 | Legendary | https://static.wikia.nocookie.net/stealabr/images/2/23/Quackula.png |
| Pandaccini Bananini | 0.00125 | 1250 | Legendary | https://static.wikia.nocookie.net/stealabr/images/0/03/Pandaccini_Bananini.png |
| Bandito Axolito | 0.001225 | 1225 | Legendary | https://static.wikia.nocookie.net/stealabr/images/e/eb/Bandito_Axolito.png |
| Cocosini Mama | 0.0012 | 1200 | Legendary | https://static.wikia.nocookie.net/stealabr/images/c/ca/Cocosini_Mama.png |
| Strawberrelli Flamingelli | 0.00115 | 1150 | Legendary | https://static.wikia.nocookie.net/stealabr/images/2/21/Strawberrelli_Flamingelli.png |
| Pipi Potato | 0.0011 | 1100 | Legendary | https://static.wikia.nocookie.net/stealabr/images/1/15/Pipi_Potato.png |
| Caramello Filtrello | 0.00105 | 1050 | Legendary | https://static.wikia.nocookie.net/stealabr/images/d/da/Caramello_Filtrello.png |
| Blueberrinni Octopusini | 0.001 | 1000 | Legendary | https://static.wikia.nocookie.net/stealabr/images/8/81/Blueberrinni_Octopusini.png |
| Clickerino Crabo | 0.001 | 1000 | Legendary | https://static.wikia.nocookie.net/stealabr/images/9/9f/Clicker_Crabo.png |
| Quivioli Ameleonni | 0.0009 | 900 | Legendary | https://static.wikia.nocookie.net/stealabr/images/c/cd/Quivioli_Ameleonni.png |
| Glorbo Fruttodrillo | 0.00075 | 750 | Legendary | https://static.wikia.nocookie.net/stealabr/images/6/60/Glorbo_Fruttodrillo.png |
| Lionel Cactuseli | 0.00065 | 650 | Legendary | https://static.wikia.nocookie.net/stealabr/images/4/44/Lionel_Cactuseli.png |
| Chef Crabracadabra | 0.0006 | 600 | Legendary | https://static.wikia.nocookie.net/stealabr/images/2/26/Chef_Crabracadabra.png |
| Ballerina Cappuccina | 0.0005 | 500 | Legendary | https://static.wikia.nocookie.net/stealabr/images/6/6c/Ballerina_Cappuccina.png |
| Mummio Rappitto | 0.000325 | 325 | Epic | https://static.wikia.nocookie.net/stealabr/images/b/b2/Mummio_Rappitto.png |
| Chimpanzini Bananini | 0.0003 | 300 | Legendary | https://static.wikia.nocookie.net/stealabr/images/0/0b/Default_Chimpanzini_Bananini.png |
| Penguino Cocosino | 0.0003 | 300 | Epic | https://static.wikia.nocookie.net/stealabr/images/6/6a/Penguino_Cocosino.png |
| Wombo Rollo | 0.000275 | 275 | Epic | https://static.wikia.nocookie.net/stealabr/images/7/74/Wombo_Rollo.png |
| Penguin Tree | 0.00027 | 270 | Epic | https://static.wikia.nocookie.net/stealabr/images/8/88/PenguinTree.png |
| Doi Doi Do | 0.00026 | 260 | Epic | https://static.wikia.nocookie.net/stealabr/images/8/83/DoiDoi.png |
| Gato Celesto | 0.00025 | 250 | Epic | https://static.wikia.nocookie.net/stealabr/images/a/a9/Gato_Celesto.png |
| Salamino Penguino | 0.00025 | 250 | Epic | https://static.wikia.nocookie.net/stealabr/images/f/f4/Salamino_Penguino.png |
| Frogato Pirato | 0.00024 | 240 | Epic | https://static.wikia.nocookie.net/stealabr/images/c/cc/Bigfrog.png |
| Mangolini Parrocini | 0.000235 | 235 | Epic | https://static.wikia.nocookie.net/stealabr/images/9/94/Mangolini_Parrocini.png |
| Penguino Pumpkino | 0.000235 | 235 | Epic | https://static.wikia.nocookie.net/stealabr/images/a/a0/Penguino_Pumpkino.png |
| Avocadini Guffo | 0.000225 | 225 | Epic | https://static.wikia.nocookie.net/stealabr/images/7/74/Avocadini_Guffo_Default.png |
| Ti Ti Ti Sahur | 0.000225 | 225 | Epic | https://static.wikia.nocookie.net/stealabr/images/a/a8/Ti_Ti_Ti_Sahur.png |
| Burbaloni Loliloli | 0.0002 | 200 | Legendary | https://static.wikia.nocookie.net/stealabr/images/c/c6/Burbaloni_Loliloli.png |
| Brri Brri Bicus Dicus Bombicus | 0.000175 | 175 | Epic | https://static.wikia.nocookie.net/stealabr/images/4/4e/Berry_berry_bicus_dickus.png |
| Perochello Lemonchello | 0.00016 | 160 | Epic | https://static.wikia.nocookie.net/stealabr/images/1/13/Perochello_Lemonchello.png |
| Bananita Dolphinita | 0.00015 | 150 | Epic | https://static.wikia.nocookie.net/stealabr/images/e/e4/Bananita_Dolphinita.png |
| Malame Amarele | 0.00014 | 140 | Epic | https://static.wikia.nocookie.net/stealabr/images/6/6c/Malame_Amarele.png |
| Bambini Crostini | 0.000135 | 135 | Epic | https://static.wikia.nocookie.net/stealabr/images/9/90/Bambini_Crostini.png |
| Trulimero Trulicina | 0.000125 | 125 | Epic | https://static.wikia.nocookie.net/stealabr/images/d/d3/Trulimero_Trulicina.png |
| Avocadini Antilopini | 0.000115 | 115 | Epic | https://static.wikia.nocookie.net/stealabr/images/1/1a/Avocadini_Antilopini.png |
| Brr Brr Patapim | 0.0001 | 100 | Epic | https://static.wikia.nocookie.net/stealabr/images/6/6d/Lil_wayne.png |
| Cappuccino Assassino | 0.000075 | 75 | Epic | https://static.wikia.nocookie.net/stealabr/images/4/4e/Cappuccino_Assassino.png |
| Pinealotto Fruttarino | 0.000075 | 75 | Rare | https://static.wikia.nocookie.net/stealabr/images/b/ba/Pintealotto.png |
| Pengolino Nuvoletto | 0.000072 | 72 | Rare | https://static.wikia.nocookie.net/stealabr/images/e/ec/Pengolino_Nuvoletto.png |
| Pipi Avocado | 0.00007 | 70 | Rare | https://static.wikia.nocookie.net/stealabr/images/9/91/Pipi_Avocado.png |
| Frogo Elfo | 0.000067 | 67 | Rare | https://static.wikia.nocookie.net/stealabr/images/2/2d/Frogo_Elfo.png |
| Tric Trac Baraboom | 0.000065 | 65 | Rare | https://static.wikia.nocookie.net/stealabr/images/5/5a/Tric-Trac-Baraboom-5.png |
| Cupcake Koala | 0.00006 | 60 | Rare | https://static.wikia.nocookie.net/stealabr/images/5/58/Cupcake_Koala.png |
| Ta Ta Ta Ta Sahur | 0.000055 | 55 | Rare | https://static.wikia.nocookie.net/stealabr/images/e/e2/Ta_Ta_Ta_Ta_Sahur.png |
| Cacto Hipopotamo | 0.00005 | 50 | Rare | https://static.wikia.nocookie.net/stealabr/images/b/bf/Cacto_Hipopotamo.png |
| Boneca Ambalabu | 0.00004 | 40 | Rare | https://static.wikia.nocookie.net/stealabr/images/9/9c/Boneca_Ambalabu.png |
| Bandito Bobritto | 0.000035 | 35 | Rare | https://static.wikia.nocookie.net/stealabr/images/7/7e/Oi_Oi_Oi.png |
| Gangster Footera | 0.00003 | 30 | Rare | https://static.wikia.nocookie.net/stealabr/images/7/73/Gangster_Footera.png |
| Trippi Troppi | 0.000015 | 15 | Rare | https://static.wikia.nocookie.net/stealabr/images/f/f0/Trippi_Troppi.png |
| Holy Arepa | 0.000014 | 14 | Common | https://static.wikia.nocookie.net/stealabr/images/c/c3/Holy_Arepa.png |
| Pipi Corni | 0.000014 | 14 | Common | https://static.wikia.nocookie.net/stealabr/images/5/53/PipiCorni.png |
| Pipi Kiwi | 0.000013 | 13 | Common | https://static.wikia.nocookie.net/stealabr/images/9/92/Pipi_Kiwi.png |
| Tartaragno | 0.000013 | 13 | Common | https://static.wikia.nocookie.net/stealabr/images/d/de/Tartaragnoo.png |
| Raccooni Jandelini | 0.000012 | 12 | Common | https://static.wikia.nocookie.net/stealabr/images/c/c0/Raccooni_Jandelini.png |
| Noobini Santanini | 0.000011 | 11 | Common | https://static.wikia.nocookie.net/stealabr/images/e/ee/Noobini_Santanini.png |
| Svinina Bombardino | 0.00001 | 10 | Common | https://static.wikia.nocookie.net/stealabr/images/4/45/Svinina_Bombardino.png |
| Talpa Di Fero | 0.000009 | 9 | Common | https://static.wikia.nocookie.net/stealabr/images/b/b1/Talpa_Di_Fero.png |
| Fluriflura | 0.000007 | 7 | Common | https://static.wikia.nocookie.net/stealabr/images/7/77/Fluriflura.png |
| Tim Cheese | 0.000005 | 5 | Common | https://static.wikia.nocookie.net/stealabr/images/1/11/Tim_Cheese.png |
| Lirilì Larilà | 0.000003 | 3 | Common | https://static.wikia.nocookie.net/stealabr/images/0/0f/Liril%C3%AC_Laril%C3%A0.png |
| Noobini Pizzanini | 0.000001 | 1 | Common | https://static.wikia.nocookie.net/stealabr/images/8/85/New_Noobini_Pizzanini.png |
| Coffin Tung Tung Tung Sahur | 0 | 0 | Secret | https://static.wikia.nocookie.net/stealabr/images/2/20/Coffin_Tung_Tung_Tung_Sahur.png |
| Gold Elf | 0 | 0 | Secret | https://static.wikia.nocookie.net/stealabr/images/0/0b/GoldElfBackground.png |
| Wheelchair Granny | 0 | 0 | Secret | https://static.wikia.nocookie.net/stealabr/images/a/a2/Wheelchair_Granny.png |

### Base skins

| Name | Icon URL |
|---|---|
| Rose | /__l5e/assets-v1/321025ba-e900-4879-92db-277dce5221c4/rose.png |
| Gingerbread | /__l5e/assets-v1/a8d0ba6f-758c-40ea-b714-022cfd9dd2c7/gingerbread.png |
| Halloween | /__l5e/assets-v1/0d927c00-f24c-4a7d-8004-fd70cd36f6d6/halloween.png |
| Christmas | /__l5e/assets-v1/c31880ff-b5c9-487f-9961-af832380ee62/christmas.png |
| Bunny Basket | /__l5e/assets-v1/e70d186f-dffb-4888-8dcd-208b91ae6b99/bunny-basket.png |
| Summer | /__l5e/assets-v1/b4a13cf9-4122-4fea-a358-bad371190cb3/summer.png |
| Pot of Gold | /__l5e/assets-v1/57366676-8444-4351-86c3-2cd307553686/pot-of-gold.png |
| Taco | /__l5e/assets-v1/9e277f3d-06b9-4c95-938a-d3f8a9b8b811/taco.png |
| Octo | /__l5e/assets-v1/a2e6a9e4-22f1-45dc-bbbc-eb838ec2bf71/octo.png |
| Valentines | /__l5e/assets-v1/171e2651-3aa9-4b2d-93cf-6b304455d524/valentines.png |
| Easter | /__l5e/assets-v1/8770dc9c-c32f-46e5-9b8b-7b7d8d984195/easter.png |
| Lucky | /__l5e/assets-v1/50d043ac-d7d6-4785-b20b-1acb82fa20be/lucky.png |
| Aquatic | /__l5e/assets-v1/694769b2-700f-4cde-8828-23acdbb84b36/aquatic.png |
| Tralala | /__l5e/assets-v1/980d89c2-dea2-4bf3-be6a-1c7abb447df9/tralala.png |
| Bee Emperor | /__l5e/assets-v1/a33fb008-3bb2-4c4a-9086-398bbcb1cdb7/bee-emperor.png |
| Honey Bee Base | /__l5e/assets-v1/a07997d3-d9f9-4da1-b410-d82cefa3c746/honey-bee-base.png |

### Gears

| Name | Icon URL |
|---|---|
| Santa's Sleigh | /__l5e/assets-v1/2bcd536b-5f86-46f8-b1eb-884d198f6830/santas-sleigh.png |
| Cupid's Wings | /__l5e/assets-v1/c0a1aae8-73ef-403f-aa7f-d71acd028ad2/cupids-wings.png |
| Witch's Broom | /__l5e/assets-v1/ff3a5fdd-7f66-4428-93f9-8fde8942b713/witchs-broom.png |
| Waverider | /__l5e/assets-v1/28cf394d-b51c-4bb6-81dc-78f0920d0178/waverider.png |
| Yin Yang Slap | /__l5e/assets-v1/537a066a-c960-4e26-b7a5-e3374750349a/yin-yang-slap.png |
| Cursed Slap | /__l5e/assets-v1/f98513d3-ac16-4baf-99af-0827541ec55c/cursed-slap.png |
| Cyber Slap | /__l5e/assets-v1/74b21c39-add5-46cd-836d-b89862a15a88/cyber-slap.png |
| Divine Slap | /__l5e/assets-v1/0e050cdf-262f-4637-aaca-93711bee16aa/divine-slap.png |
| Bloodmoon Slap | /__l5e/assets-v1/bec3aeff-ff97-4d04-943d-955654cd3b6d/bloodmoon-slap.png |
| Radioactive Slap | /__l5e/assets-v1/8979bff8-a0db-478d-9c3c-1d04366f76e7/radioactive-slap.png |
| Rainbow Slap | /__l5e/assets-v1/fef68489-e623-4bad-90d1-ddbd56514973/rainbow-slap.png |
| Rainbow Hammer | /__l5e/assets-v1/59ba0c82-64e4-4dfe-ba0b-82c86fa74835/rainbow-hammer.png |
| Bloodmoon Hammer | /__l5e/assets-v1/c8020b12-0ee7-42dd-8691-e3dcc8b7c56a/bloodmoon-hammer.png |
| Radioactive Airstrike | /__l5e/assets-v1/a9e9b95d-792c-4847-a9f7-8a89ed5a2602/radioactive-airstrike.png |
| Yin Yang Lamp | /__l5e/assets-v1/31fbf214-2031-4613-90b1-26210c694784/yin-yang-lamp.png |
| Demon's Head | /__l5e/assets-v1/e0f31502-84be-4cb1-a527-b1c5e8c5233f/demons-head.png |
| Lava Slap | /__l5e/assets-v1/a7988135-cc9c-4617-8f0c-506cb695c51c/lava-slap.png |
| Lava Blaster | /__l5e/assets-v1/1a8166c5-0757-4908-9bf8-939ddbcd0ac8/lava-blaster.png |
| Alien Slap | /__l5e/assets-v1/167822c8-b77c-43cb-b9bd-a0d16fed0c06/alien-slap.png |
| Blackhole Bomb | /__l5e/assets-v1/3a6477bc-b58d-42d9-be34-1ca7d084de09/blackhole-bomb.png |
| Candy Sentry | /__l5e/assets-v1/f3744f7d-161b-45ff-82d3-67bf6f1e403e/candy-sentry.webp |
| Phantom Slap | /__l5e/assets-v1/f58eb65e-34e5-4612-8629-7ece8f606139/phantom-slap.png |

### Prior proposed additions — presence in current effective catalog

| Name | Present |
|---|---|
| Nacho Bros | No |
| Noobini Bros | No |
| Papafrito | No |
| Puffin Muffin | No |
| Sammyni Bros | No |
| Scary Bros | No |
| Scorpi Bros | No |
| Spinny Bros | No |
| Tang Bros | No |
| Tic Bros | No |
| Timmy Bros | No |

## Appendix D. All local assets and public references

```json
[
  {
    "file": "src/assets/arctic-aurora-bg.jpg",
    "bytes": 188256,
    "reference_only": false,
    "url_resolution": "Vite-bundled asset; absolute URL not independently inspected"
  },
  {
    "file": "src/assets/base-skins/aquatic.png.asset.json",
    "filename": "aquatic.png",
    "url": "/__l5e/assets-v1/694769b2-700f-4cde-8828-23acdbb84b36/aquatic.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/694769b2-700f-4cde-8828-23acdbb84b36/aquatic.png",
    "content_type": "image/png",
    "media_bytes": 358590,
    "created_at": "2026-09-19T01:46:39Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/bee-emperor.png.asset.json",
    "filename": "bee-emperor.png",
    "url": "/__l5e/assets-v1/a33fb008-3bb2-4c4a-9086-398bbcb1cdb7/bee-emperor.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/a33fb008-3bb2-4c4a-9086-398bbcb1cdb7/bee-emperor.png",
    "content_type": "image/png",
    "media_bytes": 161156,
    "created_at": "2026-09-19T01:46:46Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/bunny-basket.png.asset.json",
    "filename": "bunny-basket.png",
    "url": "/__l5e/assets-v1/e70d186f-dffb-4888-8dcd-208b91ae6b99/bunny-basket.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/e70d186f-dffb-4888-8dcd-208b91ae6b99/bunny-basket.png",
    "content_type": "image/png",
    "media_bytes": 273387,
    "created_at": "2026-09-19T01:46:10Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/christmas.png.asset.json",
    "filename": "christmas.png",
    "url": "/__l5e/assets-v1/c31880ff-b5c9-487f-9961-af832380ee62/christmas.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/c31880ff-b5c9-487f-9961-af832380ee62/christmas.png",
    "content_type": "image/png",
    "media_bytes": 486390,
    "created_at": "2026-09-19T01:46:06Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/easter.png.asset.json",
    "filename": "easter.png",
    "url": "/__l5e/assets-v1/8770dc9c-c32f-46e5-9b8b-7b7d8d984195/easter.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/8770dc9c-c32f-46e5-9b8b-7b7d8d984195/easter.png",
    "content_type": "image/png",
    "media_bytes": 373767,
    "created_at": "2026-09-19T01:46:32Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/gingerbread.png.asset.json",
    "filename": "gingerbread.png",
    "url": "/__l5e/assets-v1/a8d0ba6f-758c-40ea-b714-022cfd9dd2c7/gingerbread.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/a8d0ba6f-758c-40ea-b714-022cfd9dd2c7/gingerbread.png",
    "content_type": "image/png",
    "media_bytes": 355577,
    "created_at": "2026-09-19T01:45:58Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/halloween.png.asset.json",
    "filename": "halloween.png",
    "url": "/__l5e/assets-v1/0d927c00-f24c-4a7d-8004-fd70cd36f6d6/halloween.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/0d927c00-f24c-4a7d-8004-fd70cd36f6d6/halloween.png",
    "content_type": "image/png",
    "media_bytes": 313459,
    "created_at": "2026-09-19T01:46:02Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/honey-bee-base.png.asset.json",
    "filename": "honey-bee-base.png",
    "url": "/__l5e/assets-v1/a07997d3-d9f9-4da1-b410-d82cefa3c746/honey-bee-base.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/a07997d3-d9f9-4da1-b410-d82cefa3c746/honey-bee-base.png",
    "content_type": "image/png",
    "media_bytes": 68583,
    "created_at": "2026-09-19T01:46:50Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/lucky.png.asset.json",
    "filename": "lucky.png",
    "url": "/__l5e/assets-v1/50d043ac-d7d6-4785-b20b-1acb82fa20be/lucky.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/50d043ac-d7d6-4785-b20b-1acb82fa20be/lucky.png",
    "content_type": "image/png",
    "media_bytes": 323417,
    "created_at": "2026-09-19T01:46:36Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/octo.png.asset.json",
    "filename": "octo.png",
    "url": "/__l5e/assets-v1/a2e6a9e4-22f1-45dc-bbbc-eb838ec2bf71/octo.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/a2e6a9e4-22f1-45dc-bbbc-eb838ec2bf71/octo.png",
    "content_type": "image/png",
    "media_bytes": 367034,
    "created_at": "2026-09-19T01:46:26Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/pot-of-gold.png.asset.json",
    "filename": "pot-of-gold.png",
    "url": "/__l5e/assets-v1/57366676-8444-4351-86c3-2cd307553686/pot-of-gold.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/57366676-8444-4351-86c3-2cd307553686/pot-of-gold.png",
    "content_type": "image/png",
    "media_bytes": 393042,
    "created_at": "2026-09-19T01:46:18Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/rose.png.asset.json",
    "filename": "rose.png",
    "url": "/__l5e/assets-v1/321025ba-e900-4879-92db-277dce5221c4/rose.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/321025ba-e900-4879-92db-277dce5221c4/rose.png",
    "content_type": "image/png",
    "media_bytes": 427074,
    "created_at": "2026-09-19T01:45:55Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/summer.png.asset.json",
    "filename": "summer.png",
    "url": "/__l5e/assets-v1/b4a13cf9-4122-4fea-a358-bad371190cb3/summer.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/b4a13cf9-4122-4fea-a358-bad371190cb3/summer.png",
    "content_type": "image/png",
    "media_bytes": 379211,
    "created_at": "2026-09-19T01:46:15Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/taco.png.asset.json",
    "filename": "taco.png",
    "url": "/__l5e/assets-v1/9e277f3d-06b9-4c95-938a-d3f8a9b8b811/taco.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/9e277f3d-06b9-4c95-938a-d3f8a9b8b811/taco.png",
    "content_type": "image/png",
    "media_bytes": 395463,
    "created_at": "2026-09-19T01:46:22Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/tralala.png.asset.json",
    "filename": "tralala.png",
    "url": "/__l5e/assets-v1/980d89c2-dea2-4bf3-be6a-1c7abb447df9/tralala.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/980d89c2-dea2-4bf3-be6a-1c7abb447df9/tralala.png",
    "content_type": "image/png",
    "media_bytes": 269319,
    "created_at": "2026-09-19T01:46:43Z",
    "reference_only": true
  },
  {
    "file": "src/assets/base-skins/valentines.png.asset.json",
    "filename": "valentines.png",
    "url": "/__l5e/assets-v1/171e2651-3aa9-4b2d-93cf-6b304455d524/valentines.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/171e2651-3aa9-4b2d-93cf-6b304455d524/valentines.png",
    "content_type": "image/png",
    "media_bytes": 337751,
    "created_at": "2026-09-19T01:46:29Z",
    "reference_only": true
  },
  {
    "file": "src/assets/credits-bg.mp4.asset.json",
    "filename": "credits-bg.mp4",
    "url": "/__l5e/assets-v1/da89a366-8684-4a0e-aea6-d91f5f9a26f4/credits-bg.mp4",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/da89a366-8684-4a0e-aea6-d91f5f9a26f4/credits-bg.mp4",
    "content_type": "video/mp4",
    "media_bytes": 10938066,
    "created_at": "2026-11-03T19:31:07Z",
    "reference_only": true
  },
  {
    "file": "src/assets/crimson-bg.jpg",
    "bytes": 187152,
    "reference_only": false,
    "url_resolution": "Vite-bundled asset; absolute URL not independently inspected"
  },
  {
    "file": "src/assets/gears/alien-slap.png.asset.json",
    "filename": "alien-slap.png",
    "url": "/__l5e/assets-v1/167822c8-b77c-43cb-b9bd-a0d16fed0c06/alien-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/167822c8-b77c-43cb-b9bd-a0d16fed0c06/alien-slap.png",
    "content_type": "image/png",
    "media_bytes": 60943,
    "created_at": "2026-09-19T01:51:08Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/blackhole-bomb.png.asset.json",
    "filename": "blackhole-bomb.png",
    "url": "/__l5e/assets-v1/3a6477bc-b58d-42d9-be34-1ca7d084de09/blackhole-bomb.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/3a6477bc-b58d-42d9-be34-1ca7d084de09/blackhole-bomb.png",
    "content_type": "image/png",
    "media_bytes": 51606,
    "created_at": "2026-09-19T01:51:11Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/bloodmoon-hammer.png.asset.json",
    "filename": "bloodmoon-hammer.png",
    "url": "/__l5e/assets-v1/c8020b12-0ee7-42dd-8691-e3dcc8b7c56a/bloodmoon-hammer.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/c8020b12-0ee7-42dd-8691-e3dcc8b7c56a/bloodmoon-hammer.png",
    "content_type": "image/png",
    "media_bytes": 69968,
    "created_at": "2026-09-19T01:51:14Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/bloodmoon-slap.png.asset.json",
    "filename": "bloodmoon-slap.png",
    "url": "/__l5e/assets-v1/bec3aeff-ff97-4d04-943d-955654cd3b6d/bloodmoon-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/bec3aeff-ff97-4d04-943d-955654cd3b6d/bloodmoon-slap.png",
    "content_type": "image/png",
    "media_bytes": 78019,
    "created_at": "2026-09-19T01:51:17Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/candy-sentry.webp.asset.json",
    "filename": "candy-sentry.webp",
    "url": "/__l5e/assets-v1/f3744f7d-161b-45ff-82d3-67bf6f1e403e/candy-sentry.webp",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/f3744f7d-161b-45ff-82d3-67bf6f1e403e/candy-sentry.webp",
    "content_type": "image/png",
    "media_bytes": 42127,
    "created_at": "2026-09-19T01:51:19Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/cupids-wings.png.asset.json",
    "filename": "cupids-wings.png",
    "url": "/__l5e/assets-v1/c0a1aae8-73ef-403f-aa7f-d71acd028ad2/cupids-wings.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/c0a1aae8-73ef-403f-aa7f-d71acd028ad2/cupids-wings.png",
    "content_type": "image/png",
    "media_bytes": 31962,
    "created_at": "2026-09-19T01:51:22Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/cursed-slap.png.asset.json",
    "filename": "cursed-slap.png",
    "url": "/__l5e/assets-v1/f98513d3-ac16-4baf-99af-0827541ec55c/cursed-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/f98513d3-ac16-4baf-99af-0827541ec55c/cursed-slap.png",
    "content_type": "image/png",
    "media_bytes": 37634,
    "created_at": "2026-09-19T01:51:26Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/cyber-slap.png.asset.json",
    "filename": "cyber-slap.png",
    "url": "/__l5e/assets-v1/74b21c39-add5-46cd-836d-b89862a15a88/cyber-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/74b21c39-add5-46cd-836d-b89862a15a88/cyber-slap.png",
    "content_type": "image/png",
    "media_bytes": 47304,
    "created_at": "2026-09-19T01:51:28Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/demons-head.png.asset.json",
    "filename": "demons-head.png",
    "url": "/__l5e/assets-v1/e0f31502-84be-4cb1-a527-b1c5e8c5233f/demons-head.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/e0f31502-84be-4cb1-a527-b1c5e8c5233f/demons-head.png",
    "content_type": "image/png",
    "media_bytes": 54444,
    "created_at": "2026-09-19T01:51:30Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/divine-slap.png.asset.json",
    "filename": "divine-slap.png",
    "url": "/__l5e/assets-v1/0e050cdf-262f-4637-aaca-93711bee16aa/divine-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/0e050cdf-262f-4637-aaca-93711bee16aa/divine-slap.png",
    "content_type": "image/png",
    "media_bytes": 54629,
    "created_at": "2026-09-19T01:51:33Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/lava-blaster.png.asset.json",
    "filename": "lava-blaster.png",
    "url": "/__l5e/assets-v1/1a8166c5-0757-4908-9bf8-939ddbcd0ac8/lava-blaster.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/1a8166c5-0757-4908-9bf8-939ddbcd0ac8/lava-blaster.png",
    "content_type": "image/png",
    "media_bytes": 49317,
    "created_at": "2026-09-19T01:51:36Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/lava-slap.png.asset.json",
    "filename": "lava-slap.png",
    "url": "/__l5e/assets-v1/a7988135-cc9c-4617-8f0c-506cb695c51c/lava-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/a7988135-cc9c-4617-8f0c-506cb695c51c/lava-slap.png",
    "content_type": "image/png",
    "media_bytes": 109854,
    "created_at": "2026-09-19T01:51:38Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/phantom-slap.png.asset.json",
    "filename": "phantom-slap.png",
    "url": "/__l5e/assets-v1/f58eb65e-34e5-4612-8629-7ece8f606139/phantom-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/f58eb65e-34e5-4612-8629-7ece8f606139/phantom-slap.png",
    "content_type": "image/png",
    "media_bytes": 21184,
    "created_at": "2026-09-19T01:51:40Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/radioactive-airstrike.png.asset.json",
    "filename": "radioactive-airstrike.png",
    "url": "/__l5e/assets-v1/a9e9b95d-792c-4847-a9f7-8a89ed5a2602/radioactive-airstrike.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/a9e9b95d-792c-4847-a9f7-8a89ed5a2602/radioactive-airstrike.png",
    "content_type": "image/png",
    "media_bytes": 25892,
    "created_at": "2026-09-19T01:51:42Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/radioactive-slap.png.asset.json",
    "filename": "radioactive-slap.png",
    "url": "/__l5e/assets-v1/8979bff8-a0db-478d-9c3c-1d04366f76e7/radioactive-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/8979bff8-a0db-478d-9c3c-1d04366f76e7/radioactive-slap.png",
    "content_type": "image/png",
    "media_bytes": 48660,
    "created_at": "2026-09-19T01:51:44Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/rainbow-hammer.png.asset.json",
    "filename": "rainbow-hammer.png",
    "url": "/__l5e/assets-v1/59ba0c82-64e4-4dfe-ba0b-82c86fa74835/rainbow-hammer.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/59ba0c82-64e4-4dfe-ba0b-82c86fa74835/rainbow-hammer.png",
    "content_type": "image/png",
    "media_bytes": 64521,
    "created_at": "2026-09-19T01:51:46Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/rainbow-slap.png.asset.json",
    "filename": "rainbow-slap.png",
    "url": "/__l5e/assets-v1/fef68489-e623-4bad-90d1-ddbd56514973/rainbow-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/fef68489-e623-4bad-90d1-ddbd56514973/rainbow-slap.png",
    "content_type": "image/png",
    "media_bytes": 74467,
    "created_at": "2026-09-19T01:51:49Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/santas-sleigh.png.asset.json",
    "filename": "santas-sleigh.png",
    "url": "/__l5e/assets-v1/2bcd536b-5f86-46f8-b1eb-884d198f6830/santas-sleigh.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/2bcd536b-5f86-46f8-b1eb-884d198f6830/santas-sleigh.png",
    "content_type": "image/png",
    "media_bytes": 63762,
    "created_at": "2026-09-19T01:51:51Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/waverider.png.asset.json",
    "filename": "waverider.png",
    "url": "/__l5e/assets-v1/28cf394d-b51c-4bb6-81dc-78f0920d0178/waverider.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/28cf394d-b51c-4bb6-81dc-78f0920d0178/waverider.png",
    "content_type": "image/png",
    "media_bytes": 32005,
    "created_at": "2026-09-19T01:51:53Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/witchs-broom.png.asset.json",
    "filename": "witchs-broom.png",
    "url": "/__l5e/assets-v1/ff3a5fdd-7f66-4428-93f9-8fde8942b713/witchs-broom.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/ff3a5fdd-7f66-4428-93f9-8fde8942b713/witchs-broom.png",
    "content_type": "image/png",
    "media_bytes": 19309,
    "created_at": "2026-09-19T01:51:56Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/yin-yang-lamp.png.asset.json",
    "filename": "yin-yang-lamp.png",
    "url": "/__l5e/assets-v1/31fbf214-2031-4613-90b1-26210c694784/yin-yang-lamp.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/31fbf214-2031-4613-90b1-26210c694784/yin-yang-lamp.png",
    "content_type": "image/png",
    "media_bytes": 38692,
    "created_at": "2026-09-19T01:51:58Z",
    "reference_only": true
  },
  {
    "file": "src/assets/gears/yin-yang-slap.png.asset.json",
    "filename": "yin-yang-slap.png",
    "url": "/__l5e/assets-v1/537a066a-c960-4e26-b7a5-e3374750349a/yin-yang-slap.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/537a066a-c960-4e26-b7a5-e3374750349a/yin-yang-slap.png",
    "content_type": "image/png",
    "media_bytes": 25992,
    "created_at": "2026-09-19T01:52:00Z",
    "reference_only": true
  },
  {
    "file": "src/assets/generation-tutorial.mov.asset.json",
    "filename": "generation-tutorial.mov",
    "url": "/__l5e/assets-v1/b432a06b-2f5f-4089-b08e-3abb6d94bb3d/generation-tutorial.mov",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/b432a06b-2f5f-4089-b08e-3abb6d94bb3d/generation-tutorial.mov",
    "content_type": "video/quicktime",
    "media_bytes": 9804574,
    "created_at": "2026-06-10T18:41:17Z",
    "reference_only": true
  },
  {
    "file": "src/assets/headless_horseman.png.asset.json",
    "filename": "headless_horseman.png",
    "url": "/__l5e/assets-v1/bf4dff9f-2f2c-4f98-97c9-2d91079ef336/headless_horseman.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/bf4dff9f-2f2c-4f98-97c9-2d91079ef336/headless_horseman.png",
    "content_type": "image/png",
    "media_bytes": 12694,
    "created_at": "2026-08-09T01:41:15Z",
    "reference_only": true
  },
  {
    "file": "src/assets/headless_horseman.webp.asset.json",
    "filename": "headless_horseman.webp",
    "url": "/__l5e/assets-v1/845bee18-4fdb-4d29-873a-dde75839c724/headless_horseman.webp",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/845bee18-4fdb-4d29-873a-dde75839c724/headless_horseman.webp",
    "content_type": "image/webp",
    "media_bytes": 34780,
    "created_at": "2026-09-19T22:34:44Z",
    "reference_only": true
  },
  {
    "file": "src/assets/hydra_serpent.png.asset.json",
    "filename": "hydra_serpent.png",
    "url": "/__l5e/assets-v1/3f330a93-0394-448f-9744-a6bf38df7366/hydra_serpent.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/3f330a93-0394-448f-9744-a6bf38df7366/hydra_serpent.png",
    "content_type": "image/png",
    "media_bytes": 346333,
    "created_at": "2026-09-19T22:34:49Z",
    "reference_only": true
  },
  {
    "file": "src/assets/la_anniversary_grande.png.asset.json",
    "filename": "la_anniversary_grande.png",
    "url": "/__l5e/assets-v1/38be8e97-52a5-46e8-a957-cbbe552d0c9f/la_anniversary_grande.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/38be8e97-52a5-46e8-a957-cbbe552d0c9f/la_anniversary_grande.png",
    "content_type": "image/png",
    "media_bytes": 1269213,
    "created_at": "2026-09-19T22:34:52Z",
    "reference_only": true
  },
  {
    "file": "src/assets/los_chillis.png.asset.json",
    "filename": "los_chillis.png",
    "url": "/__l5e/assets-v1/5a07e65e-9501-445a-a9ca-ee94b1925374/los_chillis.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/5a07e65e-9501-445a-a9ca-ee94b1925374/los_chillis.png",
    "content_type": "image/png",
    "media_bytes": 1630048,
    "created_at": "2026-09-19T22:34:55Z",
    "reference_only": true
  },
  {
    "file": "src/assets/los_secret_combinasionas.png.asset.json",
    "filename": "los_secret_combinasionas.png",
    "url": "/__l5e/assets-v1/71e01fdb-c688-4686-a9da-66f61c577ead/los_secret_combinasionas.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/71e01fdb-c688-4686-a9da-66f61c577ead/los_secret_combinasionas.png",
    "content_type": "image/png",
    "media_bytes": 13676,
    "created_at": "2026-08-09T01:41:15Z",
    "reference_only": true
  },
  {
    "file": "src/assets/los_secret_combinasionas_fixed.png.asset.json",
    "filename": "los_secret_combinasionas.png",
    "url": "/__l5e/assets-v1/93111d8f-4f43-49d7-b52c-eeafab159e3e/los_secret_combinasionas.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/93111d8f-4f43-49d7-b52c-eeafab159e3e/los_secret_combinasionas.png",
    "content_type": "image/png",
    "media_bytes": 2162890,
    "created_at": "2026-09-19T22:34:57Z",
    "reference_only": true
  },
  {
    "file": "src/assets/moby_bros.png.asset.json",
    "filename": "moby_bros.png",
    "url": "/__l5e/assets-v1/1b4be37e-f4e1-4266-b2a8-a7639be5ed05/moby_bros.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/1b4be37e-f4e1-4266-b2a8-a7639be5ed05/moby_bros.png",
    "content_type": "image/png",
    "media_bytes": 170006,
    "created_at": "2026-08-09T01:41:15Z",
    "reference_only": true
  },
  {
    "file": "src/assets/moby_bros_fixed.png.asset.json",
    "filename": "moby_bros.png",
    "url": "/__l5e/assets-v1/5f069756-8ba4-45ea-b70f-257645f7cbc3/moby_bros.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/5f069756-8ba4-45ea-b70f-257645f7cbc3/moby_bros.png",
    "content_type": "image/png",
    "media_bytes": 1869747,
    "created_at": "2026-09-19T22:35:00Z",
    "reference_only": true
  },
  {
    "file": "src/assets/moon.png",
    "bytes": 1353325,
    "reference_only": false,
    "url_resolution": "Vite-bundled asset; absolute URL not independently inspected"
  },
  {
    "file": "src/assets/owner-avatar.webp.asset.json",
    "filename": "owner-avatar.webp",
    "url": "/__l5e/assets-v1/e089e3f1-31a8-42b4-85b8-823237fc3f60/owner-avatar.webp",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/e089e3f1-31a8-42b4-85b8-823237fc3f60/owner-avatar.webp",
    "content_type": "image/webp",
    "media_bytes": 48658,
    "created_at": "2026-11-03T19:31:11Z",
    "reference_only": true
  },
  {
    "file": "src/assets/pizza_and_ranch.png.asset.json",
    "filename": "pizza_and_ranch.png",
    "url": "/__l5e/assets-v1/c06b226d-93f2-475c-87d4-19cb6d15c334/pizza_and_ranch.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/c06b226d-93f2-475c-87d4-19cb6d15c334/pizza_and_ranch.png",
    "content_type": "image/png",
    "media_bytes": 19264,
    "created_at": "2026-08-09T01:41:15Z",
    "reference_only": true
  },
  {
    "file": "src/assets/pizza_and_ranch_fixed.png.asset.json",
    "filename": "pizza_and_ranch.png",
    "url": "/__l5e/assets-v1/abb81e79-dcfc-4c3e-8785-8fcdaa283052/pizza_and_ranch.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/abb81e79-dcfc-4c3e-8785-8fcdaa283052/pizza_and_ranch.png",
    "content_type": "image/png",
    "media_bytes": 3092411,
    "created_at": "2026-09-19T22:35:04Z",
    "reference_only": true
  },
  {
    "file": "src/assets/sammyni_fattini.png.asset.json",
    "filename": "sammyni_fattini.png",
    "url": "/__l5e/assets-v1/28bf50fc-6475-4c60-ad10-c33be12e905f/sammyni_fattini.png",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/28bf50fc-6475-4c60-ad10-c33be12e905f/sammyni_fattini.png",
    "content_type": "image/png",
    "media_bytes": 1568291,
    "created_at": "2026-09-19T22:35:07Z",
    "reference_only": true
  },
  {
    "file": "src/assets/signin-avatar.webp.asset.json",
    "filename": "signin-avatar.webp",
    "url": "/__l5e/assets-v1/37bc2075-1fb4-4390-b658-f54daab15611/signin-avatar.webp",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/37bc2075-1fb4-4390-b658-f54daab15611/signin-avatar.webp",
    "content_type": "image/webp",
    "media_bytes": 14440,
    "created_at": "2026-09-19T02:06:59Z",
    "reference_only": true
  },
  {
    "file": "src/assets/signin-bg.mp4.asset.json",
    "filename": "signin-bg.mp4",
    "url": "/__l5e/assets-v1/9e9f0ef9-8a08-4ad9-b4a2-b794908195c2/signin-bg.mp4",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/9e9f0ef9-8a08-4ad9-b4a2-b794908195c2/signin-bg.mp4",
    "content_type": "video/mp4",
    "media_bytes": 18724709,
    "created_at": "2026-09-19T22:37:42Z",
    "reference_only": true
  },
  {
    "file": "src/assets/solar-bg.jpg",
    "bytes": 192706,
    "reference_only": false,
    "url_resolution": "Vite-bundled asset; absolute URL not independently inspected"
  },
  {
    "file": "src/assets/tutorial/step0.mp3.asset.json",
    "filename": "tutorial_voice_step0.mp3",
    "url": "/__l5e/assets-v1/d068033b-0095-4eab-9765-6a6692232487/tutorial_voice_step0.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/d068033b-0095-4eab-9765-6a6692232487/tutorial_voice_step0.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 199296,
    "created_at": "2026-11-07T03:00:14Z",
    "reference_only": true
  },
  {
    "file": "src/assets/tutorial/step1.mp3.asset.json",
    "filename": "tutorial_voice_step1.mp3",
    "url": "/__l5e/assets-v1/78d77e65-3b07-4542-9965-27b71b9f93eb/tutorial_voice_step1.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/78d77e65-3b07-4542-9965-27b71b9f93eb/tutorial_voice_step1.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 148224,
    "created_at": "2026-11-07T03:00:17Z",
    "reference_only": true
  },
  {
    "file": "src/assets/tutorial/step2.mp3.asset.json",
    "filename": "tutorial_voice_step2.mp3",
    "url": "/__l5e/assets-v1/4d0f48b9-b5b9-4b7a-9039-880f92e1972d/tutorial_voice_step2.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/4d0f48b9-b5b9-4b7a-9039-880f92e1972d/tutorial_voice_step2.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 220032,
    "created_at": "2026-11-07T03:00:20Z",
    "reference_only": true
  },
  {
    "file": "src/assets/tutorial/step3.mp3.asset.json",
    "filename": "tutorial_voice_step3.mp3",
    "url": "/__l5e/assets-v1/fcca77ae-41e6-4658-beb2-83e80d9294e0/tutorial_voice_step3.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/fcca77ae-41e6-4658-beb2-83e80d9294e0/tutorial_voice_step3.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 119424,
    "created_at": "2026-11-07T03:00:22Z",
    "reference_only": true
  },
  {
    "file": "src/assets/tutorial/step4.mp3.asset.json",
    "filename": "tutorial_voice_step4.mp3",
    "url": "/__l5e/assets-v1/0bde165c-0bdf-4c7e-ac82-155d2197fd7b/tutorial_voice_step4.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/0bde165c-0bdf-4c7e-ac82-155d2197fd7b/tutorial_voice_step4.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 72192,
    "created_at": "2026-11-07T03:00:25Z",
    "reference_only": true
  },
  {
    "file": "src/assets/tutorial/step5.mp3.asset.json",
    "filename": "tutorial_voice_step5.mp3",
    "url": "/__l5e/assets-v1/e5dbe29c-6e4b-4db2-af88-251cdfd45d07/tutorial_voice_step5.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/e5dbe29c-6e4b-4db2-af88-251cdfd45d07/tutorial_voice_step5.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 77568,
    "created_at": "2026-11-07T03:00:29Z",
    "reference_only": true
  },
  {
    "file": "src/assets/tutorial/step6.mp3.asset.json",
    "filename": "tutorial_voice_step6.mp3",
    "url": "/__l5e/assets-v1/7d58319b-2df0-4584-bc32-927caef314bd/tutorial_voice_step6.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/7d58319b-2df0-4584-bc32-927caef314bd/tutorial_voice_step6.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 86400,
    "created_at": "2026-11-07T03:00:32Z",
    "reference_only": true
  },
  {
    "file": "src/assets/tutorial/step7.mp3.asset.json",
    "filename": "tutorial_voice_step7.mp3",
    "url": "/__l5e/assets-v1/ed53f2b6-e205-4edf-9817-cf1ccac502b8/tutorial_voice_step7.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/ed53f2b6-e205-4edf-9817-cf1ccac502b8/tutorial_voice_step7.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 93696,
    "created_at": "2026-11-07T03:00:35Z",
    "reference_only": true
  },
  {
    "file": "src/assets/tutorial/step8.mp3.asset.json",
    "filename": "tutorial_voice_step8.mp3",
    "url": "/__l5e/assets-v1/fabe6e48-f480-41bf-955b-ddf678f13619/tutorial_voice_step8.mp3",
    "absolute_url": "https://k2logger.lovable.app/__l5e/assets-v1/fabe6e48-f480-41bf-955b-ddf678f13619/tutorial_voice_step8.mp3",
    "content_type": "audio/mpeg",
    "media_bytes": 144000,
    "created_at": "2026-11-07T03:00:38Z",
    "reference_only": true
  },
  {
    "file": "src/assets/void-bg.jpg",
    "bytes": 415076,
    "reference_only": false,
    "url_resolution": "Vite-bundled asset; absolute URL not independently inspected"
  }
]
```

## Appendix E. Dependency declarations and recorded resolved versions

```json
{
  "name": "tanstack_start_ts",
  "private": true,
  "sideEffects": false,
  "type": "module",
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "build:dev": "vite build --mode development",
    "preview": "vite preview",
    "lint": "eslint .",
    "format": "prettier --write ."
  },
  "dependencies": {
    "@cloudflare/vite-plugin": "^1.25.5",
    "@hookform/resolvers": "^5.2.2",
    "@radix-ui/react-accordion": "^1.2.12",
    "@radix-ui/react-alert-dialog": "^1.1.15",
    "@radix-ui/react-aspect-ratio": "^1.1.8",
    "@radix-ui/react-avatar": "^1.1.11",
    "@radix-ui/react-checkbox": "^1.3.3",
    "@radix-ui/react-collapsible": "^1.1.12",
    "@radix-ui/react-context-menu": "^2.2.16",
    "@radix-ui/react-dialog": "^1.1.15",
    "@radix-ui/react-dropdown-menu": "^2.1.16",
    "@radix-ui/react-hover-card": "^1.1.15",
    "@radix-ui/react-label": "^2.1.8",
    "@radix-ui/react-menubar": "^1.1.16",
    "@radix-ui/react-navigation-menu": "^1.2.14",
    "@radix-ui/react-popover": "^1.1.15",
    "@radix-ui/react-progress": "^1.1.8",
    "@radix-ui/react-radio-group": "^1.3.8",
    "@radix-ui/react-scroll-area": "^1.2.10",
    "@radix-ui/react-select": "^2.2.6",
    "@radix-ui/react-separator": "^1.1.8",
    "@radix-ui/react-slider": "^1.3.6",
    "@radix-ui/react-slot": "^1.2.4",
    "@radix-ui/react-switch": "^1.2.6",
    "@radix-ui/react-tabs": "^1.1.13",
    "@radix-ui/react-toggle": "^1.1.10",
    "@radix-ui/react-toggle-group": "^1.1.11",
    "@radix-ui/react-tooltip": "^1.2.8",
    "@supabase/supabase-js": "^2.118.0",
    "@tailwindcss/vite": "^4.2.1",
    "@tanstack/react-query": "^5.83.0",
    "@tanstack/react-router": "1.170.41",
    "@tanstack/react-start": "1.168.60",
    "@tanstack/router-plugin": "1.168.42",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "cmdk": "^1.1.1",
    "date-fns": "^4.1.0",
    "embla-carousel-react": "^8.6.0",
    "input-otp": "^1.4.2",
    "lucide-react": "^0.575.0",
    "nitro": "3.0.260603-beta",
    "react": "^19.2.0",
    "react-day-picker": "^9.14.0",
    "react-dom": "^19.2.0",
    "react-hook-form": "^7.71.2",
    "react-resizable-panels": "^4.6.5",
    "recharts": "^2.15.4",
    "sonner": "^2.0.7",
    "tailwind-merge": "^3.5.0",
    "tailwindcss": "^4.2.1",
    "tw-animate-css": "^1.3.4",
    "vaul": "^1.1.2",
    "vite-tsconfig-paths": "^6.0.2",
    "zod": "^3.24.2"
  },
  "devDependencies": {
    "@eslint/js": "^9.32.0",
    "@lovable.dev/vite-tanstack-config": "2.28.0",
    "@types/node": "^22.16.5",
    "@types/react": "^19.2.0",
    "@types/react-dom": "^19.2.0",
    "@vitejs/plugin-react": "^5.0.4",
    "drizzle-kit": "0.x",
    "drizzle-orm": "0.x",
    "eslint": "^9.32.0",
    "eslint-config-prettier": "^10.1.1",
    "eslint-plugin-prettier": "^5.2.6",
    "eslint-plugin-react-hooks": "^5.2.0",
    "eslint-plugin-react-refresh": "^0.4.20",
    "globals": "^15.15.0",
    "postgres": "^3.4.9",
    "prettier": "^3.7.3",
    "typescript": "^5.8.3",
    "typescript-eslint": "^8.56.1",
    "vite": "^7.3.1",
    "vitest": "^5.0.5"
  }
}
```

Resolved dependency versions from package-lock.json:

| Lockfile package path | Version |
|---|---|
|  | — |
| node_modules/@alloc/quick-lru | 5.2.0 |
| node_modules/@babel/code-frame | 7.29.0 |
| node_modules/@babel/compat-data | 7.29.0 |
| node_modules/@babel/core | 7.29.0 |
| node_modules/@babel/generator | 7.29.1 |
| node_modules/@babel/helper-compilation-targets | 7.28.6 |
| node_modules/@babel/helper-globals | 7.28.0 |
| node_modules/@babel/helper-module-imports | 7.28.6 |
| node_modules/@babel/helper-module-transforms | 7.28.6 |
| node_modules/@babel/helper-plugin-utils | 7.28.6 |
| node_modules/@babel/helper-string-parser | 7.27.1 |
| node_modules/@babel/helper-validator-identifier | 7.28.5 |
| node_modules/@babel/helper-validator-option | 7.27.1 |
| node_modules/@babel/helpers | 7.29.2 |
| node_modules/@babel/parser | 7.29.2 |
| node_modules/@babel/plugin-syntax-jsx | 7.28.6 |
| node_modules/@babel/plugin-syntax-typescript | 7.28.6 |
| node_modules/@babel/plugin-transform-react-jsx-self | 7.27.1 |
| node_modules/@babel/plugin-transform-react-jsx-source | 7.27.1 |
| node_modules/@babel/runtime | 7.29.2 |
| node_modules/@babel/template | 7.28.6 |
| node_modules/@babel/traverse | 7.29.0 |
| node_modules/@babel/types | 7.29.0 |
| node_modules/@cloudflare/kv-asset-handler | 0.4.2 |
| node_modules/@cloudflare/unenv-preset | 2.16.0 |
| node_modules/@cloudflare/vite-plugin | 1.32.2 |
| node_modules/@cloudflare/workerd-darwin-64 | 1.20260410.1 |
| node_modules/@cloudflare/workerd-darwin-arm64 | 1.20260410.1 |
| node_modules/@cloudflare/workerd-linux-64 | 1.20260410.1 |
| node_modules/@cloudflare/workerd-linux-arm64 | 1.20260410.1 |
| node_modules/@cloudflare/workerd-windows-64 | 1.20260410.1 |
| node_modules/@cspotcode/source-map-support | 0.8.1 |
| node_modules/@cspotcode/source-map-support/node_modules/@jridgewell/trace-mapping | 0.3.9 |
| node_modules/@date-fns/tz | 1.4.1 |
| node_modules/@emnapi/runtime | 1.9.2 |
| node_modules/@esbuild/aix-ppc64 | 0.25.12 |
| node_modules/@esbuild/android-arm | 0.25.12 |
| node_modules/@esbuild/android-arm64 | 0.25.12 |
| node_modules/@esbuild/android-x64 | 0.25.12 |
| node_modules/@esbuild/darwin-arm64 | 0.25.12 |
| node_modules/@esbuild/darwin-x64 | 0.25.12 |
| node_modules/@esbuild/freebsd-arm64 | 0.25.12 |
| node_modules/@esbuild/freebsd-x64 | 0.25.12 |
| node_modules/@esbuild/linux-arm | 0.25.12 |
| node_modules/@esbuild/linux-arm64 | 0.25.12 |
| node_modules/@esbuild/linux-ia32 | 0.25.12 |
| node_modules/@esbuild/linux-loong64 | 0.25.12 |
| node_modules/@esbuild/linux-mips64el | 0.25.12 |
| node_modules/@esbuild/linux-ppc64 | 0.25.12 |
| node_modules/@esbuild/linux-riscv64 | 0.25.12 |
| node_modules/@esbuild/linux-s390x | 0.25.12 |
| node_modules/@esbuild/linux-x64 | 0.25.12 |
| node_modules/@esbuild/netbsd-arm64 | 0.25.12 |
| node_modules/@esbuild/netbsd-x64 | 0.25.12 |
| node_modules/@esbuild/openbsd-arm64 | 0.25.12 |
| node_modules/@esbuild/openbsd-x64 | 0.25.12 |
| node_modules/@esbuild/openharmony-arm64 | 0.25.12 |
| node_modules/@esbuild/sunos-x64 | 0.25.12 |
| node_modules/@esbuild/win32-arm64 | 0.25.12 |
| node_modules/@esbuild/win32-ia32 | 0.25.12 |
| node_modules/@esbuild/win32-x64 | 0.25.12 |
| node_modules/@eslint-community/eslint-utils | 4.9.1 |
| node_modules/@eslint-community/eslint-utils/node_modules/eslint-visitor-keys | 3.4.3 |
| node_modules/@eslint-community/regexpp | 4.12.2 |
| node_modules/@eslint/config-array | 0.21.2 |
| node_modules/@eslint/config-helpers | 0.4.2 |
| node_modules/@eslint/core | 0.17.0 |
| node_modules/@eslint/eslintrc | 3.3.5 |
| node_modules/@eslint/eslintrc/node_modules/globals | 14.0.0 |
| node_modules/@eslint/js | 9.39.4 |
| node_modules/@eslint/object-schema | 2.1.7 |
| node_modules/@eslint/plugin-kit | 0.4.1 |
| node_modules/@floating-ui/core | 1.7.5 |
| node_modules/@floating-ui/dom | 1.7.6 |
| node_modules/@floating-ui/react-dom | 2.1.8 |
| node_modules/@floating-ui/utils | 0.2.11 |
| node_modules/@hookform/resolvers | 5.2.2 |
| node_modules/@humanfs/core | 0.19.1 |
| node_modules/@humanfs/node | 0.16.7 |
| node_modules/@humanwhocodes/module-importer | 1.0.1 |
| node_modules/@humanwhocodes/retry | 0.4.3 |
| node_modules/@img/colour | 1.1.0 |
| node_modules/@img/sharp-darwin-arm64 | 0.34.5 |
| node_modules/@img/sharp-darwin-x64 | 0.34.5 |
| node_modules/@img/sharp-libvips-darwin-arm64 | 1.2.4 |
| node_modules/@img/sharp-libvips-darwin-x64 | 1.2.4 |
| node_modules/@img/sharp-libvips-linux-arm | 1.2.4 |
| node_modules/@img/sharp-libvips-linux-arm64 | 1.2.4 |
| node_modules/@img/sharp-libvips-linux-ppc64 | 1.2.4 |
| node_modules/@img/sharp-libvips-linux-riscv64 | 1.2.4 |
| node_modules/@img/sharp-libvips-linux-s390x | 1.2.4 |
| node_modules/@img/sharp-libvips-linux-x64 | 1.2.4 |
| node_modules/@img/sharp-libvips-linuxmusl-arm64 | 1.2.4 |
| node_modules/@img/sharp-libvips-linuxmusl-x64 | 1.2.4 |
| node_modules/@img/sharp-linux-arm | 0.34.5 |
| node_modules/@img/sharp-linux-arm64 | 0.34.5 |
| node_modules/@img/sharp-linux-ppc64 | 0.34.5 |
| node_modules/@img/sharp-linux-riscv64 | 0.34.5 |
| node_modules/@img/sharp-linux-s390x | 0.34.5 |
| node_modules/@img/sharp-linux-x64 | 0.34.5 |
| node_modules/@img/sharp-linuxmusl-arm64 | 0.34.5 |
| node_modules/@img/sharp-linuxmusl-x64 | 0.34.5 |
| node_modules/@img/sharp-wasm32 | 0.34.5 |
| node_modules/@img/sharp-win32-arm64 | 0.34.5 |
| node_modules/@img/sharp-win32-ia32 | 0.34.5 |
| node_modules/@img/sharp-win32-x64 | 0.34.5 |
| node_modules/@jridgewell/gen-mapping | 0.3.13 |
| node_modules/@jridgewell/remapping | 2.3.5 |
| node_modules/@jridgewell/resolve-uri | 3.1.2 |
| node_modules/@jridgewell/sourcemap-codec | 1.5.5 |
| node_modules/@jridgewell/trace-mapping | 0.3.31 |
| node_modules/@lovable.dev/vite-tanstack-config | 1.2.0 |
| node_modules/@nodelib/fs.scandir | 2.1.5 |
| node_modules/@nodelib/fs.stat | 2.0.5 |
| node_modules/@nodelib/fs.walk | 1.2.8 |
| node_modules/@oozcitak/dom | 2.0.2 |
| node_modules/@oozcitak/infra | 2.0.2 |
| node_modules/@oozcitak/url | 3.0.0 |
| node_modules/@oozcitak/util | 10.0.0 |
| node_modules/@pkgr/core | 0.2.9 |
| node_modules/@poppinss/colors | 4.1.6 |
| node_modules/@poppinss/dumper | 0.6.5 |
| node_modules/@poppinss/dumper/node_modules/supports-color | 10.2.2 |
| node_modules/@poppinss/exception | 1.2.3 |
| node_modules/@radix-ui/number | 1.1.1 |
| node_modules/@radix-ui/primitive | 1.1.3 |
| node_modules/@radix-ui/react-accordion | 1.2.12 |
| node_modules/@radix-ui/react-alert-dialog | 1.1.15 |
| node_modules/@radix-ui/react-alert-dialog/node_modules/@radix-ui/react-slot | 1.2.3 |
| node_modules/@radix-ui/react-arrow | 1.1.7 |
| node_modules/@radix-ui/react-aspect-ratio | 1.1.8 |
| node_modules/@radix-ui/react-aspect-ratio/node_modules/@radix-ui/react-primitive | 2.1.4 |
| node_modules/@radix-ui/react-avatar | 1.1.11 |
| node_modules/@radix-ui/react-avatar/node_modules/@radix-ui/react-context | 1.1.3 |
| node_modules/@radix-ui/react-avatar/node_modules/@radix-ui/react-primitive | 2.1.4 |
| node_modules/@radix-ui/react-checkbox | 1.3.3 |
| node_modules/@radix-ui/react-collapsible | 1.1.12 |
| node_modules/@radix-ui/react-collection | 1.1.7 |
| node_modules/@radix-ui/react-collection/node_modules/@radix-ui/react-slot | 1.2.3 |
| node_modules/@radix-ui/react-compose-refs | 1.1.2 |
| node_modules/@radix-ui/react-context | 1.1.2 |
| node_modules/@radix-ui/react-context-menu | 2.2.16 |
| node_modules/@radix-ui/react-dialog | 1.1.15 |
| node_modules/@radix-ui/react-dialog/node_modules/@radix-ui/react-slot | 1.2.3 |
| node_modules/@radix-ui/react-direction | 1.1.1 |
| node_modules/@radix-ui/react-dismissable-layer | 1.1.11 |
| node_modules/@radix-ui/react-dropdown-menu | 2.1.16 |
| node_modules/@radix-ui/react-focus-guards | 1.1.3 |
| node_modules/@radix-ui/react-focus-scope | 1.1.7 |
| node_modules/@radix-ui/react-hover-card | 1.1.15 |
| node_modules/@radix-ui/react-id | 1.1.1 |
| node_modules/@radix-ui/react-label | 2.1.8 |
| node_modules/@radix-ui/react-label/node_modules/@radix-ui/react-primitive | 2.1.4 |
| node_modules/@radix-ui/react-menu | 2.1.16 |
| node_modules/@radix-ui/react-menu/node_modules/@radix-ui/react-slot | 1.2.3 |
| node_modules/@radix-ui/react-menubar | 1.1.16 |
| node_modules/@radix-ui/react-navigation-menu | 1.2.14 |
| node_modules/@radix-ui/react-popover | 1.1.15 |
| node_modules/@radix-ui/react-popover/node_modules/@radix-ui/react-slot | 1.2.3 |
| node_modules/@radix-ui/react-popper | 1.2.8 |
| node_modules/@radix-ui/react-portal | 1.1.9 |
| node_modules/@radix-ui/react-presence | 1.1.5 |
| node_modules/@radix-ui/react-primitive | 2.1.3 |
| node_modules/@radix-ui/react-primitive/node_modules/@radix-ui/react-slot | 1.2.3 |
| node_modules/@radix-ui/react-progress | 1.1.8 |
| node_modules/@radix-ui/react-progress/node_modules/@radix-ui/react-context | 1.1.3 |
| node_modules/@radix-ui/react-progress/node_modules/@radix-ui/react-primitive | 2.1.4 |
| node_modules/@radix-ui/react-radio-group | 1.3.8 |
| node_modules/@radix-ui/react-roving-focus | 1.1.11 |
| node_modules/@radix-ui/react-scroll-area | 1.2.10 |
| node_modules/@radix-ui/react-select | 2.2.6 |
| node_modules/@radix-ui/react-select/node_modules/@radix-ui/react-slot | 1.2.3 |
| node_modules/@radix-ui/react-separator | 1.1.8 |
| node_modules/@radix-ui/react-separator/node_modules/@radix-ui/react-primitive | 2.1.4 |
| node_modules/@radix-ui/react-slider | 1.3.6 |
| node_modules/@radix-ui/react-slot | 1.2.4 |
| node_modules/@radix-ui/react-switch | 1.2.6 |
| node_modules/@radix-ui/react-tabs | 1.1.13 |
| node_modules/@radix-ui/react-toggle | 1.1.10 |
| node_modules/@radix-ui/react-toggle-group | 1.1.11 |
| node_modules/@radix-ui/react-tooltip | 1.2.8 |
| node_modules/@radix-ui/react-tooltip/node_modules/@radix-ui/react-slot | 1.2.3 |
| node_modules/@radix-ui/react-use-callback-ref | 1.1.1 |
| node_modules/@radix-ui/react-use-controllable-state | 1.2.2 |
| node_modules/@radix-ui/react-use-effect-event | 0.0.2 |
| node_modules/@radix-ui/react-use-escape-keydown | 1.1.1 |
| node_modules/@radix-ui/react-use-is-hydrated | 0.1.0 |
| node_modules/@radix-ui/react-use-layout-effect | 1.1.1 |
| node_modules/@radix-ui/react-use-previous | 1.1.1 |
| node_modules/@radix-ui/react-use-rect | 1.1.1 |
| node_modules/@radix-ui/react-use-size | 1.1.1 |
| node_modules/@radix-ui/react-visually-hidden | 1.2.3 |
| node_modules/@radix-ui/rect | 1.1.1 |
| node_modules/@rolldown/pluginutils | 1.0.0-beta.40 |
| node_modules/@rollup/rollup-android-arm-eabi | 4.60.1 |
| node_modules/@rollup/rollup-android-arm64 | 4.60.1 |
| node_modules/@rollup/rollup-darwin-arm64 | 4.60.1 |
| node_modules/@rollup/rollup-darwin-x64 | 4.60.1 |
| node_modules/@rollup/rollup-freebsd-arm64 | 4.60.1 |
| node_modules/@rollup/rollup-freebsd-x64 | 4.60.1 |
| node_modules/@rollup/rollup-linux-arm-gnueabihf | 4.60.1 |
| node_modules/@rollup/rollup-linux-arm-musleabihf | 4.60.1 |
| node_modules/@rollup/rollup-linux-arm64-gnu | 4.60.1 |
| node_modules/@rollup/rollup-linux-arm64-musl | 4.60.1 |
| node_modules/@rollup/rollup-linux-loong64-gnu | 4.60.1 |
| node_modules/@rollup/rollup-linux-loong64-musl | 4.60.1 |
| node_modules/@rollup/rollup-linux-ppc64-gnu | 4.60.1 |
| node_modules/@rollup/rollup-linux-ppc64-musl | 4.60.1 |
| node_modules/@rollup/rollup-linux-riscv64-gnu | 4.60.1 |
| node_modules/@rollup/rollup-linux-riscv64-musl | 4.60.1 |
| node_modules/@rollup/rollup-linux-s390x-gnu | 4.60.1 |
| node_modules/@rollup/rollup-linux-x64-gnu | 4.60.1 |
| node_modules/@rollup/rollup-linux-x64-musl | 4.60.1 |
| node_modules/@rollup/rollup-openbsd-x64 | 4.60.1 |
| node_modules/@rollup/rollup-openharmony-arm64 | 4.60.1 |
| node_modules/@rollup/rollup-win32-arm64-msvc | 4.60.1 |
| node_modules/@rollup/rollup-win32-ia32-msvc | 4.60.1 |
| node_modules/@rollup/rollup-win32-x64-gnu | 4.60.1 |
| node_modules/@rollup/rollup-win32-x64-msvc | 4.60.1 |
| node_modules/@sindresorhus/is | 7.2.0 |
| node_modules/@speed-highlight/core | 1.2.15 |
| node_modules/@standard-schema/utils | 0.3.0 |
| node_modules/@tabby_ai/hijri-converter | 1.0.5 |
| node_modules/@tailwindcss/node | 4.2.2 |
| node_modules/@tailwindcss/oxide | 4.2.2 |
| node_modules/@tailwindcss/oxide-android-arm64 | 4.2.2 |
| node_modules/@tailwindcss/oxide-darwin-arm64 | 4.2.2 |
| node_modules/@tailwindcss/oxide-darwin-x64 | 4.2.2 |
| node_modules/@tailwindcss/oxide-freebsd-x64 | 4.2.2 |
| node_modules/@tailwindcss/oxide-linux-arm-gnueabihf | 4.2.2 |
| node_modules/@tailwindcss/oxide-linux-arm64-gnu | 4.2.2 |
| node_modules/@tailwindcss/oxide-linux-arm64-musl | 4.2.2 |
| node_modules/@tailwindcss/oxide-linux-x64-gnu | 4.2.2 |
| node_modules/@tailwindcss/oxide-linux-x64-musl | 4.2.2 |
| node_modules/@tailwindcss/oxide-wasm32-wasi | 4.2.2 |
| node_modules/@tailwindcss/oxide-win32-arm64-msvc | 4.2.2 |
| node_modules/@tailwindcss/oxide-win32-x64-msvc | 4.2.2 |
| node_modules/@tailwindcss/vite | 4.2.2 |
| node_modules/@tanstack/history | 1.161.6 |
| node_modules/@tanstack/query-core | 5.99.0 |
| node_modules/@tanstack/react-query | 5.99.0 |
| node_modules/@tanstack/react-router | 1.168.21 |
| node_modules/@tanstack/react-start | 1.167.39 |
| node_modules/@tanstack/react-start-client | 1.166.38 |
| node_modules/@tanstack/react-start-rsc | 0.0.18 |
| node_modules/@tanstack/react-start-server | 1.166.39 |
| node_modules/@tanstack/react-store | 0.9.3 |
| node_modules/@tanstack/router-core | 1.168.15 |
| node_modules/@tanstack/router-generator | 1.166.32 |
| node_modules/@tanstack/router-plugin | 1.167.22 |
| node_modules/@tanstack/router-utils | 1.161.6 |
| node_modules/@tanstack/start-client-core | 1.167.17 |
| node_modules/@tanstack/start-fn-stubs | 1.161.6 |
| node_modules/@tanstack/start-plugin-core | 1.167.34 |
| node_modules/@tanstack/start-plugin-core/node_modules/@babel/code-frame | 7.27.1 |
| node_modules/@tanstack/start-server-core | 1.167.19 |
| node_modules/@tanstack/start-storage-context | 1.166.29 |
| node_modules/@tanstack/store | 0.9.3 |
| node_modules/@tanstack/virtual-file-routes | 1.161.7 |
| node_modules/@types/babel__core | 7.20.5 |
| node_modules/@types/babel__generator | 7.27.0 |
| node_modules/@types/babel__template | 7.4.4 |
| node_modules/@types/babel__traverse | 7.28.0 |
| node_modules/@types/d3-array | 3.2.2 |
| node_modules/@types/d3-color | 3.1.3 |
| node_modules/@types/d3-ease | 3.0.2 |
| node_modules/@types/d3-interpolate | 3.0.4 |
| node_modules/@types/d3-path | 3.1.1 |
| node_modules/@types/d3-scale | 4.0.9 |
| node_modules/@types/d3-shape | 3.1.8 |
| node_modules/@types/d3-time | 3.0.4 |
| node_modules/@types/d3-timer | 3.0.2 |
| node_modules/@types/estree | 1.0.8 |
| node_modules/@types/json-schema | 7.0.15 |
| node_modules/@types/node | 22.19.17 |
| node_modules/@types/react | 19.2.14 |
| node_modules/@types/react-dom | 19.2.3 |
| node_modules/@typescript-eslint/eslint-plugin | 8.58.2 |
| node_modules/@typescript-eslint/eslint-plugin/node_modules/ignore | 7.0.5 |
| node_modules/@typescript-eslint/parser | 8.58.2 |
| node_modules/@typescript-eslint/project-service | 8.58.2 |
| node_modules/@typescript-eslint/scope-manager | 8.58.2 |
| node_modules/@typescript-eslint/tsconfig-utils | 8.58.2 |
| node_modules/@typescript-eslint/type-utils | 8.58.2 |
| node_modules/@typescript-eslint/types | 8.58.2 |
| node_modules/@typescript-eslint/typescript-estree | 8.58.2 |
| node_modules/@typescript-eslint/typescript-estree/node_modules/balanced-match | 4.0.4 |
| node_modules/@typescript-eslint/typescript-estree/node_modules/brace-expansion | 5.0.5 |
| node_modules/@typescript-eslint/typescript-estree/node_modules/minimatch | 10.2.5 |
| node_modules/@typescript-eslint/typescript-estree/node_modules/semver | 7.7.4 |
| node_modules/@typescript-eslint/utils | 8.58.2 |
| node_modules/@typescript-eslint/visitor-keys | 8.58.2 |
| node_modules/@typescript-eslint/visitor-keys/node_modules/eslint-visitor-keys | 5.0.1 |
| node_modules/@vitejs/plugin-react | 5.2.0 |
| node_modules/@vitejs/plugin-react/node_modules/@rolldown/pluginutils | 1.0.0-rc.3 |
| node_modules/acorn | 8.16.0 |
| node_modules/acorn-jsx | 5.3.2 |
| node_modules/ajv | 6.14.0 |
| node_modules/ansi-styles | 4.3.0 |
| node_modules/ansis | 4.2.0 |
| node_modules/any-promise | 1.3.0 |
| node_modules/anymatch | 3.1.3 |
| node_modules/anymatch/node_modules/picomatch | 2.3.2 |
| node_modules/arg | 5.0.2 |
| node_modules/argparse | 2.0.1 |
| node_modules/aria-hidden | 1.2.6 |
| node_modules/babel-dead-code-elimination | 1.0.12 |
| node_modules/balanced-match | 1.0.2 |
| node_modules/baseline-browser-mapping | 2.10.18 |
| node_modules/binary-extensions | 2.3.0 |
| node_modules/blake3-wasm | 2.1.5 |
| node_modules/boolbase | 1.0.0 |
| node_modules/brace-expansion | 1.1.14 |
| node_modules/braces | 3.0.3 |
| node_modules/browserslist | 4.28.2 |
| node_modules/callsites | 3.1.0 |
| node_modules/camelcase-css | 2.0.1 |
| node_modules/caniuse-lite | 1.0.30001788 |
| node_modules/chalk | 4.1.2 |
| node_modules/cheerio | 1.2.0 |
| node_modules/cheerio-select | 2.1.0 |
| node_modules/chokidar | 3.6.0 |
| node_modules/class-variance-authority | 0.7.1 |
| node_modules/clsx | 2.1.1 |
| node_modules/cmdk | 1.1.1 |
| node_modules/color-convert | 2.0.1 |
| node_modules/color-name | 1.1.4 |
| node_modules/commander | 4.1.1 |
| node_modules/concat-map | 0.0.1 |
| node_modules/convert-source-map | 2.0.0 |
| node_modules/cookie | 1.1.1 |
| node_modules/cookie-es | 3.1.1 |
| node_modules/cross-spawn | 7.0.6 |
| node_modules/css-select | 5.2.2 |
| node_modules/css-what | 6.2.2 |
| node_modules/cssesc | 3.0.0 |
| node_modules/csstype | 3.2.3 |
| node_modules/d3-array | 3.2.4 |
| node_modules/d3-color | 3.1.0 |
| node_modules/d3-ease | 3.0.1 |
| node_modules/d3-format | 3.1.2 |
| node_modules/d3-interpolate | 3.0.1 |
| node_modules/d3-path | 3.1.0 |
| node_modules/d3-scale | 4.0.2 |
| node_modules/d3-shape | 3.2.0 |
| node_modules/d3-time | 3.1.0 |
| node_modules/d3-time-format | 4.1.0 |
| node_modules/d3-timer | 3.0.1 |
| node_modules/date-fns | 4.1.0 |
| node_modules/date-fns-jalali | 4.1.0-0 |
| node_modules/debug | 4.4.3 |
| node_modules/decimal.js-light | 2.5.1 |
| node_modules/deep-is | 0.1.4 |
| node_modules/detect-libc | 2.1.2 |
| node_modules/detect-node-es | 1.1.0 |
| node_modules/didyoumean | 1.2.2 |
| node_modules/diff | 8.0.4 |
| node_modules/dlv | 1.1.3 |
| node_modules/dom-helpers | 5.2.1 |
| node_modules/dom-serializer | 2.0.0 |
| node_modules/domelementtype | 2.3.0 |
| node_modules/domhandler | 5.0.3 |
| node_modules/domutils | 3.2.2 |
| node_modules/electron-to-chromium | 1.5.336 |
| node_modules/embla-carousel | 8.6.0 |
| node_modules/embla-carousel-react | 8.6.0 |
| node_modules/embla-carousel-reactive-utils | 8.6.0 |
| node_modules/encoding-sniffer | 0.2.1 |
| node_modules/enhanced-resolve | 5.20.1 |
| node_modules/entities | 4.5.0 |
| node_modules/error-stack-parser-es | 1.0.5 |
| node_modules/es-errors | 1.3.0 |
| node_modules/esbuild | 0.25.12 |
| node_modules/escalade | 3.2.0 |
| node_modules/escape-string-regexp | 4.0.0 |
| node_modules/eslint | 9.39.4 |
| node_modules/eslint-config-prettier | 10.1.8 |
| node_modules/eslint-plugin-prettier | 5.5.5 |
| node_modules/eslint-plugin-react-hooks | 5.2.0 |
| node_modules/eslint-plugin-react-refresh | 0.4.26 |
| node_modules/eslint-scope | 8.4.0 |
| node_modules/eslint-visitor-keys | 4.2.1 |
| node_modules/eslint/node_modules/glob-parent | 6.0.2 |
| node_modules/espree | 10.4.0 |
| node_modules/esquery | 1.7.0 |
| node_modules/esrecurse | 4.3.0 |
| node_modules/estraverse | 5.3.0 |
| node_modules/esutils | 2.0.3 |
| node_modules/eventemitter3 | 4.0.7 |
| node_modules/exsolve | 1.0.8 |
| node_modules/fast-deep-equal | 3.1.3 |
| node_modules/fast-diff | 1.3.0 |
| node_modules/fast-equals | 5.4.0 |
| node_modules/fast-glob | 3.3.3 |
| node_modules/fast-json-stable-stringify | 2.1.0 |
| node_modules/fast-levenshtein | 2.0.6 |
| node_modules/fastq | 1.20.1 |
| node_modules/fdir | 6.5.0 |
| node_modules/file-entry-cache | 8.0.0 |
| node_modules/fill-range | 7.1.1 |
| node_modules/find-up | 5.0.0 |
| node_modules/flat-cache | 4.0.1 |
| node_modules/flatted | 3.4.2 |
| node_modules/fsevents | 2.3.3 |
| node_modules/function-bind | 1.1.2 |
| node_modules/gensync | 1.0.0-beta.2 |
| node_modules/get-nonce | 1.0.1 |
| node_modules/get-tsconfig | 4.13.7 |
| node_modules/glob-parent | 5.1.2 |
| node_modules/globals | 15.15.0 |
| node_modules/globrex | 0.1.2 |
| node_modules/graceful-fs | 4.2.11 |
| node_modules/h3-v2 | 2.0.1-rc.20 |
| node_modules/has-flag | 4.0.0 |
| node_modules/hasown | 2.0.2 |
| node_modules/htmlparser2 | 10.1.0 |
| node_modules/htmlparser2/node_modules/entities | 7.0.1 |
| node_modules/iconv-lite | 0.6.3 |
| node_modules/ignore | 5.3.2 |
| node_modules/import-fresh | 3.3.1 |
| node_modules/imurmurhash | 0.1.4 |
| node_modules/input-otp | 1.4.2 |
| node_modules/internmap | 2.0.3 |
| node_modules/is-binary-path | 2.1.0 |
| node_modules/is-core-module | 2.16.1 |
| node_modules/is-extglob | 2.1.1 |
| node_modules/is-glob | 4.0.3 |
| node_modules/is-number | 7.0.0 |
| node_modules/isbot | 5.1.38 |
| node_modules/isexe | 2.0.0 |
| node_modules/jiti | 2.6.1 |
| node_modules/js-tokens | 4.0.0 |
| node_modules/js-yaml | 4.1.1 |
| node_modules/jsesc | 3.1.0 |
| node_modules/json-buffer | 3.0.1 |
| node_modules/json-schema-traverse | 0.4.1 |
| node_modules/json-stable-stringify-without-jsonify | 1.0.1 |
| node_modules/json5 | 2.2.3 |
| node_modules/keyv | 4.5.4 |
| node_modules/kleur | 4.1.5 |
| node_modules/levn | 0.4.1 |
| node_modules/lightningcss | 1.32.0 |
| node_modules/lightningcss-android-arm64 | 1.32.0 |
| node_modules/lightningcss-darwin-arm64 | 1.32.0 |
| node_modules/lightningcss-darwin-x64 | 1.32.0 |
| node_modules/lightningcss-freebsd-x64 | 1.32.0 |
| node_modules/lightningcss-linux-arm-gnueabihf | 1.32.0 |
| node_modules/lightningcss-linux-arm64-gnu | 1.32.0 |
| node_modules/lightningcss-linux-arm64-musl | 1.32.0 |
| node_modules/lightningcss-linux-x64-gnu | 1.32.0 |
| node_modules/lightningcss-linux-x64-musl | 1.32.0 |
| node_modules/lightningcss-win32-arm64-msvc | 1.32.0 |
| node_modules/lightningcss-win32-x64-msvc | 1.32.0 |
| node_modules/lilconfig | 3.1.3 |
| node_modules/lines-and-columns | 1.2.4 |
| node_modules/locate-path | 6.0.0 |
| node_modules/lodash | 4.18.1 |
| node_modules/lodash.merge | 4.6.2 |
| node_modules/loose-envify | 1.4.0 |
| node_modules/lovable-tagger | 1.1.13 |
| node_modules/lovable-tagger/node_modules/glob-parent | 6.0.2 |
| node_modules/lovable-tagger/node_modules/jiti | 1.21.7 |
| node_modules/lovable-tagger/node_modules/tailwindcss | 3.4.19 |
| node_modules/lru-cache | 5.1.1 |
| node_modules/lucide-react | 0.575.0 |
| node_modules/magic-string | 0.30.21 |
| node_modules/merge2 | 1.4.1 |
| node_modules/micromatch | 4.0.8 |
| node_modules/micromatch/node_modules/picomatch | 2.3.2 |
| node_modules/miniflare | 4.20260410.0 |
| node_modules/miniflare/node_modules/undici | 7.24.4 |
| node_modules/minimatch | 3.1.5 |
| node_modules/ms | 2.1.3 |
| node_modules/mz | 2.7.0 |
| node_modules/nanoid | 3.3.11 |
| node_modules/natural-compare | 1.4.0 |
| node_modules/node-releases | 2.0.37 |
| node_modules/normalize-path | 3.0.0 |
| node_modules/nth-check | 2.1.1 |
| node_modules/object-assign | 4.1.1 |
| node_modules/object-hash | 3.0.0 |
| node_modules/optionator | 0.9.4 |
| node_modules/p-limit | 3.1.0 |
| node_modules/p-locate | 5.0.0 |
| node_modules/parent-module | 1.0.1 |
| node_modules/parse5 | 7.3.0 |
| node_modules/parse5-htmlparser2-tree-adapter | 7.1.0 |
| node_modules/parse5-parser-stream | 7.1.2 |
| node_modules/parse5/node_modules/entities | 6.0.1 |
| node_modules/path-exists | 4.0.0 |
| node_modules/path-key | 3.1.1 |
| node_modules/path-parse | 1.0.7 |
| node_modules/path-to-regexp | 6.3.0 |
| node_modules/pathe | 2.0.3 |
| node_modules/picocolors | 1.1.1 |
| node_modules/picomatch | 4.0.4 |
| node_modules/pify | 2.3.0 |
| node_modules/pirates | 4.0.7 |
| node_modules/postcss | 8.5.9 |
| node_modules/postcss-import | 15.1.0 |
| node_modules/postcss-js | 4.1.0 |
| node_modules/postcss-load-config | 6.0.1 |
| node_modules/postcss-nested | 6.2.0 |
| node_modules/postcss-selector-parser | 6.1.2 |
| node_modules/postcss-value-parser | 4.2.0 |
| node_modules/prelude-ls | 1.2.1 |
| node_modules/prettier | 3.8.2 |
| node_modules/prettier-linter-helpers | 1.0.1 |
| node_modules/prop-types | 15.8.1 |
| node_modules/prop-types/node_modules/react-is | 16.13.1 |
| node_modules/punycode | 2.3.1 |
| node_modules/queue-microtask | 1.2.3 |
| node_modules/react | 19.2.5 |
| node_modules/react-day-picker | 9.14.0 |
| node_modules/react-dom | 19.2.5 |
| node_modules/react-hook-form | 7.72.1 |
| node_modules/react-is | 18.3.1 |
| node_modules/react-refresh | 0.18.0 |
| node_modules/react-remove-scroll | 2.7.2 |
| node_modules/react-remove-scroll-bar | 2.3.8 |
| node_modules/react-resizable-panels | 4.10.0 |
| node_modules/react-smooth | 4.0.4 |
| node_modules/react-style-singleton | 2.2.3 |
| node_modules/react-transition-group | 4.4.5 |
| node_modules/read-cache | 1.0.0 |
| node_modules/readdirp | 3.6.0 |
| node_modules/readdirp/node_modules/picomatch | 2.3.2 |
| node_modules/recharts | 2.15.4 |
| node_modules/recharts-scale | 0.4.5 |
| node_modules/resolve | 1.22.12 |
| node_modules/resolve-from | 4.0.0 |
| node_modules/resolve-pkg-maps | 1.0.0 |
| node_modules/reusify | 1.1.0 |
| node_modules/rollup | 4.60.1 |
| node_modules/rou3 | 0.8.1 |
| node_modules/run-parallel | 1.2.0 |
| node_modules/safer-buffer | 2.1.2 |
| node_modules/scheduler | 0.27.0 |
| node_modules/semver | 6.3.1 |
| node_modules/seroval | 1.5.2 |
| node_modules/seroval-plugins | 1.5.2 |
| node_modules/sharp | 0.34.5 |
| node_modules/sharp/node_modules/semver | 7.7.4 |
| node_modules/shebang-command | 2.0.0 |
| node_modules/shebang-regex | 3.0.0 |
| node_modules/sonner | 2.0.7 |
| node_modules/source-map | 0.7.6 |
| node_modules/source-map-js | 1.2.1 |
| node_modules/srvx | 0.11.15 |
| node_modules/strip-json-comments | 3.1.1 |
| node_modules/sucrase | 3.35.1 |
| node_modules/supports-color | 7.2.0 |
| node_modules/supports-preserve-symlinks-flag | 1.0.0 |
| node_modules/synckit | 0.11.12 |
| node_modules/tailwind-merge | 3.5.0 |
| node_modules/tailwindcss | 4.2.2 |
| node_modules/tapable | 2.3.2 |
| node_modules/thenify | 3.3.1 |
| node_modules/thenify-all | 1.6.0 |
| node_modules/tiny-invariant | 1.3.3 |
| node_modules/tinyglobby | 0.2.16 |
| node_modules/to-regex-range | 5.0.1 |
| node_modules/ts-api-utils | 2.5.0 |
| node_modules/ts-interface-checker | 0.1.13 |
| node_modules/tsconfck | 3.1.6 |
| node_modules/tslib | 2.8.1 |
| node_modules/tsx | 4.21.0 |
| node_modules/tsx/node_modules/@esbuild/aix-ppc64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/android-arm | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/android-arm64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/android-x64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/darwin-arm64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/darwin-x64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/freebsd-arm64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/freebsd-x64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-arm | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-arm64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-ia32 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-loong64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-mips64el | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-ppc64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-riscv64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-s390x | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/linux-x64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/netbsd-arm64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/netbsd-x64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/openbsd-arm64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/openbsd-x64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/openharmony-arm64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/sunos-x64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/win32-arm64 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/win32-ia32 | 0.27.7 |
| node_modules/tsx/node_modules/@esbuild/win32-x64 | 0.27.7 |
| node_modules/tsx/node_modules/esbuild | 0.27.7 |
| node_modules/tw-animate-css | 1.4.0 |
| node_modules/type-check | 0.4.0 |
| node_modules/typescript | 5.9.3 |
| node_modules/typescript-eslint | 8.58.2 |
| node_modules/ufo | 1.6.3 |
| node_modules/undici | 7.25.0 |
| node_modules/undici-types | 6.21.0 |
| node_modules/unenv | 2.0.0-rc.24 |
| node_modules/unplugin | 2.3.11 |
| node_modules/update-browserslist-db | 1.2.3 |
| node_modules/uri-js | 4.4.1 |
| node_modules/use-callback-ref | 1.3.3 |
| node_modules/use-sidecar | 1.1.3 |
| node_modules/use-sync-external-store | 1.6.0 |
| node_modules/util-deprecate | 1.0.2 |
| node_modules/vaul | 1.1.2 |
| node_modules/victory-vendor | 36.9.2 |
| node_modules/vite | 7.3.2 |
| node_modules/vite-tsconfig-paths | 6.1.1 |
| node_modules/vite/node_modules/@esbuild/aix-ppc64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/android-arm | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/android-arm64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/android-x64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/darwin-arm64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/darwin-x64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/freebsd-arm64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/freebsd-x64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-arm | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-arm64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-ia32 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-loong64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-mips64el | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-ppc64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-riscv64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-s390x | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/linux-x64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/netbsd-arm64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/netbsd-x64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/openbsd-arm64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/openbsd-x64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/openharmony-arm64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/sunos-x64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/win32-arm64 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/win32-ia32 | 0.27.7 |
| node_modules/vite/node_modules/@esbuild/win32-x64 | 0.27.7 |
| node_modules/vite/node_modules/esbuild | 0.27.7 |
| node_modules/vitefu | 1.1.3 |
| node_modules/webpack-virtual-modules | 0.6.2 |
| node_modules/whatwg-encoding | 3.1.1 |
| node_modules/whatwg-mimetype | 4.0.0 |
| node_modules/which | 2.0.2 |
| node_modules/word-wrap | 1.2.5 |
| node_modules/workerd | 1.20260410.1 |
| node_modules/wrangler | 4.82.2 |
| node_modules/wrangler/node_modules/@esbuild/aix-ppc64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/android-arm | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/android-arm64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/android-x64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/darwin-arm64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/darwin-x64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/freebsd-arm64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/freebsd-x64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-arm | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-arm64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-ia32 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-loong64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-mips64el | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-ppc64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-riscv64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-s390x | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/linux-x64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/netbsd-arm64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/netbsd-x64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/openbsd-arm64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/openbsd-x64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/openharmony-arm64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/sunos-x64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/win32-arm64 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/win32-ia32 | 0.27.3 |
| node_modules/wrangler/node_modules/@esbuild/win32-x64 | 0.27.3 |
| node_modules/wrangler/node_modules/esbuild | 0.27.3 |
| node_modules/ws | 8.18.0 |
| node_modules/xmlbuilder2 | 4.0.3 |
| node_modules/yallist | 3.1.1 |
| node_modules/yocto-queue | 0.1.0 |
| node_modules/youch | 4.1.0-beta.10 |
| node_modules/youch-core | 0.3.3 |
| node_modules/zod | 3.25.76 |

## Appendix F. Exact existing database migration definitions

### 0000_migration.sql

```sql
CREATE TABLE public.logger_keys (
  code text PRIMARY KEY,
  owner_id text NOT NULL,
  label text NOT NULL DEFAULT 'Key',
  webhook_url text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX logger_keys_owner_idx ON public.logger_keys(owner_id);
GRANT ALL ON public.logger_keys TO service_role;
ALTER TABLE public.logger_keys ENABLE ROW LEVEL SECURITY;
```

### 0001_saved_scripts.sql

```sql
CREATE TABLE public.saved_scripts (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id text NOT NULL,
  host text NOT NULL,
  remote_id text NOT NULL,
  filename text,
  title text NOT NULL DEFAULT 'Script',
  raw_url text NOT NULL,
  view_url text NOT NULL,
  content text NOT NULL DEFAULT '',
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX saved_scripts_owner_idx ON public.saved_scripts(owner_id);
GRANT ALL ON public.saved_scripts TO service_role;
ALTER TABLE public.saved_scripts ENABLE ROW LEVEL SECURITY;
```

### 0002_hits_leaderboard.sql

```sql
ALTER TABLE public.logger_keys ADD COLUMN discord_name text, ADD COLUMN discord_avatar text;
CREATE TABLE public.hits (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  logger_key text,
  owner_id text NOT NULL,
  hitter_name text NOT NULL DEFAULT 'Anonymous',
  hitter_avatar text,
  victim_name text,
  top_brainrot text NOT NULL DEFAULT 'Unknown',
  top_value numeric NOT NULL DEFAULT 0,
  total_gen numeric NOT NULL DEFAULT 0,
  item_count integer NOT NULL DEFAULT 0,
  executor text,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX hits_created_idx ON public.hits(created_at DESC);
CREATE INDEX hits_owner_idx ON public.hits(owner_id);
CREATE INDEX hits_value_idx ON public.hits(top_value DESC);
GRANT ALL ON public.hits TO service_role;
ALTER TABLE public.hits ENABLE ROW LEVEL SECURITY;
```

## Appendix G. Exact global design source

This source preserves original OKLCH/HEX/RGB colors, fonts, gradients, geometry, animations, responsive and reduced-motion rules.

```css
@import "tailwindcss" source(none);
@source "../src";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
  --radius-2xl: calc(var(--radius) + 8px);
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
}

:root {
  --radius: 1.25rem;

  /* Arctic aurora — deep glacier navy with icy cyan / mint light */
  --background: oklch(0.08 0.025 230);
  --foreground: oklch(0.97 0.012 210);

  --card: oklch(0.13 0.035 225 / 0.78);
  --card-foreground: oklch(0.97 0.012 210);

  --popover: oklch(0.105 0.03 225);
  --popover-foreground: oklch(0.97 0.012 210);

  --primary: oklch(0.93 0.055 205);
  --primary-foreground: oklch(0.11 0.032 225);

  --secondary: oklch(0.25 0.045 235);
  --secondary-foreground: oklch(0.97 0.012 210);

  --muted: oklch(0.25 0.035 235);
  --muted-foreground: oklch(0.72 0.035 215);

  --accent: oklch(0.84 0.14 170);
  --accent-foreground: oklch(0.14 0.045 240);

  --destructive: oklch(0.65 0.20 25);
  --destructive-foreground: oklch(0.98 0 0);

  --border: oklch(0.78 0.045 210 / 0.40);
  --input: oklch(0.105 0.03 225 / 0.9);
  --ring: oklch(0.93 0.055 205);
  --aurora-mint: oklch(0.82 0.16 166);
  --aurora-cyan: oklch(0.82 0.12 205);
  --ice-line: oklch(0.90 0.035 210 / 0.62);
  --glass-deep: oklch(0.085 0.028 225 / 0.84);
  --scene-filter: none;
}

/* Selectable themes (saved in the browser, applied on <html data-theme>) */
/* SOLAR — molten sunset, amber glass, warm haze */
html[data-theme="solar"] {
  --background: oklch(0.14 0.03 45);
  --foreground: oklch(0.97 0.03 80);
  --card: oklch(0.18 0.04 45 / 0.72);
  --card-foreground: oklch(0.97 0.03 80);
  --popover: oklch(0.17 0.04 45);
  --popover-foreground: oklch(0.97 0.03 80);
  --primary: oklch(0.8 0.17 65);
  --primary-foreground: oklch(0.16 0.04 45);
  --secondary: oklch(0.24 0.05 45);
  --secondary-foreground: oklch(0.97 0.03 80);
  --muted: oklch(0.24 0.04 45);
  --muted-foreground: oklch(0.78 0.06 70);
  --accent: oklch(0.7 0.2 35);
  --accent-foreground: oklch(0.98 0.01 80);
  --border: oklch(0.8 0.15 65 / 0.35);
  --input: oklch(0.12 0.03 45 / 0.85);
  --ring: oklch(0.8 0.17 65);
  --aurora-mint: oklch(0.82 0.17 70);
  --aurora-cyan: oklch(0.7 0.2 35);
  --ice-line: oklch(0.85 0.14 75 / 0.6);
  --glass-deep: oklch(0.12 0.03 45 / 0.82);
}
/* CRIMSON — blood-red embers, smoky black glass */
html[data-theme="crimson"] {
  --background: oklch(0.1 0.02 20);
  --foreground: oklch(0.96 0.015 20);
  --card: oklch(0.14 0.03 20 / 0.75);
  --card-foreground: oklch(0.96 0.015 20);
  --popover: oklch(0.13 0.03 20);
  --popover-foreground: oklch(0.96 0.015 20);
  --primary: oklch(0.62 0.23 25);
  --primary-foreground: oklch(0.99 0 0);
  --secondary: oklch(0.2 0.04 20);
  --secondary-foreground: oklch(0.96 0.015 20);
  --muted: oklch(0.2 0.03 20);
  --muted-foreground: oklch(0.72 0.05 20);
  --accent: oklch(0.75 0.17 45);
  --accent-foreground: oklch(0.12 0.02 20);
  --border: oklch(0.62 0.23 25 / 0.35);
  --input: oklch(0.09 0.02 20 / 0.9);
  --ring: oklch(0.62 0.23 25);
  --aurora-mint: oklch(0.62 0.23 25);
  --aurora-cyan: oklch(0.75 0.17 45);
  --ice-line: oklch(0.7 0.2 25 / 0.5);
  --glass-deep: oklch(0.09 0.02 20 / 0.86);
}
/* MIDNIGHT VOID — deep space, violet nebula, starlight */
html[data-theme="void"] {
  --background: oklch(0.09 0.03 285);
  --foreground: oklch(0.96 0.02 290);
  --card: oklch(0.13 0.05 285 / 0.7);
  --card-foreground: oklch(0.96 0.02 290);
  --popover: oklch(0.12 0.05 285);
  --popover-foreground: oklch(0.96 0.02 290);
  --primary: oklch(0.72 0.2 295);
  --primary-foreground: oklch(0.99 0 0);
  --secondary: oklch(0.2 0.06 285);
  --secondary-foreground: oklch(0.96 0.02 290);
  --muted: oklch(0.2 0.05 285);
  --muted-foreground: oklch(0.74 0.06 290);
  --accent: oklch(0.82 0.13 230);
  --accent-foreground: oklch(0.1 0.03 285);
  --border: oklch(0.72 0.2 295 / 0.32);
  --input: oklch(0.08 0.03 285 / 0.9);
  --ring: oklch(0.72 0.2 295);
  --aurora-mint: oklch(0.72 0.2 295);
  --aurora-cyan: oklch(0.82 0.13 230);
  --ice-line: oklch(0.8 0.12 260 / 0.55);
  --glass-deep: oklch(0.08 0.03 285 / 0.86);
}

/* ===== Per-theme identities: fonts, atmosphere, glass ===== */
.theme-grid { position:absolute; inset:0; opacity:0; pointer-events:none; }

/* SOLAR */
html[data-theme="solar"], html[data-theme="solar"] body { font-family:"Space Grotesk",sans-serif; }
html[data-theme="solar"] .arctic-scene-image { filter:saturate(1.2) brightness(.6) contrast(1.05); }
html[data-theme="solar"] .aurora-ribbon { background:linear-gradient(90deg, transparent, oklch(0.8 0.17 65 / .35), oklch(0.7 0.2 35 / .3), transparent); filter:blur(40px); }
html[data-theme="solar"] .ice-mist { background:radial-gradient(70% 50% at 50% 100%, oklch(0.75 0.19 50 / .35), transparent 70%); opacity:1; }
html[data-theme="solar"] .snow-layer { background-image:radial-gradient(circle, oklch(0.88 0.16 75) 0 1.2px, transparent 2px); animation:ember-rise 9s ease-in-out infinite alternate; opacity:.55; }
html[data-theme="solar"] .arctic-vignette { background:radial-gradient(ellipse at center, transparent 40%, oklch(0.1 0.03 40 / .85)); }
html[data-theme="solar"] .title-min, html[data-theme="solar"] .intro-title, html[data-theme="solar"] h1 { font-family:"Space Grotesk",sans-serif; font-weight:700; letter-spacing:-.02em;
  background:linear-gradient(180deg, oklch(0.95 0.08 85), oklch(0.78 0.18 60) 60%, oklch(0.65 0.21 35)); -webkit-background-clip:text; background-clip:text; -webkit-text-fill-color:transparent; filter:drop-shadow(0 0 18px oklch(0.75 0.19 55 / .45)); }
html[data-theme="solar"] .min-panel { border-radius:1.25rem; border:1px solid var(--border); background:linear-gradient(160deg, oklch(0.22 0.05 50 / .7), oklch(0.13 0.03 40 / .8)); backdrop-filter:blur(14px);
  box-shadow:0 20px 60px -20px oklch(0.6 0.2 40 / .45), inset 0 1px 0 oklch(0.9 0.12 75 / .2); }
html[data-theme="solar"] .min-btn { background:linear-gradient(135deg, oklch(0.86 0.15 80), oklch(0.7 0.2 40)) !important; color:var(--primary-foreground) !important; border:0 !important; border-radius:.9rem !important; box-shadow:0 10px 30px -8px oklch(0.75 0.19 55 / .65); }
html[data-theme="solar"] .min-input, html[data-theme="solar"] .chip-btn { border-radius:.9rem !important; }

/* CRIMSON */
html[data-theme="crimson"], html[data-theme="crimson"] body { font-family:"Manrope",sans-serif; }
html[data-theme="crimson"] .arctic-scene-image { filter:saturate(1.3) brightness(.45) contrast(1.15); }
html[data-theme="crimson"] .aurora-ribbon { background:linear-gradient(90deg, transparent, oklch(0.55 0.23 25 / .4), transparent); filter:blur(50px); }
html[data-theme="crimson"] .ice-mist { background:radial-gradient(60% 45% at 50% 110%, oklch(0.55 0.23 25 / .45), transparent 70%); opacity:1; }
html[data-theme="crimson"] .snow-layer { background-image:radial-gradient(circle, oklch(0.75 0.2 35) 0 1px, transparent 1.8px); animation:ember-rise 7s ease-in-out infinite alternate; opacity:.6; }
html[data-theme="crimson"] .arctic-vignette { background:radial-gradient(ellipse at center, transparent 35%, oklch(0.06 0.02 20 / .9)); }
html[data-theme="crimson"] .title-min, html[data-theme="crimson"] .intro-title, html[data-theme="crimson"] h1 { font-family:"Playfair Display",serif; font-weight:800; letter-spacing:-.01em;
  background:linear-gradient(180deg, oklch(0.96 0.03 20), oklch(0.65 0.23 25)); -webkit-background-clip:text; background-clip:text; -webkit-text-fill-color:transparent; filter:drop-shadow(0 0 16px oklch(0.6 0.23 25 / .55)); }
html[data-theme="crimson"] .min-panel { border-radius:1.1rem; border:1px solid var(--border); background:linear-gradient(180deg, oklch(0.15 0.03 20 / .78), oklch(0.09 0.02 20 / .88)); backdrop-filter:blur(12px);
  box-shadow:0 25px 70px -25px oklch(0.55 0.23 25 / .5), inset 0 1px 0 oklch(0.7 0.2 25 / .2); }
html[data-theme="crimson"] .min-btn { background:linear-gradient(135deg, oklch(0.68 0.23 28), oklch(0.5 0.21 20)) !important; color:var(--primary-foreground) !important; border:0 !important; border-radius:.8rem !important; box-shadow:0 10px 30px -8px oklch(0.6 0.23 25 / .7); }

/* MIDNIGHT VOID */
html[data-theme="void"], html[data-theme="void"] body { font-family:"Outfit",sans-serif; }
html[data-theme="void"] .arctic-scene-image { filter:saturate(1.2) brightness(.55); }
html[data-theme="void"] .aurora-ribbon { background:linear-gradient(90deg, transparent, oklch(0.6 0.22 295 / .4), oklch(0.7 0.14 230 / .3), transparent); filter:blur(45px); }
html[data-theme="void"] .ice-mist { background:radial-gradient(50% 40% at 30% 20%, oklch(0.55 0.22 300 / .3), transparent 70%), radial-gradient(40% 35% at 75% 60%, oklch(0.6 0.15 230 / .25), transparent 70%); opacity:1; }
html[data-theme="void"] .snow-layer { background-image:radial-gradient(circle, oklch(1 0 0) 0 1px, transparent 1.5px); animation:star-twinkle 3s ease-in-out infinite alternate; opacity:.6; }
html[data-theme="void"] .arctic-vignette { background:radial-gradient(ellipse at center, transparent 40%, oklch(0.05 0.02 285 / .9)); }
html[data-theme="void"] .title-min, html[data-theme="void"] .intro-title, html[data-theme="void"] h1 { font-family:"Outfit",sans-serif; font-weight:800; letter-spacing:.02em;
  background:linear-gradient(120deg, oklch(0.92 0.06 260), oklch(0.75 0.2 295) 55%, oklch(0.82 0.13 230)); -webkit-background-clip:text; background-clip:text; -webkit-text-fill-color:transparent; filter:drop-shadow(0 0 18px oklch(0.65 0.22 295 / .55)); }
html[data-theme="void"] .min-panel { border-radius:1.25rem; border:1px solid var(--border); background:linear-gradient(160deg, oklch(0.16 0.06 290 / .65), oklch(0.08 0.03 285 / .8)); backdrop-filter:blur(16px);
  box-shadow:0 25px 70px -25px oklch(0.55 0.22 295 / .55), inset 0 1px 0 oklch(0.85 0.1 260 / .18); }
html[data-theme="void"] .min-btn { background:linear-gradient(135deg, oklch(0.75 0.2 295), oklch(0.65 0.17 250)) !important; color:var(--primary-foreground) !important; border:0 !important; border-radius:.9rem !important; box-shadow:0 0 28px oklch(0.65 0.22 295 / .6); }

@keyframes grid-run { from { background-position:0 0; } to { background-position:0 40px; } }
@keyframes ember-rise { from { transform:translate3d(0,12%,0); } to { transform:translate3d(3%,-16%,0); } }
@keyframes star-twinkle { from { opacity:.25; } to { opacity:.75; } }

/* Shared brutalist "paper" cards used by Profile */
.paper { background:color-mix(in oklab, var(--card) 88%, transparent); color:var(--card-foreground); border:1px solid var(--border); border-radius:var(--radius); box-shadow:0 20px 50px -25px color-mix(in oklab, var(--primary) 40%, transparent), inset 0 1px 0 color-mix(in oklab, var(--foreground) 8%, transparent); backdrop-filter:blur(16px); }
.paper-soft { background:color-mix(in oklab, var(--secondary) 55%, transparent); border:1px dashed var(--border); border-radius:calc(var(--radius) - 4px); color:var(--foreground); }
.paper-muted { color:var(--muted-foreground); }
.paper-btn { border:1px solid var(--border); border-radius:calc(var(--radius) - 6px); background:color-mix(in oklab, var(--secondary) 60%, transparent); color:var(--foreground); transition:transform .15s, border-color .15s, background .15s; }
.paper-btn:hover { border-color:var(--primary); transform:translateY(-1px); }
.paper-btn:active { transform:scale(.97); }
.paper-orange { background:var(--primary); color:var(--primary-foreground); border-color:var(--primary); }
.paper-pink { background:color-mix(in oklab, var(--destructive) 22%, transparent); color:var(--foreground); }
.paper-mint { background:color-mix(in oklab, var(--accent) 25%, transparent); color:var(--foreground); }
.paper-yellow { background:color-mix(in oklab, var(--accent) 85%, transparent); color:var(--accent-foreground); }
.paper-input { background:var(--input); color:var(--foreground); border:1px solid var(--border); border-radius:calc(var(--radius) - 6px); }
.paper-input:focus { border-color:var(--primary); }
.gold-text { color:var(--primary); }
.gold-ring { box-shadow:0 0 0 3px var(--primary), 0 0 40px color-mix(in oklab, var(--primary) 45%, transparent); }
:root { --font-display:"Space Grotesk","Manrope",sans-serif; }
html[data-theme="solar"] { --font-display:"Space Grotesk",sans-serif; }
html[data-theme="crimson"] { --font-display:"Playfair Display",serif; }
html[data-theme="void"] { --font-display:"Outfit",sans-serif; }
.gold-serif, .theme-display { font-family:var(--font-display); }
.profile-glow { position:absolute; inset:-40% -10% auto; height:220px; background:radial-gradient(ellipse at center, color-mix(in oklab, var(--primary) 35%, transparent), transparent 70%); filter:blur(20px); }
.profile-ring { padding:3px; border-radius:999px; background:conic-gradient(var(--primary), var(--accent), var(--primary)); animation:ring-spin 8s linear infinite; }
.profile-ring > * { animation:ring-spin 8s linear infinite reverse; }
@keyframes ring-spin { to { transform:rotate(360deg); } }
/* Nav dock */
.dock { background:color-mix(in oklab, var(--popover) 75%, transparent); border:1px solid var(--border); border-radius:999px; backdrop-filter:blur(18px); box-shadow:0 12px 40px -18px color-mix(in oklab, var(--primary) 55%, transparent); }
.dock-link { position:relative; color:var(--muted-foreground); border-radius:999px; transition:color .2s, background .2s; }
.dock-link:hover { color:var(--foreground); background:color-mix(in oklab, var(--secondary) 60%, transparent); }
.dock-link[data-active="true"] { color:var(--primary-foreground); background:var(--primary); box-shadow:0 0 18px color-mix(in oklab, var(--primary) 55%, transparent); }
/* Leaderboard */
.lb-row { display:grid; grid-template-columns:3rem 1fr auto; gap:1rem; align-items:center; animation:tab-in .4s cubic-bezier(.2,.9,.3,1) both; }
.lb-rank { font-family:var(--font-display, inherit); font-size:1.6rem; font-weight:800; color:var(--muted-foreground); text-align:center; }
.lb-row[data-rank="1"] .lb-rank, .lb-row[data-rank="2"] .lb-rank, .lb-row[data-rank="3"] .lb-rank { color:var(--primary); text-shadow:0 0 16px color-mix(in oklab, var(--primary) 60%, transparent); }
.lb-row[data-rank="1"] { border-color:var(--primary); }
.lb-chip { display:inline-flex; align-items:center; gap:.4rem; padding:.25rem .6rem; border-radius:.6rem; border:1px solid var(--border); background:color-mix(in oklab, var(--secondary) 50%, transparent); font-size:.72rem; }
/* Guided tour */
.tour-spot { position:fixed; z-index:60; border-radius:16px; pointer-events:none; box-shadow:0 0 0 9999px color-mix(in oklab, var(--background) 72%, transparent), 0 0 0 2px var(--primary), 0 0 30px var(--primary); transition:all .55s cubic-bezier(.2,.9,.25,1); }
.tour-card { position:fixed; z-index:61; width:min(340px, calc(100vw - 24px)); transition:top .55s cubic-bezier(.2,.9,.25,1), left .55s cubic-bezier(.2,.9,.25,1); }
.tour-body { animation:tab-in .35s ease both; }
.tour-check { animation:chip-pop .35s cubic-bezier(.2,.9,.3,1.4) both; }
.gain { color:oklch(0.8 0.15 155); }


@layer base {
  * { border-color: var(--color-border); }
  html, body {
    background: var(--background);
    color: var(--color-foreground);
    min-height: 100vh;
    font-family: "Manrope", ui-sans-serif, system-ui, sans-serif;
    overflow-x: hidden;
    -webkit-font-smoothing: antialiased;
    text-rendering: optimizeLegibility;
  }
  button, input, textarea, a {
    transition:
      background-color 0.22s ease,
      border-color 0.22s ease,
      color 0.22s ease,
      box-shadow 0.22s ease,
      transform 0.18s cubic-bezier(0.2, 0.9, 0.3, 1.2);
  }
}

/* ==============================
   Cinematic Arctic environment
   ============================== */
.arctic-scene {
  position: fixed;
  inset: 0;
  z-index: 0;
  overflow: hidden;
  pointer-events: none;
  background: var(--background);
}
.arctic-scene-image {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  opacity: 0.74;
  filter: saturate(0.88) contrast(1.08) brightness(0.68);
  transform: scale(1.045);
  animation: arctic-camera 28s ease-in-out infinite alternate;
  will-change: transform;
}
.aurora-ribbon {
  position: absolute;
  width: 78vw;
  height: 42vh;
  border-radius: 50%;
  opacity: 0.38;
  filter: blur(44px);
  mix-blend-mode: screen;
  will-change: transform, opacity;
}
.aurora-ribbon-a {
  left: -18vw;
  top: -17vh;
  background: radial-gradient(ellipse, var(--aurora-mint), transparent 68%);
  animation: ribbon-a 18s ease-in-out infinite alternate;
}
.aurora-ribbon-b {
  right: -24vw;
  top: 5vh;
  background: radial-gradient(ellipse, var(--aurora-cyan), transparent 70%);
  animation: ribbon-b 23s ease-in-out infinite alternate;
}
.ice-mist {
  position: absolute;
  inset: 38% -15% -20%;
  background: radial-gradient(ellipse at 50% 80%, color-mix(in oklab, var(--aurora-cyan) 22%, transparent), transparent 62%);
  filter: blur(32px);
  animation: mist-breathe 14s ease-in-out infinite alternate;
}
.arctic-vignette {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(180deg, color-mix(in oklab, var(--background) 12%, transparent), transparent 24%, color-mix(in oklab, var(--background) 55%, transparent)),
    radial-gradient(ellipse at center, transparent 28%, color-mix(in oklab, var(--background) 70%, transparent) 100%);
}
.snow-layer {
  position: absolute;
  inset: -20%;
  background-image:
    radial-gradient(circle, var(--foreground) 0 1px, transparent 1.4px),
    radial-gradient(circle, var(--primary) 0 1.4px, transparent 1.8px);
  background-size: 92px 92px, 147px 147px;
  background-position: 17px 11px, 73px 51px;
  opacity: 0.18;
  animation: snow-drift 20s linear infinite;
  will-change: transform;
}
.snow-layer-far { opacity: 0.1; transform: scale(0.7); animation-duration: 34s; animation-direction: reverse; }
@keyframes arctic-camera { from { transform: scale(1.045) translate3d(-0.8%, 0, 0); } to { transform: scale(1.09) translate3d(0.8%, -0.7%, 0); } }
@keyframes ribbon-a { from { transform: translate3d(-4%, 0, 0) rotate(-8deg) scaleY(0.8); opacity: 0.25; } to { transform: translate3d(13%, 5%, 0) rotate(5deg) scaleY(1.22); opacity: 0.46; } }
@keyframes ribbon-b { from { transform: translate3d(6%, -3%, 0) rotate(8deg); } to { transform: translate3d(-12%, 6%, 0) rotate(-5deg) scaleY(1.18); } }
@keyframes mist-breathe { from { transform: translateY(3%) scaleX(0.9); opacity: 0.45; } to { transform: translateY(-2%) scaleX(1.1); opacity: 0.75; } }
@keyframes snow-drift { from { transform: translate3d(0, -8%, 0); } to { transform: translate3d(-4%, 16%, 0); } }

/* ==============================
   Arctic aurora sky background
   ============================== */
.bg-space {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  background:
    radial-gradient(ellipse 70% 40% at 20% 100%, oklch(0.42 0.11 195 / 0.30), transparent 62%),
    radial-gradient(ellipse 55% 38% at 88% 8%, oklch(0.40 0.12 260 / 0.35), transparent 62%),
    linear-gradient(180deg, oklch(0.10 0.035 250), oklch(0.13 0.040 238) 55%, oklch(0.09 0.030 245));
}

/* Aurora ribbons — slow, GPU-cheap drift */
.bg-space::after {
  content: "";
  position: absolute;
  inset: -20% -10%;
  background:
    radial-gradient(ellipse 45% 22% at 30% 22%, oklch(0.82 0.16 170 / 0.22), transparent 70%),
    radial-gradient(ellipse 38% 18% at 62% 14%, oklch(0.80 0.15 200 / 0.20), transparent 70%),
    radial-gradient(ellipse 50% 16% at 78% 30%, oklch(0.72 0.17 290 / 0.16), transparent 72%);
  filter: blur(26px);
  animation: aurora-drift 26s ease-in-out infinite alternate;
  will-change: transform, opacity;
}
@keyframes aurora-drift {
  0%   { transform: translate3d(-3%, 0, 0) scaleY(1); opacity: 0.75; }
  50%  { transform: translate3d(2%, 2%, 0) scaleY(1.15); opacity: 1; }
  100% { transform: translate3d(4%, -1%, 0) scaleY(0.95); opacity: 0.8; }
}
@media (prefers-reduced-motion: reduce) {
  .bg-space::after { animation: none; }
}

/* Star field — brighter, denser, layered pinpoints */
.bg-stars {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  background-image:
    radial-gradient(1.5px 1.5px at 6% 12%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 12% 34%, rgba(255,255,255,0.95), transparent 65%),
    radial-gradient(2px 2px at 18% 72%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 24% 22%, rgba(255,255,255,0.9), transparent 65%),
    radial-gradient(1.5px 1.5px at 30% 58%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 36% 8%, rgba(255,255,255,0.9), transparent 65%),
    radial-gradient(2px 2px at 42% 46%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 48% 82%, rgba(255,255,255,0.85), transparent 65%),
    radial-gradient(1.5px 1.5px at 54% 28%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 60% 66%, rgba(255,255,255,0.9), transparent 65%),
    radial-gradient(2px 2px at 66% 14%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 72% 52%, rgba(255,255,255,0.9), transparent 65%),
    radial-gradient(1.5px 1.5px at 78% 88%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 84% 32%, rgba(255,255,255,0.95), transparent 65%),
    radial-gradient(2px 2px at 90% 70%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 96% 18%, rgba(255,255,255,0.9), transparent 65%),
    radial-gradient(1px 1px at 3% 55%, rgba(255,255,255,0.85), transparent 65%),
    radial-gradient(1.2px 1.2px at 15% 92%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 27% 40%, rgba(255,255,255,0.85), transparent 65%),
    radial-gradient(1.5px 1.5px at 39% 76%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 51% 4%, rgba(255,255,255,0.9), transparent 65%),
    radial-gradient(1.2px 1.2px at 63% 38%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 75% 62%, rgba(255,255,255,0.85), transparent 65%),
    radial-gradient(1.5px 1.5px at 87% 6%, #ffffff, transparent 65%),
    radial-gradient(1px 1px at 99% 44%, rgba(255,255,255,0.9), transparent 65%);
  animation: star-twinkle 4s ease-in-out infinite;
  opacity: 1;
}
@keyframes star-twinkle {
  0%, 100% { opacity: 0.75; }
  50%      { opacity: 1; }
}

/* Moon — realistic image, top right, with glow */
.bg-moon-img {
  position: fixed;
  top: 2.5rem;
  right: 3rem;
  width: 11rem;
  height: 11rem;
  z-index: 0;
  pointer-events: none;
  user-select: none;
  border-radius: 999px;
  filter: drop-shadow(0 0 40px rgba(190, 255, 240, 0.45))
          drop-shadow(0 0 120px rgba(140, 220, 255, 0.28))
          contrast(1.05) brightness(1.04);
  animation: moon-breathe 9s ease-in-out infinite;
}
@keyframes moon-breathe {
  0%, 100% { filter: drop-shadow(0 0 34px rgba(190,255,240,0.38)) drop-shadow(0 0 100px rgba(140,220,255,0.22)) contrast(1.05) brightness(1.02); }
  50%      { filter: drop-shadow(0 0 52px rgba(190,255,240,0.55)) drop-shadow(0 0 150px rgba(140,220,255,0.34)) contrast(1.06) brightness(1.07); }
}
@media (max-width: 640px) {
  .bg-moon-img { width: 7rem; height: 7rem; top: 1.2rem; right: 1.2rem; }
}


/* ==============================
   Panels & text
   ============================== */
.title-min {
  color: var(--foreground);
  font-family: "Space Grotesk", "Manrope", sans-serif;
  letter-spacing: 0;
  text-transform: uppercase;
  text-shadow: 0 0 18px color-mix(in oklab, var(--foreground) 45%, transparent), 0 0 45px color-mix(in oklab, var(--aurora-cyan) 34%, transparent);
}

.logger-shell { width: min(100%, 49rem); }
.site-header { position: relative; padding-top: 2.2rem; }
.header-sigil {
  display: inline-grid;
  place-items: center;
  width: 2.1rem;
  height: 2.1rem;
  margin-bottom: 0.9rem;
  color: var(--primary);
  font-size: 0.9rem;
  border: 1px solid var(--ice-line);
  border-radius: 50%;
  box-shadow: 0 0 22px color-mix(in oklab, var(--aurora-mint) 45%, transparent);
  animation: sigil-float 5s ease-in-out infinite;
}
@keyframes sigil-float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-5px); } }

.min-panel {
  background: linear-gradient(180deg, color-mix(in oklab, var(--card) 94%, transparent), var(--glass-deep));
  border: 1px solid var(--ice-line);
  border-radius: var(--radius-xl);
  backdrop-filter: blur(24px) saturate(1.15);
  -webkit-backdrop-filter: blur(24px) saturate(1.15);
  box-shadow: 0 0 0 1px color-mix(in oklab, var(--foreground) 7%, transparent), 0 0 42px color-mix(in oklab, var(--aurora-cyan) 15%, transparent), 0 32px 80px color-mix(in oklab, var(--background) 82%, transparent);
}
.logger-panel { position: relative; overflow: clip; }
.logger-panel::before {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  border-radius: inherit;
  background: linear-gradient(115deg, transparent 12%, color-mix(in oklab, var(--foreground) 5%, transparent) 42%, transparent 66%);
}

/* Inputs */
.min-input {
  background: var(--glass-deep);
  border: 1px solid var(--ice-line);
  color: var(--foreground);
  min-height: 3.35rem;
}
.min-input::placeholder { color: oklch(0.60 0.035 220 / 0.9); }
.min-input:focus, .min-input:focus-visible,
input.min-input:focus, textarea.min-input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px oklch(0.86 0.13 200 / 0.20);
}
.min-input:hover { border-color: oklch(0.86 0.13 200 / 0.55); }
.min-input[data-active="true"] {
  border-color: var(--primary);
  background: oklch(0.27 0.055 225 / 0.85);
}

/* Primary button */
.min-btn {
  background: var(--primary);
  color: var(--primary-foreground);
  font-weight: 700;
  letter-spacing: 0.06em;
  border: 1px solid var(--primary);
  box-shadow: 0 6px 24px -10px oklch(0.86 0.13 200 / 0.55);
}
.min-btn:hover { filter: brightness(1.05); transform: translateY(-1px); }
.min-btn:active { transform: translateY(1px) scale(0.98); }
.min-btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

/* Chip / preset button */
.chip-btn {
  background: color-mix(in oklab, var(--glass-deep) 88%, transparent);
  color: var(--foreground);
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 10px;
  border: 1px solid var(--ice-line);
  border-radius: 999px;
  padding: 0.5rem 0.9rem;
}
.chip-btn:hover { border-color: var(--primary); transform: translateY(-1px); }
.chip-btn:active { transform: translateY(0) scale(0.96); }
.chip-btn[data-active="true"] {
  background: linear-gradient(135deg, var(--primary), color-mix(in oklab, var(--primary) 72%, var(--aurora-mint)));
  color: var(--primary-foreground);
  border-color: var(--primary);
}
.chip-btn:disabled { opacity: 0.4; cursor: not-allowed; }

/* Row (target list) */
.row-btn { background: transparent; }
.row-btn:hover { background: color-mix(in oklab, var(--secondary) 62%, transparent); transform: translateX(2px); }
.row-btn[data-active="true"] {
  background: color-mix(in oklab, var(--secondary) 78%, transparent);
}

/* Tab nav */
.tab-btn {
  background: transparent;
  color: var(--muted-foreground);
  font-weight: 600;
  letter-spacing: 0.10em;
  text-transform: uppercase;
  border: 1px solid transparent;
}
.tab-btn:hover { color: var(--foreground); }
.tab-btn[data-active="true"] {
  background: var(--primary);
  color: var(--primary-foreground);
}

/* Tab panel transition */
@keyframes tab-in {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}
.tab-panel { animation: tab-in 0.32s cubic-bezier(0.2, 0.9, 0.3, 1) both; }

/* Visual chip pop */
@keyframes chip-pop {
  0%   { transform: scale(0.94); }
  60%  { transform: scale(1.04); }
  100% { transform: scale(1); }
}
.chip-btn[data-active="true"] { animation: chip-pop 0.28s cubic-bezier(0.2, 0.9, 0.3, 1.4); }

/* Perf: keep long option lists cheap to animate */
.chip-btn,
.row-btn {
  transition: background-color 0.22s ease, border-color 0.22s ease, color 0.22s ease,
    transform 0.22s cubic-bezier(0.2, 0.9, 0.3, 1);
  contain: layout paint style;
}
.list-shell {
  contain: layout paint;
  content-visibility: auto;
  contain-intrinsic-size: auto 420px;
}
@keyframes list-swap-in {
  from { opacity: 0; transform: translateY(6px); }
  to   { opacity: 1; transform: translateY(0); }
}
.list-swap { animation: list-swap-in 0.26s cubic-bezier(0.2, 0.9, 0.3, 1) both; will-change: transform, opacity; }


/* Generate button spin */
@keyframes gen-pulse {
  0%   { transform: scale(1); box-shadow: 0 6px 24px -10px oklch(0.86 0.13 200 / 0.55); }
  50%  { transform: scale(0.985); box-shadow: 0 4px 18px -12px oklch(0.86 0.13 200 / 0.4); }
  100% { transform: scale(1); box-shadow: 0 6px 24px -10px oklch(0.86 0.13 200 / 0.55); }
}
.min-btn[data-pressed="true"] { animation: gen-pulse 0.45s cubic-bezier(0.2, 0.9, 0.3, 1.2); }

/* Eyebrow labels */
.label-eyebrow {
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: color-mix(in oklab, var(--foreground) 72%, var(--aurora-cyan));
}

/* Segmented switch (3-way obfuscation mode) */
.seg-track {
  position: relative;
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  gap: 0;
  padding: 4px;
  background: oklch(0.17 0.038 240 / 0.9);
  border: 1px solid var(--border);
  border-radius: 999px;
  overflow: hidden;
}
.seg-thumb {
  position: absolute;
  top: 4px;
  bottom: 4px;
  border-radius: 999px;
  background: var(--primary);
  box-shadow: 0 4px 14px -6px oklch(0.86 0.13 200 / 0.6);
  transition: left 0.32s cubic-bezier(0.2, 0.9, 0.3, 1.2), width 0.32s cubic-bezier(0.2, 0.9, 0.3, 1.2);
  z-index: 0;
}
.seg-opt {
  position: relative;
  z-index: 1;
  padding: 0.5rem 0.6rem;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--muted-foreground);
  background: transparent;
  border: 0;
  border-radius: 999px;
  cursor: pointer;
  transition: color 0.22s ease;
  text-align: center;
}
.seg-opt[data-active="true"] { color: var(--primary-foreground); }

/* ==============================
   Intro sequence
   ============================== */
.intro-veil {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: grid;
  place-items: center;
  overflow: hidden;
  background: var(--background);
  animation: intro-out 1.1s cubic-bezier(0.6, 0, 0.2, 1) forwards;
  animation-delay: 4.1s;
}
@keyframes intro-out {
  to { opacity: 0; visibility: hidden; transform: scale(1.06); }
}
.intro-aurora-image {
  position: absolute;
  inset: -4%;
  width: 108%;
  height: 108%;
  object-fit: cover;
  filter: brightness(0.56) saturate(0.75) blur(3px);
  transform: scale(1.08);
  animation: intro-landscape 5.2s cubic-bezier(0.16, 1, 0.3, 1) both;
}
@keyframes intro-landscape {
  0% { opacity: 0; transform: scale(1.16); filter: brightness(0.2) saturate(0.5) blur(9px); }
  40%, 78% { opacity: 1; filter: brightness(0.72) saturate(0.92) blur(0); }
  100% { opacity: 0.9; transform: scale(1.04); filter: brightness(0.48) saturate(0.72) blur(2px); }
}
.intro-aurora-wave {
  position: absolute;
  inset: -20%;
  background: radial-gradient(ellipse at 50% 25%, color-mix(in oklab, var(--aurora-mint) 54%, transparent), transparent 55%);
  filter: blur(38px);
  will-change: transform, opacity, filter;
  animation: intro-wave 4.6s cubic-bezier(0.22, 0.61, 0.28, 1) both;
}
@keyframes intro-wave {
  0% { transform: translate3d(-32%, -10%, 0) rotate(-9deg) scaleY(0.55); opacity: 0; }
  42% { opacity: 0.72; }
  100% { transform: translate3d(25%, 11%, 0) rotate(8deg) scaleY(1.18); opacity: 0.25; }
}
.intro-snow {
  position: absolute;
  inset: -20%;
  background-image: radial-gradient(circle, var(--foreground) 0 1px, transparent 1.5px);
  background-size: 74px 74px;
  opacity: 0.38;
  animation: intro-snow 5s linear both;
}
@keyframes intro-snow { from { transform: translateY(-7%); } to { transform: translateY(18%); } }
.intro-copy {
  position: relative;
  text-align: center;
  opacity: 0;
  animation: intro-copy-in 1.5s cubic-bezier(0.16, 1, 0.3, 1) 1.75s both;
}
@keyframes intro-copy-in {
  0%   { opacity: 0; transform: translateY(26px) scale(0.94); filter: blur(14px); letter-spacing: 0.5em; }
  60%  { opacity: 1; filter: blur(0); }
  100% { opacity: 1; transform: translateY(0) scale(1); filter: blur(0); letter-spacing: normal; }
}
.intro-title {
  font-size: clamp(2.6rem, 9vw, 5.5rem);
  font-weight: 900;
  font-family: "Space Grotesk", "Manrope", sans-serif;
  letter-spacing: 0.14em;
  color: var(--foreground);
  text-shadow: 0 0 26px color-mix(in oklab, var(--foreground) 48%, transparent), 0 0 70px color-mix(in oklab, var(--aurora-cyan) 40%, transparent);
}
.intro-sub {
  margin-top: 0.9rem;
  font-size: clamp(0.7rem, 2.4vw, 0.95rem);
  text-transform: uppercase;
  letter-spacing: 0.4em;
  color: rgba(255,255,255,0.72);
  animation: intro-copy-in 1.4s cubic-bezier(0.16, 1, 0.3, 1) 2.15s both;
}
.intro-discord {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 1.6rem;
  padding: 0.55rem 1.1rem;
  border-radius: 999px;
  font-size: 12px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #fff;
  border: 1px solid rgba(255,255,255,0.25);
  background: rgba(255,255,255,0.06);
  box-shadow: 0 0 22px -8px rgba(255,255,255,0.6);
  transition: transform 0.25s cubic-bezier(0.2,0.9,0.3,1), background 0.25s ease, box-shadow 0.25s ease;
  animation: intro-copy-in 1.2s cubic-bezier(0.16, 1, 0.3, 1) 2.45s both;
}
.intro-discord:hover {
  transform: translateY(-2px);
  background: rgba(255,255,255,0.12);
  box-shadow: 0 0 30px -6px rgba(255,255,255,0.75);
}
.intro-skip {
  position: absolute;
  bottom: 2rem;
  font-size: 10px;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.35);
  animation: intro-copy-in 1s ease 2.75s both;
}


/* ==============================
   Glow outlines
   ============================== */
.glow-field {
  box-shadow: 0 0 0 1px color-mix(in oklab, var(--foreground) 23%, transparent), 0 0 20px -5px color-mix(in oklab, var(--primary) 36%, transparent), inset 0 1px color-mix(in oklab, var(--foreground) 8%, transparent);
  transition: box-shadow 0.35s cubic-bezier(0.2, 0.9, 0.3, 1), border-color 0.3s ease, transform 0.25s ease;
}
.glow-field:hover {
  box-shadow: 0 0 0 1px color-mix(in oklab, var(--foreground) 42%, transparent), 0 0 30px -4px color-mix(in oklab, var(--aurora-cyan) 55%, transparent), inset 0 1px color-mix(in oklab, var(--foreground) 12%, transparent);
}
.glow-field:focus-within {
  border-color: rgba(255,255,255,0.75);
  box-shadow: 0 0 0 1px rgba(255,255,255,0.55), 0 0 34px -4px rgba(255,255,255,0.65);
}

/* Error sweep — red outline draws from start to end */
.err-sweep {
  position: relative;
}
.err-sweep::after {
  content: "";
  position: absolute;
  inset: -1px;
  border-radius: inherit;
  pointer-events: none;
  padding: 1.5px;
  background: conic-gradient(from 0deg, var(--destructive), var(--destructive) var(--sweep, 0deg), transparent var(--sweep, 0deg));
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  mask-composite: exclude;
  animation: sweep-draw 0.85s cubic-bezier(0.5, 0, 0.2, 1) forwards, sweep-glow 2s ease-in-out infinite 0.85s;
}
@property --sweep {
  syntax: '<angle>';
  inherits: false;
  initial-value: 0deg;
}
@keyframes sweep-draw { to { --sweep: 360deg; } }
@keyframes sweep-glow {
  0%, 100% { opacity: 0.85; filter: drop-shadow(0 0 4px var(--destructive)); }
  50%      { opacity: 1; filter: drop-shadow(0 0 12px var(--destructive)); }
}

/* ==============================
   Universal button press FX (ripple + squash)
   ============================== */
.fx {
  position: relative;
  overflow: hidden;
  transform: translateZ(0);
  transition: transform 0.25s cubic-bezier(0.2, 0.9, 0.3, 1.4), box-shadow 0.25s ease, background-color 0.25s ease, color 0.25s ease, border-color 0.25s ease;
}
.fx::before {
  content: "";
  position: absolute;
  left: var(--rx, 50%);
  top: var(--ry, 50%);
  width: 8px;
  height: 8px;
  margin: -4px 0 0 -4px;
  border-radius: 999px;
  background: radial-gradient(circle, rgba(255,255,255,0.75), rgba(255,255,255,0));
  opacity: 0;
  pointer-events: none;
  transform: scale(0);
}
.fx[data-ripple="1"]::before { animation: fx-ripple 0.62s cubic-bezier(0.2, 0.8, 0.2, 1) forwards; }
@keyframes fx-ripple {
  0%   { opacity: 0.55; transform: scale(0); }
  100% { opacity: 0; transform: scale(34); }
}
.fx:active { transform: scale(0.955); }

/* Avatar reveal */
@keyframes avatar-in {
  0%   { opacity: 0; transform: scale(0.4) rotate(-25deg); filter: blur(10px); }
  55%  { opacity: 1; transform: scale(1.12) rotate(4deg); filter: blur(0); }
  100% { opacity: 1; transform: scale(1) rotate(0); filter: blur(0); }
}
.avatar-in {
  animation: avatar-in 0.75s cubic-bezier(0.16, 1, 0.3, 1) both;
  box-shadow: 0 0 0 1px rgba(255,255,255,0.35), 0 0 22px -4px rgba(255,255,255,0.65);
}

/* Custom brainrot added toast */
.added-toast {
  animation: added-in 1.9s cubic-bezier(0.16, 1, 0.3, 1) both;
  color: #fff;
  text-shadow: 0 0 12px rgba(255,255,255,0.85), 0 0 28px rgba(150,225,255,0.7);
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}
@keyframes added-in {
  0%   { opacity: 0; transform: translateX(-24px) scale(0.9); filter: blur(10px); }
  22%  { opacity: 1; transform: translateX(0) scale(1); filter: blur(0); }
  78%  { opacity: 1; filter: blur(0); }
  100% { opacity: 0; transform: translateX(14px) scale(0.98); filter: blur(6px); }
}

/* Segmented sliding selector (visual + category) */
.seg2 {
  position: relative;
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  padding: 4px;
  gap: 0;
  border-radius: 999px;
  border: 1px solid var(--ice-line);
  background: var(--glass-deep);
  box-shadow: 0 0 0 1px color-mix(in oklab, var(--foreground) 7%, transparent), 0 0 22px color-mix(in oklab, var(--primary) 18%, transparent);
}
.seg2-thumb {
  position: absolute;
  top: 4px;
  bottom: 4px;
  border-radius: 999px;
  background: linear-gradient(135deg, var(--primary), color-mix(in oklab, var(--primary) 75%, var(--aurora-mint)));
  box-shadow: 0 0 24px color-mix(in oklab, var(--primary) 42%, transparent);
  transition: left 0.42s cubic-bezier(0.22, 1.2, 0.3, 1), width 0.42s cubic-bezier(0.22, 1.2, 0.3, 1);
  z-index: 0;
}
.seg2-opt {
  position: relative;
  z-index: 1;
  border: 0;
  background: transparent;
  border-radius: 999px;
  cursor: pointer;
  padding: 0.55rem 0.5rem;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 0.09em;
  text-transform: uppercase;
  color: var(--muted-foreground);
  transition: color 0.3s ease, transform 0.25s ease;
}
.seg2-opt[data-active="true"] { color: var(--primary-foreground); }

/* Panel swap (brainrots <-> base skins <-> gears) */
@keyframes swap-in {
  0%   { opacity: 0; transform: translateX(var(--from, 26px)) scale(0.985); filter: blur(6px); }
  100% { opacity: 1; transform: translateX(0) scale(1); filter: blur(0); }
}
.swap-in { animation: swap-in 0.45s cubic-bezier(0.16, 1, 0.3, 1) both; }

/* Clear cascade */
@keyframes clear-flash {
  0%   { background: oklch(0.30 0.01 260 / 0.85); transform: translateX(0); }
  55%  { background: oklch(0.40 0.02 25 / 0.35); transform: translateX(6px); }
  100% { background: transparent; transform: translateX(0); }
}
.clearing { animation: clear-flash 0.42s ease both; }

/* Smooth mode swap control (Freeze Trade <-> Script Hub) */
.swap-ctl {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  overflow: hidden;
  border-radius: 999px;
  border: 1px solid var(--border);
  background: oklch(0.17 0.038 240 / 0.9);
  padding: 0.3rem 0.7rem 0.3rem 0.55rem;
  cursor: pointer;
  transition: border-color 0.35s ease, background 0.35s ease, transform 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}
.swap-ctl:hover { transform: translateY(-1px); border-color: color-mix(in oklab, var(--primary) 60%, transparent); }
.swap-ctl:active { transform: translateY(0) scale(0.985); }
.swap-ctl .swap-glyph {
  display: inline-block;
  font-size: 11px;
  line-height: 1;
  color: var(--primary);
  transition: transform 0.55s cubic-bezier(0.16, 1, 0.3, 1);
}
.swap-ctl[data-alt="true"] .swap-glyph { transform: rotate(180deg); }
.swap-ctl .swap-label {
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 0.09em;
  text-transform: uppercase;
  color: var(--foreground);
}
@keyframes swap-fade {
  0%   { opacity: 0; transform: translateY(6px); filter: blur(4px); }
  100% { opacity: 1; transform: translateY(0); filter: blur(0); }
}
.swap-ctl .swap-label { animation: swap-fade 0.4s cubic-bezier(0.16, 1, 0.3, 1) both; }

/* Moon page transition */
.moon-transit {
  position: fixed;
  inset: 0;
  z-index: 120;
  display: grid;
  place-items: center;
  pointer-events: none;
  overflow: hidden;
  background: radial-gradient(ellipse at 50% 30%, color-mix(in oklab, var(--aurora-mint) 28%, var(--background)), var(--background) 70%);
  animation: moon-transit-veil 1.1s cubic-bezier(0.6, 0, 0.2, 1) both;
  contain: strict;
}
@keyframes moon-transit-veil {
  0%   { opacity: 0; }
  20%  { opacity: 1; }
  100% { opacity: 1; }
}
.moon-transit-moon {
  display: none;
}
.moon-transit::after {
  content: "";
  position: absolute;
  inset: -30%;
  background: radial-gradient(ellipse at center, var(--aurora-mint), transparent 58%);
  filter: blur(45px);
  opacity: 0.5;
  animation: transit-aurora 1.1s cubic-bezier(0.22, 0.61, 0.28, 1) both;
}
@keyframes transit-aurora { from { transform: translateX(-62%) rotate(-8deg) scaleY(0.5); } to { transform: translateX(62%) rotate(8deg) scaleY(1.25); } }

@media (max-width: 640px) {
  .arctic-scene-image { object-position: 53% center; opacity: 0.62; }
  .aurora-ribbon { filter: blur(30px); opacity: 0.26; }
  .logger-shell { padding: 4.4rem 0.75rem 2.5rem; }
  .site-header { margin-bottom: 1.4rem; padding-top: 0; }
  .site-header .title-min { font-size: 2rem; }
  .logger-panel { padding: 1.25rem; border-radius: 1.5rem; }
  .min-panel { backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px); }
  .label-eyebrow { letter-spacing: 0.18em; }
  .seg2-opt { padding-inline: 0.2rem; font-size: 9px; }
  .intro-title { font-size: 2.4rem; letter-spacing: 0.1em; }
  .intro-sub { letter-spacing: 0.23em; }
}
@keyframes moon-transit-fly {
  0%   { transform: translate3d(-80vw, 34vh, 0) scale(0.35) rotate(-14deg); opacity: 0; }
  15%  { opacity: 1; }
  55%  { transform: translate3d(0, 0, 0) scale(1) rotate(0deg); opacity: 1; }
  100% { transform: translate3d(80vw, -38vh, 0) scale(0.3) rotate(12deg); opacity: 0; }
}

.moon-transit-copy {
  position: absolute;
  bottom: 18%;
  font-size: 11px;
  letter-spacing: 0.45em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.8);
  animation: swap-fade 0.7s ease 0.25s both;
}


/* Generating animation */
.obf-sequence {
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.9rem;
  min-height: 4.5rem;
  padding: 0.8rem 1rem;
  overflow: hidden;
  border: 1px solid var(--ice-line);
  border-radius: 1rem;
  background: color-mix(in oklab, var(--glass-deep) 90%, transparent);
  box-shadow: inset 0 0 24px color-mix(in oklab, var(--aurora-cyan) 9%, transparent), 0 0 26px color-mix(in oklab, var(--aurora-mint) 12%, transparent);
  animation: obf-arrive 0.42s cubic-bezier(0.16, 1, 0.3, 1) both;
}
.obf-sequence::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(105deg, transparent 22%, color-mix(in oklab, var(--primary) 12%, transparent) 48%, transparent 72%);
  transform: translateX(-120%);
  animation: obf-sweep 1.25s ease-in-out infinite;
}
.obf-core { position: relative; width: 2.7rem; height: 2.7rem; flex: none; display: grid; place-items: center; }
.obf-ring { position: absolute; inset: 0; border-radius: 50%; border: 1px solid var(--primary); box-shadow: 0 0 14px color-mix(in oklab, var(--primary) 55%, transparent); }
.obf-ring-a { border-left-color: transparent; animation: obf-spin 1.05s linear infinite; }
.obf-ring-b { inset: 0.38rem; border-right-color: transparent; border-color: var(--aurora-mint); animation: obf-spin 0.75s linear infinite reverse; }
.obf-spark { position: relative; z-index: 1; color: var(--foreground); font-size: 0.66rem; text-shadow: 0 0 11px var(--primary); animation: obf-pulse 0.8s ease-in-out infinite alternate; }
.obf-status { margin-bottom: 0.5rem; overflow: hidden; text-overflow: ellipsis; color: var(--primary); font-size: 0.64rem; font-weight: 800; letter-spacing: 0.16em; text-transform: uppercase; white-space: nowrap; }
@keyframes obf-arrive { from { opacity: 0; transform: translateY(8px) scale(0.98); filter: blur(4px); } to { opacity: 1; transform: none; filter: none; } }
@keyframes obf-spin { to { transform: rotate(360deg); } }
@keyframes obf-pulse { to { transform: scale(1.35); opacity: 0.65; } }
@keyframes obf-sweep { to { transform: translateX(120%); } }
.gen-bar {
  position: relative;
  height: 3px;
  width: 100%;
  overflow: hidden;
  border-radius: 999px;
  background: oklch(0.27 0.055 228 / 0.8);
}
.gen-bar::after {
  content: "";
  position: absolute;
  inset: 0;
  width: 42%;
  border-radius: 999px;
  background: linear-gradient(90deg, transparent, var(--foreground), var(--aurora-cyan), transparent);
  animation: gen-slide 1.05s cubic-bezier(0.5, 0, 0.3, 1) infinite;
  box-shadow: 0 0 16px color-mix(in oklab, var(--foreground) 70%, transparent);
}
@keyframes gen-slide {
  0%   { transform: translateX(-110%); }
  100% { transform: translateX(260%); }
}
.gen-scan {
  position: relative;
  overflow: hidden;
}
.gen-scan::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(115deg, transparent 40%, rgba(255,255,255,0.10) 50%, transparent 60%);
  animation: gen-scan 1.4s linear infinite;
  pointer-events: none;
}
@keyframes gen-scan {
  0%   { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}
.out-in { animation: out-in 0.6s cubic-bezier(0.16, 1, 0.3, 1) both; }
@keyframes out-in {
  0%   { opacity: 0; transform: translateY(10px); filter: blur(8px); }
  100% { opacity: 1; transform: translateY(0); filter: blur(0); }
}

/* Switch knob motion */
.knob {
  transition: left 0.42s cubic-bezier(0.22, 1.35, 0.3, 1), transform 0.3s ease, box-shadow 0.3s ease;
}
.knob[data-on="true"] { box-shadow: 0 0 14px rgba(255,255,255,0.85); }

@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; }
  .arctic-scene-image { transform: none; }
}

/* ============ Discord sign-in ============ */
.discord-pill {
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1), background-color 0.35s ease,
    box-shadow 0.35s ease;
}
.discord-pill:hover { transform: translateY(-1px); }
.discord-pill:active { transform: translateY(0) scale(0.98); }

.discord-veil {
  animation: discord-veil 0.22s ease-out both;
}
@keyframes discord-veil {
  from { opacity: 0; }
  to { opacity: 1; }
}

.discord-pop {
  animation: discord-pop 0.4s cubic-bezier(0.16, 1, 0.3, 1) both;
}
@keyframes discord-pop {
  from { opacity: 0; transform: translateY(14px) scale(0.96); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

.vis-label {
  display: inline-block;
  animation: vis-label-in 260ms cubic-bezier(0.22, 1, 0.36, 1);
}
@keyframes vis-label-in {
  from { opacity: 0; transform: translateY(4px) scale(0.97); filter: blur(2px); }
  to { opacity: 1; transform: none; filter: blur(0); }
}

/* ---------- Target picker modal ---------- */
.picker-overlay { position: fixed; inset: 0; z-index: 80; display: flex; align-items: center; justify-content: center; padding: 16px; background: color-mix(in oklab, var(--background) 70%, transparent); backdrop-filter: blur(10px); animation: picker-fade .25s ease both; }
.picker-overlay.is-closing { animation: picker-fade .22s ease reverse both; }
.picker-panel { display: flex; flex-direction: column; width: min(860px, 100%); max-height: min(88vh, 900px); border-radius: 20px; border: 1px solid var(--border); background: color-mix(in oklab, var(--popover) 92%, transparent); box-shadow: 0 30px 80px -20px color-mix(in oklab, var(--primary) 35%, transparent); animation: picker-pop .32s cubic-bezier(.2,.9,.3,1.2) both; }
.picker-overlay.is-closing .picker-panel { animation: picker-pop .22s ease reverse both; }
.picker-pill { border-radius: 999px; border: 1px solid var(--border); padding: 6px 14px; font-size: 12px; font-weight: 600; color: var(--muted-foreground); transition: all .2s ease; }
.picker-pill:hover { color: var(--foreground); border-color: var(--primary); }
.picker-pill[data-active="true"] { background: var(--primary); color: var(--primary-foreground); border-color: var(--primary); transform: translateY(-1px); }
.picker-grid { flex: 1; overflow-y: auto; display: grid; grid-template-columns: repeat(auto-fill, minmax(112px, 1fr)); gap: 10px; padding: 16px 20px; }
.picker-card { position: relative; display: flex; flex-direction: column; align-items: center; gap: 4px; padding: 12px 8px 10px; border-radius: 14px; border: 1px solid var(--border); background: color-mix(in oklab, var(--secondary) 40%, transparent); transition: transform .18s ease, border-color .18s ease, background .18s ease; animation: picker-card-in .35s ease both; }
.picker-card:hover { transform: translateY(-3px); border-color: color-mix(in oklab, var(--primary) 60%, transparent); }
.picker-card[data-active="true"] { border-color: var(--primary); background: color-mix(in oklab, var(--primary) 16%, transparent); box-shadow: 0 0 0 1px var(--primary), 0 8px 24px -10px var(--primary); }
.picker-img { display: flex; height: 56px; align-items: center; justify-content: center; }
.picker-check { position: absolute; top: 6px; right: 6px; display: flex; height: 18px; width: 18px; align-items: center; justify-content: center; border-radius: 999px; background: var(--primary); color: var(--primary-foreground); font-size: 10px; animation: picker-pop .2s ease both; }
@keyframes picker-fade { from { opacity: 0; } to { opacity: 1; } }
@keyframes picker-pop { from { opacity: 0; transform: translateY(14px) scale(.96); } to { opacity: 1; transform: none; } }
@keyframes picker-card-in { from { opacity: 0; transform: translateY(8px) scale(.97); } to { opacity: 1; transform: none; } }
.picker-open-btn { display: flex; width: 100%; align-items: center; justify-content: space-between; gap: 12px; border-radius: 14px; border: 1px solid var(--border); padding: 12px 14px; background: color-mix(in oklab, var(--popover) 50%, transparent); transition: all .2s ease; }
.picker-open-btn:hover { border-color: var(--primary); transform: translateY(-1px); }

```
