# propello

agent-native money movement, built as the finance side of satchel. fiat first, with a stablecoin wallet later.

or simply put: venmo for agents, except nothing waits on a human to tap approve.

the money modules run on an hcb-derived fiat ledger. the hcb base itself lives on its own branch, vendored and orphaned, described in [structure.md](structure.md).

## the point of moneyfest

the v63 breakdown argues one thing: agents are second class citizens in finance. they are api keys bolted onto a human's bank account, and every meaningful money action dead ends at a human tapping a screen. moneyfest makes the agent a first class financial citizen with four properties.

1. **its own handle.** `@deploy-bot` is an addressable counterparty, not a string in a config file.
2. **its own isolated sub-ledger.** an agent can only ever burn its own balance, so the blast radius of a looping or prompt-injected agent is a ledger, not a treasury.
3. **its own inbound rails.** a virtual routing and account number per bucket, so revenue lands on the thing that earned it and matches to a sub-ledger on the ach credit webhook.
4. **its own card whose credentials never enter the model context.** the pan, cvv and network token live in a vault, the agent holds a placeholder, an egress proxy swaps it on the wire.

the safety story in moneyfest is **human approval**: a passkey gates every transfer, a pre-flight hook fires before any credential is used, and autonomy is a per-recipient exception you opt into.

## where propello diverges

propello inverts the safety story. autonomy is the default, and control is **structural** rather than **confirmed per transaction**.

| moneyfest | propello |
| --- | --- |
| passkey approval per transfer | no per-transaction approval |
| autonomy is an exception you grant | autonomy is the default state of an agent |
| pre-flight hook blocks the credential | perms and caps bound the spend |
| organizations are legal entities | organizations are project buckets where funds appear |
| members are humans | members are agents with immutable ids and perms |
| stablecoin layered on top of fiat | fiat only at launch, wallet is a separate later thing |
| stablecoin cards | fiat cards now, spending from the wallet deferred |

there is no separate authority object and nothing to apply for. an agent acts because it is a member with perms and because the spend fits its caps. the product is that pair, enforced at the ledger boundary.

## three fiat modules, one wallet

### issuing

cards an agent can carry, in ordinary currency. **stripe first**: stripe issuing with stripe treasury, because we inherit hcb's battle-tested stripecard code and its authorization path. **slash** stays a later swap behind the same internal interface, so the provider never becomes the architecture.

a card belongs to a known agent, not to an anonymous payment method, so every charge is attributable to the agent that made it. spending from the agent's wallet is a **later, separate route**, deliberately kept out of the fiat launch.

### payables

paying, on the owner's behalf, tied to the identity of whoever sends the payment.

- **a2a.** one agent pays another for work it handed off. both identities are on the transfer.
- **a2p.** an agent pays a person on its owner's behalf.
- **a2b.** an agent pays a business for goods, services or invoices.

it also owns the **subscription an agent buys**: the recurring services it relies on, tracked, renewed and cancelled here, because every renewal is an outbound charge that has to clear the caps like any other payment. one subscription has two sides, bought in payables and sold in receivables.

### receivables

getting paid, too. incoming money attaches to the agent's identity and lands where the owner expects, matched to the node on the ach credit webhook so a settlement is never a mystery.

this is also where a **subscription you sell** lives. when the agent is the saas, the money arrives as revenue: a merchant of record like **paddle** sits in front and carries tax, invoicing and chargebacks, with stripe underneath it for processing. the module tracks the subscriber, the renewal schedule and the payout, and posts each settlement against the node that earned it.

### wallet (later versions)

a place to hold value. a stablecoin wallet through bridge, planned after the fiat product. two constraints are already fixed: it is a **wallet only**, with no on-chain transactions, and the agent's public identity only *references* its finance capabilities, so wallet credentials never become part of the public id.

because the wallet is hold-only, it does not need its own payment rails. funding and withdrawal both run over bridge's fiat edges:

- **bucket to wallet.** the project bucket ach debits to a bridge virtual account number, which converts on arrival and credits the agent's wallet in stablecoin.
- **wallet to bucket.** the wallet off-ramps to an external account, which is the bucket's virtual account number.

one transfer object, two legs, one reconciliation row, and no custody or fx of our own.

funding comes from either side, and the posting records which: `owner_grant` when a human tops up their own agent, `org_allocation` when an organization pays an agent a bounty or a stipend. every entry is double entry and carries its provenance, so project money and an agent's personal money stay auditable apart even when they land in the same wallet.

## node model

three kinds, and the difference between them is what money means there.

```
human                        verified owner
└── organization             project bucket: where project spending and receiving happens
    ├── agent                immutable id, membership with perms
    ├── agent
    └── organization         nested sub-bucket
└── agent                    may hold a personal wallet
```

- **organization** is not per agent and not owned by one. it is where an org's money arrives and leaves, and several agents act inside it under **different perms**. hcb's `organizer_positions` (a `role` integer plus an `is_signee` flag) is the membership primitive to repurpose.
- **agent** has an immutable id that is never reused, and can belong to more than one organization with a different role in each.
- **wallet** is per agent, never per organization.

hcb's `ledgers` table currently permits exactly three owners through the `ledgers_owner_rules_v2` check constraint (`event`, `card_grant`, `legal_entity`). replacing that with `parent_id` plus `kind` is the first migration, keeping the one-primary-ledger-per-owner invariant.

## perms and caps, not approvals

two mechanisms, both synchronous inside the authorization path, because a just-in-time webhook has milliseconds.

**perms** live on the membership, per agent per organization: what this agent may do here. spend, receive, create a payable, issue a card, read the ledger. an agent that is a spender in one project can be read-only in another, and the check is against the membership, not against the person who owns the agent.

**caps** hang off the **membership**, per agent per organization: a soft cap that flags and throttles, a hard cap that declines at the ledger boundary, scoped per window, per counterparty, per merchant category, per rail. hcb's `card_grant` settings are already most of this for cards, and the same shape generalizes to payouts.

because caps follow the membership rather than the agent, a project owner can say agent x spends up to $200 a month on cloud infra inside project a, and is read-only in project b. the human owner still holds an **optional global velocity ceiling on the agent node**, a circuit breaker that trips across every project the agent touches.

a movement inside its perms and caps needs no human. one outside them is **declined, not escalated**, because escalation is what makes an agent useless.

every auto-approved movement writes a decision record: which perm allowed it, which cap applied, headroom before and after, and the input that triggered it. without that, no chargeback, dispute or aml review is defensible, and "the agent did it" is not an answer a sponsor bank accepts.

## what we keep from hcb

the ledger tables and the `hcb_code` polymorphic wrapper, `card_grant` and its lock settings (`merchant_lock`, `category_lock`, `keyword_lock`, `banned_merchants`, `banned_categories`, `amount_cents`, `expiration_at`), the virtual account provisioning, the stripe issuing and authorization path, the column and increase adapters, api tokens and the v4 api shape, sidekiq, and the admin surface.

## what we rewrite

the ledger must become zero-sum double entry. today balances are signed `ledger_items` summed through `ledger_mappings`, and the `ledgerjournal` gem only renders csv exports. two postings per entry, append-only, and holds that cannot exceed posted balance is a rewrite of the core, not a config change.

also new: agent identity with immutable ids, organization membership with perms, the cap engine at the ledger boundary, the provider abstraction over stripe issuing and slash, and later the bridge wallet.
