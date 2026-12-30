# PlacementPulse

**A free placement tracking app for college students in India.**

PlacementPulse collects placement announcements from college Telegram groups, uses Google Gemini to extract important details, and displays them in one searchable feed. Students can track opportunities, check eligibility, and receive notifications without manually searching through multiple groups.

## Features

- **Placement feed:** View placement and internship announcements collected from selected Telegram groups.
- **Automatic data extraction:** Uses Google Gemini to identify company names, roles, packages, deadlines, eligibility criteria, and other useful information.
- **Search and filters:** Search opportunities and filter by opportunity type, location, minimum package, and date.
- **Opportunity types:** Internship, Internship + Placement, and Full-time.
- **Eligibility checker:** Check eligibility using branch, CGPA, 10th and 12th marks, and backlog details.
- **Saved opportunities:** Save placement announcements for later.
- **Deadline badges:** Quickly identify opportunities with approaching deadlines.
- **Calendar widget:** View placement-related dates.
- **Company logos:** Display company logos alongside opportunities.
- **Push notifications:** Receive placement notifications through the Android app.
- **Personal Telegram groups:** Choose which of your own Telegram groups PlacementPulse should follow.
- **Bring your own Gemini key:** Each student provides their own Gemini API key for extraction.

## How It Works

PlacementPulse has a web application, an Android application, a Telegram login API, and a scheduled background worker.

### System Flow

```text
       Student's Telegram Account
                  |
                  v
          Select Telegram Groups
                  |
                  v
          Login API (FastAPI)
                  |
                  v
       Encrypted Telegram Session
             Stored in Supabase
                  |
                  v
       GitHub Actions Scheduled Worker
                  |
                  v
       Read Shared Telegram Groups
                  |
                  v
          Keyword Pre-filter
                  |
                  v
             Google Gemini
                  |
                  v
        Structured Placement Data
                  |
                  v
           Supabase Database
                  |
          +-------+--------+
          |                |
          v                v
       Web App         Android App
          |                |
          v                v
     Search and         Push
      Filters        Notifications
```

### 1. Telegram Group Selection

Students connect their Telegram accounts and choose which of their own groups to follow.

The worker determines which groups need to be read. When multiple students follow the same group, it reads that shared group once through one connected user's account and shares the extracted results.

### 2. Telegram Login API

The Python FastAPI service in `login-api/` handles Telegram authentication.

It supports:
- Phone number login.
- Telegram verification code.
- Optional two-step verification password.
- Encrypted Telegram session storage.
- Gemini API key validation and encrypted storage.

Telegram sessions and Gemini API keys are encrypted using Fernet encryption with `ENC_KEY` and stored in Supabase.

Telegram identifies the app connection as:

```text
PlacementPulse, Desktop, Cloud
```

Ending this device session from Telegram disconnects PlacementPulse.

### 3. Background Worker

The Python worker is located in:

```text
app/run_multi.py
```

It is triggered by the GitHub Actions workflow:

```text
poll-multi.yml
```

The workflow runs at minutes **3, 18, 33, and 48 of every hour**.

This means placement announcements are generally processed about every 15 minutes. Updates are near-real-time, not instant.

The worker:
- Determines which Telegram groups need to be checked.
- Reads shared groups once through one connected user's account.
- Uses previously processed message records to avoid duplicate extraction.
- Shares extracted results with students following the same group.
- Skips users who do not have a Gemini API key.

Messages already handled are recorded in the `processed_messages` table. This acts as a cache so the same message does not need to be extracted repeatedly for different students.

### 4. Placement Data Extraction

The extraction logic is located in:

```text
app/extractor.py
```

It uses two stages:

1. A keyword-based pre-filter identifies messages that may contain placement announcements.
2. Google Gemini processes relevant messages and returns structured JSON data.

The extraction model is configured through `EXTRACTION_MODEL`.

The documented default model is:

```text
gemini-3.5-flash-lite
```

The extracted information can include:

| Field | Description |
|---|---|
| `company` | Company name |
| `roles` | Available job roles |
| `package_lpa` | Estimated package in LPA |
| `deadline` | Application deadline text |
| `deadline_date` | Extracted deadline date |
| `mode` | Work or placement mode |
| `eligibility` | Eligibility details |
| `eligibility_branches` | Eligible academic branches |
| `eligibility_batch` | Eligible student batches |
| `eligibility_min_cgpa` | Minimum CGPA requirement |
| Backlogs rule | Backlog eligibility requirement |
| Tech stack | Required technical skills |
| Prep topics | Topics students may need to prepare |

The extracted package is an estimate and should not be treated as a verified offer.

### 5. Database

PlacementPulse uses **Supabase**, which provides PostgreSQL database storage and Realtime functionality.

Main tables:

| Table | Purpose |
|---|---|
| `placements` | Extracted placement announcements |
| `processed_messages` | Tracks messages that have already been processed |
| `backfill_state` | Tracks backfill progress |
| `company_domains` | Stores company domain information |
| `push_tokens` | Stores push notification tokens |
| `user_chats` | Per-user chat data |
| `user_settings` | Per-user settings |
| `user_secrets` | Encrypted Telegram sessions and Gemini API keys |

Row Level Security (RLS) controls access to placement data. A user can read only placements from groups they have switched on.

A PostgreSQL function named `enforce_user_cap` enforces the sign-up limit and invite code.

**Important schema note:** `supabase/schema.sql` in the repository is older than the live database schema.

### 6. Web Application

The web application is located in:

```text
web/
```

It is a plain HTML, CSS, and JavaScript Progressive Web App (PWA), hosted on Netlify.

**Web address:** https://placementpulse-dsu.netlify.app

The web application provides:

- Sign-up and sign-in with an invite code.
- Telegram account connection.
- Telegram group selection.
- Searchable placement feed.
- Opportunity type, location, minimum package, and date filters.
- Saved opportunities.
- Deadline badges.
- Calendar widget.
- Company logos.
- Eligibility checking.
- Telegram and Gemini API key settings.

#### Eligibility Checking

Students can enter their academic details to check placement eligibility:

- Branch.
- CGPA.
- 10th marks.
- 12th marks.
- Backlog details.

#### Mobile Layout

The web app uses a responsive mobile layout.

The feed layout uses a CSS grid with:

```css
minmax(0, 1fr)
```

This prevents long company names and placement descriptions from pushing the three-dots menu off the screen.

### 7. Android Application

The Android application is located in:

```text
mobile/
```

It is built using Expo React Native.

The Android app is a WebView shell around the hosted PlacementPulse web application. It also supports push notifications.

Push notification flow:

```text
PlacementPulse Backend
        |
        v
    push_tokens
        |
        v
    Expo Push
        |
        v
       FCM
        |
        v
  Android Device
```

The APK is built using Expo Application Services (EAS).

The download page is:

```text
web/download.html
```

The download button links to a GitHub Release APK named:

```text
placementpulse.apk
```

The app version is stored in:

```text
web/version.json
```

**Platform support: Android only.**

## Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| Web frontend | HTML, CSS, JavaScript | Placement feed and user interface |
| Web hosting | Netlify | Hosts the web application |
| Android frontend | Expo React Native | Android application |
| Web integration | WebView | Displays the hosted web application |
| Android notifications | Expo Push and FCM | Push notifications |
| Backend API | Python FastAPI | Telegram authentication and key management |
| Background worker | Python | Telegram message processing |
| AI extraction | Google Gemini | Structured placement data extraction |
| Database | Supabase PostgreSQL | Stores placement and user data |
| Realtime | Supabase Realtime | Database change functionality |
| Authentication | Telegram login | Connects students' Telegram accounts |
| Encryption | Fernet | Encrypts Telegram sessions and Gemini keys |
| Background scheduling | GitHub Actions | Runs the scheduled worker |
| API hosting | Vercel | Hosts the login API |
| Android builds | Expo EAS | Builds the Android APK |

## Project Structure

```text
PlacementPulse/
|
|-- app/
|   |-- run_multi.py
|   |-- extractor.py
|   |
|   |-- worker.py              # Legacy worker
|   |-- run_once.py             # Legacy single-run worker
|   |-- telegram_client.py      # Legacy Telegram client
|   |-- list_groups.py          # Legacy group listing
|
|-- login-api/
|   |-- api/
|   |   |-- index.py            # FastAPI login API
|
|-- web/
|   |-- config.js               # Public Supabase configuration
|   |-- download.html           # Android download page
|   |-- version.json            # App version
|
|-- mobile/                     # Expo React Native Android app
|
|-- supabase/
|   |-- schema.sql              # Older database schema
|
|-- tools/
|   |-- make_session.py         # Legacy session generator
|
|-- .github/
|   |-- workflows/
|       |-- poll-multi.yml      # Current multi-user worker
|       |-- poll.yml            # Legacy manual workflow
|
|-- Dockerfile                  # Legacy deployment setup
|-- .gitignore
```

**Note:** The structure above lists the documented project files.

## Legacy Components

Some files belong to an older single-user version of PlacementPulse.

These components are not required by the current live multi-user system:

| File | Legacy purpose |
|---|---|
| `Dockerfile` | Older Docker deployment |
| `app/worker.py` | Single-user worker |
| `app/run_once.py` | One-time worker execution |
| `app/telegram_client.py` | Older Telegram client |
| `app/list_groups.py` | Older Telegram group listing |
| `tools/make_session.py` | Local Telegram session generation |
| `poll.yml` | Legacy manually triggered workflow |
| `placement_session.session` | Local Telegram session file |

The current live system uses `app/run_multi.py` and the scheduled `poll-multi.yml` workflow.

These legacy files can remain in the repository for reference, but the live multi-user system does not need them.

## Setup Guide for the Owner

This section describes the main services required to run PlacementPulse.

You will need access to Supabase, Netlify, Vercel, GitHub Actions, Google Gemini, Telegram API credentials, and Expo EAS.

### 1. Set Up Supabase

1. Create or use a Supabase project.
2. Configure the PostgreSQL database.
3. Ensure the required tables exist:
   - `placements`
   - `processed_messages`
   - `backfill_state`
   - `company_domains`
   - `push_tokens`
   - `user_chats`
   - `user_settings`
   - `user_secrets`
4. Configure Row Level Security policies.
5. Ensure users can read only placements from groups they have enabled.
6. Configure the `enforce_user_cap` PostgreSQL function for sign-up limits and invite code enforcement.
7. Enable and configure Supabase Realtime where required.

**Important:** The existing `supabase/schema.sql` is older than the live database schema.

Keep the Supabase service role key private. Never put it in the web application.

### 2. Set Up the Netlify Web Application

1. Connect the GitHub repository to Netlify.
2. Configure the web application using the `web/` folder.
3. Add the public Supabase anon key to:

   ```text
   web/config.js
   ```

4. Configure the hosted website.
5. Verify sign-up, sign-in, Telegram connection, group selection, and placement feed functionality.

The public Supabase anon key belongs in `web/config.js`.

**Never put the Supabase `service_role` key in the web application.**

### 3. Deploy the Vercel Login API

The login API is located in:

```text
login-api/
```

It uses Python FastAPI and is hosted on Vercel.

1. Connect the repository to Vercel.
2. Configure the project to use the `login-api/` directory.
3. Add the required server-side environment variables.
4. Configure the allowed web application origin.
5. Deploy the API.
6. Test Telegram login, verification code handling, optional two-step verification, and encrypted session storage.
7. Test Gemini API key validation and encrypted storage.

### 4. Configure GitHub Actions

The current multi-user worker is run through:

```text
.github/workflows/poll-multi.yml
```

Configure the required GitHub Actions secrets for the worker.

The documented environment variable names are:

| Variable | Purpose |
|---|---|
| `TELEGRAM_API_ID` or `TG_API_ID` | Telegram API ID |
| `TELEGRAM_API_HASH` or `TG_API_HASH` | Telegram API hash |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_KEY` | Supabase server-side service key |
| `ENC_KEY` | Fernet encryption key |
| `GEMINI_API_KEY` | Gemini API key |
| `OWNER_USER_ID` | Owner user identifier |
| `ALLOWED_ORIGIN` | Allowed application origin |
| `RETENTION_DAYS` | Data retention period; default is 7 |
| `BACKFILL_LIMIT` | Backfill limit; default is 200 |
| `MAX_EXTRACT_PER_USER` | Maximum extractions per user; default is 60 |
| `STAGGER_SECONDS` | Processing stagger; default is 8 |
| `EXTRACTION_MODEL` | Gemini extraction model |

After configuration:

1. Enable the scheduled workflow.
2. Confirm it runs at minutes 3, 18, 33, and 48 of every hour.
3. Check the GitHub Actions logs for processing errors.
4. Verify that processed messages are not extracted repeatedly.

The live workflow is `poll-multi.yml`. The older `poll.yml` workflow is for the legacy single-user mode and is manual-run only.

### 5. Build the Android Application

The Android app is located in:

```text
mobile/
```

It uses Expo React Native and EAS.

General build process:

1. Configure the Expo project.
2. Check the WebView integration with the hosted web app.
3. Configure Expo Push notification support.
4. Configure the Android build through EAS.
5. Build the APK.
6. Publish the APK as a GitHub Release file named `placementpulse.apk`.
7. Configure `web/download.html` to link to the release file.
8. Update `web/version.json` when the app version changes.

## How Students Use PlacementPulse

### 1. Download the App

Open the PlacementPulse download page:

https://placementpulse-dsu.netlify.app/download.html

Download the Android APK and install it.

### 2. Sign Up or Sign In

Open PlacementPulse and create an account using the invite code.

Existing users can sign in.

The invite code should be shared privately.

### 3. Connect Telegram

1. Open the Telegram connection settings.
2. Enter your Telegram phone number.
3. Enter the verification code sent by Telegram.
4. Enter your two-step verification password if Telegram requests it.
5. Complete the connection.

Telegram may show the connected device as:

```text
PlacementPulse, Desktop, Cloud
```

### 4. Choose Telegram Groups

After connecting Telegram:

1. View the available groups.
2. Choose the groups you want PlacementPulse to follow.
3. Enable the groups relevant to your placement announcements.

PlacementPulse processes announcements from the groups you select.

### 5. Add Your Gemini API Key

Open the Gemini key settings in the app and add your own Gemini API key.

The login API validates the key and stores it encrypted in Supabase.

Users without a Gemini API key are skipped by the worker.

### 6. Track Opportunities

Once the worker processes placement announcements, students can:

- Browse the placement feed.
- Search for companies and roles.
- Filter opportunities.
- Save interesting announcements.
- Check deadlines.
- Use the eligibility checker.
- Receive Android push notifications.

## Troubleshooting

### 1. Placement Feed Shows "0 Updates"

Possible reasons:

- The scheduled worker has not run yet.
- The worker is still waiting for its next scheduled execution.
- The selected groups do not contain relevant placement announcements.
- The user has not added a Gemini API key.
- Telegram is disconnected.
- Gemini rate limits have affected extraction.
- A processing or database error has occurred.

What to check:

1. Confirm that the correct Telegram groups are enabled.
2. Confirm that Telegram is connected.
3. Confirm that a Gemini API key is configured.
4. Check the latest `poll-multi.yml` GitHub Actions run.
5. Review the worker logs for errors.

Remember that the worker runs approximately every 15 minutes, so updates are not instant.

### 2. "Telegram Session Expired. Reconnect Telegram."

This message means the Telegram session used by PlacementPulse is no longer valid.

Possible reasons:

- The connected PlacementPulse device was ended from Telegram.
- The Telegram session expired or became disconnected.

To reconnect:

1. Open PlacementPulse.
2. Go to Telegram settings.
3. Connect Telegram again.
4. Select the groups you want to follow.

Telegram identifies the app connection as:

```text
PlacementPulse, Desktop, Cloud
```

### 3. Three-Dots Menu Is Missing

The mobile web layout uses a grid with `minmax(0, 1fr)` to prevent long placement descriptions from pushing the menu outside the screen.

When the menu is missing:

1. Refresh the application.
2. Check the latest deployed web version.
3. Verify that the mobile layout is loading correctly.
4. Check the placement feed layout for long company names or descriptions.

## Security Notes

Security is important because PlacementPulse connects to students' personal Telegram accounts and stores their API credentials.

### Repository Security

Never commit the following files or folders:

```text
.env
*.session
venv/
```

These are listed in `.gitignore`.

Before pushing changes, check that sensitive files are not included in the commit.

### Telegram Session Security

- Telegram sessions are encrypted at rest using Fernet encryption.
- The encryption key is configured using `ENC_KEY`.
- Sessions are stored in the Supabase `user_secrets` table.
- Never publish Telegram session files or encryption keys.

### Gemini API Key Security

- Students bring their own Gemini API keys.
- The login API validates submitted keys.
- Gemini API keys are encrypted before being stored.
- Never expose private Gemini keys in the web application or public repository.

### Supabase Security

- The Supabase public anon key belongs in `web/config.js`.
- The Supabase `service_role` key is server-only.
- Never put the service role key in `web/`.
- Row Level Security limits which placement records users can read.

### Invite Code Security

Share the invite code privately with intended users.

Do not commit real invite codes to GitHub or publish them in documentation.

### If a Telegram Session Is Exposed

If a Telegram session file leaks or an account connection is compromised:

1. Open Telegram.
2. Go to **Settings → Devices**.
3. Find the affected session.
4. Terminate the exposed session.

**Important:** Do not terminate the **PlacementPulse** device unless you want to disconnect the app.

### Telegram Terms of Service

Students should use PlacementPulse responsibly and follow Telegram's Terms of Service when connecting accounts and accessing group messages.

## Message Tabs and 7-Day Expiry

**Updates** shows new job and internship openings, plus messages that give both pay and eligibility details for a drive. Messages announcing released offer letters or selected students are not included.

**Offer letters** shows everything else: offer letters, selection results, and shortlists, interview invites and notices without those job details.

Messages in both tabs expire 7 days after they were posted:

- The app hides them once they are older than 7 days. This limit is set in `web/index.html`.
- The poller deletes them from the database using `RETENTION_DAYS` (default 7). This happens only when the poller runs.

If you change `RETENTION_DAYS`, change the limit in `web/index.html` too.

## Known Limitations

| Limitation | Description |
|---|---|
| Processing delay | Placement announcements may take about 15 minutes to appear. |
| Gemini rate limits | Gemini free-tier rate limits can affect extraction. |
| Chat retention | Chats are kept for only 7 days. |
| Platform support | The mobile application currently supports Android only. |
| Telegram connection | A friend must reconnect their Telegram account if PlacementPulse shows it as disconnected. |

Additional notes:

- Placement extraction depends on the quality and content of Telegram messages.
- Package information may be an estimate.
- Processing is scheduled, not instant.
- Users need their own Gemini API key under the documented current setup.

## Environment Variables

The following environment variable names are documented for the worker and login API. Values must be configured securely in the relevant deployment environment.

```text
TELEGRAM_API_ID
TG_API_ID
TELEGRAM_API_HASH
TG_API_HASH
SUPABASE_URL
SUPABASE_SERVICE_KEY
ENC_KEY
GEMINI_API_KEY
OWNER_USER_ID
ALLOWED_ORIGIN
RETENTION_DAYS
BACKFILL_LIMIT
MAX_EXTRACT_PER_USER
STAGGER_SECONDS
EXTRACTION_MODEL
```

Default values:

| Variable | Default |
|---|---:|
| `RETENTION_DAYS` | `7` |
| `BACKFILL_LIMIT` | `200` |
| `MAX_EXTRACT_PER_USER` | `60` |
| `STAGGER_SECONDS` | `8` |
| `EXTRACTION_MODEL` | `gemini-3.5-flash-lite` |

Never add actual credentials or secret values to this README.

## Contributing

Contributions should preserve the current multi-user architecture and existing security practices.

Before submitting changes:

1. Do not commit credentials, session files, or local virtual environments.
2. Do not expose server-side Supabase credentials in frontend code.
3. Preserve Row Level Security requirements.
4. Avoid duplicate message extraction.
5. Test changes to Telegram login, Gemini extraction, and the placement feed where relevant.

## License

The project's license has not been specified.

---

**PlacementPulse** brings college placement announcements into one searchable place, helping students spend less time scrolling through Telegram groups and more time preparing for opportunities.