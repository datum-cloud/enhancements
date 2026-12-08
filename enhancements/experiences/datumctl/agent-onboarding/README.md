---
status: provisional
stage: alpha
latest-milestone: "v0.x"
---

<!-- omit from toc -->
# Setting Up an Organization from an Agent

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [How It Works](#how-it-works)
  - [What the Person Always Does](#what-the-person-always-does)
  - [User Stories](#user-stories)
  - [What It Looks Like](#what-it-looks-like)
  - [Notes and Constraints](#notes-and-constraints)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Overview](#design-overview)
- [Measuring Success](#measuring-success)
- [Rollout](#rollout)
- [Open Questions](#open-questions)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)

## Summary

A new customer can only set up a Datum Cloud organization in the cloud
portal. Someone who starts with an agent, such as Claude Code with
`datumctl`, gets as far as signing in and is then sent to a browser to
finish: name the organization, fill in billing details and add a card or
apply for payment terms.

This enhancement lets the agent do that setup itself. The agent creates
the organization and its billing account, and then does one of two
things:

- **Card.** It gives the person a secure link to a Stripe-hosted page.
  The person adds their card there, on any device, and the agent carries
  on as soon as the card is accepted.
- **Payment terms.** It fills in the application with the person, checks
  that they're authorized to apply, and submits it for staff review.

The person only does what only they should do: sign in, accept our
terms, type in their card and vouch for their organization. Everything
else is the agent's job, and from then on the agent can deploy
straight away.

## Motivation

More of our customers start in a terminal with an agent rather than in
the portal. They ask it to "deploy this to Datum" and expect it to
handle the rest.

- **The first thing an agent hits is a dead end.** `datumctl login` with
  no organization opens the portal and stops. The agent can't tell when
  setup is finished, so the person has to come back and say so.
- **Our agent tooling assumes the organization exists.** datum-mcp, the
  Datum Claude Code plugins and Patch all start from an organization and
  a project. None of them can get a new customer there.
- **Card entry is browser-only, and the browser is the portal.** Even a
  person happy to add a card has to sign in to the portal, find billing
  and go through onboarding pages built for people who started there.
- **Setup is where we lose people.** Every hand-off between the terminal
  and the browser is a point where someone gives up before their first
  deploy.

### Goals

- A person working with an agent goes from "no Datum account" to a
  running project without opening the portal.
- The agent can tell at any point what's left to set up, and what to ask
  the person for.
- Card details are only ever typed into a page Stripe hosts. Neither the
  agent nor Datum sees them.
- Payment terms can be applied for from the terminal, with the same
  review as the portal.
- An organization set up by an agent is identical to one set up in the
  portal: same checks, same billing, and it can be managed from either.

### Non-Goals

- **Agents paying with no person involved.** Stripe now offers ways for
  agents to pay with a person's saved card (shared payment tokens, Link's
  agent wallet). They suit one-off purchases, not the monthly invoices we
  send, so they wait until customers can buy prepaid credits.
- **Changing portal onboarding.** The portal keeps its own flow.
- **Bank accounts and other payment methods.** Card only, as today.
- **Faster payment terms review.** Staff still review every application.

## Proposal

### How It Works

1. **Sign in.** The agent runs `datumctl login`. The person signs in in
   their browser, as today. With no organization yet, datumctl now
   carries on instead of sending them to the portal.
2. **Create the organization.** The agent asks for the organization's
   name and contact details and runs one command that creates the
   organization and its billing account.
3. **Choose how to pay.**
   - **Card:** the agent asks for a card link and gives it to the person.
     The link opens a Stripe page that adds a card to their new account.
     It works on any device and expires after a day. The agent waits, and
     carries on once Stripe accepts the card.
   - **Payment terms:** the agent gathers the application details (legal
     name, website, how they pay suppliers, and for invoicing an
     accounts payable email and spend estimate). It asks the person
     directly whether they're authorized to apply, and submits only if
     they say yes. Staff review it as they do portal applications.
4. **Check what's left.** One status command says whether the
   organization is ready, and if not, what's missing and what to do next.
   The agent checks it instead of guessing.
5. **Get to work.** Once the organization is ready, the agent creates a
   project and carries on with what the person asked for.

### What the Person Always Does

| Step | Why it stays with the person |
| --- | --- |
| Sign in | It's their identity |
| Accept the Terms of Service | It's a legal agreement (see [Open Questions](#open-questions)) |
| Type in their card | Only Stripe should see card details |
| Confirm they're authorized to ask for payment terms | It's a statement about their organization the agent can't make for them |
| Wait for a terms decision | Staff review every application |

### User Stories

**A developer deploying their first app.** Priya asks Claude Code to
deploy her side project to Datum. She has never used Datum. The agent
installs `datumctl`, signs her in, asks what to call her organization,
sets it up and gives her a card link. She adds her card, and two minutes
later her app is live on a Datum URL. She never opens the portal.

**Adding a card from a phone.** Sam runs an agent on a build server with
no browser. The agent posts the card link to him in chat. He opens it on
his phone, adds the company card, and the agent on the server carries on
with the deploy.

**A company that pays by invoice.** Alex's company doesn't put vendors
on cards. Alex asks the agent to set up Datum for the team. The agent
sets up the organization and fills in the payment terms application with
Alex: legal name, website, accounts payable email, estimated spend. It
asks whether Alex is authorized to apply for the company, and Alex says
yes. The agent submits it and says the review usually takes a few working
days, and that the organization can't run anything until it's approved.
When Alex comes back after approval, the agent sees the organization is
ready and picks up where it stopped.

**Finishing a setup someone else started.** Jordan started setting up an
organization in the portal and stopped at the billing step. Later Jordan
asks an agent to deploy something there. The agent sees the organization
still needs a payment method and offers a card link, instead of failing
on its first command.

**A link that expired.** Taylor got a card link on Friday and didn't open
it. On Monday the agent sees the link has expired and gets a new one.

**A second organization for a new team.** Morgan already has an
organization and wants a separate one for a new team, billed separately.
The agent sets it up the same way, and Morgan adds the team's card with
the link.

### What It Looks Like

An illustrative session. The commands are the agent's; the conversation
is what the person sees.

```text
You:    Deploy this app to Datum Cloud.

Agent:  You don't have a Datum organization yet. What should I call it,
        and what's the billing contact and address?

You:    Acme Labs, me, 1 Main St, Austin TX 78701.

Agent:  $ datumctl billing setup --name "Acme Labs" --contact-file contact.json
        Created organization Acme Labs and its billing account.

        To pay by card, open this link and add your card. It's a Stripe
        page and works on your phone too. It expires in 24 hours.
        https://checkout.stripe.com/c/pay/cs_live_…

        $ datumctl billing payment-methods add --wait
        Waiting for your card…
        Visa ending 4242 added. Acme Labs is ready.

        $ datumctl create project …
```

### Notes and Constraints

- **Payment terms take days.** An organization waiting for a terms
  decision can't create projects, from the portal or the terminal. The
  agent says so plainly rather than retrying.
- **New users are checked for fraud first.** A brand-new user may have
  to wait for that check before they can create an organization, as in
  the portal.
- **Card links are bearer links.** Anyone with the link can add a card
  to that account until it expires. It can't charge anything or show
  any account details.
- **Same rules as the portal.** Organizations created this way go
  through the same fraud checks, limits and staff review.

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| An agent claims the person is authorized to apply for terms when they never said so | The Datum agent skill only submits after asking the person directly. The application records the signed-in user as the applicant, and staff review every one. |
| Phishing with fake "add your card" links | Card links are always on `checkout.stripe.com` and expire in 24 hours. Our docs and the agent say so. |
| Agents creating organizations in bulk | Same fraud and abuse checks as portal signups. Activity logs record which client created each organization. |
| The agent's flow and the portal's drift apart | Both read the same readiness signal. Logic the portal does in the browser today moves to the platform, so every client gets it. |

## Design Overview

Kept light on purpose. Technical design lives in the billing repo.

- **Billing API.** A payment method can ask for a hosted setup page, and
  carries the page's link and expiry in its status.
- **stripe-provider.** For a hosted payment method it creates a Stripe
  Checkout session in setup mode. Stripe's existing card-accepted events
  finish the job, as they do for portal cards.
- **Billing plugin for datumctl.** New commands: `setup`, `setup status`,
  `payment-methods add` and `payment-terms apply / status / withdraw`.
  Each is safe to re-run and has JSON output for agents.
- **datumctl.** Signing in without an organization carries on instead of
  opening the portal, and plugins can run before an organization exists.
- **Platform, not portal.** Making the accounts payable email the invoice
  email on a terms application moves from the portal to billing.
- **Cloud portal.** A simple "Card added, go back to your terminal" page
  for Stripe to send people to.
- **Datum agent skill.** An `onboard-org` skill for Claude Code that walks
  the flow, including the questions only the person can answer.

## Measuring Success

- Share of new organizations set up from `datumctl`.
- Time from sign-in to first project, for agent and portal signups.
- How many card links are opened, and how many end with an accepted card.
- Agent sessions that stop at "go to the portal" (should drop to zero
  apart from Terms of Service, if that has to stay in a browser).

## Rollout

1. **Card links.** Billing API and stripe-provider, with the "Card added"
   page. Useful on its own: the portal could offer "Send me a link" to
   someone who wants to add a card from their phone.
2. **Terminal setup.** datumctl sign-in change and the billing plugin
   commands, on staging first.
3. **Agent skill.** The `onboard-org` skill, tried end to end on staging
   with new test users, then released with the plugin.

## Open Questions

1. **Terms of Service.** Can the person accept our terms in the terminal,
   with the agent showing them the link and asking, or must they accept
   in a browser? Needs product and legal.
2. **Fraud check wait.** What should the agent tell a brand-new user
   whose fraud check is still running, and how long should it wait?
3. **Where "create organization" lives.** In the billing plugin, since
   setting up an organization and its billing go together, or in
   `datumctl` itself for other plugins to use?
4. **Invitations.** Should the agent check for pending invitations first
   and suggest joining an existing organization, as the portal does?

## Implementation History

- 2026-12-08: Proposed.

## Drawbacks

- The billing plugin stops being read-only, so it needs more care with
  errors and retries than a viewer does.
- A second way to onboard is a second thing to keep working. Sharing one
  readiness signal and moving portal logic to the platform keeps the gap
  small.

## Alternatives

- **Keep sending people to the portal.** Works, but it's the step where
  agents and people both get stuck.
- **A portal page that reuses today's card form.** Less backend work, but
  the person has to sign in to the portal again, and it doesn't work
  from an agent on a machine with no browser.
- **Stripe's agent payments (shared payment tokens, Link's agent wallet).**
  No browser at all, but built for one-off purchases. They can't be saved
  for monthly invoices, and the API is in preview. A good fit for prepaid
  credits later.
