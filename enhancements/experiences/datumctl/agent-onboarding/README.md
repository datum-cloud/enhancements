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
  - [Accepting Our Terms](#accepting-our-terms)
  - [The Account Check](#the-account-check)
  - [Joining Instead of Creating](#joining-instead-of-creating)
  - [Who Creates the Billing Account](#who-creates-the-billing-account)
  - [Billing Addresses](#billing-addresses)
  - [User Stories](#user-stories)
  - [What It Looks Like](#what-it-looks-like)
  - [Notes and Constraints](#notes-and-constraints)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Overview](#design-overview)
- [Measuring Success](#measuring-success)
- [Rollout](#rollout)
- [Decisions](#decisions)
- [Open Questions](#open-questions)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)

## Summary

A new customer can only set up a Datum Cloud organization in the cloud
portal. Someone who starts with an agent, such as Claude Code with
`datumctl`, gets as far as signing in and is then sent to a browser to
finish: agree to our terms, name the organization, fill in billing
details and add a card or apply for payment terms.

This enhancement lets the agent do that setup itself, with `datumctl`.
The agent offers any organization the person can already join, creates
a new one if they want it, and then does one of two things:

- **Card.** It gives the person a secure link to a Stripe-hosted page.
  The person adds their card there, on any device, and the agent carries
  on as soon as the card is accepted.
- **Payment terms.** It fills in the application with the person, checks
  that they're authorized to apply, and submits it for staff review.

The person only does what only they should do: sign in, agree to our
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
- `datumctl` can create organizations itself, for agents and for anyone
  scripting Datum.
- The agent can tell at any point what's left to set up, and what to ask
  the person for.
- Card details are only ever typed into a page Stripe hosts. Neither the
  agent nor Datum sees them.
- Payment terms can be applied for from the terminal, with the same
  review as the portal.
- An organization set up by an agent is identical to one set up in the
  portal: same terms, same account check, same billing, and it can be
  managed from either.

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
2. **Agree to our terms.** datumctl shows the same agreement the portal
   shows, with links, and asks for the person's country. Carrying on
   counts as agreeing, as pressing "Agree and continue" does in the
   portal. See [Accepting Our Terms](#accepting-our-terms).
3. **Wait for the account check.** New accounts get a quick security
   check, as in the portal. datumctl says what's happening and waits. See
   [The Account Check](#the-account-check).
4. **Join or create.** If the person has an invitation, or their email
   address lets them join an organization, datumctl lists those first and
   the agent asks whether to join one. Otherwise, or if they'd rather
   have their own, the agent asks for the organization's name and contact
   details and creates it with `datumctl`.
5. **Pay.** Billing creates the organization's billing account from
   those contact details by itself (see
   [Who Creates the Billing Account](#who-creates-the-billing-account)).
   The agent then uses the billing plugin for one of:
   - **Card:** the agent asks for a card link and gives it to the person.
     The link opens a Stripe page that adds a card to their new account.
     It works on any device and expires after a day. The agent waits, and
     carries on once Stripe accepts the card.
   - **Payment terms:** the agent gathers the application details (legal
     name, website, how they pay suppliers, and for invoicing an
     accounts payable email and spend estimate). It asks the person
     directly whether they're authorized to apply, and submits only if
     they say yes. Staff review it as they do portal applications.
6. **Check what's left.** `datumctl` says whether the organization is
   ready, and if not, what's missing and the command that fixes it. The
   agent checks it instead of guessing.
7. **Get to work.** Once the organization is ready, the agent creates a
   project and carries on with what the person asked for.

### What the Person Always Does

| Step | Why it stays with the person |
| --- | --- |
| Sign in | It's their identity |
| Agree to the Terms of Service and Privacy Policy | It's their agreement with us. The agent shows the text and asks; it never agrees silently |
| Choose to join an organization or create one | It decides who they work with and who pays |
| Type in their card | Only Stripe should see card details |
| Confirm they're authorized to ask for payment terms | It's a statement about their organization the agent can't make for them |
| Wait for a terms decision | Staff review every application |

### Accepting Our Terms

The portal asks for the person's country on its first onboarding page,
above this line:

> By continuing, you agree to Datum's Terms of Service and Privacy
> Policy, and to receive periodic emails with updates.

Pressing "Agree and continue" is the agreement. `datumctl` does the
same: it prints the same sentence with links to both documents, asks for
the country, and carrying on is the agreement.

- **Interactive:** datumctl shows the text and asks "Agree and
  continue? [y/N]".
- **Agents:** the agent shows the person the same text and links, asks,
  and passes `--accept-terms` only when the person says yes. The Datum
  agent skill does this; the flag's help says so.

Both save the person's country the way the portal does, so someone who
agreed in the terminal isn't asked again in the portal, and the other
way round.

### The Account Check

New accounts get the same security check as in the portal. `datumctl`
reads the same status the portal does and uses the portal's words:

| Status | What datumctl says | What happens next |
| --- | --- | --- |
| Checking | "Verifying your account. We're running a quick security check. This usually takes less than 30 seconds." | datumctl waits and carries on by itself |
| Email not verified | "Check your email. We sent a verification link to your email address. Open it to continue." | datumctl waits until the link is opened |
| Under review | "Your account is under review. Our team is reviewing your account. You'll receive an email when the review is complete." | datumctl stops. The agent tells the person and doesn't retry |
| Suspended | "Your account has been suspended. If you believe this is an error, please contact support@datum.net." | datumctl stops |

### Joining Instead of Creating

Before creating anything, `datumctl` lists what the person can already
join, as the portal's "Join your team on Datum" page does:

- invitations sent to their email address;
- organizations their email domain lets them join.

The agent tells the person and asks. Joining finishes setup straight
away, because the organization already has billing. Declining an
invitation, or choosing to create their own, carries on to creating an
organization.

### User Stories

**A developer deploying their first app.** Priya asks Claude Code to
deploy her side project to Datum. She has never used Datum. The agent
installs `datumctl` and signs her in. It shows her our terms and asks
for her country, and she agrees. It asks what to call her organization,
sets it up and gives her a card link. She adds her card, and two minutes
later her app is live on a Datum URL. She never opens the portal.

**Joining the team instead.** Chris signs up with his work email and
asks an agent to deploy to Datum. datumctl finds that his company
already has an organization he can join by email domain. The agent asks
whether he wants to join it, he says yes, and he's deploying into the
team's project without setting up billing.

**Adding a card from a phone.** Sam runs an agent on a build server with
no browser. The agent posts the card link to him in chat. He opens it on
his phone, adds the company card, and the agent on the server carries on
with the deploy.

**A company that pays by invoice.** Alex's company doesn't put vendors
on cards. Alex asks the agent to set up Datum for the team. The agent
creates the organization and fills in the payment terms application with
Alex: legal name, website, accounts payable email, estimated spend. It
asks whether Alex is authorized to apply for the company, and Alex says
yes. The agent submits it and says the review usually takes a few working
days, and that the organization can't run anything until it's approved.
When Alex comes back after approval, the agent sees the organization is
ready and picks up where it stopped.

**An account held for review.** Riley signs up and the account check
puts the account under review. The agent tells Riley that our team is
reviewing the account and will send an email when it's done, and stops
there instead of retrying.

**Finishing a setup someone else started.** Jordan started setting up an
organization in the portal and stopped at the billing step. Later Jordan
asks an agent to deploy something there. The agent sees the organization
still needs a payment method and offers a card link, instead of failing
on its first command.

**A link that expired.** Taylor got a card link on Friday and didn't open
it. On Monday the agent sees the link has expired and gets a new one.

**A second organization for a new team.** Morgan already has an
organization and wants a separate one for a new team, billed separately.
The agent creates it with `datumctl`, and Morgan adds the team's card
with the link.

### What It Looks Like

An illustrative session. The commands are the agent's; the conversation
is what the person sees. Command names are placeholders.

```text
You:    Deploy this app to Datum Cloud.

Agent:  You're signed in, but you don't have a Datum organization yet.
        By continuing, you agree to Datum's Terms of Service
        (https://datum.net/terms-of-service) and Privacy Policy
        (https://datum.net/privacy-policy), and to receive periodic
        emails with updates. Which country are you in, and shall I
        carry on?

You:    United States, yes.

Agent:  What should I call the organization, and what's the billing
        contact and address?

You:    Acme Labs, me, 1 Main St, Austin TX 78701.

Agent:  $ datumctl create organization "Acme Labs" --contact-file contact.json \
            --country US --accept-terms
        Created organization Acme Labs. Its billing account is ready.

        To pay by card, open this link and add your card. It's a Stripe
        page and works on your phone too. It expires in 24 hours.
        https://checkout.stripe.com/c/pay/cs_live_…

        $ datumctl billing payment-methods add --wait
        Waiting for your card…
        Visa ending 4242 added. Acme Labs is ready.

        $ datumctl create project …
```

### Who Creates the Billing Account

**Billing does, for every organization, whichever client created it.**
Neither the portal nor `datumctl` creates billing accounts or cleans up
after one fails.

- **When.** As soon as an organization has its contact details, billing
  creates its billing account from them: contact name and email,
  business name and address. Billing already works this way for new
  projects, which it binds to the account without any client asking.
- **If it fails.** Billing keeps retrying. The organization stays "not
  ready" with the reason "billing account missing" until it succeeds,
  and nobody deletes the organization. There's nothing for a client to
  recover: a person or agent who comes back later finds the account
  there, or sees why it isn't yet.
- **One readiness signal.** The portal and `datumctl` both wait on the
  same organization status Milo already publishes: contact details
  missing, billing account missing, payment method not ready, or ready.
  Neither has its own idea of "set up".
- **The portal follows.** The portal stops creating billing accounts and
  drops its own rollback. Until it does, billing creates the account
  under the same name the portal would, so whichever gets there first
  wins and there's never a second account.
- **Opting out.** As with project binding, an organization nobody should
  be billed for (an internal one, say) can be marked so billing leaves
  it alone.
- **Later changes.** Contact details are copied once, when the account
  is created. After that the billing contact is edited on the billing
  account, as today.

### Billing Addresses

Every billing account set up from the terminal has a full postal
address, and every card has its cardholder address, as in the portal.

- **The billing account.** `datumctl create organization` asks for a
  full address: street, city, postal code and country, plus state or
  region where the country uses one. Billing copies it onto the billing
  account. That's stricter than the portal, where everything but the
  country is optional, so terminal-created accounts never reach
  invoicing with only a country.
- **The card.** The Stripe page asks for the cardholder's billing
  address, as the portal's card form does. Stripe saves it on the card,
  and Datum shows it with the card's other details.
- **Stripe's copy.** Today, when an account's own address is missing or
  only a country, Datum gives Stripe the default card's address for tax
  and invoices. That carries on unchanged.

### Notes and Constraints

- **Payment terms take days.** An organization waiting for a terms
  decision can't create projects, from the portal or the terminal. The
  agent says so plainly rather than retrying.
- **Card links are bearer links.** Anyone with the link can add a card
  to that account until it expires. It can't charge anything or show
  any account details.
- **Same rules as the portal.** Organizations created this way go
  through the same terms, account check, limits and staff review.

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| An agent agrees to our terms without showing the person | `--accept-terms` is documented as "only after showing the person the terms". The Datum agent skill always shows the text and asks. This is the same "continuing means agreeing" the portal uses. |
| An agent claims the person is authorized to apply for terms when they never said so | The Datum agent skill only submits after asking the person directly. The application records the signed-in user as the applicant, and staff review every one. |
| An agent creates a new organization when the person should have joined their team's | datumctl lists invitations and email-domain organizations before creating, and the skill asks the person to choose. |
| Phishing with fake "add your card" links | Card links are always on `checkout.stripe.com` and expire in 24 hours. Our docs and the agent say so. |
| Agents creating organizations in bulk | Same account check and abuse limits as portal signups. Activity logs record which client created each organization. |
| The agent's flow and the portal's drift apart | Both read the same readiness signal, and billing creates every billing account. Logic the portal does in the browser today moves to the platform, so every client gets it. |
| An organization is created but its billing account isn't | Billing retries until it exists, and the organization says why it isn't ready. No client deletes or rolls back an organization. |
| Billing and the portal both create an account during the switch-over | Billing uses the name the portal would, so the second create fails harmlessly instead of making a second account. |

## Design Overview

Kept light on purpose. Technical design lives in the billing repo.

- **datumctl (native).**
  - Signing in without an organization carries on instead of opening the
    portal.
  - Terms and country, with `--accept-terms` for agents.
  - The account check, waiting or stopping with the portal's messages.
  - Listing and accepting invitations and email-domain organizations.
  - `datumctl create organization`, on the person's own control plane.
  - What's left to set up on each organization, with the command that
    fixes it, building on the setup status `datumctl get organizations`
    already shows.
- **Billing controller.** Creates each organization's billing account
  from its contact details, retries until it exists, and skips
  organizations marked as not billed.
- **Billing plugin for datumctl.** New commands: `payment-methods add`
  and `payment-terms apply / status / withdraw`. Each is safe to re-run
  and has JSON output for agents.
- **Billing API.** A payment method can ask for a hosted setup page, and
  carries the page's link and expiry in its status.
- **stripe-provider.** For a hosted payment method it creates a Stripe
  Checkout session in setup mode, with the billing address required.
  Stripe's existing card-accepted events finish the job, as they do for
  portal cards, and already copy the card's address onto Datum's card
  record.
- **Platform, not portal.** Making the accounts payable email the invoice
  email on a terms application moves from the portal to billing.
- **Cloud portal.** A simple "Card added, go back to your terminal" page
  for Stripe to send people to. Onboarding stops creating billing
  accounts and rolling back organizations.
- **Datum agent skill.** An `onboard-org` skill for Claude Code that walks
  the flow, including every question only the person can answer.

## Measuring Success

- Share of new organizations set up from `datumctl`.
- Time from sign-in to first project, for agent and portal signups.
- How many card links are opened, and how many end with an accepted card.
- Agent sessions that stop at "go to the portal" (should drop to zero).

## Rollout

1. **Card links.** Billing API and stripe-provider, with the "Card added"
   page. Useful on its own: the portal could offer "Send me a link" to
   someone who wants to add a card from their phone.
2. **Billing creates billing accounts.** Before release, a dry run lists
   the existing organizations that would get an account. Then the portal
   stops creating them.
3. **datumctl onboarding.** Sign-in without an organization, terms, the
   account check, invitations and `datumctl create organization`.
4. **Billing from the terminal.** The billing plugin commands, on
   staging first.
5. **Agent skill.** The `onboard-org` skill, tried end to end on staging
   with new test users, then released with the plugin.

## Decisions

- **Terms:** accepted the way the portal accepts them. datumctl shows the
  same text and links, and carrying on is the agreement. Agents pass
  `--accept-terms` only after showing the person and asking.
- **Account check:** datumctl uses the portal's statuses and messages,
  waits while the check runs or an email is unverified, and stops for a
  review or a suspension.
- **Creating organizations:** native `datumctl` functionality, not part
  of the billing plugin.
- **Invitations:** datumctl lists invitations and email-domain
  organizations before creating one, and the agent asks the person.
- **Billing accounts:** billing creates one for every organization from
  its contact details and owns retrying when that fails. Clients never
  create billing accounts or roll back organizations, and all of them
  wait on Milo's organization status.

## Open Questions

None at the moment.

## Implementation History

- 2026-12-08: Proposed.
- 2026-12-08: Settled terms, the account check, where organization
  creation lives and invitations.
- 2026-12-08: Billing creates billing accounts and owns recovery, after
  review.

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
- **Clients create billing accounts.** Either `datumctl billing setup`
  creates the account and is re-run after a failure, or
  `datumctl create organization` creates both and rolls back like the
  portal. Each client then needs its own recovery, and the portal and
  CLI drift apart.
- **Creating organizations in the billing plugin.** Keeps the first
  version in one repo, but other plugins and scripts need organizations
  too, and creating one isn't a billing task.
