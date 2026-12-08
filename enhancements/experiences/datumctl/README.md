# datumctl

**The official command-line tool for Datum Cloud.**

`datumctl` is how people work with Datum Cloud from the terminal — managing
organizations, projects, DNS, networking, and more, without needing to know
Kubernetes. It's a first-class experience, and this section collects the
enhancements that shape it: how it's structured, how it's extended, and how it
grows alongside the platform.

## Enhancements

- [`api-proxy/`](./api-proxy) — a local front door to the Datum Cloud API: one
  command gives every tool on your machine authenticated access, with
  credentials attached automatically and kept fresh in the background.
- [`plugin-marketplace/`](./plugin-marketplace) — open the plugin ecosystem so
  community authors and enterprise platform teams can publish their own catalogs
  of `datumctl` plugins, and users can register, search, browse, and install
  across them — with the curated Datum catalog staying the trusted default and
  clear trust signals throughout.
- [`agent-onboarding/`](./agent-onboarding) — let an agent set up a new
  organization from the terminal: agree to our terms, join or create an
  organization, add a card through a Stripe-hosted link or apply for payment
  terms, and get to a first deploy without opening the portal.

_New datumctl enhancements are added here as they're proposed._
