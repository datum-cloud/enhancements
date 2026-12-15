---
status: provisional
stage: alpha
latest-milestone: "v0.x"
---

<!-- omit from toc -->
# Pricing by Location

- [Summary](#summary)
- [Motivation](#motivation)
  - [What the Catalog Needs](#what-the-catalog-needs)
  - [What We Have Today](#what-we-have-today)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories](#user-stories)
  - [Locations and Facilities](#locations-and-facilities)
    - [Which Locations Billing Accepts](#which-locations-billing-accepts)
    - [A Place We Only Sell From](#a-place-we-only-sell-from)
  - [Catalog Prices by Location](#catalog-prices-by-location)
  - [Offer Lines](#offer-lines)
  - [Invoices](#invoices)
  - [Tax at the Location](#tax-at-the-location)
  - [Usage at a Location](#usage-at-a-location)
  - [What Customers See](#what-customers-see)
  - [Existing Prices and Offers](#existing-prices-and-offers)
  - [Notes and Constraints](#notes-and-constraints)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Overview](#design-overview)
- [Rollout](#rollout)
- [Open Questions](#open-questions)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)
- [References](#references)

## Summary

Colocation, power, cross connects and bare metal are sold at a location. A
customer can have racks in two data centers, each with its own power and
cross connects, and the Q4 2026 service catalog taxes most of these products
where the data center is, not where the customer is.

Our catalog has no idea of location. A fixed fee has one amount, an Offer
can include each price once, and every line is taxed at the customer's
address. So today, staff would have to make a catalog price for every product
in every location, or fall back to one-off fees. Both work against the goal
that every price we charge lives in the catalog.

This enhancement adds **locations** to billing, using Milo's Locations API:

- A catalog price can be offered at one or more locations, with its own
  amount at each where prices differ.
- An Offer line names the location it's for, so the same catalog price can
  appear once per location, each with its own quantity and amount.
- Invoice lines say which location they're for, and products the catalog
  taxes where they're delivered are taxed at the address of the location's
  facility.
- Customers see their Offer and invoices by location.

The facility behind a location, with its street address, stays internal.
One-off fees stay for what the catalog really doesn't cover.

## Motivation

### What the Catalog Needs

The Q4 2026 service catalog lists 27 SKUs. Its "Tax Sourcing" column puts
10 of them at the **facility**, as a Stripe performance location:

| Category | SKUs | How they're billed |
|---|---|---|
| Colocation | COLO-RACK, COLO-CAGE-BUILD, COLO-STRUCTURED-CABLING, COLO-RACK-SETUP | Rack space monthly; build-out, cabling and rack setup once per project |
| Power | PWR-PORT, PWR-COMMIT, PWR-OVERAGE, PWR-SETUP | Ports and committed kW monthly; overage metered; setup once, passed through at cost |
| Interconnect | XCONN, XCONN-INSTALL | Cross connects monthly; install once |

The five bare metal SKUs (usage and committed for each server type, and
BM-SETUP) are taxed at the customer's location, but the catalog says "Order
specifies server type and location".

The rest are taxed at the customer's location and aren't tied to a place we
sell from: cloud usage (data transfer, DNS, load balancers, tunnels, compute,
storage), IPv4 space, and the platform tools, which are included. They need
nothing from this enhancement.

The catalog also says:

- **Some prices are set per project.** Cage build, structured cabling, rack
  setup and power setup are "usually quoted per project; price on order
  form". They're still catalog products: a $0 list price that staff must
  price on the Offer, which billing already supports.
- **Lines need a little detail.** For COLO-RACK-SETUP, "Rack type (GPU, CPU,
  Network) goes in the invoice line description". Bare metal orders name a
  server type.
- **Rack space, cross connects and committed bare metal bill monthly in
  advance**, and prorate only for a month-end start or an agreed alignment.
  When each service bills is outside this proposal.

### What We Have Today

| | Today |
|---|---|
| Usage prices | A rate can match one value of one of the meter's dimensions, such as `region`. Usage could be priced per location if its meter carried one. |
| Fixed fees (one-time and recurring) | One amount, with no location. |
| Offers | An Offer includes each price once, keyed by its name, with a quantity, discount, timing and number of periods. A customer price based on a list price can carry its own display name. |
| Staff portal | The price list has one row per list price. A fee outside the catalog can be added any number of times. |
| Tax | A price carries a Stripe tax code. Stripe Tax taxes every line at the customer's address. |
| Locations | Milo has a `Location` resource (a location class, topology and coordinates), used by compute and the edge. It has no street address. Datum's own Locations are declared on the platform control plane, service catalog copies the ones a project can use into that project, and a customer can declare Locations of their own. |
| Facilities | fleet keeps internal `Facility` records, each pointing at a Location. They have no street address either. |

So a customer with racks in Dallas and Chicago can't be put on one catalog
price for each. Staff could add "Colocation Rack" once from the price list,
then add Chicago as a one-off fee, losing the catalog's SKU, tax code and
reporting. Or someone could add a catalog price per product per location,
which multiplies the catalog by the number of locations and still taxes
everything at the customer's address.

### Goals

- Every product in the Q4 catalog can be sold from the catalog at any
  location, with no one-off fees.
- One catalog price per SKU, whatever the number of locations. Adding a
  location doesn't add catalog prices.
- A price can differ by location where it needs to, and stay the same where
  it doesn't.
- An Offer can include the same product at several locations, each with
  its own quantity, amount and note.
- Invoice lines say which location they're for.
- Products the catalog taxes where they're delivered are taxed at the
  address of the location's facility.
- Customers can see their Offer and invoices by location.
- Billing uses Milo's Locations and keeps no list of places of its own.

### Non-Goals

- **Where resources run.** This is about billing. Placing workloads, servers
  or racks at a location stays with the services that do it.
- **Metering by location.** Usage priced per location needs its meter to
  carry the location. Adding that to a meter belongs to the service that
  emits it (power metering, for PWR-OVERAGE).
- **Showing facilities to customers.** Customers see locations. Buildings and
  their street addresses stay internal.
- **Currencies per location.** Everything stays in the account's currency.
- **Inventory and capacity.** Whether a location has a free rack isn't
  billing's concern.
- **Moving a customer between locations mid-term.** It's a change to the
  Offer like any other: end one line and start another.

## Proposal

### User Stories

- **Staff selling colocation.** A customer takes two racks in Dallas and one
  in Chicago, with power and cross connects at both. Staff add Colocation
  Rack from the price list twice, pick Dallas and Chicago, and set the
  quantity and the price from the order form for each. Every line keeps the
  catalog's SKU and tax code.
- **Staff quoting a project.** A cage build in Dallas is priced on the order
  form. Staff add Colocation Cage Build at Dallas, enter the quoted amount and
  a note for the invoice line ("Cage C-12 build-out").
- **Finance.** Finance sees revenue per product and per location, and every
  product delivered at a location taxed in that location's jurisdiction.
- **Product.** A new location opens. Once it's a Milo Location with a
  facility address, the catalog products sold there get a price for it, or
  use their default price.
- **Customer.** The billing page lists "Colocation Rack · Dallas · 2 racks"
  and "Colocation Rack · Chicago · 1 rack", and invoices show the same.

### Locations and Facilities

Billing is based on Milo's Locations API. A **location** is a Milo
`Location`: a place we run or sell from, which compute and the edge already
use. Catalog prices, Offer lines, invoices and customer views all name a
Location. Billing keeps no list of its own.

A **facility** is the building behind a location: the data center, with its
street address. Facilities are internal. Staff can see them and customers
never do, and no catalog price, Offer or invoice names one. Tax is the only
part of billing that needs a facility, for its address.

- **Every place we sell from is a Location**, including one where no
  workloads run. See [A Place We Only Sell From](#a-place-we-only-sell-from).
- **Each Location we tax at has a facility address.** fleet's internal
  `Facility` records already point at a Location, so the address can live
  there. See [Open Questions](#open-questions).
- **Staff choose from the Locations billing accepts**, not from every
  Location.

#### Which Locations Billing Accepts

Not every Location is a place we sell from. A customer can declare Locations
of their own, on capacity they bring. A Location can be dedicated to one
customer. And service catalog copies the Locations a project can use into
that project's control plane. A customer's own Location has no facility of
ours behind it, so nothing can be taxed there.

A catalog price or an Offer line can name a Location only when all of these
hold:

1. **It's declared on the platform control plane.** That's where Datum's own
   Locations are declared, and where the catalog and Offers live. A
   customer's own Location is declared in that customer's project control
   plane, and the copies service catalog makes are there too. Billing never
   reads a project's Locations, so a price or an Offer line can't name one.
2. **Its class is one billing sells from.** Billing's configuration lists
   the `LocationClass` names it accepts, as a service's configuration lists
   the classes it supports. To start, that's `datum-managed` and the class
   for a place we only sell from. A class added later for capacity dedicated
   to one customer stays off the list.
3. **The price is sold there**, when the price lists its Locations.
4. **It has a facility address**, when the price is taxed at the location.

Billing checks these when a price or an Offer is saved. It needs the
Location to exist, not to be `Ready`: `Ready` says the controller behind the
Location's class has it serving, which says nothing about whether we sell
there.

Rack space a customer buys from us is sold at our Location. If that rack
later becomes a Location the customer runs workloads on, that one is the
customer's, and the Offer line still names ours.

#### A Place We Only Sell From

Service catalog offers a Location to a project when the Location's class is
one that a service the project uses supports, and that service says it's
available there. Compute and bare metal support `datum-managed`, the class
all of Datum's Locations have today. So a colocation site where no workloads
run can't be a `datum-managed` Location: one availability record would make
compute offer it as a place to run a workload.

A place we only sell from gets a class of its own, called `datum-colocation`
here. No service lists it in the classes it supports, so service catalog
never copies those Locations into a project and compute never offers them.
Billing lists it in the classes it sells from.

Customers still see the location on their Offer and invoices. Those come
from billing, not from the Locations in their project.

### Catalog Prices by Location

A fixed-fee catalog price (one-time or recurring) can say which locations
it's sold at, and its amount at each:

- **One amount everywhere.** The price has an amount and lists the
  locations it's sold at, or none for every Location [billing
  accepts](#which-locations-billing-accepts).
- **Amounts by location.** The price has a default amount and an amount for
  each location that differs.
- **Priced on the order form.** A $0 amount, as today, means staff must enter
  the customer's amount on the Offer, at whatever location.

A price keeps one SKU and one tax code, whatever the number of locations.
Prices can't change once published, so a new location amount means a new
version of the price, as any price change does today. The new version keeps
its SKU.

In Stripe, a price taxed at the customer's address keeps one Product. A price
taxed at the location gets a Product for each location it's sold at, which
stripe-provider makes. [Tax at the Location](#tax-at-the-location) says why.

Usage prices already have rates by dimension; [Usage at a
Location](#usage-at-a-location) covers them.

### Offer Lines

Each fee on an Offer can name a location. An Offer can then include the
same catalog price more than once, at different locations, each with its
own:

- location;
- quantity, discount, billing timing and number of periods, as today;
- amount, when the customer's price differs from the list price, as today;
- **note** for the invoice line, such as the rack type or server type. It's
  free text, written by staff, and is not a fixed list per product.

A price sold only at certain locations can only be added at those. A price
that's priced on the order form needs an amount at each location it's added
at.

In the staff portal, each price list row gets an "Add another location"
action. Each row shows its location, and a row can't be saved without one
when its price is sold by location.

A fee without a location stays valid, so existing Offers and prices don't
change.

### Invoices

Every invoice line for a fee at a location says where it is: "Colocation Rack
· Dallas". The note, when there is one, goes in the line's description. SKUs
stay internal: they're in the line's metadata, never in its name or
description. So does the facility: a line never shows a building or its
address.

The location is also in the line's metadata, so finance can report revenue by
product and location.

### Tax at the Location

A catalog price says whether it's taxed at the customer's address, as today,
or where it's delivered. The catalog's "Tax Sourcing" column says which, for
each SKU.

Stripe Tax can tax a single invoice line at a given address: a **performance
location**, a saved address that makes Stripe tax a line there instead of at
the customer's address. It's meant for goods and services delivered at a
physical place. One invoice can carry lines taxed in several jurisdictions,
so we don't need an invoice per location.

On an invoice, the performance location comes from the Stripe Product behind
the line. An invoice line has none of its own. So each Location we sell from
gets a performance location in Stripe, made from its facility's address, and
each price taxed at the location gets a Stripe Product per Location that
points to it. stripe-provider makes both, as it makes Stripe Products from
catalog prices today, and writes each line against the Product for its
Location ([Writing Our Own Stripe Invoices][stripe-invoicing]). Previews do
the same, so staff see each line's tax at its location before an Offer is
saved.

Three things follow:

- **The tax code must allow a performance location.** Stripe rejects one on
  a code that doesn't take it, such as the IaaS code the catalog gives cloud
  and bare metal. Those lines follow the customer, as the catalog says they
  should.
- **We must be registered where the facility is.** Stripe collects tax only
  in states where we have a registration, so each facility's state needs one
  before its lines are taxed.
- **A line with its own tax code has no Product.** stripe-provider writes a
  line whose tax code staff changed without a Product, so it can't carry a
  performance location and is taxed at the customer's address. See [Open
  Questions](#open-questions).

#### What We Tested

On 2026-12-11 we tested the catalog's tax codes in a Stripe sandbox, with a
customer in New York, facility addresses in Oak Brook, Illinois and Dallas,
Texas (placeholders), and registrations in both states.

| Tax code | Catalog products | At the Illinois address | At the Texas address |
|---|---|---|---|
| General - Services (`txcd_20030000`) | COLO-RACK, PWR-PORT, PWR-COMMIT, PWR-OVERAGE | Exempt | Exempt |
| Installation of Hardware - Permanent (`txcd_20020010`) | COLO-CAGE-BUILD, COLO-STRUCTURED-CABLING, PWR-SETUP | Exempt | Exempt |
| Installation of Hardware - Nonpermanent (`txcd_20020009`) | COLO-RACK-SETUP, XCONN-INSTALL | Exempt | Taxed at 8.25% |
| Nontaxable (`txcd_00000000`) | XCONN | Never taxed | Never taxed |
| General - Tangible Goods (`txcd_99999999`), as a control | None | Taxed at 7.75% | Taxed at 8.25% |

- The control line shows the facility's address overrides the customer's:
  a New York customer was charged Illinois or Texas tax on it.
- The same result came back from the Tax API, an invoice preview and a
  finalized invoice. One invoice held lines at both addresses and cloud
  lines that followed the customer.
- Every tax code the catalog taxes at the facility accepts a performance
  location. Nontaxable is never taxed, so one does nothing for cross
  connects.
- An invoice shows a tax rate only on a line that's taxed. A line that's
  exempt where it's delivered shows nothing, so the location in the line's
  name is the only place a customer sees it.

This differs from [stripe-provider's invoicing design][stripe-provider-invoicing],
which says Stripe's performance locations can't be used for this and leans
towards an invoice per facility instead. Stripe's guide says a tax code that
allows a performance location can have one on invoices too, and lines on one
invoice can be taxed at different locations ([Stripe: Tax in-person sales at
a specific location][stripe-performance-location]). The test above confirms
it. The `tax.location` (`Customer` or `Facility`) that design plans on
`ServicePricing` is the same setting this proposal uses. Once this is
accepted, stripe-provider's design is updated to match: a performance
location per Location, a Product per price and Location, and no invoice per
facility.

### Usage at a Location

PWR-OVERAGE is metered and taxed where it's delivered. A usage price can
already set a rate per value of one of its meter's dimensions, so once the
power meter carries the location, the price can have a rate per location. The
invoice then needs one usage line per location, each on the Stripe Product
for its Location, so each can be taxed where it is.

Bare metal is taxed at the customer's address, and its tax code can't take a
performance location. Showing its location on the line would still match the
order form.

### What Customers See

- **Billing page.** The Pricing list groups fees by location, with quantity
  and amount.
- **Invoices.** The hosted Stripe invoice shows each line's location and
  note, and its tax there.
- **Usage.** Usage by location follows once a meter carries it.

Customers never see a facility or its address.

### Existing Prices and Offers

Nothing existing changes on its own. A price without locations is sold
everywhere at its one amount, and a fee without a location is billed as
today, taxed at the customer's address.

**Prices.** Prices can't change once published, so giving a price location
amounts, limiting it to some locations or taxing it at the location means
publishing a new version with the same SKU, as any price change does today.
The old version stays for the Offers that use it. The Q4 products sold at a
location get new versions anyway when finance sets their amounts and tax
codes, so locations can go into those versions, with no extra version for
them.

**Offers.** A customer's Offer moves to lines by location through a change
to it, like any other. Staff end the fee without a location and add the same
product at its location, or at each location, from the same date. Picking
the next billing date keeps the customer's invoice the same apart from the
location on each line and, for a product taxed at the location, its tax. An
Offer on an old price version keeps it until it's changed onto the new one,
as today.

Staff don't have to move an Offer. Its fees keep billing on their old price
versions, taxed at the customer's address, until it's changed.

### Notes and Constraints

- **OpenMeter.** An Offer's fees become OpenMeter rate card items. Each line
  at a location needs its own item, keyed by price and location, so OpenMeter
  rates them separately and stripe-provider can tell them apart when it
  writes the invoice.
- **Customer prices.** A customer's price based on a list price has its list
  price's locations, SKU and tax, as today.
- **Location names are permanent.** Offers and invoices refer to them, so a
  closed location is retired, not deleted.

### Risks and Mitigations

| Risk | Mitigation |
|---|---|
| A line is taxed in the wrong jurisdiction | Finance signs off each facility's address and each tax code. The preview shows tax per line, at its location, before an Offer is saved. |
| A state taxes a product differently from what finance expects | The sandbox test gives the result for each tax code in each facility's state, and is run again for each new location. Finance confirms the results before tax at the location is switched on. |
| A line is taxed at the customer's address because it has no performance location | stripe-provider refuses to write a line for a price taxed at the location without its Location's Product. |
| Staff pick the wrong location | The editor shows the location on every line, and the preview and the customer's billing page repeat it. |
| An Offer line names a customer's own Location, which has no facility address | Billing reads Locations only from the platform control plane, and only of the classes it sells from. |
| Compute offers a colocation-only site as a place to run a workload | The site's Location has a class no service supports, so service catalog never offers it to a project. |
| The catalog grows unreadable | One price per product, with location amounts inside it, instead of one price per product per location. |
| Old Offers break | A location is optional on every line, and nothing existing gets one. |

## Design Overview

The shape below is a sketch for discussion. The design lands in billing's own
docs once this is agreed.

| Area | Change |
|---|---|
| billing | `ServicePricing` fees get the Locations they're sold at, amounts by Location, and a tax location (customer or facility). An Offer's fees are keyed by price and Location, with a Location and a note per line. `status.contract` and `status.prices` show Locations. Configuration lists the Location classes billing sells from. Validation: the Location is declared on the platform control plane, its class is one billing sells from, the price is sold there, and it has a facility address when the price is taxed at the location. |
| Locations and facilities | A `LocationClass` for places we only sell from, which no service supports. A Location for each such place. A facility address for each Location we tax at, kept on an internal record and never shown to customers. |
| openmeter-provider | One rate card item per price and Location, with the Location in its metadata. |
| stripe-provider | A Stripe performance location per Location, from its facility's address, and a Stripe Product per price and Location for prices taxed at the location. Invoice lines carry the Location in their name, description and metadata, and are written against their Location's Product. Previews do the same. |
| staff-portal | Locations in the Offer editor and the price list, more than one row per price, a note per line. |
| cloud-portal | Locations on the Pricing list and the upcoming invoices. |
| datumctl billing, Patch | Usage and prices by location. |

## Rollout

Before step 1, finance settles whether prices differ by location. If they
don't, step 1 only lets a price list the locations it's sold at, and amounts
by location are left out until a price needs one.

1. **Catalog prices by location.** Make sure every place we sell from is a
   Location, on the sell-only class where no workloads run, and let fees
   name Locations and amounts. Put the Q4 products
   sold at a location on staging at the locations we sell from.
2. **Offer lines by location.** Offers, the staff portal's Offer editor and
   OpenMeter rate card items. Invoice lines show the location in their name.
3. **Customer views.** The cloud portal's Pricing list and upcoming invoices
   by location.
4. **Tax at the location.** Once each Location has a facility address that
   finance has confirmed, and a Stripe registration in its state: a
   performance location per Location and a Product per price and Location,
   used on every line stripe-provider writes for a price taxed at the
   location.
5. **Usage by location.** When the power meter carries the location,
   PWR-OVERAGE gets a rate per location.

Steps 1 to 3 change nothing in Stripe and help on their own: the catalog
stops multiplying, and Offers stop needing one-off fees for a second
location.

## Open Questions

- **Where a facility's address is kept.** Facilities are internal, and
  fleet's `Facility` records already point at a Location, but have no street
  address today. Either they gain one, or billing's configuration holds an
  address per Location.
- **A Location with more than one facility.** If two buildings at one
  Location sit in different tax jurisdictions, one address can't tax both.
  Either they're separate Locations, or the Offer line records which
  facility it's at, internally. The same question decides colocation in a
  city that already has a `datum-managed` Location: sell at that Location,
  or add a sell-only one for the colocation building.
- **The sell-only class.** Its name, and which controller it names. A
  Location is `Ready` only when the controller its class names reports on
  it. Billing doesn't need `Ready`, but anything else that lists Locations
  might.
- **A sell-only site that later runs workloads.** Offer lines and invoices
  refer to a Location by name. A Location's class reference isn't immutable
  in the API today, so the Location could move to `datum-managed` and keep
  its name. Confirm that's supported.
- **What a location is called on an invoice.** A Location has a name and a
  topology, and no display name. Invoices need "Dallas". Datum's Locations
  carry a city in their topology, which would do unless two Locations share
  a city.
- **Which locations we sell from, and their facility addresses.**
- **Do prices actually differ by location?** The catalog doesn't say. This
  is settled before [step 1](#rollout). If they never do, the catalog only
  says where a product is sold, and amounts stay on the Offer line.
- **The two install codes.** In Texas, Stripe taxes the nonpermanent install
  code (rack setup, cross connect install) and exempts the permanent one
  (cage build, structured cabling, power setup). Finance confirms the split
  is intended.
- **Cross connects.** On the Nontaxable code they're never taxed, anywhere.
  If a future location's state should decide, they need a taxable code.
- **Lines with their own tax code.** A line whose tax code staff changed is
  written without a Product, so it can't be taxed at its location. Either
  stripe-provider makes a Product for the changed code and Location, or the
  editor doesn't allow a tax code change on a line taxed at the location.
- **Power overage metering.** Peak kW or kWh (the catalog says "Confirm
  unit"), and how the meter will report its location.

## Implementation History

- 2026-11-21: Proposed, from the Q4 2026 service catalog.
- 2026-11-22: Line notes made free text. Reconciled with stripe-provider's
  invoicing design, and added how existing prices and contracts move.
- 2026-12-11: Updated for finance's tax codes and a Stripe sandbox test of
  performance locations. A price taxed at the location now needs a Stripe
  Product per Location. Based on Milo's Locations API, with facilities kept
  internal, in place of a facility list in billing. Contract wording changed
  to Offers. After review: said which Locations billing accepts, and gave a
  place we only sell from a Location class of its own.

## Drawbacks

- It's work across billing, both providers and both portals, for products
  only some customers buy.
- Tax at the location multiplies Stripe Products: one per Location for each
  price taxed there. stripe-provider makes them and staff never see them.
- Every place we sell from has to be a Milo Location, including one that
  runs no workloads, which needs a Location class no service supports.

## Alternatives

- **A catalog price per product per location.** Works today with no code. The
  catalog grows by every location, prices drift apart, and an Offer shows
  the same product as unrelated prices. Tax stays at the customer's address
  until each price's Stripe Product is given a performance location.
- **One-off fees for every location after the first.** Works today. Loses
  the SKU, tax code and reporting, and is exactly what the catalog is meant
  to replace.
- **Location only on the Offer line, never in the catalog.** Simpler, and
  enough if prices never differ by location (see [Open
  Questions](#open-questions)). It can't say where a product is sold, and the
  catalog can't hold a location's price.
- **A facility list in billing.** An earlier version of this proposal.
  Billing would keep its own places, each with an address, pointing at a
  Location when there is one. It gives the platform two lists of places, and
  puts building names in front of customers that match nothing else they
  see.
- **An invoice per facility.** Would tax each at its facility through the
  invoice's address, without performance locations. stripe-provider's
  invoicing design leans this way today. Customers would get several invoices a month, and
  OpenMeter bills one per account.

## References

- [Writing Our Own Stripe Invoices][stripe-invoicing]
- [stripe-provider: Invoicing][stripe-provider-invoicing]
- [Service Pricing, Offers, and Billing Entitlements](../pricing-and-offers/)
- [Stripe: Tax in-person sales at a specific location][stripe-performance-location]
- [Stripe: Tax location-based sales][stripe-location-sales]
- [Milo Locations][milo-locations]

[stripe-invoicing]: ../stripe-invoicing/
[stripe-performance-location]: https://docs.stripe.com/tax/optional-tax-location/integration-guide
[stripe-location-sales]: https://docs.stripe.com/tax/location-sales
[stripe-provider-invoicing]: https://github.com/milo-os/stripe-provider/blob/main/docs/architecture/invoicing.md
[milo-locations]: https://github.com/milo-os/locations
