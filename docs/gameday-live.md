# GameDay live markets

In-play markets on one real match. Trading stops the moment something happens
on the pitch, each market's result is proposed as soon as it is known, and the
payout follows 15 minutes later. These match Solana's GameDay live markets
(outcomia `docs/gameday-live.md`), which describe the markets a match opens and
the bot that runs them. Code: `Outcomia.Live`, plus choices on `BinaryMarket`,
`OrderBook` and `ResolutionProposal`.

```mermaid
flowchart LR
  Market[Public binary market] -->|creator registers| Live[Live market]
  Live -->|pause| Paused
  Paused -->|cancel orders, then reopen| Live
  Live -->|settle| Proposal
  Paused -->|settle| Proposal
  Proposal -->|correct, before it can finalize| Proposal
  Proposal -->|operator, after at most 15 minutes| Final[FinalResolution]
```

## Who runs them

- **Live operators** (`LiveOperators`): one list per protocol lineage, at most
  64 parties, usually a match-feed bot. The operator creates it once with no
  parties, as for `DisputeSettings`. Active protocol admins add and remove
  parties (`LiveOperators_Add`, `LiveOperators_Remove`).
- **Authority** (`LiveAuthority`): every live choice takes either
  `AsAdmin roles` (an active protocol-root admin) or `AsLiveOperator cid` (a
  party on the list). Authority from another deployment is rejected.
- Nobody else can pause, reopen, settle or correct a live market.

## Registering

`Binary_RegisterLive` (the creator, while an active admin) makes a market the
live market of one fixture: the match ID in the live feed (API-Football, or
ESPN on devnet). It records the fixture and who registered it on the market.

| Rule | Value |
| --- | --- |
| Market | Protocol-root, public (no factory, no access list), Draft or Open, not live yet |
| Review delay | At most 15 minutes |
| Dispute window | The market's own window, or 15 minutes (the regular window if shorter); at most 15 minutes |
| Fallback | Must not have taken over |

Registration stores the window on the market, so `Binary_SetDisputeWindow` can't
raise it over 15 minutes later.

## Running a match

| Choice | What |
| --- | --- |
| `Binary_LivePause` | Open → Paused at once. Resting orders stay. |
| `OrderBook_CancelLive` | Once trading stops, cancel one resting order and refund its owner. |
| `OrderBook_ResumeLive` | Paused → Open, before the close time, once the book is empty. |
| `Binary_SettleLive` | Stop trading and propose the result in one step, before or after the close time. |
| `ResolutionProposal_LiveCorrect` | Replace the result before it can finalize, e.g. after a goal is ruled out. |

- **Paused** is a market status. Placing orders, filling them and splitting
  all need Open, so nothing trades while a market is paused. The factory
  standard has no pause, so its view shows Paused as Closed.
- **Cancelling** takes the market's current record as proof that trading
  stopped (`LiveStop`): the paused or closed market, or its proposal, dispute or
  final result. The record must belong to the same market and be live.
- **Reopening** needs an empty book, so nobody trades against prices set before
  the event.
- **Settling** skips the resolver's window (the close and earliest resolution
  time) but not the fallback: once the fallback is available, live settling and
  correcting stop. Evidence follows the usual rules (see
  [Resolution](resolution.md)).
- **Correcting** restarts the review delay and dispute window and increments
  the revision.

The proposal, any dispute and the final result keep the fixture (`live`).
Holders can dispute within the window as on any market. The operator
finalizes after the review delay and the window, both at most 15 minutes.

Live operators never receive funds: cancellations refund the order's owner, and
settling only stores a proposal.

## Differences from Solana

- **List, not accounts:** live operators are one list per deployment, not one
  account per key.
- **Status name:** Solana's `Frozen` is `Paused`.
- **Reopen through the book:** Canton reopens through the order book, which
  proves the book is empty. Solana checks the book in `resume_live_prediction`.
- **Two choices:** settling and correcting are separate choices, not one
  instruction with a `correction` flag.
- **Finalization:** the operator finalizes, as on every Canton market. On
  Solana anyone can.
- **Bot:** the app's GameDay bot only runs on Solana for now.
