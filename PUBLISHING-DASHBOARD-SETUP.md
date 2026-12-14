# Iconic Women's Dynam website — publishing dashboard setup

## What is included
- Updated responsive website navigation: About Us and Our Work dropdowns.
- Stories & Updates section for success stories, news/field reports and newsletters.
- `/admin/` publishing dashboard scaffold (Decap CMS).
- Content collections for success stories, events/market days, newsletters and updates.

## Important: publishing is not connected yet
The website was previously uploaded using Netlify Drop. A static Drop deployment does not provide a secure multi-user publishing workflow by itself. The `/admin/` page will not be ready to accept logins or publish until the site is connected to a GitHub repository and OAuth authentication is configured.

## Recommended permission model
- Owner: repository administrator (full control).
- Authorised IWD team members: add each person's GitHub account to the repository with the least permission needed to create/edit content (typically Write).
- Do not share one password. Each person should use their own account. Remove access when a member no longer needs it.

## Setup still required by the site owner / Netlify administrator
1. Create a private GitHub repository for this website and upload the extracted site files.
2. Connect the Netlify site to that repository (Site configuration / Build & deploy / Continuous deployment).
3. Configure a secure GitHub OAuth provider for Decap CMS using a server-side OAuth handler. Keep the client secret in Netlify environment variables; never put secrets in `admin/config.yml`.
4. Replace `YOUR_GITHUB_USERNAME/YOUR_REPOSITORY` and `YOUR-SITE-NAME` in `admin/config.yml` with the real values.
5. Deploy from the connected repository and test `/admin/` with the owner account and one invited editor before sharing it with the whole team.

The OAuth provider setup depends on the GitHub organisation/account and the exact Netlify deployment configuration. Do not assume the dashboard is live until these steps have been completed and tested.

## Adding content
Once connected, authorised editors can visit `/admin/`, sign in with their own approved account, and create:
- Success stories
- Hustlers Fest and quarterly Market Day Sales event posts
- Newsletters (including PDF editions)
- News and field reports

## Safety and editorial practice
Obtain consent before publishing identifiable community photographs or personal stories. Avoid publishing sensitive beneficiary details. Review spelling, dates, image permissions and contact information before publishing.
