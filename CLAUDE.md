# quickcloset.github.io — rules for this repo

This is the live marketing site (`quickcloset.co.za`) and admin portal (`admin.html`), deployed via GitHub Actions to Pages on every push to `main`. It is a separate repo from the QuickCloset app (`Quickcloset/quickcloset`) — don't confuse the two.

## Light only — no dark mode on the public site

**Decision (Adele, 18 Dec 2026: "Match the app"; QCB-47 home page, QCB-49 other pages):** the public site is light only, like the app (the app's `app.json` sets `userInterfaceStyle: "light"` and `constants/theme.ts` has no dark theme). Every public page (`index.html`, `about/`, `founder/`, `blog/index.html`, `blog/post.html` and the post pages built from it, `terms.html`, `privacy.html`, `policies.html`) carries `<meta name="color-scheme" content="light" />` and has **no** `@media (prefers-color-scheme: dark)` or `[data-theme="dark"]` overrides. Don't add them back.

**Colours** are the app's light palette from `constants/theme.ts`: background `#F1E9DC`, surface `#FBF7F0`, surfaceAlt `#E6DCC8` (footer), sage `#7C9468` (fills only), sage tint `#E4EBDC`, text `#33291F`, secondary text `#6F6152`, border `#DDD0BB`, text on sage `#0D0D0D`.

**Contrast rules (WCAG AA), from the home redesign:**
1. Sage `#7C9468` is only 2.8:1 as text on sand. Small sage text (eyebrows, links, success messages) uses the darker sage `#4A5E3A` (`--sage-deep` on the subpages, `--qc-sage-text` on the home page).
2. Text on a sage fill (buttons, the nav CTA, the statement band) is `#0D0D0D`, never white or `#FBF7F0` (3.1:1).
3. The app's muted `#A69885` is never used for text (2.3:1). Use `#6F6152`, or `#33291F` on surfaceAlt (`#6F6152` is 4.4:1 there).
4. Error text uses `#9E4430`, not the app's `#B5533C` (4.1:1 on sand).

**Before calling a colour change done:** render the page at desktop and phone width and check contrast, and render it once with the device set to dark mode to confirm it still shows the light page.

**History (2026-08-29 incident, kept for the lesson):** when the site had a dark mode, footer and "problem" text reused `--sand`, which flipped to near-black in dark mode and made the text invisible on a permanently dark backdrop. The lesson still applies to any fixed-colour section: give its text a fixed colour, not a variable that has a different job elsewhere.

`admin.html` is separate: it is not part of this decision, was not changed by QCB-49, and still has light and dark modes. For any colour change there, keep checking both: know what each variable holds in the base `:root`, the `prefers-color-scheme: dark` block and both `[data-theme]` blocks; give fixed-colour sections fixed variables (like `--on-dark`); and render the change in dark mode before calling it done.

## Integrations page — keep it in sync automatically, don't wait to be asked

`admin.html`'s Integrations tab is meant to be "every external system QuickCloset depends on to run, in one place." That's only true if it's updated the moment reality changes, not on request.

**Rule (added 2026-08-30, explicit user instruction):** whenever an integration/vendor is added to or removed from the codebase (a new third-party API key, SDK, or service; or one being ripped out — e.g. Sentry was added then removed the same day after its free tier turned out to be trial-gated), update this Integrations tab in the *same* piece of work, automatically — do not wait for the user to ask. Concretely:
- Adding a real external vendor → add a card to the relevant group (`Backend & Infrastructure`, `Payments & Fulfillment`, `Communications`, `AI & Data`, `App Distribution`, or a new group if none fit) with its name, what it's for, the env var/secret it needs, and a dashboard link.
- Removing a vendor → delete its card entirely, don't leave a stale "not set up" placeholder pointing at something no longer used.
- If the thing being added is an in-house feature built on infrastructure already listed here (e.g. client-error logging built on Supabase, not a new vendor), it doesn't get its own vendor card — but if it has a real admin-facing data view, add that as a live section instead (see "Client Errors" for the pattern: `section-title` + CSV export button + `table-wrap`).

## Anonymous inserts (waitlist, page views, etc.) — always `Prefer: return=minimal`

Both `waitlist_signups` and `page_views` are insert-only tables with `with check (true)` RLS and deliberately **no SELECT policy** — an anonymous row has no owning user to self-select against. Requesting the row back after insert (`Prefer: return=representation`, or omitting `Prefer` entirely — the default) forces PostgREST to do an implicit `RETURNING`, which needs a SELECT policy to satisfy; with none, it throws a `42501` RLS-violation error that looks exactly like a broken INSERT policy but isn't one. Confirmed by testing: the identical insert with `Prefer: return=minimal` succeeds (`201`).

**Rule**: any fetch that inserts into an anonymous/ownerless table in this repo must send `'Prefer': 'return=minimal'` and never chain a way to read the row back. Both existing call sites (`waitlist_signups`, `page_views` in `index.html`) already do this correctly — copy their pattern exactly for any new anonymous-insert table, don't reinvent it.
