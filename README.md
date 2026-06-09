# GSL Marketing Mirror — live Meta Ads + Instagram + LinkedIn

A marketing dashboard for Get Set Learn. Three live integrations, each via a secure serverless
function that holds its token **server-side** (the browser only ever calls `/api/...`). When a
backend isn't configured, that page falls back to sample data, so nothing ever breaks.

| Page | Source | Status |
|------|--------|--------|
| Performance | **Meta Ads** | Works once token + ad account ID are set (no approval needed) |
| Social → Instagram | **Instagram** | Code ready; needs Facebook Page access + IG_USER_ID |
| Social → Facebook | **Facebook Page** | Code ready; same Meta token + FB_PAGE_ID (page scopes) |
| Social → LinkedIn | **LinkedIn** | Code ready; needs LinkedIn's Community Management API approval + token |
| Design (Task Board) | **Jira** | Works once email + API token are set (no approval needed). Read-only mirror of a Jira project. |

The three are NOT equal in effort: Meta is easy, Instagram needs a Page-access grant, LinkedIn
needs LinkedIn to approve your developer app. Details below.

## File structure (must be at the repo root)

```
your-repo/
├── public/
│   └── index.html        <- dashboard (served at /)
├── api/
│   ├── meta.js            <- Meta Ads proxy   (/api/meta)
│   ├── instagram.js       <- Instagram proxy  (/api/instagram)
│   └── linkedin.js        <- LinkedIn proxy   (/api/linkedin)
├── vercel.json
├── package.json
├── .env.example
└── .gitignore
```

No wrapper folder. With this layout, Vercel's **Root Directory stays blank**.

## How to use this file

1. **Unzip** it. Inside you'll see `public/`, `api/`, and the loose files above.
2. In your GitHub repo, make sure the **top level** shows `public` and `api` directly (not inside another folder). Upload by dragging the `public` folder, the `api` folder, and the loose files into the repo root.
3. In Vercel: **Settings -> Root Directory = blank**.
4. Add environment variables (below) for whichever integrations you're enabling.
5. **Redeploy** (Deployments -> latest -> "..." -> Redeploy). Env changes only apply to new deployments.

## Environment variables (Vercel -> Settings -> Environment Variables)

| Name | For | Value |
|------|-----|-------|
| `META_ACCESS_TOKEN` | Meta + Instagram | System User token (scopes below) |
| `META_AD_ACCOUNT_ID` | Meta | `556917763746521` |
| `IG_USER_ID` | Instagram | your Instagram professional account ID |
| `FB_PAGE_ID` | Facebook | your Facebook Page's numeric ID |
| `FB_PAGE_TOKEN` | Facebook | optional long-lived Page token (else fetched via /me/accounts) |
| `LINKEDIN_ACCESS_TOKEN` | LinkedIn | OAuth token w/ org analytics scopes |
| `LINKEDIN_ORG_ID` | LinkedIn | your Company Page's numeric org ID |
| `LINKEDIN_API_VERSION` | LinkedIn | optional, default `202505` |
| `JIRA_BASE_URL` | Jira | `https://getsetlearninfo.atlassian.net` |
| `JIRA_EMAIL` | Jira | the Atlassian login email that owns the API token |
| `JIRA_API_TOKEN` | Jira | API token from id.atlassian.com (not your password) |
| `JIRA_PROJECT_KEY` | Jira | optional, default `DES` (the Design project) |
| `JIRA_JQL` | Jira | optional, full JQL override of `JIRA_PROJECT_KEY` |

---

## 1) Meta Ads (easiest — start here)

1. Generate a Meta **System User token** with `ads_read` (Business Settings -> System Users).
2. Set `META_ACCESS_TOKEN` and `META_AD_ACCOUNT_ID` in Vercel, redeploy.
3. Verify: `https://<your-site>/api/meta` returns JSON; Performance page shows green "Live from Meta".

Reading your own ad account needs no App Review.

## 2) Instagram

Prerequisites: a Business/Creator Instagram **linked to a Facebook Page**, and your account must have access to that Page.

1. Regenerate `META_ACCESS_TOKEN` adding `instagram_basic`, `instagram_manage_insights`, `pages_read_engagement` (keep `ads_read`). One token serves both Meta and Instagram.
2. Deploy, then open `https://<your-site>/api/instagram?resource=whoami` to find your Instagram account ID. Set it as `IG_USER_ID` and redeploy.
3. Verify: `https://<your-site>/api/instagram?resource=account` returns your profile; Social page shows purple "Live from Instagram".

Note: reading your own account needs only **Standard Access** (add the account to your app + Business Verification), not the full App Review. If `whoami` returns no Pages, your account lacks access to the Facebook Page — ask a GSL Page admin to add you to the Page.

The Social page shows live Instagram metrics: followers, reach, impressions, profile views, accounts engaged, interactions, likes, comments, saves, shares, link taps, engagement rate, format performance, and audience demographics (country / age / gender, where the account qualifies).

## 2b) Facebook Page

Same Meta token — just add the Page scopes and a Page ID.

1. Regenerate `META_ACCESS_TOKEN` adding `pages_read_engagement`, `read_insights`, `pages_show_list` (keep the other scopes).
2. Open `https://<your-site>/api/facebook?resource=whoami` to list the Pages your token manages; copy the chosen Page's `id` into `FB_PAGE_ID` and redeploy.
3. Verify: `https://<your-site>/api/facebook?resource=account` returns the page; the Social → Facebook tab shows a blue "Live from Facebook" badge.

Live Facebook metrics: followers, page likes, reach, impressions, engagements, engagement rate, new/net followers, page views, video views, a 30-day reach+engagement trend, recent posts (reactions/comments/shares), and fan demographics where Facebook still exposes them. Page insights need a **Page** access token — the proxy fetches it automatically from `/me/accounts`, or set `FB_PAGE_TOKEN` to skip that lookup.

## 3) LinkedIn (most involved — approval required)

LinkedIn is the strictest platform. Company Page analytics require the **Community Management API**, which LinkedIn must approve.

1. **Admin role**: you (or your token's user) must be an Admin of GSL's LinkedIn Company Page.
2. **Developer app + approval**: at linkedin.com/developers create an app linked to the GSL Company Page, then apply for **Community Management API** access (Development Tier, then Standard Tier with a screen recording). This is a review by LinkedIn and can take time.
3. **Token**: complete LinkedIn OAuth to get an access token with `r_organization_social` and `rw_organization_admin`. LinkedIn tokens expire (~60 days) and must be refreshed — there is no permanent token.
4. Set `LINKEDIN_ACCESS_TOKEN` in Vercel, deploy, then open `https://<your-site>/api/linkedin?resource=whoami` to list the organizations your token administers. Copy the number after `urn:li:organization:` into `LINKEDIN_ORG_ID` and redeploy.
5. Verify: `https://<your-site>/api/linkedin?resource=account` returns followers/impressions; Social page shows a "Live from LinkedIn" option (a platform switcher appears when both Instagram and LinkedIn are connected).

If `account` returns a 403 or "unavailable", your app likely isn't approved for that endpoint yet, or the token is missing a scope.

## 4) Jira (Design Task Board — easy, no approval needed)

The **Design → Task Board** mirrors a live Jira project. It is **read-only**: manage tasks in
Jira and the board reflects them within ~2 minutes. When Jira isn't configured, the board falls
back to the editable local sample tasks.

1. Create an **API token** at https://id.atlassian.com/manage-profile/security/api-tokens (this is
   tied to your Atlassian account; it is not your password).
2. Set `JIRA_BASE_URL` (e.g. `https://getsetlearninfo.atlassian.net`), `JIRA_EMAIL` (the account
   that owns the token), and `JIRA_API_TOKEN` in Vercel, then redeploy.
3. By default it pulls the **`DES` (Design)** project. To use another project set `JIRA_PROJECT_KEY`
   (e.g. `SMC`), or set `JIRA_JQL` for full control (e.g. `project = DES AND statusCategory != Done`).
4. Verify: `https://<your-site>/api/jira?resource=whoami` returns your account; the Design board
   shows a blue "Live from Jira" badge and the cards link to the issues.

How fields map onto the board:

- **Status** → columns by Jira status category: *To Do* (new), *In Progress* (indeterminate),
  *Done* (done). Any status named "Blocked" lands in the Blocked column.
- **Priority** → Highest/High → High, Medium → Medium, Low/Lowest → Low.
- **Assignee** → owner; **Due date** → due (overdue items flag red); the **summary** is auto-tagged
  to a vertical (HBI / STEM / YP / Bootcamps / AI / Social).

---

## Local development

```bash
cp .env.example .env.local   # paste your real values
vercel dev
```

## Notes

- **Read-only:** all integrations only read; they cannot post, spend, or modify anything (Jira tasks are managed in Jira).
- **Data freshness:** insights are near-real-time (aggregated with a short delay). Performance polls ~90s, Instagram ~120s, LinkedIn ~180s.
- **What's never "live":** competitor benchmarking and content-category breakdowns aren't provided by these APIs, so they remain planning aids.
- **Security:** never commit real tokens; if one leaks, revoke and regenerate, then update Vercel and redeploy.
