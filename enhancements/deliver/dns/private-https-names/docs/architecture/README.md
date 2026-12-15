# Private HTTPS for VPC services

[Return to the proposal](../../README.md#design-details)

The context view shows who connects to whom. The closer views follow
ownership within each boundary. Blue identifies existing services, green marks
proposed components and gray identifies dependencies outside the owning
team. Network services owns two additions shown in gray, permanent label
assignment and restricted platform egress. Datum operates managed ACME. The optional plugin runs inside
the customer's ACME client. The diagrams describe responsibilities without
requiring a separate deployment for every box.

## Level 1 · System context

The tenant connects directly to the service over its private address.
Let's Encrypt checks public DNS. It never needs a route into the VPC.

![Tenant, customer, DNS, network services and certificate authority relationships](context.png)

[Context source](context.puml)

## Level 2 · Private address publication

A change to web-01 updates both names from the same contribution.
The HTTPS mirror follows the owning network UID through address changes
and withdrawals. Peer associations cannot expose the mirror.

![One address contribution feeds two managed zones in the owning resolver context](resolution.png)

[Publication source](resolution.puml)

## Level 2 · Issuance and renewal

The Datum certificate service will operate ACME with a separate account per network, target and grant.
Only the managed client can use the restricted CA path. No customer VPC
route is added. Optional customer clients use customer-approved egress.
After the managed client sees the exact TXT value through the public view, it
asks the CA to validate over the same outbound connection path. It then
fetches the certificate and removes its challenge value. Service address
queries continue to use the private view throughout renewal.

![Managed ACME uses private challenge and resolver endpoints while the CA queries public DNS](issuance.png)

[Issuance source](issuance.puml)

## Level 3 · Managed HTTPS activation

The proposed CSR path keeps TLS private keys inside the private service.
The certificate service validates the signed request and returns the public
chain. Its ACME account key is separate from the TLS key.

The service activates and rotates TLS automatically. Customers use the HTTPS
URL once the service verifies the active certificate from inside the VPC.
Each service chooses how to implement TLS.

![Automatic issuance, endpoint verification and renewal status](delivery.png)

[Delivery source](delivery.puml)

## Level 3 · Private challenge API

Managed ACME uses a scoped service identity. Customers who choose their own
ACME client use a scoped plugin credential instead. Both follow the same checks.

A resource grant for web-01 permits a digest at
`_acme-challenge.web-01.<label>.gvpc.dev`. The VPC wildcard requires a
separate grant at `_acme-challenge.<label>.gvpc.dev`. When orders overlap,
cleanup removes only the matching value.

![Credential and identity checks precede server-side owner construction and TXT publication](challenge.png)

[Challenge source](challenge.puml)

## Level 3 · Readiness controller

A successful write alone leaves publication unproven. Check the exact
digest at every advertised authority and through the client resolver,
then verify cleanup. Stale evidence yields Unknown. A known failure
yields False. A ready VPC still needs current publication evidence for
the requested resource. The service separately reports the verified active
certificate revision and expiry. See the [condition contract](../../README.md#readiness-is-a-release-requirement).

![Four independent conditions feed the VPC certificate challenge status](readiness.png)

[Readiness source](readiness.puml)

## Regenerate the diagrams

Run this command here after editing the PlantUML sources. Commit each
changed source with its rendered PNG.

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/data" plantuml/plantuml -tpng '/data/*.puml'
```
