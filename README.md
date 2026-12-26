# Tenantframe

**B2B SaaS starter kit with SSO, SCIM and roles.** Fastify, React and PostgreSQL, full source.

![Tenantframe: the parts of a B2B SaaS that enterprise buyers check](images/01-cover.png)

Your first large customer sends a security questionnaire. Do you support SAML? Can we provision users from Okta? Can we require two-factor? Who changed this role, and when?

Tenantframe is a B2B SaaS codebase where those answers are already yes. You get the full source of a working app, API and web, and build your product on top of it.

## For your customers' IT team

- **Single sign-on.** SAML 2.0 for each organization, configured by the customer's own admin. Sign-in from your app or from their portal, single logout, and email domains verified by DNS.
- **Directory sync.** SCIM 2.0 adds people, updates them and removes them. Someone who leaves the company is signed out everywhere.
- **Roles from groups.** Map identity provider groups to roles, in order of priority.
- **Two-factor.** Authenticator apps and recovery codes. An organization can require it of every member.
- **Audit log.** Who did what and when, for each organization and for the whole platform.

![Single sign-on settings](images/02-sso.png)

![Directory sync](images/03-directory-sync.png)

![Roles](images/04-roles.png)

## For your product

- **Organizations.** Invitations, members, three built-in roles and any number of custom ones, 15 permissions.
- **Sign-in.** Email and password, Google, Microsoft and GitHub. Email confirmation, password reset, lockout after failed attempts.
- **Billing.** Stripe checkout, customer portal and webhooks that survive retries and wrong order. Free organizations have a member limit.
- **API keys.** Create, list and revoke them. A working example of a feature that opens with a subscription.
- **Admin console.** Every organization and user, two-factor reset, and impersonation with an audit entry.
- **Blog.** Every organization gets a public blog with its own logo, rendered on the server, with RSS and a sitemap.
- **Integrations.** OAuth 2.0 connections and signed incoming webhooks, ready for the providers you add.
- **Also inside.** Notifications, background jobs, data export, account deletion, and a public demo mode with a private workspace for each visitor.

![Billing](images/05-billing.png)

![Sign-in](images/06-sign-in.png)

![Admin console](images/07-admin.png)

![Public blog](images/08-blog.png)

## For you as a developer

- **TypeScript everywhere**, in one pnpm monorepo: Fastify 5, Drizzle ORM and PostgreSQL on the server, React 19 and Vite in the browser.
- **PostgreSQL is the only service you have to run.** Jobs use it too. No Redis and no paid auth provider.
- **450+ automated tests** that run against a real PostgreSQL and a SAML provider that signs its responses.
- **40 accessible components** built on React Aria and Tailwind CSS 4, with Storybook.
- **Documentation** for sign-in, SSO, directory sync, integrations and deployment, plus an `AGENTS.md` that teaches your AI assistant the conventions of the code.
- **Deployment files:** Dockerfiles, Docker Compose, Railway configuration and a GitHub Actions workflow.

![Component library](images/09-components.png)

![What is in the archive](images/10-inside.png)

## Start in a few minutes

```bash
pnpm install
cp apps/api/.env.example apps/api/.env   # add your PostgreSQL address
pnpm db:migrate && pnpm db:seed
pnpm dev
```

Stripe, email and social sign-in are optional while you develop. Emails are printed to the console until you add a key.

## Good to know before you buy

- This is a separate API and a React app. It is not a Next.js project.
- Billing covers one Stripe price for each organization. Several plans, usage-based pricing and per-seat pricing are yours to add.
- Billing is tested against Stripe's mock server. Make a payment in Stripe's test mode before you go live.
- API keys are ready to issue, and a function checks them, but no endpoint accepts them out of the box. You choose which of yours do.
- No third-party integrations are included. You get the framework for them and a guide with examples.
- SSO and directory sync follow the formats of Okta and Microsoft Entra ID, and the automated tests cover both. Test with your customer's provider before you promise a date.
- Email goes through Resend. Another provider means writing one small adapter.
- English and Spanish, light theme.
- You receive a ZIP archive, without access to a Git repository. Support is not included.

**Requirements:** Node.js 22 or newer, pnpm 11, PostgreSQL 14 or newer. A Stripe account for billing and a Resend account for email.

## Licenses and prices

One-time payment, no subscription.

| License | Who can use it | Price at launch | |
|---|---|---|---|
| **Solo** | One developer | $199 | [Buy](https://buy.polar.sh/polar_cl_KrL85qlpviJwntRLDzAeV8WSjZITTZDAoAJjl3vYRVp) |
| **Team** | Everybody working for one company | $449 | [Buy](https://buy.polar.sh/polar_cl_mvhBFugQGaKxtWpEnYoDPXbGl0USCuWJNJQEe3MAOdO) |

Both licenses come with the same files.

Unlimited products, for yourself and for clients. Every update is free for as long as the kit is sold. You may not resell the kit, publish its source or build a competing starter kit with it. The full text is in [EULA.md](EULA.md).

## Where to buy

Use the links in the table above. You pay through [Polar](https://polar.sh) and then download the ZIP archive. If you
have ordered here before, Polar first sends a sign-in code to your email.

**Refunds:** you receive source code, which can't be returned, so the price is not refundable once you have
downloaded it, except where the law or Polar's refund policy says otherwise.

This repository is the product page: it holds the description and the screenshots, not the source code.

Questions: sourceparcel@gmail.com
