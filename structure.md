# structure

two branches, and they never mix.

## main

propello itself. no hcb code at the root, no upstream history, no upstream authors.

## hcb

the hcb codebase we port from, kept as a single orphaned commit with the whole tree under `hcb/`.

orphaned on purpose. hcb carries 15,693 commits from hundreds of people who never worked on this project. inheriting that history would put their work in our log and their names in our contributor list, and neither is true. the branch carries the code, not the authorship.

read anything from it without switching branches:

```sh
git show hcb:hcb/app/models/ledger.rb
git ls-tree -r --name-only hcb | head -40
```

## decoupled first

each module is built and tested on its own, then wired to the ledger underneath. nothing is assembled early and nothing imports sideways.

- **issuing** cards an agent can carry
- **payables** a2a, a2p and a2b payments
- **receivables** money in, plus subscriptions
- **wallet** later: a stablecoin wallet per agent, holding value only
- **ledger** the thing all four write to

a module reaches the ledger through one interface and talks to the others through events, never through their tables.

## pulling code across

when a piece of hcb is worth keeping, copy it out of the `hcb` branch into the module that owns it, and adapt it there. the vendored tree is a reference, not a dependency, and it is never merged back.

```sh
git checkout hcb -- hcb/app/models/card_grant.rb
```

that lands the file at its vendored path, so move it where it belongs before committing.
