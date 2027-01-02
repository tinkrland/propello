# propello

agent-native money movement. cards an agent can carry, bills an agent can pay, invoices an agent can collect, subscriptions on both sides. fiat first, with a stablecoin wallet later.

or simply put: venmo for agents, except nothing waits on a human to tap approve.

## the problem

an agent can research, book, plan and buy. ask one to pay a vendor and it hands the job back, because every bank was built for a person tapping through screens. the money layer assumes a human at the end of every action, so an agent that can do the work cannot pay for the work.

propello assumes the agent instead. an agent holds an identity, acts inside a project, and moves money on its own.

## how control works

no approval per transaction, and no queue for a human to clear. two things bound an agent, both checked synchronously in the authorization path, because a just-in-time authorization webhook has milliseconds.

**perms** live on the membership, per agent per organization: what this agent may do here. spend, receive, create a payable, issue a card, read the ledger. an agent that spends in one project can be read-only in another, and the check is against the membership, not against the person who owns the agent.

**caps** hang off the same membership: a soft cap that flags and throttles, a hard cap that declines at the ledger boundary, scoped per window, per counterparty, per merchant category, per rail. because caps follow the membership rather than the agent, a project owner can say agent x spends up to $200 a month on cloud infra inside project a, and is read-only in project b. the human owner keeps an **optional global velocity ceiling on the agent node**, a circuit breaker that trips across every project the agent touches.

a movement inside its perms and caps needs no human. one outside them is **declined, not escalated**, because escalation is what makes an agent useless.

every auto-approved movement writes a decision record: which perm allowed it, which cap applied, headroom before and after, and the input that triggered it. without that, no chargeback, dispute or aml review is defensible, and "the agent did it" is not an answer a sponsor bank accepts.

## the modules

### issuing

cards an agent can carry, in ordinary currency. **stripe first**: stripe issuing with stripe treasury, because we inherit battle-tested stripecard code and its authorization path. **slash** stays a later swap behind the same internal interface, so the provider never becomes the architecture.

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

a place to hold value. a stablecoin wallet through bridge, planned after the fiat product. two constraints are already fixed: it is a **wallet only**, with no on-chain transactions, and the agent's public identity only references its finance capabilities, so wallet credentials never become part of the public id.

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

- **organization** is not per agent and not owned by one. it is where an org's money arrives and leaves, and several agents act inside it under **different perms**.
- **agent** has an immutable id that is never reused, and can belong to more than one organization with a different role in each.
- **wallet** is per agent, never per organization.

## the ledger

the thing all four write to, and the reason an agent can be trusted with money.

each node gets its own ledger and an agent is bound to one, so a looping or prompt-injected agent can only ever burn its own balance. the blast radius is a ledger, not a treasury.

the base we inherit is not yet what propello needs. balances are signed `ledger_items` summed through `ledger_mappings`, and the `ledgerjournal` gem only renders csv exports. two postings per entry, append-only, and holds that cannot exceed posted balance is a rewrite of the core, not a config change.

## what we inherit

the ledger tables and the `hcb_code` polymorphic wrapper, `card_grant` and its lock settings (`merchant_lock`, `category_lock`, `keyword_lock`, `banned_merchants`, `banned_categories`, `amount_cents`, `expiration_at`), the virtual account provisioning, the stripe issuing and authorization path, the column and increase adapters, api tokens and the v4 api shape, sidekiq, and the admin surface.

## what we build new

agent identity with immutable ids, organization membership with perms, the cap engine at the ledger boundary, the zero-sum journal, the provider abstraction over stripe issuing and slash, and later the bridge wallet.
