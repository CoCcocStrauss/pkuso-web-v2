# PKUSO Assistant

When a rehearsal moves to a different night, which sections will be short of players? PKUSO Assistant helps the Peking University Student Symphony Orchestra coordinate rehearsals, from booking a room to finding a substitute.

## Find the WeChat Mini Program

1. Open **WeChat** and tap the search icon.
2. Search for **PKUSO 助手**. Keep the space between “PKUSO” and “助手”.
3. Select **Mini Programs** and open the result named **PKUSO 助手**.

After your first visit, swipe down on the WeChat chat list to find the app among your recently used Mini Programs.

> **The web app is restricted to the orchestra’s management team.** Orchestra members should use the WeChat Mini Program. This repository contains the web app only.

## Before rehearsal

| Orchestra members | Management team |
| --- | --- |
| Check the latest time, venue, and program. | Reserve a room and publish rehearsal updates. |
| Find the right instrumental part in the score library. | Check attendance by section and identify gaps. |
| Request leave and follow its status. | Review leave requests and arrange substitutes. |

## Contributors

- [**@CoCcocStrauss**](https://github.com/CoCcocStrauss) designed and developed PKUSO Assistant.
- [**@DWangSE**](https://github.com/DWangSE) co-developed the web app, including rehearsal room booking, announcements, dark mode, and the [application refactor](https://github.com/CoCcocStrauss/pkuso-web-v2/pull/2).

## Local development

The web app uses Next.js, TypeScript, Tailwind CSS, and Supabase. Use a separate Supabase project for development.

| Variable in `.env.local` | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Development project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public client key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side administrative operations |
| `RESEND_API_KEY` | Email notifications |

Keep server keys and member data out of version control.

```bash
npm ci
npm run dev
```
