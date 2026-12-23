# WhereTo Promos

Offers we run from Supabase, with no app release. One row of the `promos` table is one promo: photo, words, offer, code, fine print, button, and where it shows.

- Table and photo bucket: `supabase/migrations/20261223_promos.sql`
- App: `src/lib/promos.ts` (load, save, date check), `src/components/PromoKit.tsx` (how it looks), `app/more/promos.tsx` (Current Promos), `app/more/promo.tsx` (one promo, `?slug=`)
- Website: not built yet. It will be `wheretotrips.com/promos/`, not `/promo/`, which is the partner tracking link path.

## When a promo shows

| status | Who sees it |
| --- | --- |
| `draft` | Nobody. The public key can't read it. |
| `testing` | Only the WhereTo Test app (`.dev`), inside its dates. Check a promo on a phone first. |
| `active` | Everyone, inside its dates. |
| `paused`, `ended` | Nobody. |

- Dates: `starts_at` empty means right away; `ends_at` empty means until you change the status. Times are stored in UTC; type them with a zone. Type `ends_at` as 11:59 PM Hawaii time on the last day: `2027-01-31 23:59 Pacific/Honolulu`. The app reads that as the end day (Jan 31) on every phone and hides the promo at 11:59 PM on each phone's own clock, which matches "by 11:59 PM your local time" in the terms. The server keeps the row readable until Hawaii's midnight, the last US zone.
- The database only hands back running rows. The phone checks the dates again, so a saved copy never shows a promo past its end.
- The app reads promos at launch, on every return to the app, and when the menu opens.
- The **Current Promos** menu row shows only while a promo is running. One promo opens straight to it; two or more show a card each, in `sort_order`.
- `show_in_app`, `show_on_website`, `show_on_dashboard` pick the places.
- Dashboard spot (`PromoSpot`): first thing under the hero, above the intro line, for the first running promo with `show_on_dashboard`. No photo. Top, centered: `eyebrow` plus a day counter ("Limited time · 8 days left", "Last day" on the end date). Below it, left: the offer number large ("10%", % superscripted) with the rest ("back") small under it. Right: `dashboard_headline` (or `offer_detail`, or `title`), the end date, and Offer details.

## Fields

| Field | What it is |
| --- | --- |
| `slug` | Short link name, lowercase with dashes: `hotel-credit` |
| `eyebrow` | Small caps over the title: "Limited time" |
| `title`, `subtitle` | The headline and the line under it. A % in a headline is superscripted. |
| `offer_value`, `offer_detail` | The big number ("10% back") and what it's on ("on every hotel stay") |
| `body` | Main copy. A blank line starts a new paragraph. |
| `steps` | "How it works", one step per item: `{"Book any hotel","Stay","Get 10% back"}` |
| `promo_code` | Shown with a Copy button. Empty when nothing needs to be entered. |
| `terms` | Fine print at the bottom |
| `image_url`, `card_image_url` | Big photo, and an optional different photo for the list card |
| `focus_x`, `focus_y` | Where the subject is, 0 to 1 across and down. Crops keep it in frame. |
| `image_alt` | Describes the photo for screen readers |
| `cta_label` | Button words: "Discover" |
| `cta_route` | In-app place: `/search/discover`, `/search/direct`, `/group`, `/bookings` |
| `cta_url` | Web link, used on the site, and in the app when `cta_route` is empty |
| `dashboard_headline`, `dashboard_copy` | Short words for the dashboard spot; empty uses title and subtitle |

No button shows unless both `cta_label` and a route or URL are set.

## Photos

Upload to the public `promos` bucket (Storage in the Supabase dashboard), copy the file's public URL, and paste it into `image_url`. JPEG, PNG, or WebP, up to 5 MB. Photos are never squished: they fill their frame and crop around `focus_x` / `focus_y`.

## Copy

American English and US units, like everything else. `npm run check:american` doesn't read database rows from this table yet, so read the copy before setting `active`.

## Analytics

PostHog, all keyed by `slug`. Funnel: seen, opened, button tapped, hotel booked.

| Event | When | Properties |
|---|---|---|
| `promo_seen` | The dashboard spot is shown, once per slug per app session | slug, placement (`dashboard`) |
| `promo_opened` | The promo page opens | slug, from (`dashboard`, `menu`, `list`) |
| `promo_cta_tapped` | The button on the promo page | slug, target, from |
| `promo_code_copied` | Copy on a promo code | slug, from |
| `hotel_booked` | Any hotel booking | `promos_running`: slugs live at the time |

Nobody has to tap a promo to get an offer. For the 2026 hotel credit every hotel booking counts, so `promos_running` counts bookings made while it ran, and the funnel shows interest, not who qualified.

### Who to email (Supabase)

For signed-in people the app also saves each step to `promo_engagements` (one row per person per promo, first time of each step: `seen_at`, `opened_at`, `cta_at`, `code_copied_at`). It goes through the `record_promo_engagement` function, app 1.0.209 and later. Signed-out people are not saved. Only the server can read the table. Use it for reminders like "1 day left" to people who opened or tapped but have not booked, and only to people with `profiles.marketing_opt_in` on. Setup: `supabase/migrations/20261223_promo_engagements.sql`.

## Push notifications

Supabase sends pushes through Expo's push service to `profiles.push_token`. No app release is needed for a new push.

- **Where a tap goes:** put `route` in the push's `data`, an in-app path such as `/more/promo?slug=hotel-credit&from=push`. App 1.0.210 and later open it. Also set `type` (for example `promo`) so `push_opened` in PostHog says what it was. Older versions ignore `route` and just open the app.
- **Who may get one:** a promo or deals push goes only to people with `profiles.marketing_push_opt_in = true` and a `push_token`. That setting is off until the person turns it on (More > Notifications > Push > Trip ideas and deals). Booking, trip and group alerts don't depend on it.
- There's no sending tool yet; it's planned.
