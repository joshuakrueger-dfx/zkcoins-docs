---
title: Risks
---

# Known Risks & Limitations

This page documents the known risks, limitations, and open problems of the zkCoins **target design** — the protocol defined in the [Specification](/specification), which is the single normative source ([Implementation Mandate](/implementation-mandate)). Current implementation status — what the running node does today versus the spec — is **not** in scope here; it is tracked in the project's implementation roadmap (in the [node repository](https://github.com/zk-coins/node)). How the project verifies the design against these risks — and the gates that verification imposes before launch — is defined in the [Assurance Roadmap](/assurance). Transparency about limitations is essential.

## Data availability and recovery

**Risk: Losing your coin data means losing the coins.**

zkCoins is client-side-validated: a coin's spendability lives entirely in its off-chain `CoinProof` bundle and the recursive proof it carries. Bitcoin holds only the opaque transition nullifier `(Pkᵢ, Rᵢ)` ([spec §3.1](/specification#31-the-on-chain-object)), which cannot reconstruct a lost proof. Unlike a regular Bitcoin wallet, **seed-phrase recovery alone is insufficient**: the seed re-derives every key and detection tag, but a coin's *value* is a choice someone else made and exists only inside the bundle ([spec §4.5](/specification#45-recovery)).

**Mitigation:** The protocol makes durability a hard requirement, not best-effort caching. A node MUST persist every value-bearing artefact before acting on it (the store-everything invariant, [spec §4.8](/specification#48-durability--the-store-everything-invariant)); every bundle is replicated to at least `k = 3` independent holders ([spec §4.6](/specification#46-data-availability--replication-factor-k)); and change/state bundles are self-delivered to the owner's own relay set, so a second device — or a wallet recovering from seed alone — rebuilds the full spendable state ([spec §4.2](/specification#42-bundle-delivery), [§4.5](/specification#45-recovery)). The residual risk is irreducible: if every replica of a `CoinProof` bundle is lost, that coin is unspendable forever. Availability is never a custody risk — an unavailable bundle can never be spent by anyone else ([spec §4.6](/specification#46-data-availability--replication-factor-k)). Research on UTxO binding for data availability is ongoing ([ePrint 2025/569](https://eprint.iacr.org/2025/569)).

## Proving cost and latency

**Risk: Building a transition is computationally expensive, so payments are not instant.**

Each transition carries a recursive zero-knowledge validity proof. Generating it is CPU-intensive — on the order of seconds to minutes — with the foreign-field BIP-340 verification and in-circuit SHA-256 dominating the cost ([spec §2.6](/specification#26-in-circuit-non-native-cryptography-normative)). The sender waits for proving before the `SpendRecord` can be handed to a publisher and anchored.

**Mitigation:** Proving is **node-side**: the node holds the operational bundle and runs the prover, while the wallet stays a thin key-holder that only signs ([spec §6.1](/specification#61-components-and-responsibilities), [§6.2](/specification#62-wallet--node)). Self-hosting means you bear the proving cost on your own hardware; delegating to a node offloads it (at the privacy cost below). Receipt verification, by contrast, is **constant-time** regardless of a coin's history ([spec §2.2](/specification#22-proof-types)), so the cost falls on the sender, never the receiver.

## Node plaintext visibility

**Risk: A node you delegate to sees your transaction details.**

A node that proves and serves on your behalf holds your operational bundle (`ivk` / `ovk` / `op` / `nk` / `op_secret`) and therefore sees your plaintext — amounts, assets, senders, and recipients ([spec §6.1](/specification#61-components-and-responsibilities), [§6.6](/specification#66-threat-model-and-trust-configurations)). Using someone else's node discloses this to that operator — the same spectrum as pointing a Bitcoin wallet at someone else's Electrum server.

**Mitigation:** Self-host. Your own node verifies your transactions and sees your plaintext, and since you are the operator, nothing leaks — trustlessness and privacy at once ([spec §6.6](/specification#66-threat-model-and-trust-configurations)). The SPEND branch never leaves the wallet in any configuration ([spec §1.2](/specification#12-key-hierarchy)), so a node — yours or foreign — can never steal, forge, or double-spend; only privacy and liveness are delegated.

## Wallet key custody

**Risk: The wallet device is the custody boundary.**

The wallet holds the seed and is the sole custodian of the SPEND branch (`skᵢ`); the spend key never leaves it ([spec §1.2](/specification#12-key-hierarchy)). A compromised wallet endpoint can extract it. (`nk` — own hardened branch `A/3'` — is derived from the seed but delegated to the wallet's *own* node as part of the operational bundle so the node can build proving witnesses; it cannot spend, only link the account's own spends.)

**Mitigation:** The key hierarchy is hardened so that the operational bundle a wallet delegates to a node (`ivk` / `ovk` / `op` / `nk` / `op_secret`) **cannot** derive the SPEND branch ([spec §1.2](/specification#12-key-hierarchy)) — a captured node, or a leaked view grant, never yields spend authority. Securing the wallet device itself (key storage at rest, authentication) is the user's responsibility, as with any self-custodial wallet.

## Coin creation time leak

**Risk: The approximate creation time of a coin is revealed to its receiver.**

The sender discloses an upper bound on when the coin was created, so the receiver knows how many confirmations to expect. Additionally, multiple outputs of the same transaction may be linkable to each other.

**Mitigation:** Wallets should create a single output per transaction where unlinkability matters. The protocol authors acknowledge this leak and are exploring mitigations (see [paper section 6.3](https://eprint.iacr.org/2025/068)).

## Anonymity set depends on usage

**Risk: Privacy strengthens with adoption.**

The anonymity set is global — every coin in the system — but if very few people transact, that set is small and timing analysis on the stream of published nullifiers could reveal patterns. The privacy guarantees strengthen as adoption grows.

**Structural note:** The set is global by construction (the asset and amount are hidden, so coins never partition per-asset, [spec §3.5](/specification#35-inscription-format)), so it grows with total usage rather than per-round participation — but it is still bounded by real adoption.

## Publisher economics

**Risk: Publishing is a paid service whose fee market has not been analysed.**

A publisher pays the Bitcoin fee for the inscription it broadcasts and is reimbursed **in zkCoins** through the fee-coin mechanism, not in BTC ([spec §3.8](/specification#38-fees-and-economics)). Fee policy is deliberately **not** consensus: a publisher MAY quote any fee in any asset it accepts, and a wallet that dislikes the price MAY use another publisher or self-publish. What that market settles at — whether enough operators run a publisher at all, and at what price — is an actor-behaviour question the specification does not answer.

**Structural note:** the concentration pressure that a serially-advancing accumulator would create does **not** exist in this design. A nullifier references **no shared global state**, so there is no ordering slot to win, two publishers inscribing in the same block never conflict, and redundant publication is idempotent — each unique `Pkⱼ` is folded once by first occurrence ([spec §3.4](/specification#34-the-publisher), [§3.6](/specification#36-chain-scanning)). There is also no publisher-side circuit: a publisher performs only non-interactive Schnorr half-aggregation over signatures it has collected, which needs no secret key and no proving ([spec §2.5](/specification#25-circuit-dimensioning-normative), [§3.3](/specification#33-half-aggregation)). Self-publishing is therefore always available at trivial cost, which caps any rent a dominant publisher could charge. No publisher holds custody or is trusted for correctness; the worst one can do is censor or delay. Publisher fee-market economics remain tracked in the incentive-analysis workstream of the [Assurance Roadmap](/assurance).

## Publisher griefing via conflicting SpendRecords

**Risk: A spender can fan out conflicting SpendRecords to many publishers, so all but one pay a Bitcoin fee for a nullifier that will never be creditable.**

A spender can sign N conflicting transitions that advance from the same account state — each verifies individually, because a per-account proof makes no in-circuit claim of global non-membership ([spec §2.1](/specification#21-the-compliance-predicate)). Handing one to each of N publishers makes each inscribe, and pay for, a nullifier under the same rotating key `Pkᵢ`. First occurrence admits exactly one; every later occurrence is a rejected double-spend ([spec §3.6](/specification#36-chain-scanning) step 5). The losing publishers collect nothing, because the fee coin of an un-anchored transition never reaches `completed` ([spec §3.8](/specification#38-fees-and-economics)), yet they have already paid the Bitcoin fee for their inscription.

**Mitigation:** The attack is wasted-fee griefing, not a safety break: nullifier idempotence guarantees at most one of the competing transitions ever settles ([spec §3.7](/specification#37-the-nullifier-accumulator)), and funds are never lost or double-spent. Two properties of this design bound the damage sharply. The wasted work is **not** a recursive proof — a publisher only half-aggregates, so a loss costs its share of one Bitcoin fee rather than the dominant proving cost ([spec §2.5](/specification#25-circuit-dimensioning-normative), [§3.3](/specification#33-half-aggregation)). And admission is **per nullifier**, not per batch: a losing member does not invalidate the inscription it travelled in, so innocent co-members in the same aggregate are unaffected ([spec §3.6](/specification#36-chain-scanning)). A publisher may additionally check each offered `Pkᵢ` for non-membership against the live accumulator and verify the fee coin before inscribing ([spec §3.7](/specification#37-the-nullifier-accumulator), [§3.8](/specification#38-fees-and-economics)), and may price fees to cover the residual race risk. No deposit-based or on-chain defence is specified in v1; this ties to the open publisher-economics work in the [Assurance Roadmap](/assurance).

## Accumulator storage grows monotonically

**Risk: The nullifier accumulator can never be pruned by age.**

Nullifier keys are uniformly distributed over the 256-bit key space, so "old" maps to no discardable region, and every inserted `Pkᵢ` must stay represented to answer both membership and arbitrary non-membership against the current tip ([spec §3.7](/specification#37-the-nullifier-accumulator)). A node's accumulator state therefore grows with the total number of transitions ever made, not with the active set.

**Structural note:** this is the standing cost of nullifier-based double-spend protection, shared with the *Shielded CSV* paper and with Zcash, not specific to zkCoins. It is bounded and cheap in practice — scanning only the marker inscriptions costs on the order of ~64 bytes per transition, far less than full Bitcoin validation — and the tree's sparseness means never-occupied key space is never stored ([spec §3.7](/specification#37-the-nullifier-accumulator)). It carries **no** data-availability assumption: the accumulator is a pure function of the on-chain nullifiers, so a node rebuilds it from Bitcoin alone with nothing to fetch off-chain ([spec §3.6](/specification#36-chain-scanning), [§4.6](/specification#46-data-availability--replication-factor-k)).

## Interactive receive

**Risk: Receiving a payment requires the recipient to be reachable.**

A payment is delivered as an off-chain `CoinProof` bundle that the sender hands to the recipient over the relay mesh ([spec §4.2](/specification#42-bundle-delivery)); the recipient must fetch and verify it before the coin is credited ([spec §2.3.3](/specification#233-receive)). There is no purely on-chain receive — the chain carries only the opaque transition nullifier.

**Mitigation:** Delivery is store-and-forward, so the recipient need not be online at send time — only eventually reachable. Relays retain the gift-wrapped bundle until the recipient (or its always-on node) comes online and runs the `detect_tag` scan ([spec §4.2](/specification#42-bundle-delivery), [§4.4](/specification#44-note-discovery)); the always-on node, not the wallet, holds the live subscription and verifies on the wallet's behalf ([spec §4.9](/specification#49-real-time-push-delivery)). The sender retains and replicates its copy until it receives an acknowledgement ([spec §4.2](/specification#42-bundle-delivery)).

## Carrying real Bitcoin requires a bridge

**Risk: The protocol moves shielded coins, not on-chain BTC.**

zkCoins settles its own coins on Bitcoin L1 for ordering and anchoring, but a coin in the system is not itself on-chain BTC — permissionless native assets are the protocol's value model. Carrying real Bitcoin value in and out requires a **bridge**, which is outside the protocol; a fully trustless bridge is an open research problem (an N-of-M federation at launch, a 1-of-n BitVM bridge as the target — see the [bridge research](https://github.com/zk-coins/research/blob/develop/zkcoins-design/BITVM_BRIDGE.md)).

**Mitigation:** The protocol's trustless guarantees do not depend on a bridge, and native assets need none. A bridge is a separate, out-of-protocol component: a federation can censor or, at its threshold, collude, while the BitVM target needs only 1-of-n honesty (funds are burned rather than stolen if all operators cheat).

## No smart contracts

**Risk: zkCoins supports only payments.**

There is no global state, no programmability, no DeFi. Lending, a DEX, or other smart-contract use cases are out of scope for the protocol.

**Possible future:** Combination with RGB for programmable logic on Bitcoin L1.

## Regulatory uncertainty

**Risk: Privacy protocols face increasing regulatory scrutiny.**

Tornado Cash (OFAC-sanctioned 2022), Samourai Wallet (founders arrested 2024), and the GENIUS Act (2025) show that privacy tools attract regulatory attention.

**Structural advantage:** Unlike mixers, zkCoins has no coordinator, no smart-contract address, and no central service that can be sanctioned. It is a peer-to-peer protocol, comparable to Bitcoin itself.
