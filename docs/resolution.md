# Resolution and redemption

Resolution fixes the outcome and moves no funds. Redemption then pays holders
from the market's reserve.

```mermaid
flowchart LR
  Market[Opened market] -->|eligible resolver| Pending[Proposal]
  Pending -->|correction before the delay ends| Pending
  Pending -->|holder, inside the window| Disputed[DisputedProposal]
  Disputed -->|admin rules, or it expires| Final
  Pending -->|operator, after the delay and the window| Final[FinalResolution]
  Final -->|operator binds the reserve| Settled[SettledReserve]
  Settled -->|owner redeems lots| Balance[Asset balance]
```

## Who resolves

- **Primary resolver:** the market creator, who must be an active admin when acting.
- **Fallback:** only a resolver named in the terms. There is no implicit operator
  fallback.
- **Club and multi-outcome markets:** the factory's current admins resolve, with
  no fallback.

**Windows (ledger time):**

```text
earliest = earliestResolutionAt, or closeAt
primary  = [earliest, fallback.availableAt)
fallback = [fallback.availableAt, fallback.deadlineAt)   (deadline optional)
```

A never-opened market cannot be resolved. A missed deadline leaves the market
unresolved until an admin voids it (see [Stranded markets](#stranded-markets));
nothing picks a winner or voids it automatically.

**Role checks use real signatures.** Corrections check roles through the
`ProtocolRoles` interface against the operator's actual signature. A view that only
claims a role is rejected. Always pass the current protocol ID.

## Proposals and corrections

- **Proposing:** consumes the market and records:
  - the outcome: `YesWins`, `NoWins` or `Invalid`;
  - evidence: a 1–4,096-character summary, an `https://` or `ar://` URI of at most
    512 characters, and a lowercase SHA-256;
  - a revision, and `finalizableAt = proposedAt + review delay`;
  - its dispute window, `disputeEndsAt = proposedAt + window` (see
    [Disputes](#disputes)).
- **Settings first:** every proposal choice takes the operator's
  `DisputeSettings`, so markets can't receive proposals until they exist.
- **Correcting** (`ResolutionProposal_Correct`) needs the eligible active resolver,
  must come before `finalizableAt`, and must change the outcome or evidence. It
  increments the revision and restarts the full delay and the dispute window.
  Identical or failed corrections leave the timers unchanged.
- **Fallback takeover:** a fallback can replace a primary proposal after handover,
  but only before the current deadline.

The evidence checks confirm the format, not truth or availability: the app must
verify the document.

## Disputes

These match Solana's disputes (outcomia `docs/clubs.md`, Disputes), for binary
and [multi-outcome](#multi-outcome-disputes) markets.

**Settings** (`DisputeSettings`, operator):

| Setting | Solana value |
| --- | --- |
| Window for protocol-root markets | 3 days |
| Window for factory (club) markets | 5 days |
| Bond | 1 whole collateral unit |
| Ruling period, then one extension | 7 days, then 7 more |
| Treasury | A party |

Settings changes apply to later proposals and disputes. `readers` see the
settings without disclosure; disputers usually get them from the operator.

**A market's own window.** Before its result is proposed, the creator of a
protocol-root market can set a shorter window, from 15 minutes up to the regular
one (`Binary_SetDisputeWindow`). Price markets use 30 minutes. Factory markets
can't.

**Opening** (`ResolutionProposal_Dispute`):
- **Who:** a holder of the market's contracts. The disputer presents one of its
  lots through the `MarketHolding` interface; the vault must have signed it.
- **When:** inside the window, once per market: the dispute consumes the
  proposal, so it can no longer be corrected or finalized.
- **Bond:** `AssetBalance_LockBond` moves it from the disputer's balance into a
  `BondEscrow` that only the operator releases.

**Ruling** (`DisputedProposal_Rule`, before `expiresAt`):
- **Who:** an active protocol admin who isn't the creator, the resolver, the
  fallback or the disputer. For a factory market the admin presents the issuing
  factory's roles and must not be one of its admins.

  | Ruling | Result | Bond |
  | --- | --- | --- |
  | `Uphold` | Proposed outcome is final | Forfeited to the treasury |
  | `Overturn o` | `o`, which must differ and not be Invalid | Refunded to the disputer's wallet |
  | `RuleInvalid` | Invalid, paying ½ per side | Refunded |

- **Club penalty:** Overturn or Invalid on a factory market sets
  `clubPenaltyDue` in the dispute record. Every factory market counts as a club
  market here, as for the factory window and the club fee share. Penalties
  aren't collected yet, as on Solana.

**Expiry** (`DisputedProposal_Expire`, any party to the dispute, from
`expiresAt`): the market becomes Invalid and the bond is forfeited, with no club
penalty.

**Forfeited bonds** become a `BondForfeit`, which the treasury claims into its
wallet (`BondForfeit_Claim`). A transfer to the treasury needs its own
authorization, so a ruling can't send it directly.

**Differences from Solana:**
- Canton can't prove a party holds no lots, so the ruler's own positions are
  not checked.
- Canton keeps no record of former factory admins, so an admin who left in the
  last 90 days is not excluded.
- Refunds go to the disputer's wallet, not back to its balance.
- Markets from a public (non-club) factory count as factory markets: they get
  the factory window and can set `clubPenaltyDue`. On Solana, public markets
  get the 3-day window.

### Multi-outcome disputes

Multi-outcome markets follow the same rules with their own templates. They are
always factory markets, so they use the factory window and the ruler must be
outside the issuing factory.

- **Proposing:** `Multi_Propose` takes the `DisputeSettings` and fixes the
  window on the `MultiProposal`; a correction restarts it, and
  `MultiProposal_Finalize` waits for it.
- **Opening:** `MultiProposal_Dispute` creates a `DisputedMultiProposal`, with
  the same holder and bond checks.
- **Ruling** (`DisputedMultiProposal_Rule`):

  | Ruling | Result | Bond |
  | --- | --- | --- |
  | `MultiUphold` | Proposed result is final | Forfeited to the treasury |
  | `MultiOverturn i` | Outcome `i`, a valid index other than the proposed winner; an invalid proposal can be overturned to any outcome | Refunded |
  | `MultiRuleInvalid` | Invalid, refunding `1/N` per contract | Refunded |

  Overturn and Invalid set `clubPenaltyDue`.
- **Expiry** (`DisputedMultiProposal_Expire`): the result is Invalid and the
  bond is forfeited, with no club penalty.
- **Record:** `MultiFinal.dispute` holds the dispute, with `winnerIndex`
  mirroring its result. `finalMultiResult` gives the result to pay, and
  `MultiReserve_BindResolution` binds it.

## Finalization

Only the operator finalizes, at or after both `finalizableAt` and
`disputeEndsAt`. It creates `FinalResolution`, an exact snapshot that nothing can
change. Revoking a resolver later does not undo an earlier valid proposal. The
operator is a liveness dependency.

A ruling or an expiry creates `FinalResolution` too, with a `dispute` record.
`finalOutcome` gives the outcome to pay: the ruling's, or the proposal's when
there was no dispute.

## Stranded markets

These match Solana's `void_stranded_prediction` and `void_stranded_multi_outcome`.

**When:** nobody proposed a result 60 days after the latest of:
- the earliest resolution time (or the close);
- the close;
- the fallback's start (binary markets).

`strandedAt` and `multiStrandedAt` compute this time.

**Who:** any active protocol admin who could rule on the market's dispute:
- not its creator or fallback;
- for factory markets, not an admin of the issuing factory. They present that
  factory's roles.

A resolver can't void a market by staying silent.

**How** (`Binary_VoidStranded`, `Multi_VoidStranded`): the market is consumed
and the result is Invalid. No funds move. Never-opened binary markets can't be
voided.

**Record:** the void creates the usual `FinalResolution` or `MultiFinal` with
`voidedBy` set. Its `proposal` is an Invalid snapshot:
- taken at the void time, by the voiding admin;
- revision 0, with no review delay or dispute window;
- fixed evidence: the summary "Voided: no result was proposed within 60 days of
  the resolution time" and the market's rules document.

Binding and redemption are unchanged. As for rulings, the admin's own positions
aren't checked.

## Redemption

1. **Bind:** the operator binds the final result to the reserve
   (`MarketReserve_BindResolution`), creating a `SettledReserve`. Split and merge end.
2. **Redeem:** owners redeem 1–16 of their lots at a time
   (`SettledReserve_Redeem`). The payout goes to their asset balance; withdrawal
   then moves it to their wallet.

| Result | One YES | One NO |
| --- | --- | --- |
| YES wins | 1 | 0 |
| NO wins | 0 | 1 |
| Invalid | 0.5 | 0.5 |

**Example:** 3 YES and 2 NO pay 3, 2 or 2.5.

**Rules:**
- **Reserve invariant:** `remainingCollateral = payout(outstanding YES, outstanding
  NO)`. Fees are separate and cannot fund claims.
- **Exact half payouts:** reserves reject lots whose half payout can't be represented
  in the asset's precision, so a whole-unit token needs an even lot.
- **Open orders:** they are not cancelled automatically. Owners cancel them and
  then redeem the returned lots.
- **Lots are fully cleared:** losing lots are consumed with zero payout, and a fully
  redeemed reserve stays as a zero-valued `SettledReserve`.
