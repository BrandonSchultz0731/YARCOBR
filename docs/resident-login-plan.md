# Plan: residents-only reports

Working document. Nothing here is built yet — this is the proposed approach
and the checklist to get there. For Brandon and Daniel to review before any
work starts.

**Status:** proposed. Waiting on the open decisions at the bottom.

---

## The goal

The website stays public. The **PDFs** — market reports and Community Pulse
surveys — become residents-only:

- Anyone can **request an account** (their own email + password).
- An **admin approves** each request before that person can view or download
  a PDF.
- Not logged in, or not yet approved: the page shows the report's title and
  summary, and a "Residents only — log in or request access" panel where the
  PDF would be.

## The problem with doing this on today's setup

GitHub Pages serves every file in the repo to anyone who asks. A login screen
written in JavaScript can hide a page, but `liveyarcobr.com/reports/2026-11.pdf`
would still download for anyone who has (or guesses) the link. Worse, **the
repo is public**, so every PDF is also downloadable from GitHub — including
from the history of past commits.

Real protection means the PDFs live somewhere that checks the login _before_
sending the file. GitHub Pages can't do that.

## The decision

**Keep GitHub Pages for the site. Add Supabase for accounts and PDF storage.**

Supabase is a hosted backend: login, a database and private file storage,
managed through a dashboard. The site talks to it from the visitor's browser;
we write no server code.

- **Auth** handles sign-up, log-in, password hashing and "forgot password"
  emails. Residents' passwords never touch our code.
- **Database** holds a `profiles` table — name, street address, and an
  `approved` checkbox per resident. Approving someone is ticking that box in
  the dashboard; no admin page to build.
- **Storage** holds the PDFs in a **private** bucket.
- **Access rules** (Row Level Security) run on Supabase's servers: _only a
  logged-in user whose profile is approved can read a PDF_. Editing the site's
  JavaScript to skip the check gets nothing — the refusal happens server-side.

The browser only ever holds Supabase's **public** key, which is designed to be
visible and grants nothing on its own. The **secret** key, which bypasses the
rules, stays in a git-ignored file on Brandon's computer and is used only to
upload PDFs.

### Why not Railway (or another server host)

Railway would mean writing and maintaining our own server: login, sessions,
password hashing, reset emails, file serving, an admin page — and patching it.
Every mistake in home-made login code is a security hole, for no benefit this
site needs. Supabase also doesn't lock us in: if the site later becomes a React
app or grows a real server, the same Supabase project works behind it.

### Side benefit: the 10-minute caching problem goes away

Each PDF is fetched through a fresh, short-lived link, so a replaced report
shows up immediately instead of after GitHub Pages' 10-minute cache.

## Cost

| Item                                                         | Cost                                                                                   |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| GitHub Pages                                                 | Free (unchanged)                                                                       |
| Supabase, free plan                                          | Free — 50,000 monthly users, 1 GB storage, ~5 GB downloads/month (~7,000 report views) |
| Resend (email sending for sign-up and password-reset emails) | Free — 3,000 emails/month                                                              |
| GitHub Pro, _optional_ — makes the repo private              | $4/month (see open decision 4)                                                         |

Supabase's free plan has two catches:

- **It pauses after 7 days with no activity**, and nobody can log in while it's
  paused. Fixed by a free scheduled GitHub job that pings it every few days.
  (Supabase Pro, $25/month, never pauses — only worth it if the ping proves
  unreliable.)
- **No automatic backups.** The PDFs also live on Brandon's computer; the
  resident list is the thing to protect. Export the `profiles` table to CSV
  every month or two.

---

## Phase 0 — Accounts and decisions (Brandon, ~30–45 min)

- [ ] Agree the open decisions below with Daniel.
- [ ] Create a Supabase account (sign in with GitHub) and a project, region
      US East. Save the generated database password in a password manager.
- [ ] Create a Resend account and add the DNS records it asks for on
      liveyarcobr.com, so sign-up and reset emails come from our domain and
      don't land in spam. **Supabase's built-in email is for testing only** —
      it sends a few emails an hour, and newsletter day would blow through
      that.
- [ ] Give Claude the project URL and the public key (both safe to share).
      Put the secret key in `.env` in the repo folder — set up in Phase 1 so
      git ignores it.

## Phase 1 — Supabase setup

- [ ] `supabase/setup.sql`, committed to the repo so the setup is documented
      and repeatable. Brandon pastes it into Supabase's SQL editor once. It
      creates:
  - the `profiles` table (name, street address, email, `approved`, created
    date);
  - a trigger that creates a profile with `approved = false` for every new
    sign-up, filled in from the request-access form;
  - access rules: a resident can **read only their own** profile and can
    **never change** `approved` — only the dashboard (admin) can;
  - a private `pdfs` storage bucket (market reports and surveys), readable only by approved residents.
- [ ] Auth settings: Site URL `https://liveyarcobr.com`; allowed redirect
      `http://localhost:8000` for testing; email confirmation on; Resend's
      SMTP settings pasted in.
- [ ] `.env` added to `.gitignore` before the secret key goes anywhere near
      the repo.

## Phase 2 — Accounts on the site

- [ ] Vendor the Supabase JavaScript library in `js/vendor/`, the way PDF.js
      already is — no build step, no CDN dependency.
- [ ] `js/auth.js` — one shared place for "who's logged in, and are they
      approved?"
- [ ] Header: "Log in" when logged out; "Log out" when logged in.
- [ ] `/login` page: log in, request access (name, street address, email,
      password), and "forgot password". A short privacy note on the request
      form: what we collect, that it's used only to confirm residency, and
      who can see it.
- [ ] `/reset-password` page — where the reset email's link lands.
- [ ] Clear states with plain wording: _check your email to confirm_ →
      _waiting for approval_ → _approved_. Large text and buttons; much of this
      audience is over 60.

## Phase 3 — Residents-only PDFs

- [ ] Report page: logged out → "Residents only" panel with Log in and
      Request access buttons; pending → "Your request is waiting for
      approval"; approved → the report exactly as today.
- [ ] Same for the Community Pulse page's survey PDF.
- [ ] PDFs load through a signed link from Supabase (valid ~1 hour). Feeds
      both the phone viewer (PDF.js) and the desktop viewer, plus the
      Download and Open full screen buttons.
- [ ] Report titles, summaries and survey buttons stay public — the home page
      and archive still show what's available, which is the reason to sign up.

## Phase 4 — Publishing workflow

Uploading a PDF on GitHub would make it public again, so this changes.

- [ ] `npm run publish-report <file.pdf>` — one command that:
  1. adds clickable links (today's `add-pdf-links.mjs` step);
  2. uploads the PDF to the private bucket;
  3. updates `reports.json` / `survey.json` (titles, summaries, survey link —
     no PDF);

  then Brandon commits and pushes the updated JSON.

- [ ] Retire the "Update Report & Survey Index" GitHub Action — there are no
      PDFs in the repo for it to scan.
- [ ] Rewrite `reports/README.md` and `survey/README.md` for the new steps.
- [ ] `.gitignore` PDFs in `reports/` and `survey/`, so one can't be committed
      by accident.

**Trade-off:** publishing needs Brandon's computer (or anyone set up with the
repo and the secret key). Daniel can no longer publish from the GitHub
website.

## Phase 5 — Move the existing PDFs

- [ ] Upload the 6 market reports and the Community Pulse PDF to the bucket.
- [ ] Delete them from the repo.
- [ ] Deal with the copies in git history — see open decision 4.

## Phase 6 — Keep Supabase awake

- [ ] Scheduled GitHub Action that makes one harmless request to Supabase
      every 3 days, so the free project never hits the 7-day pause.

## Phase 7 — Verification

On `localhost:8000` against the real project, with test accounts, before
anything ships:

- [ ] Request access → confirmation email arrives (via Resend, not spam).
- [ ] Pending account: report page shows "waiting for approval"; **the PDF
      request is refused by Supabase**, not just hidden by the page.
- [ ] Tick `approved` in the dashboard → the report loads, on desktop and
      phone width; Download and Open full screen work.
- [ ] **A logged-in resident cannot approve themselves** by calling Supabase
      directly with the public key. The single most important test.
- [ ] Logged out, with a PDF's direct storage URL: refused.
- [ ] Un-tick `approved` → access stops (a link already handed out works
      until it expires, ~1 hour).
- [ ] Forgot password → email arrives → reset works.
- [ ] Old `liveyarcobr.com/reports/2026-11.pdf` links: gone.
- [ ] `publish-report` end to end: a test PDF appears for approved residents
      and in the archive.

## Phase 8 — Ship

- [ ] Merge and push. Live test from liveyarcobr.com after the deploy settles.
- [ ] Real phone check: iPhone Safari and the Gmail in-app browser, which is
      how most residents open the newsletter.
- [ ] Brandon and Daniel create their own accounts and approve each other.
- [ ] Tell residents in the next newsletter: reports now need a free resident
      account, here's how to request one.

## Day to day, once live

- **Approve someone:** Supabase dashboard → Table Editor → `profiles` → tick
  `approved`.
- **Remove someone:** un-tick `approved`, or ban/delete them under
  Authentication → Users.
- **Publish a report:** `npm run publish-report ~/Downloads/2026-12.pdf`, then
  commit and push.
- **Forgotten password:** nothing to do — the resident resets it themselves.
- **Every month or two:** export `profiles` to CSV as a backup.

---

## Open decisions

1. **How does the admin find out about new requests?** (a) Check the
   dashboard now and then — nothing to build. (b) An email per request — a
   small Supabase function plus Resend; adds a piece to maintain. Suggest
   (a) to start, (b) if requests sit unnoticed.
2. **Is the resident told when they're approved?** Same trade-off: (a) they
   find out next time they log in, or (b) an automatic "you're approved"
   email. (b) is the friendlier experience for this audience.
3. **Who approves?** Brandon only, or Daniel too? Anyone approving needs
   access to the Supabase dashboard — which shows every resident's name,
   address and email.
4. **The PDFs already in the public repo.** Three options:
   - **GitHub Pro ($4/month): make the repo private.** Site stays public on
     GitHub Pages; nothing in the repo or its history is visible any more.
     Simplest. _Suggested._
   - Rewrite git history to remove the PDFs. Free, but fiddly, and anyone who
     already copied the repo keeps them.
   - Accept that reports published before the switch stay public; protect
     only new ones.
5. **Does the newsletter itself carry the PDF?** If the Mailchimp email
   attaches the report, or links to a copy hosted somewhere public, the site
   gate is moot for anyone on the list. The email should link to the report
   page instead.
6. **How is residency checked?** Street address against a list of YARCOBR
   addresses, or Daniel's judgement? If there's a list, the request form could
   flag addresses that aren't on it.

## Risks

- **A mistake in the access rules is the real risk** — it's the only thing
  standing between a non-resident and the PDFs. Mitigation: the rules live in
  one committed SQL file, and Phase 7 tests them from the outside, as an
  attacker would, not just through the website.
- **Sign-up friction.** Every resident who used to click straight to a report
  now needs an account and an approval wait. Some won't bother. The approval
  turnaround matters — a request that sits for a week loses the reader.
- **Resident personal data** (names, addresses, emails) is now stored with a
  third party. Normal practice, but it needs the privacy note and a short
  list of who has dashboard access.
- **Free tier terms can change**, and the free plan has no backups. Hence the
  CSV exports, and Pro ($25/month) as the fallback.
- **The secret key** must never be committed. `.env` is git-ignored before it
  exists.

## Estimate

Roughly **2–3 days** of implementation and testing once Phase 0 is done, plus
time to agree the open decisions.
