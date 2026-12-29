# Roadmap

What blockchainkit does not do yet, in priority order.

blockchainkit covers the protocol core in five subpackages: `crypto`,
`structures`, `consensus`, `network` and `vm`; how contracts are designed,
broken and verified in a sixth, `contracts`; and incentives, fees and
markets in a seventh, `economics`; layer-2 scaling and
interoperability in an eighth, `channels`; and zero-knowledge and succinct
proof systems in a ninth, `proofs`; and financial fraud in a tenth,
`fraud`; anonymity and confidentiality in an eleventh, `privacy`; and keys
as users actually hold them in a twelfth, `wallets`, with 15 to 22 history
breakthroughs each, every one with its own gallery example. Those twelve
are done. The nine items below come from an audit on 2026-11-15 of what a
course covers and the package cannot yet run, in priority order:

1. `consensus`: proof of stake and BFT after 2017;
2. `defi`, a new subpackage, which needs the author's decision;
3. `crypto`: post-quantum signatures;
4. `crypto`: symmetric encryption and the sponge;
5. `proofs` and `channels`: proofs after Halo, and real proofs in the
   rollup;
6. `structures`: Ethereum's state trie, and clients that keep no state;
7. `governance`, a new subpackage, which needs the author's decision;
8. `economics` and `consensus`: mining pools and alternative puzzles;
9. `wallets` and `vm`: Taproot.

`network`, `contracts`, `fraud` and `privacy` have no gap worth an item,
and `vm` and `wallets` have only item 9. New items go above **Done**.

Each item lists why it matters, the current state, and a sketch of the
approach. The candidate breakthroughs are a draft: verify each date against
its primary source while writing the history page, and, as in Phase 5 of
`PLAN.md`, change the example rather than the breakthrough when the match is
unclear.

The audit compared the history pages with three sources read online:
Stanford CS251's lecture list (Fall 2026), the chapter list of Boneh and
Shoup, *A Graduate Course in Applied Cryptography* (v0.6), and that of
Narayanan et al., *Bitcoin and Cryptocurrency Technologies*. The Berkeley
DeFi course pages list no lectures, so item 2 rests on CS251's three
lectures on decentralized finance. Every year, author, formula and test
vector below is from memory, and `[check]` marks the ones most likely to
be wrong. Nothing listed exists in `blockchainkit/` today under another
name (searched on 2026-11-15).

Each item is sized for one session unless it says otherwise. An item that
deepens a subpackage names, for each breakthrough, the module it goes into
and the vector or closed-form result that its test and example check.

The project conventions apply to every new subpackage:
- the standard layout: `core/base.py` with frozen result dataclasses,
  `systems/`, `utils/`, `visualizers/`, and `tests/` at 100% statement and
  branch coverage;
- `import blockchainkit` stays standard-library only, with no new runtime
  dependencies;
- parameters small enough to inspect, with every departure from the deployed
  protocol stated in the history entry's *Implementation:* line and in
  `docs/source/protocol.rst`;
- explicit seeds, strict `mypy`, and NumPy-style docstrings that cite their
  source;
- a history page with at least 15 breakthroughs, each with its own gallery
  example, and an exercise page.

## 1. `consensus`: proof of stake and BFT after 2017

**Why.** CS251 gives consensus three lectures: classical state machine
replication, Nakamoto consensus, and accountability and proof of stake. The
history page ends in 2017 with Casper FFG and Algorand. Every protocol that
runs a large chain today came later.

**Now.** `pbft_round`, `FinalityGadget`, `ghost_tip`, `StakeSampler` and
`sortition`. Tendermint and HotStuff are named in two examples and
implemented nowhere. The pairing that BLS needs is in `proofs`.

**Approach.** Round-by-round simulators with a seeded Byzantine scheduler,
in the style of `pbft_round`. Two sessions: entries 1 to 4, then 5 to 8.
Candidate breakthroughs, each a new module in `consensus/systems/`:

1. 2001: BLS aggregate signatures (Boneh, Lynn, Shacham), `aggregation.py`
   on `proofs.PAIRING_CURVE`. Check: the pairing is bilinear, one aggregate
   verifies n attestations, and the rogue-key forgery works without a proof
   of possession and fails with one. The curve is the 35-bit toy, so no
   published vector applies.
2. 2014: Tendermint (Kwon; Buchman 2016), `tendermint.py`. Check: with
   fewer than n/3 Byzantine validators no seeded schedule commits two
   blocks at one height, a locked validator cannot be moved, and a block
   commits once messages arrive on time.
3. 2018: HotStuff (Yin, Malkhi, Reiter, Gueta, Abraham), `hotstuff.py`,
   chained with the three-chain commit rule. Check: the same safety
   property, and a view change costs a number of messages linear in n,
   counted exactly against `pbft_round`'s quadratic count.
4. 2022: Narwhal and Bullshark (Danezis et al.; Spiegelman et al.),
   `dag.py`: certified blocks in a round-based DAG, ordered from anchors.
   Check: every honest node derives the same order under seeded
   asynchrony, with no extra messages for ordering.
5. 2015: the Bitcoin backbone (Garay, Kiayias, Leonardos), `backbone.py`,
   measuring common prefix, chain growth and chain quality on the existing
   mining simulation. Check: under `selfish` mining the honest share of
   blocks falls to the paper's bound `1 - beta/(1 - beta)` `[check]`.
6. 2017: Ouroboros (Kiayias, Russell, David, Oliynykov), `ouroboros.py`:
   slot leaders drawn by stake from an epoch seed, the longest-chain rule,
   grinding on the seed, and a long-range fork stopped by a checkpoint.
   Check: Praos's leader probability `1 - (1 - f)**stake` is unchanged
   when a stake is split in two, exactly.
7. 2018: Avalanche (Team Rocket), `avalanche.py`: repeated sampling that
   tips a network into one of two values. Check: seeded runs converge in a
   number of rounds that grows with log n, and stall at an even split
   without the confidence counter.
8. 2020: Gasper (Buterin et al.), `lmd_ghost_tip` in `fork_choice.py`,
   under `FinalityGadget`. Check: it equals `ghost_tip` when each
   validator's latest vote is its only vote; the balancing attack of Neu,
   Tas and Tse (2021) keeps two branches tied with one seeded adversary,
   and proposer boost ends it.

Left out: Paxos and Raft (`vm`'s state-machine replication entry and PBFT
already teach the crash-fault and Byzantine cases), Bitcoin-NG, and
proofs of space.

## 2. `defi`: lending, exchanges and stablecoins as instruments

**Why.** CS251 has a section called "Decentralized finance and economics"
with three lectures: stablecoins and lending, decentralized exchanges, and
MEV. The package covers the third well and the first two by one example
each.

**Why a subpackage.** `economics` has 16 breakthroughs on incentives, from
Schelling to proposer-builder separation, and four of them are DeFi (Dai,
Uniswap, the bZx attacks, sandwiches). The draft below has 17 more. Added
to `economics`, they would make it two subjects on one page. Could instead
be six entries in `economics` (pooled lending, StableSwap, concentrated
liquidity, the cumulative-price oracle, Terra and loss-versus-rebalancing)
if a thirteenth subpackage is too many. **This choice is the author's.**

**Now.** `economics.ConstantProductPool` and `impermanent_loss`;
`PriceFeed`, `Stablecoin` and `VaultEngine` (Dai); `OracleLender` and
`OracleAttacker` (bZx); `economics.ordering` (sandwiches). There is no
pooled lending, no second pool invariant, no oracle beyond a spot feed and
a mention of the time-weighted average, and no instrument that failed.

**Reuses.** `contracts.World`, `ERC20` and `World.fork()`; the pools,
vaults and feeds above; `economics.ordering` and `economics.auctions`.

**Departures.** Prices are seeded paths, not history. Amounts are
integers in fixed-point units. Interest accrues per block. StableSwap is
shown for two coins, concentrated liquidity on a coarse tick spacing, and
Terra's demand is a stated feedback rule, not market data.

**Approach.** Contracts on `contracts.World` and pure functions for the
closed forms. Two sessions: entries 1 to 8, then 9 to 17. Candidate
breakthroughs, each with the example that would show it:

1. 2017: Bancor's bonding curve. The connector-weight price formula
   against a sequence of simulated buys.
2. 2017: medianized price feeds (Maker's Medianizer; Chainlink's
   whitepaper). A median of n reporters ignores fewer than n/2 liars; a
   mean does not.
3. 2019: Balancer's weighted pools (Martinelli, Mushegian). The spot price
   `(B_i/w_i)/(B_o/w_o)`; equal weights give `ConstantProductPool`.
4. 2019: Curve's StableSwap invariant (Egorov). Slippage near the peg
   against the constant product; the invariant tends to constant sum as
   the amplification grows and to constant product as it goes to zero.
5. 2020: Uniswap v2's cumulative-price oracle. What it costs to move the
   average over w blocks, against the one-block spot manipulation of the
   bZx example.
6. 2021: Uniswap v3's concentrated liquidity (Adams et al.). A position on
   a price range is a constant-product pool with virtual reserves; the
   full range gives back v2; capital efficiency against range width
   `[check the formula]`.
7. 2021: batch auctions at one clearing price (CoW Protocol, after Budish,
   Cramton and Shim 2015). The sandwich of `economics.ordering` earns
   nothing inside a batch.
8. 2022: loss-versus-rebalancing (Milionis, Moallemi, Roughgarden, Zhang).
   A constant-product pool loses `sigma**2 / 8` of its value per unit time
   to arbitrageurs; simulation matches, and the break-even fee follows.
9. 2016: perpetual swaps and the funding rate (BitMEX). Funding pulls the
   mark price to the index; a price drop sets off a liquidation cascade.
10. 2018: Compound's pooled lending (Leshner, Hayes). The utilization
    rate curve, a share token whose exchange rate grows with interest, the
    health factor and the liquidation incentive.
11. 2020: Black Thursday, Maker's zero-bid auctions of 12 March 2020. An
    ascending auction with congested bidders against the falling-price
    auction that replaced it in 2021.
12. 2020: liquidity mining (Compound's COMP, June 2020). The
    reward-per-share accumulator pays exactly what a per-user loop would.
13. 2020: SushiSwap's vampire attack. Liquidity migrates when rewards
    exceed the fee income given up.
14. 2020-2022: yield vaults and ERC-4626. Share accounting; the first
    depositor's donation attack, and the virtual-share defence.
15. 2020-2022: liquid staking (Lido). A rebasing share token, and its
    discount while withdrawals queue.
16. 2022: Terra's death spiral. Mint-and-burn arbitrage holds the peg
    until demand falls, then prints the sister token without bound;
    `VaultEngine` survives the same shock.
17. 2022: the Mango Markets exploit. A thin spot oracle moved to borrow
    against an unrealized perpetual gain; entries 2, 9 and 10 together.

## 3. `crypto`: post-quantum signatures

**Why.** CS251's last lecture covers post-quantum blockchains, and Boneh
and Shoup give the subject three chapters: 14 (fast signatures from
one-way functions), 16 (attacks on number-theoretic assumptions) and 17
(post-quantum cryptography from lattices). Every signature in the package
except Lamport's falls to Shor's algorithm, and the history page says so
in one sentence.

**Now.** `lamport_keypair`, `lamport_sign` and `lamport_verify`.
Baby-step giant-step and Pohlig-Hellman cover the classical attacks.

**Approach.** Hash-based schemes at real parameters on `sha256`, since
they are standard-library only by nature; lattice schemes at toy
dimension, with the departure stated. Candidate breakthroughs, each a
module in `crypto/systems/`:

1. 1979: Winternitz one-time signatures, `winternitz.py`. Check: at 32
   bytes and w = 16 a signature is 67 chains, from
   `ceil(8n / lg w) + floor(lg(len_1 (w - 1)) / lg w) + 1`; without the
   checksum chains a forgery is one more hash.
2. 1979-1989: Merkle's signature scheme, `merkle_signatures.py`: 2**h
   one-time keys under one root. Check: the authentication path has h
   hashes; signing twice from one leaf lets a third message be forged.
   `structures.merkle` sits above `crypto`, so decide first whether the
   scheme goes in `structures` or takes a small tree of its own.
3. 1994: Shor's algorithm, `quantum.py`: the reduction from factoring to
   order finding, with the quantum step replaced by a brute-force order
   oracle. Check: it factors 15, 21 and `rsa_keypair`'s default 3233, and
   a random base succeeds at least half the time. Grover's square-root
   search (1996) sets the hash sizes in the same example.
4. 2002-2015: few-time signatures and SPHINCS (Reyzin and Reyzin's HORS;
   Bernstein et al.), `stateless.py`: a hypertree of entries 1 and 2 over
   few-time leaves, at toy heights. Check: no state is kept; after r
   signatures a HORS forgery succeeds with probability `(r k / t)**k`.
5. 2005: learning with errors (Regev), `lattices.py`: one-bit encryption
   at small dimension. Check: decryption is right exactly while the
   summed error stays under q/4; with zero error Gaussian elimination
   recovers the key.
6. 2009-2024: Fiat-Shamir with aborts, Dilithium and ML-DSA
   (Lyubashevsky; Ducas et al. 2017; FIPS 204), `lattices.py`. Check:
   with rejection the signature distribution does not depend on the key,
   and without it the key leaks from seeded samples. FIPS 204's vectors do
   not apply at toy parameters.

The page would have 28 entries, 34 after item 4.

## 4. `crypto`: symmetric encryption and the sponge

**Why.** Part I of Boneh and Shoup, nine of its 23 chapters, is secret-key
cryptography: stream ciphers, block ciphers, chosen-plaintext attacks and
authenticated encryption. The history page goes from the one-time pad to
hashing and never encrypts again. Keccak is Ethereum's hash, and the
package stands SHA-256 in for it wherever a slot or a selector is derived.

**Now.** `one_time_pad`, `sha256`, `merkle_damgard` and `mac` (HMAC).
`privacy.utils.groups.keystream_xor` is an unnamed stream cipher.

**Approach.** Real algorithms at real sizes, since each has a published
vector and is short in pure Python, as RIPEMD-160 was in `wallets`.
Candidate breakthroughs, each a module in `crypto/systems/`:

1. 1973-1977: Feistel networks and DES, `block_ciphers.py`. Check: a
   Feistel network inverts for any round function; DES maps key
   `133457799BBCDFF1` and block `0123456789ABCDEF` to `85E813540F0AB405`
   `[check]`; complementing key and block complements the output.
2. 1980: modes of operation (FIPS 81), `modes.py`: ECB, CBC and CTR.
   Check: NIST SP 800-38A's AES-128 vectors (Appendix F) `[check the
   section numbers]`; ECB repeats where the plaintext repeats.
3. 2001: AES (Daemen, Rijmen; FIPS 197), `aes.py`. Check: Appendix C.1,
   key `000102...0f` and block `00112233...ff` give
   `69c4e0d86a7b0430d8cdb78070b4c55a`; the S-box is the field inverse and
   an affine map, with `S(0x53) = 0xed`.
4. 2002: Vaudenay's padding oracle, `padding_oracle_attack` in `modes.py`.
   Check: it recovers a CBC plaintext in at most 256 queries a byte, and
   recovers nothing once the ciphertext is authenticated first.
5. 2008-2015: ChaCha20 and Poly1305 (Bernstein; RFC 8439), `aead.py`.
   Check: the RFC's vectors in Sec. 2.3.2, 2.4.2, 2.5.2 (tag
   `a8061dc1305136c6c22b8baf0c0127a9`) and 2.8.2 `[check]`; one flipped
   bit fails the tag.
6. 2007-2015: Keccak and the sponge (Bertoni, Daemen, Peeters, Van
   Assche; FIPS 202), `keccak.py`. Check: SHA3-256 equals
   `hashlib.sha3_256` on seeded inputs; Keccak-256 of the empty string is
   `c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470`;
   length extension fails where it works on `merkle_damgard`.

Moving `contracts` and `structures` from SHA-256 to Keccak changes hash
domains, so it is not part of this item.

## 5. `proofs` and `channels`: proofs after Halo, and real proofs in the rollup

**Why.** CS251 gives SNARKs two lectures and rollups one. The `proofs`
page ends in 2019, before lookups and folding, which are how provers are
built now. `channels` was written before `proofs`: its zk-rollup
re-executes the batch in place of verifying a proof, as the Done section
says, and its data-availability check still needs fraud proofs for a bad
encoding.

**Now.** `sumcheck`, `kzg`, `groth16`, `plonk`, `fri`, `stark`, `halo` and
`circuits.Circuit` in `proofs`; `ZKRollup`, `OptimisticRollup`, `bisect`
and `data_availability` in `channels`.

**Approach.** Three entries in `proofs/systems/`, one in `channels`, and
one repair. Candidate breakthroughs:

1. 2008: GKR (Goldwasser, Kalai, Rothblum), `gkr.py` on `sumcheck`. Check:
   a wrong output of a layered circuit is rejected, and the soundness
   error is at most the number of sum-check rounds times the degree over
   the field size.
2. 2020: Plookup (Gabizon, Williamson), `lookups.py`. Check: a value
   outside the table fails; a range check costs fewer constraints than
   bit decomposition, counted exactly.
3. 2021: Nova's folding scheme (Kothapalli, Setty, Tzialla), `folding.py`
   on relaxed R1CS from `circuits`. Check: two satisfying instances fold
   into one, with the cross term; an unsatisfying one is caught; n steps
   need one final check.
4. 2022: data availability with polynomial commitments (EIP-4844 and
   Danksharding), in `channels/systems/data_availability.py` on
   `proofs.kzg`. Check: every sample opens against one commitment in
   constant size; a wrong encoding cannot be committed, so
   `encoding_fraud_proof` has nothing to prove; `detection_probability`
   is unchanged.
5. No history entry: `ZKRollup` verifies a Groth16 proof of a two-transfer
   batch circuit. Update the 2018 zk-rollup entry's *Implementation:* line
   and `protocol.rst`.

Left out: a proof of `vm` execution (a zkVM is not inspectable at any
parameter), Marlin and Sonic (PLONK teaches the universal setup), and
MPC-in-the-head.

## 6. `structures`: Ethereum's state trie, and clients that keep no state

**Why.** CS251's Ethereum lecture rests on the Merkle Patricia trie, and
the package commits to state with a sparse Merkle tree only. The page ends
in 2016. Since then the question has been how little a client must store.

**Now.** `merkle`, `sparse_merkle`, `mmr`, `headers` (SPV) and `bloom`.
The trie and its encoding are named in one example.

**Approach.** Candidate breakthroughs, each a module in
`structures/systems/`:

1. 2014: the Merkle Patricia trie and RLP (Wood's yellow paper),
   `trie.py` and `utils/rlp.py`. Check: RLP gives `83646f67` for "dog",
   `c88363617483646f67` for the list of "cat" and "dog", `80` for the
   empty string and `820400` for 1024; with item 4's Keccak the empty
   trie's root is `56e81f17...b421` `[check]`. Without item 4 the trie
   hashes with SHA-256 and the departure is stated.
2. 2019: Utreexo (Dryja), `utreexo.py`: a forest of perfect trees over
   the unspent outputs. Check: n leaves leave as many roots as n has one
   bits; a node holding only the roots validates a spend from its proof.
3. 2019: FlyClient (Bünz, Kiffer, Luu, Zamani), `flyclient.py` on `mmr`
   and `headers`. Check: the number of sampled headers for a given
   failure probability matches the paper's bound `[check]`, and is
   logarithmic where SPV is linear.

Left out: Verkle trees (they need `proofs.kzg`, which sits above
`structures`) and invertible Bloom lookup tables (Erlay and Graphene
would use them in `network`; compact blocks already teach relay).

## 7. `governance`: how chains and DAOs decide

**Why.** Narayanan et al. give two chapters to it: 7 (community, politics
and regulation) and 11 (decentralized institutions). Every protocol in the
package was changed at some point by a vote or a fork, and the package can
show neither. CS251 has no lecture on it, which is why it ranks below the
items above.

**Why a subpackage.** `contracts` has one governance entry, and it is an
attack (Beanstalk). The mechanisms run from social choice theory to
on-chain voting and have no page to sit on. Could instead be four entries
in `contracts` (Moloch, the Governor and timelock, vote escrow, the
Tornado Cash takeover) and three in `economics` (quadratic voting,
quadratic funding, vote buying). **This choice is the author's.**

**Reuses.** `contracts.World`, `VotesToken`, `Governance`,
`GovernanceAttacker` and CREATE2; `economics.lmsr` and `auctions`;
`crypto` signatures; `proofs.groth16` for entry 13.

**Departures.** Voters are seeded agents with stated preferences.
Snapshots are per block of `World`. MACI's tally proof may be a
re-executing stand-in, as the rollup's was.

**Approach.** Candidate breakthroughs, each with the example that would
show it:

1. 1785: Condorcet's paradox. Majority cycles in seeded preference
   profiles; with three options their frequency tends to 8.77%
   `[check]`.
2. 1951: Arrow's impossibility theorem. Plurality, Borda and pairwise
   majority each break one axiom on a small profile.
3. 1973: Gibbard and Satterthwaite. Exhaustive search finds a profitable
   misreport under Borda.
4. 2000: futarchy (Hanson). Two conditional markets on `economics.lmsr`
   choose a policy.
5. 2002: liquid democracy (Ford). Delegation graphs, cycles, and how
   voting power concentrates.
6. 2014: delegated proof of stake (Larimer). Approval voting for block
   producers, and the cartel that keeps itself elected.
7. 2016: The DAO's proposals and splits. Quorum, the split as an exit,
   and the link to `vm`'s reentrancy entry.
8. 2017: the Nakamoto coefficient (Srinivasan, Lee). The fewest holders
   that reach a majority, and the Gini coefficient of a token.
9. 2018: quadratic voting (Lalley, Weyl). Votes cost their square;
   splitting into k identities multiplies power by the root of k.
10. 2018: dark DAOs and vote buying (Daian, Kell, Miers, Juels). A bribe
    contract that pays for a provable vote.
11. 2019: quadratic funding (Buterin, Hitzig, Weyl). The match is the
    square of the sum of roots minus the sum; collusion drains it.
12. 2019: Moloch and ragequit. A minority leaves with its share before a
    proposal executes.
13. 2019: minimal anti-collusion infrastructure (Buterin; Barry
    WhiteHat). A key change makes a bought vote worthless.
14. 2020: Compound's Governor and Timelock. Propose, vote, queue and
    execute on checkpointed balances; `GovernanceAttacker`'s flash loan
    fails against a snapshot.
15. 2020: off-chain signalling (Snapshot). Signed votes verified with
    `crypto`, and nothing that forces execution.
16. 2020-2021: vote escrow and the bribe market (Curve). Voting power
    decays linearly with the remaining lock.
17. 2023: the Tornado Cash governance takeover. A proposal's code is
    replaced at the same address with CREATE2 and `selfdestruct`.

## 8. `economics` and `consensus`: mining pools and alternative puzzles

**Why.** Narayanan et al.'s chapter 5 (Bitcoin mining) covers pools, and
chapter 8 is called "Alternative Mining Puzzles". The package mines alone,
on one puzzle.

**Now.** `economics.rewards`, `fee_only` and `mining_games`;
`consensus.selfish`, `pow` and `pricing`. `wallets.scrypt` shows memory
hardness for passwords, not for mining.

**Approach.** Candidate breakthroughs:

1. 2011: pooled mining reward systems (Rosenfeld),
   `economics/systems/pools.py`: proportional, pay-per-share and
   pay-per-last-N-shares. Check: pooling leaves the mean income and cuts
   its variance by the pool's size; hopping out of a proportional pool
   after 43.5% of the difficulty in shares pays `[check]`, and the
   last-N scheme pays hoppers nothing.
2. 2015: the miner's dilemma (Eyal), `pools.py`: block withholding
   between two pools. Check: the simulated revenues match the paper's
   closed forms, and both pools attack at equilibrium and earn less.
3. 2016: Equihash (Biryukov, Khovratovich),
   `consensus/systems/puzzles.py`: Wagner's generalized birthday problem
   at toy (n, k). Check: a solution verifies in k XORs; solving with less
   memory costs the stated factor in time `[check]`.

Left out: proofs of useful work and nonoutsourceable puzzles (chapter 8's
other sections), which were never deployed at scale.

## 9. `wallets` and `vm`: Taproot

**Why.** It is the largest change to Bitcoin's scripts and keys since
2017, and both pages stop short of it: `wallets` encodes a Taproot address
with Bech32m and cannot spend from one, and `crypto`'s Schnorr is
deliberately not BIP-340.

**Now.** `wallets.bech32` (witness version 1), `wallets.ecdsa` on
secp256k1, `wallets.p2sh` over `vm.script`, and `crypto` MuSig.

**Approach.** Candidate breakthroughs, in `wallets/systems/`:

1. 2020: BIP-340 Schnorr signatures (Wuille, Nick, Ruffing), `schnorr.py`
   on secp256k1 with x-only keys. Check: the BIP's `test-vectors.csv`;
   vector 0 has secret key 3 and public key `F9308A01...36F9` `[check]`.
   Batch verification passes n signatures with one multi-scalar check.
2. 2016-2021: Merkelized scripts and Taproot (Lau's BIP-114; Maxwell
   2018; BIP-341 and 342, active November 2021), `taproot.py` over
   `vm.script`. Check: the output key is `P + H(P || m) G`; a key-path
   spend looks like any single signature; a script-path spend reveals one
   leaf and its branch; BIP-341's wallet test vectors `[check]`.

Left out: adaptor signatures and point time-locked contracts (they would
follow from entry 1 into `channels`), descriptors and partially signed
transactions.

## Done

Finished items move here with the release they shipped in, as in
CHANGELOG.md.

### 0.3.0 (2026-10-24)

- `wallets`: keys as users actually hold them, with 15 history
  breakthroughs from BCH codes to ERC-4337, each with its own gallery
  example, and an exercise page. Standards are reproduced to their
  published test vectors: Base58Check and P2PKH addresses (with a
  pure-Python RIPEMD-160), Bech32 and Bech32m, PBKDF2 and scrypt, BIP32
  extended keys and BIP39's seed derivation, and RFC 6979 ECDSA on
  secp256k1. BIP39's English word list is replaced by 2048 generated
  four-letter words; P2SH runs on `vm.script`, so it hashes with
  `OP_HASH256` and writes m-of-n as one `OP_IF` branch per signer set;
  threshold ECDSA follows Gennaro and Goldfeder with an ideal MtA in place
  of Paillier; and the social-recovery wallet and ERC-4337's EntryPoint and
  smart account are contracts on `contracts.World`. The history page
  cross-links Shamir, Feldman and MuSig in `crypto`, Script in `vm`, the
  Parity wallets in `contracts`, and address poisoning in `fraud`.
- `privacy`: anonymity and confidentiality on public ledgers, with 15
  history breakthroughs from Chaum's mix-nets to Tornado Cash, each with its
  own gallery example, and an exercise page. Everything works in
  `crypto.TEACHING_GROUP`: hashed-ElGamal mix and onion layers, AOS ring
  signatures (standing in for Rivest, Shamir and Tauman's RSA rings), LSAG
  and MLSAG with CryptoNote's key images, stealth addresses, bitwise
  ring-signature range proofs for confidential amounts, RingCT with one
  input, and Mimblewimble with kernel offsets. Zerocoin's spend proves
  membership with a ring signature over every coin rather than against its
  RSA accumulator; TumbleBit keeps the blinded RSA puzzles but not the
  on-chain fair exchange; and the Tornado-style `Mixer` contract proves
  with the Zerocash circuit of `proofs`, binding the recipient through the
  new-note commitment. Clustering, traceability and the mixer's anonymity
  sets run on seeded simulations. The history page cross-links Chaum's
  blind signatures and Pedersen commitments in `crypto`, Dandelion in
  `network`, and Zerocash and Bulletproofs in `proofs`.
- `fraud`: financial fraud on and around blockchains, with 17 history
  breakthroughs from Ponzi's scheme to address poisoning, each with its own
  gallery example, and an exercise page. Scam contracts (a chain Ponzi,
  seven Torres et al. honeypots, a token sale with a DAICO tap, sell-block
  and hidden-mint tokens, an approval drainer, a custodian that lends
  deposits) run on `contracts.World`, each showing in its example the
  Solidity its victim reads; the Solidity-level honeypot quirks are
  reproduced by their effect only. Detectors are pure functions over
  simulated transfers, trades and prices, and proofs of reserves,
  liabilities and solvency use a Merkle sum tree in `utils/` and Pedersen
  commitments. `World.fork()` was added to `contracts` for the sell test.
  The ICO entry is dated 2017-2018 (PlexCoin and the DAICO) rather than
  2020, and address poisoning 2022-2023, to match their sources.
- `proofs`: zero-knowledge and succinct proof systems, with 16 history
  breakthroughs from the Schwartz-Zippel lemma to Halo, each with its own
  gallery example, and an exercise page. Polynomials and FFTs over the
  BabyBear field in `utils/`; sum-check, IP = PSPACE, the Hadamard PCP and
  Kilian and Micali arguments; a toy supersingular pairing curve for KZG,
  powers-of-tau ceremonies, Groth16 and PLONK; Zerocash as a shielded pool
  on Groth16; and Bulletproofs, FRI, a Fibonacci STARK and Halo's
  accumulation in the teaching group. `channels`' zk-rollup still uses its
  re-executing stand-in for a validity proof.
- `channels`: layer-2 scaling and interoperability, with 16 history
  breakthroughs from Reed-Solomon codes to the Ronin and Wormhole bridge
  exploits, each with its own gallery example, and an exercise page.
  Channel outputs are `vm.script` programs; the relay, state channel and
  bridges are contracts on `contracts.World`; the routing network is built
  on `network.Graph`. Rollups use a validity-proof stand-in that
  re-executes the batch, since it was written before `proofs`.
- `economics`: incentives, fees and markets, with 16 history breakthroughs
  from Schelling's focal points to proposer-builder separation, each with
  its own gallery example, and an exercise page. Auctions, oracles, rewards
  and mining games are pure functions and seeded simulations; the exchange,
  the stablecoin and the manipulated lender are contracts on
  `contracts.World`.
- `contracts`: a world-state model of contracts calling contracts, the
  contracts and attacks of 17 history breakthroughs from Floyd and Hoare to
  Beanstalk, each with its own gallery example, the verification tools
  (Hoare triples, symbolic execution of programs and of `vm` bytecode,
  design by contract, fuzzing), and an exercise page. The three contract
  entries of `vm` stayed there, cross-linked.
- History pages and gallery examples in mathematicskit's form: one prose
  account per breakthrough with *Implementation:* and *References:* lines,
  examples with a plain docstring and one import cell, and a docs home page
  with Subpackages, History, Examples and API.
- `FinalityGadget` justification no longer depends on vote arrival order.

### 0.2.0 (2026-10-04)

- The kit-family layout: five subpackages with `core/`, `systems/`,
  `utils/`, `visualizers/` and per-subpackage tests.
- Code-review fixes: header-only mining, faster verification on prime-order
  curves, and consistent exception types.
- Execution and Merkle-proof traces, block-tree accessors, and visualizers.
- Documentation in the family structure: subpackage hubs, API pages, and
  JupyterLite.
- History: 87 breakthroughs across the five subpackages, each with its own
  gallery example.
- Tutorials and per-subpackage exercise pages with solutions executed in the
  docs build.
- Tag-driven release to PyPI, docs on GitHub Pages, and a Zenodo version DOI.
