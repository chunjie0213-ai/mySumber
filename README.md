# mySumber

A Flutter app for spotting unusual water and electricity use in Malaysia. It compares usage with government reference data, raises alerts, and lets staff investigate them. Team coursework by four students at TAR UMT.

This is my mirror of the [team repository](https://github.com/TanZhengYang0912/mySumber). The code is synced from there daily; this page is my own summary. See the team repository for everyone's work.

## Who uses it

| Role | What they can do |
|---|---|
| **Customer** | Compare household usage, get notifications, report a problem |
| **Worker** | Work through water and electricity alerts and file field reports |
| **Admin** | Manage equipment and worker accounts, review alerts, import equipment from CSV, request an AI analysis |

## My part

- Equipment dataset management and the comparison of usage against the baseline
- The combined admin equipment dashboard
- Moving the AI analysis from the app to a Supabase Edge Function, so the AI key stays on the server

## How it is built

- **App:** Flutter and Dart, with a local database that keeps recent data readable offline
- **Backend:** Supabase for sign-in, PostgreSQL and access rules (row-level security)
- **AI analysis:** runs in an Edge Function, which accepts only active admins and the database's own trigger. It calls Groq and saves the text next to the alert, without changing the alert's status or severity.
- **CSV import:** shows which rows are new, changed or skipped before anything is saved. Start from the [template](docs/equipment-import-template.csv).

```text
lib/modules/          auth, admin, dataset, leakage, usage, electricity
lib/core/             local database and offline support
supabase/migrations/  database schema and access rules
supabase/functions/   server functions
assets/               government reference data (CSV)
test/                 automated tests
```

## Run it

Needs a recent stable [Flutter](https://docs.flutter.dev/get-started/install) release.

```bash
git clone https://github.com/chunjie0213-ai/mySumber.git
cd mySumber
flutter pub get
flutter test
flutter analyze
```

The tests do not need a backend.

`flutter run` starts the app, but `lib/main.dart` points to the **team's shared Supabase project**. To try things out, create your own Supabase project, apply `supabase/migrations/`, and put your own project URL and publishable key in `lib/main.dart`.

The AI analysis needs a Groq key stored as a Supabase secret, never in the app:

```bash
npx supabase secrets set GROQ_API_KEY=<your-key>
npx supabase functions deploy generate-anomaly-analysis
```

## Limits

A student project, not an official utility service. Alerts and AI explanations can be wrong and must not be used for safety or billing decisions.
