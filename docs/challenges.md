# Direct challenges

A stake on one side of a public binary market that only one invited party can
take. Nothing touches the order book, so a price that would cross the book is
fine, and no fee is charged. These match Solana's direct challenges (outcomia
`docs/prediction-markets.md`, "Direct challenges"). Code: `Outcomia.Positions`
(`MarketReserve_CreateChallenge` and the `Challenge` template).

```mermaid
flowchart LR
  Account[Challenger's account] -->|create: stake| Challenge
  Challenge -->|invitee accepts| Sets[Complete sets: one side each]
  Challenge -->|challenger cancels, any time| Account
  Challenge -->|operator expires, once trading stopped| Account
  Sets -->|resolution| Redeem[Normal redemption]
```

## Choices

| Choice | Who | What |
| --- | --- | --- |
| `MarketReserve_CreateChallenge` | The challenger | Moves the stake, price × quantity, from the challenger's account into a vault holding the challenge owns. |
| `Challenge_Accept` | The invitee | Moves the stake and the invitee's (1 − price) × quantity into the reserve and mints quantity complete sets: the challenger's side to the challenger, the other to the invitee. |
| `Challenge_Cancel` | The challenger, at any time | Returns the whole stake to the challenger's account. |
| `Challenge_Expire` | The operator, once trading stopped | The same refund. The stake always goes back to the challenger. |

Example: Alice challenges Bob, YES at 0.60 × 10. Creating moves 6 from Alice's
account into the challenge. When Bob accepts, the 6 and 4 from Bob's account
move into the reserve, Alice gets 10 YES and Bob 10 NO. If YES wins, Alice
redeems 10; if the market is invalid, each redeems 5.

Accepting, cancelling and expiring each consume the challenge, so it pays out
once. Accepted positions are ordinary lots in the market's reserve: they
redeem, merge and sell like any other. An accepted challenge is not a trade:
it creates no fill receipt, so trade history doesn't list it.

## Rules

| Rule | Value |
| --- | --- |
| Market | Protocol-root and public (no factory, no access list), Open, before its close time |
| Price | Strictly between 0 and 1, on the market's tick |
| Quantity | Positive, a multiple of the market's contract lot |
| Stake | price × quantity, aligned to the collateral's precision |
| Invitee | Any party except the challenger and the vault |
| Accounts | Each side pays from its own account; no other account, not even the operator's, can fund or receive a challenge's money |
| Fee | None |

**Expiry.** The operator expires a challenge with no proof once the market's
close time has passed. Before then it presents the market's current record
(`TradingStop`): the market itself, if it is not Open (closed or, for GameDay
live markets, paused), or its proposal, dispute or final result. The record
must belong to the challenge's market. These are the same records as
`LiveStop` for GameDay live cancellations, for any market.

**Accepting** checks that the market is the challenge's own, still Open and
before its close time, that the reserve is that market's live reserve, that
the account is the invitee's, and that the challenge's holding holds exactly
the stake.

## Authority and visibility

- **Signatories:** the operator, the vault and the challenger sign a
  challenge; the invitee observes it. The operator's signature lets the
  invitee's accept update the reserve, which the operator and vault sign.
  Creation runs on the reserve, so it has the same three signatures.
- **Who sees it:** the challenger, the invitee, the operator and the vault.
  Challenges are not in the public catalog: each wallet reads its own.
- **Disclosure:** the invitee gets the market and reserve from the operator's
  catalog. The challenge's holding and the reserve's holding are vault
  holdings, disclosed by the registry-context service, as for order escrows.

## Differences from Solana

- **Invitee:** a party only. Solana can also invite a one-time key whose
  secret travels in the link (`#k=…`). A Canton party is a hosted identity, so
  a browser cannot mint a one-time one.
- **Escrow:** the stake moves into its own vault holding. Solana moves it from
  free to locked inside the creator's ledger account; Canton accounts have no
  locked balance.
- **No challenge ID:** the contract ID identifies a challenge. Solana derives
  the account address from a creator-chosen ID.
- **No position needed:** Solana's creator must already have a position
  account in the market. Canton creates both lots on accept.
- **Expiry:** the operator, presenting a stopped record before the close time.
  On Solana anyone can cancel once trading stops; on Canton only the operator
  sees both the challenge and the challenger's account.
- **Markets:** protocol-root public markets only, as for GameDay live markets.
  Factory markets, including clubs, are excluded, like Solana's club books.
- **Rent:** no account rent to return.

## Challenge history

Accept, cancel and expire write a private `ChallengeResult` in the same transaction
as the positions or refund. The receipt references the consumed challenge, records
the exact stake and carries one disposition: `Accepted`, `Withdrawn` or `Expired`.
The challenger, invitee, operator and vault keep the same visibility as the offer.
A closure made before this package has no receipt.
