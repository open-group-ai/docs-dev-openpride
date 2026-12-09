# App Review Guideline 2.1 response package (draft, not sent)

Task OP-EVO-2026-12-07-02, section 2. Prepared 2026-12-07 from read-only App Store Connect API calls and production probes. Nothing has been sent to Apple. The App Review Notes have not been changed.

## Release candidate (verified 2026-12-07, ASC API)

| Item | Value |
| --- | --- |
| App | OpenPride, Apple ID 6843588720, bundle `run.openpride.app` |
| Version | 1.0.0, `appStoreState` = `REJECTED`, release type `MANUAL` |
| Review submission | `9bd085e2-b658-4928-9337-a9b94ac1e2a9`, submitted 2026-12-06T08:08:20Z, state `UNRESOLVED_ISSUES`; item state `REJECTED` |
| Attached build | `202612060001`, `VALID`, uploaded 2026-12-05T23:28 PST, from openpride-ios `cade86c` (before link capture) |
| Price | Manual price schedule, base territory Portugal (EUR), price point `10000` (free) |
| In-app purchases | 0 IAP (v2), 0 subscription groups |
| Content rights | `USES_THIRD_PARTY_CONTENT` |
| Age rating | 17+ |
| URLs | Support `https://openpride.run/support`, privacy `https://openpride.run/privacy`, marketing `https://openpride.run`. All return 200. |
| Reviewer account | `demoAccountRequired` = true. Sign-in to production verified 2026-12-07 through the API (200); role `member` only, no organization or admin rights. |
| Territory availability | Not readable through the API with this key (`appAvailabilityV2` returns 404). Check it in App Store Connect → Pricing and Availability. |

The Resolution Center thread itself is not exposed by the App Store Connect API. The full Apple message must be read in the App Store Connect web UI.

## Blocking gaps before a reply can be sent

1. **Physical-device recording.**
   - mac128 has no physical device.
   - The only physical iPhone paired to an authorized host (mac48) is the owner's personal iPhone 15 Pro Max, listed as `unavailable`.
   - No iPad is attached anywhere.
   - The recording needs the device owner or a device custodian. Exact action: install build `202612060001` through TestFlight on a physical iPhone, then record the flow in "Recording plan" below.
2. **Production inventory is nearly empty.** Production on 2026-12-07 has:
   - 1 published event, with no city;
   - 0 places and 0 organizations;
   - 251 news items from 16 approved public RSS sources;
   - 17 support resources.

   The current App Review Notes say public event data includes the Agenda Cultural de Lisboa dataset, but that source has not been activated in production. The connector is deployed; activation needs a human admin to register the source and record the terms review (see the trusted-local-planning task). Until then the Notes overstate the event content, and Discover will show almost no events. Apple may also apply Guideline 4.2 (minimum functionality). Recommended order: a human admin activates AgendaLX in production and the first import is reviewed, then the video is recorded, then the reply is sent.
3. **Replying in the Resolution Center** requires the App Store Connect web UI. This runner's browser route to appstoreconnect.apple.com was refused by its permission policy on 2026-12-06. The owner sends the reply, or authorizes a route.

## Recording plan (physical iPhone, build 202612060001)

Start from the device home screen. Use chapters. Hide notifications and never show credentials on screen.

1. **00:00 Launch:** cold launch from the home screen and the guest welcome.
2. **Discover:** browse as a guest. Open an available event or a news story and show its source attribution.
3. **Sign in:** use the reviewer account (credentials only in the ASC fields), then save an event to a plan (My Life → Plans) if an event is available.
4. **Account lifecycle:** with a separate disposable account, create the account, log out, log in, then Privacy → Delete account → confirm. Show that signing in to the deleted account fails. Keep the reviewer account.
5. **Safety:** with a consented counterparty account, report a contribution (confirmation shown) and block a person (Blocked and muted, list under blocks). Staff receipt of the report is shown outside the video, in admin.
6. **Absent paths:** no in-app purchases, no paid access, no restore.

## Seven answers (fill in the bracketed parts after recording)

1. **Recording:** a screen recording on a physical [model, iOS version] running build 202612060001 is attached. It shows: launch [00:00], Discover and source attribution [..], sign-in and saving to a plan [..], sign-up, logout, login and account deletion [..], report and block [..].
2. **What the app does:** OpenPride helps LGBTQ+ people and allies find local community events, places, news and support resources, with clear source information, and make private plans with friends. Members can save events to private plans, invite friends by a private link, and report or block other members. The organizer and admin tools are on the web and are not part of this iOS build. The city pilot (Lisbon) has not launched publicly yet, so event coverage is limited.
3. **How to review** (check every path on the device before sending):
   - Launch the app and browse Discover and News as a guest.
   - Sign in with the demo account in the review fields. It is a member account with no admin rights.
   - Open an event, then use Save to plan. Plans are under My Life.
   - Report and Block are on member content and profiles. The blocked list is in Settings → Privacy.
   - Account deletion is in Settings → Privacy → Delete account.
4. **External services:**
   - The OpenPride API at openpride.run is operated by the developer. It handles authentication with email and password, and sends email through the developer's own mail relay (no-reply@openpride.run).
   - Event and venue links open in the browser (Safari View Controller). Calendar export uses EventKit on the device, and maps use Apple MapKit.
   - News headlines and short excerpts come from 16 public RSS feeds published by their sources, each linked back to the source. Some news summaries are generated server-side by the developer's inference gateway; no user data is sent.
   - RSVP links may open the OpenParty website (app.openparty.run).
   - Pride Concierge is a text assistant in the app (Concierge tab). Messages go to the OpenPride API, which calls the shared Open Group inference gateway (a dedicated OpenPride project; member calls are capped per user per day). Concierge can suggest workflows, but actions need sign-in and an explicit confirmation step with a receipt; nothing is booked or RSVP'd automatically. Signed-out users see a note that actions need an account.
   - The build has no push notifications, Sign in with Apple or payments.
5. **Restrictions:**
   - The app is free, with base territory Portugal.
   - Languages: English, Portuguese (Portugal) and Spanish.
   - Content is the same in all regions. Local event coverage depends on reviewed sources and is currently limited, because the Lisbon pilot has not launched.
   - Server-side feature flags can disable capture and AI features. There is no region-gated functionality.
6. **Content rights:**
   - News items show the headline and the short excerpt from each publisher's public RSS feed, attributed and linked to the original article.
   - No regulated content, and no licensed media, music or video.
7. **In-app purchases:** the app is free and has no in-app purchases or subscriptions; App Store Connect shows 0 IAPs and 0 subscription groups. Any event tickets are sold by third-party organizers on their own websites, outside the app.

Before sending, verify every bracketed value and each answer against the selected build.

## Correction log

- **2026-12-09 (OP-EVO-2026-12-09-01 pass 2):**
  - Answer 4 no longer claims the build has no AI chat. Candidate source `cade86c` (`ConciergeScreen.swift`) has a free-text Concierge composer, and the production capability registry reports `inference.concierge` as available through the shared Open Group inference gateway. Re-verify guest and member behaviour on the physical device before sending.
  - The Agenda Cultural de Lisboa sentence is removed from answer 6. The source is not active and production serves 0 events.
  - The same sentence was removed from the live App Review Notes through the App Store Connect API and read back. The Notes now cover guest browsing, the member account (sign-in and My Life) and the absence of organization or admin privileges.
  - Reviewer account login verified on production: `POST /api/v1/auth/login` returned 200 with role `member` only.
  - Still blocked: the physical-device recording (no paired iPhone or iPad on any reachable host; mac128 CoreDevice was restarted and lists no physical devices) and the single Resolution Center reply.
