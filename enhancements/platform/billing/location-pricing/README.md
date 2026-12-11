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
  - [Facilities](#facilities)
  - [Catalog Prices by Facility](#catalog-prices-by-facility)
  - [Contract Lines](#contract-lines)
  - [Invoices](#invoices)
  - [Tax by Facility](#tax-by-facility)
  - [Usage at a Facility](#usage-at-a-facility)
  - [What Customers See](#what-customers-see)
  - [Existing Prices and Contracts](#existing-prices-and-contracts)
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

Colocation, power, cross connects and bare metal are sold at a facility. A
customer can have racks in two data centers, each with its own power and
cross connects, and the Q4 2026 service catalog taxes most of these products
where the facility is, not where the customer is.

Our catalog has no idea of location. A fixed fee has one amount, a contract
can include each price once, and every line is taxed at the customer's
address. So today, staff would have to make a catalog price for every product
in every facility, or fall back to one-off contract fees. Both work against
the goal that every price we charge lives in the catalog.

This enhancement adds **facilities** to billing:

- A catalog price can be offered at one or more facilities, with its own
  amount at each where prices differ.
- A contract line names the facility it's for, so the same catalog price can
  appear once per facility, each with its own quantity and amount.
- Invoice lines say which facility they're for, and products the catalog
  taxes by facility are taxed at the facility's address.
- Customers see their contract and invoices by facility.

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
  price on the contract, which billing already supports.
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
| Offers and contracts | An Offer includes each price once, keyed by its name, with a quantity, discount, timing and number of periods. A customer price based on a list price can carry its own display name. |
| Staff portal contract editor | The price list has one row per list price. A contract fee outside the catalog can be added any number of times. |
| Tax | A price carries a Stripe tax code. Stripe Tax taxes every line at the customer's address. |
| Locations | Milo has a `Location` resource (a location class, topology and coordinates), used by compute and the edge. It has no street address. |

So a customer with racks in Dallas and Chicago can't be put on one catalog
price for each. Staff could add "Colocation Rack" once from the price list,
then add Chicago as a one-off fee, losing the catalog's SKU, tax code and
reporting. Or someone could add a catalog price per product per facility,
which multiplies the catalog by the number of facilities and still taxes
everything at the customer's address.

### Goals

- Every product in the Q4 catalog can be sold from the catalog at any
  facility, with no one-off fees.
- One catalog price per SKU, whatever the number of facilities. Adding a
  facility doesn't add catalog prices.
- A price can differ by facility where it needs to, and stay the same where
  it doesn't.
- A contract can include the same product at several facilities, each with
  its own quantity, amount and note.
- Invoice lines say which facility they're for.
- Products the catalog taxes by facility are taxed at the facility's
  address.
- Customers can see their contract and invoices by facility.

### Non-Goals

- **Where resources run.** This is about billing. Placing workloads, servers
  or racks at a facility stays with the services that do it.
- **Metering by facility.** Usage priced per facility needs its meter to
  carry the facility. Adding that to a meter belongs to the service that
  emits it (power metering, for PWR-OVERAGE).
- **Currencies per facility.** Everything stays in the account's currency.
- **Inventory and capacity.** Whether a facility has a free rack isn't
  billing's concern.
- **Moving a customer between facilities mid-term.** It's an amendment like
  any other: end one line and start another.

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
- **Finance.** Finance sees revenue per product and per facility, and every
  facility product taxed in the facility's jurisdiction.
- **Product.** A new facility opens. Product adds it once, and the catalog
  products sold there get a price for it, or use their default price.
- **Customer.** The billing page lists "Colocation Rack · Dallas · 2 racks"
  and "Colocation Rack · Chicago · 1 rack", and invoices show the same.

### Facilities

A **facility** is a place we sell physical products from: a data center, or a
cage within one if they're priced or taxed differently. Billing keeps a list
of them, each with:

- a name, such as `dfw-1`, and a display name, such as "Dallas";
- its street address, for tax;
- the Milo `Location` it corresponds to, when there is one.

Staff choose from this list. Facilities are platform-wide, like the catalog.

<<[UNRESOLVED where facilities live]>>
Billing could own a small `Facility` resource, or Milo's `Location` could
gain an address and billing would use Locations directly. Locations are about
where workloads run, and not every facility we sell from will be one, so the
proposal leans towards billing's own list that points at a Location when it
can.
<<[/UNRESOLVED]>>

### Catalog Prices by Facility

A fixed-fee catalog price (one-time or recurring) can say which facilities
it's sold at, and its amount at each:

- **One amount everywhere.** The price has an amount and lists the
  facilities it's sold at, or none for everywhere.
- **Amounts by facility.** The price has a default amount and an amount for
  each facility that differs.
- **Priced on the order form.** A $0 amount, as today, means staff must enter
  the customer's amount on the contract, at whatever facility.

A price keeps one SKU and one tax code, whatever the number of facilities.
Prices can't change once published, so a new facility amount means a new
version of the price, as any price change does today. The new version keeps
its SKU.

In Stripe, a price taxed at the customer's address keeps one Product. A price
taxed by facility gets a Product for each facility it's sold at, which
stripe-provider makes. [Tax by Facility](#tax-by-facility) says why.

Usage prices already have rates by dimension; [Usage at a
Facility](#usage-at-a-facility) covers them.

### Contract Lines

Each fee on a contract can name a facility. A contract can then include the
same catalog price more than once, at different facilities, each with its
own:

- facility;
- quantity, discount, billing timing and number of periods, as today;
- amount, when the customer's price differs from the list price, as today;
- **note** for the invoice line, such as the rack type or server type. It's
  free text, written by staff, and is not a fixed list per product.

A price sold only at certain facilities can only be added at those. A price
that's priced on the order form needs an amount at each facility it's added
at.

In the staff portal's contract editor, each price list row gets an "Add
another location" action. Each row shows its facility, and a row can't be
saved without one when its price is sold by facility.

A fee without a facility stays valid, so existing contracts and prices don't
change.

### Invoices

Every invoice line for a fee at a facility says where it is: "Colocation Rack
· Dallas". The note, when there is one, goes in the line's description. SKUs
stay internal: they're in the line's metadata, never in its name or
description.

The facility is also in the line's metadata, so finance can report revenue by
product and facility.

### Tax by Facility

A catalog price says whether it's taxed at the customer's address, as today,
or at the facility's. The catalog's "Tax Sourcing" column says which, for
each SKU.

Stripe Tax can tax a single invoice line at a given address: a **performance
location**, a saved address that makes Stripe tax a line there instead of at
the customer's address. It's meant for goods and services delivered at a
physical place. One invoice can carry lines taxed in several jurisdictions,
so we don't need an invoice per facility.

On an invoice, the location comes from the Stripe Product behind the line.
An invoice line has no location of its own. So each facility gets a
performance location in Stripe, and each price taxed by facility gets a
Stripe Product per facility that points to it. stripe-provider makes both,
as it makes Stripe Products from catalog prices today, and writes each line
against the Product for its facility ([Writing Our Own Stripe
Invoices][stripe-invoicing]). Previews do the same, so staff see each line's
tax at its facility before a contract is saved.

Three things follow:

- **The tax code must allow a location.** Stripe rejects one on a code that
  doesn't take it, such as the IaaS code the catalog gives cloud and bare
  metal. Those lines follow the customer, as the catalog says they should.
- **We must be registered where the facility is.** Stripe collects tax only
  in states where we have a registration, so each facility's state needs one
  before its lines are taxed.
- **A line with its own tax code has no Product.** stripe-provider writes a
  line whose tax code staff changed without a Product, so it can't carry a
  location and is taxed at the customer's address. See [Open
  Questions](#open-questions).

#### What We Tested

On 2026-12-11 we tested the catalog's tax codes in a Stripe sandbox, with a
customer in New York, facilities in Oak Brook, Illinois and Dallas, Texas
(placeholder addresses), and registrations in both states.

| Tax code | Catalog products | At the Illinois facility | At the Texas facility |
|---|---|---|---|
| General - Services (`txcd_20030000`) | COLO-RACK, PWR-PORT, PWR-COMMIT, PWR-OVERAGE | Exempt | Exempt |
| Installation of Hardware - Permanent (`txcd_20020010`) | COLO-CAGE-BUILD, COLO-STRUCTURED-CABLING, PWR-SETUP | Exempt | Exempt |
| Installation of Hardware - Nonpermanent (`txcd_20020009`) | COLO-RACK-SETUP, XCONN-INSTALL | Exempt | Taxed at 8.25% |
| Nontaxable (`txcd_00000000`) | XCONN | Never taxed | Never taxed |
| General - Tangible Goods (`txcd_99999999`), as a control | None | Taxed at 7.75% | Taxed at 8.25% |

- The control line shows the facility's address overrides the customer's:
  a New York customer was charged Illinois or Texas tax on it.
- The same result came back from the Tax API, an invoice preview and a
  finalized invoice. One invoice held lines at both facilities and cloud
  lines that followed the customer.
- Every facility tax code in the catalog accepts a location. Nontaxable is
  never taxed, so a location does nothing for cross connects.
- An invoice shows a tax rate only on a line that's taxed. A line that's
  exempt at its facility shows nothing, so the facility in the line's name
  is the only place a customer sees it.

This differs from [stripe-provider's invoicing design][stripe-provider-invoicing],
which says Stripe's performance locations can't be used for this and leans
towards an invoice per facility instead. Stripe's guide says a tax code that
allows a performance location can have one on invoices too, and lines on one
invoice can be taxed at different locations ([Stripe: Tax in-person sales at
a specific location][stripe-performance-location]). The test above confirms
it. The `tax.location` (`Customer` or `Facility`) that design plans on
`ServicePricing` is the same setting this proposal uses. Once this is
accepted, stripe-provider's design is updated to match: a performance
location per facility, a Product per price and facility, and no invoice per
facility.

### Usage at a Facility

PWR-OVERAGE is metered and taxed by facility. A usage price can already set a
rate per value of one of its meter's dimensions, so once the power meter
carries the facility, the price can have a rate per facility. The invoice
then needs one usage line per facility, each on the Stripe Product for its
facility, so each can be taxed where it is.

Bare metal is taxed at the customer's address, and its tax code can't take a
location. Showing its facility on the line would still match the order form.

### What Customers See

- **Billing page.** The Pricing list groups fees by facility, with quantity and
  amount, and the contract card shows each line's facility.
- **Invoices.** The hosted Stripe invoice shows each line's facility and
  note, and its tax at that facility.
- **Usage.** Usage by facility follows once a meter carries it.

### Existing Prices and Contracts

Nothing existing changes on its own. A price without facilities is sold
everywhere at its one amount, and a contract fee without a facility is billed
as today, taxed at the customer's address.

**Prices.** Prices can't change once published, so giving a price facility
amounts, limiting it to some facilities or taxing it by facility means
publishing a new version with the same SKU, as any price change does today.
The old version stays for the contracts that use it. The Q4 facility products
get new versions anyway when finance sets their amounts and tax codes, so
facilities can go into those versions, with no extra version for them.

**Contracts.** A contract moves to lines by facility through an amendment,
like any other change to it. Staff end the fee without a facility and add the
same product at its facility, or at each facility, from the same date. Picking
the next billing date keeps the customer's invoice the same apart from the
facility on each line and, for a product taxed by facility, its tax. A
contract on an old price version keeps it until it's amended onto the new
one, as today.

Staff don't have to move a contract. Its fees keep billing on their old
price versions, taxed at the customer's address, until it's amended.

### Notes and Constraints

- **OpenMeter.** A contract's fees become OpenMeter rate card items. Each line
  at a facility needs its own item, keyed by price and facility, so OpenMeter
  rates them separately and stripe-provider can tell them apart when it
  writes the invoice.
- **Customer prices.** A customer's price based on a list price has its list
  price's facilities, SKU and tax, as today.
- **Facility names are permanent.** Contracts and invoices refer to them, so
  a closed facility is retired, not deleted.

### Risks and Mitigations

| Risk | Mitigation |
|---|---|
| A line is taxed in the wrong jurisdiction | Finance signs off each facility's address and each tax code. The contract preview shows tax per line, at its facility, before a contract is saved. |
| A state taxes a product differently from what finance expects | The sandbox test gives the result for each tax code in each facility's state, and is run again for each new facility. Finance confirms the results before tax by facility is switched on. |
| A facility line is taxed at the customer's address because it has no location | stripe-provider refuses to write a line for a price taxed by facility without its facility's Product. |
| Staff pick the wrong facility | The editor shows the facility on every line, and the preview and the customer's contract card repeat it. |
| The catalog grows unreadable | One price per product, with facility amounts inside it, instead of one price per product per facility. |
| Old contracts break | A facility is optional on every line, and nothing existing gets one. |

## Design Overview

The shape below is a sketch for discussion. The design lands in billing's own
docs once this is agreed.

| Area | Change |
|---|---|
| billing | A facility list. `ServicePricing` fees get the facilities they're sold at, amounts by facility, and a tax location (customer or facility). An Offer's fees are keyed by price and facility, with a facility and a note per line. `status.contract` and `status.prices` show facilities. Validation: a facility must exist and the price must be sold there. |
| openmeter-provider | One rate card item per price and facility, with the facility in its metadata. |
| stripe-provider | A Stripe performance location per facility, and a Stripe Product per price and facility for prices taxed by facility. Invoice lines carry the facility in their name, description and metadata, and are written against their facility's Product. Previews do the same. |
| staff-portal | Facilities in the contract editor and the price list, more than one row per price, a note per line. A page listing facilities. |
| cloud-portal | Facilities on the Pricing list, the contract card and the upcoming invoices. |
| datumctl billing, Patch | Usage and prices by facility. |

## Rollout

Before step 1, finance settles whether prices differ by facility. If they
don't, step 1 only lets a price list the facilities it's sold at, and amounts
by facility are left out until a price needs one.

1. **Facilities and catalog prices by facility.** Add the facility list, and
   let fees name facilities and amounts. Put the Q4 facility products on
   staging at the facilities we sell from.
2. **Contract lines by facility.** Offers, contracts, the contract editor and
   OpenMeter rate card items. Invoice lines show the facility in their name.
3. **Customer views.** The cloud portal's Pricing list, contract card and
   upcoming invoices by facility.
4. **Tax by facility.** Once finance confirms each facility's address and
   has a Stripe registration in its state: a performance location per
   facility and a Product per price and facility, used on every line
   stripe-provider writes for a price taxed by facility.
5. **Usage by facility.** When the power meter carries the facility,
   PWR-OVERAGE gets a rate per facility.

Steps 1 to 3 change nothing in Stripe and help on their own: the catalog
stops multiplying, and contracts stop needing one-off fees for a second
facility.

## Open Questions

- **Where facilities live.** Billing's own list, or Milo `Location`s with an
  address? See [Facilities](#facilities).
- **Which facilities, and their addresses.** The list we sell from today, and
  which are separate tax jurisdictions.
- **Do prices actually differ by facility?** The catalog doesn't say. This
  is settled before [step 1](#rollout). If they never do, the catalog only
  says where a product is sold, and amounts stay on the contract line.
- **The two install codes.** In Texas, Stripe taxes the nonpermanent install
  code (rack setup, cross connect install) and exempts the permanent one
  (cage build, structured cabling, power setup). Finance confirms the split
  is intended.
- **Cross connects.** On the Nontaxable code they're never taxed, at any
  facility. If a future facility's state should decide, they need a taxable
  code.
- **Lines with their own tax code.** A line whose tax code staff changed is
  written without a Product, so it can't be taxed at its facility. Either
  stripe-provider makes a Product for the changed code and facility, or the
  editor doesn't allow a tax code change on a line taxed by facility.
- **Power overage metering.** Peak kW or kWh (the catalog says "Confirm
  unit"), and how the meter will report its facility.

## Implementation History

- 2026-11-21: Proposed, from the Q4 2026 service catalog.
- 2026-11-22: Line notes made free text. Reconciled with stripe-provider's
  invoicing design, and added how existing prices and contracts move.
- 2026-12-11: Updated for finance's tax codes and a Stripe sandbox test of
  performance locations. A price taxed by facility now needs a Stripe
  Product per facility.

## Drawbacks

- It's work across billing, both providers and both portals, for products
  only some customers buy.
- Tax by facility multiplies Stripe Products: one per facility for each
  price taxed there. stripe-provider makes them and staff never see them.

## Alternatives

- **A catalog price per product per facility.** Works today with no code. The
  catalog grows by every facility, prices drift apart, and a contract shows
  the same product as unrelated prices. Tax stays at the customer's address
  until each price's Stripe Product is given its facility.
- **One-off contract fees for every facility after the first.** Works today.
  Loses the SKU, tax code and reporting, and is exactly what the catalog is
  meant to replace.
- **Facility only on the contract line, never in the catalog.** Simpler, and
  enough if prices never differ by facility (see [Open
  Questions](#open-questions)). It can't say where a product is sold, and the
  catalog can't hold a facility's price.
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

[stripe-invoicing]: ../stripe-invoicing/
[stripe-performance-location]: https://docs.stripe.com/tax/optional-tax-location/integration-guide
[stripe-location-sales]: https://docs.stripe.com/tax/location-sales
[stripe-provider-invoicing]: https://github.com/milo-os/stripe-provider/blob/main/docs/architecture/invoicing.md
