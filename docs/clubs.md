# Market factory and clubs

Principle: **authorization lives on the ledger.** The indexer and the UI never
grant rights, and a private club is not a frontend filter.

## Market factory standard

`contracts/factory` is an interface-only package (Apache-2.0) that any Canton
operator can implement. It depends only on `daml-prim` and `daml-stdlib`, so it
never changes when an implementation upgrades.

- **Identity:**
  - `FactoryRef { operator, namespace, factoryId }` names a factory instance;
  - `MarketRef { factory, number }` names one of its markets;
  - each instance numbers its own markets, so factories never contend with each other.
- **`MarketTerms`** hold the question, 2–8 outcome labels with criteria, invalid
  criteria, evidence requirements, the rules URI and hash, collateral, cutoff,
  earliest resolution, review delay, tick and lot. Exactly `YES, NO` creates a
  binary market (`NO, YES` is rejected); any other list creates a multi-outcome market.
- **Interfaces:**

  | Interface | What it does |
  | --- | --- |
  | `MarketFactory` | `MarketFactory_Create`, which can take an optional creation proof |
  | `Market` | A view indexers read |
  | `EligibilityPolicy` | `EligibilityPolicy_Check` on entry actions (place, split, fill, create market). Its pure `excludes` method lets the operator clear orders of parties who lost access. |

  A result consumes the market, so proposals, disputes and final results
  (binary and multi-outcome) also implement `Market`: same reference, creator,
  question, outcomes, cutoff and access. Proposals and disputes report
  `ResolutionPending`; final results report `Resolved`. Each market has
  exactly one `Market` contract for its whole life.

- **Access:**
  - **Rules:** a market is `Public` or `Restricted policyRef`. Exits (cancel, merge,
    withdraw, redeem) never consult eligibility.
  - **Creation policies:** admins only, an allowlist, any enrolled party, or
    `ByPolicy` (for example, club membership).

**Outcomia's implementation.**
- **`OutcomiaMarketFactory`** (operator and vault) creates the market, its reserve and
  its book atomically. Its markets carry the `FactoryRef` in `MarketKey.scope`;
  markets from `Protocol_CreateBinary` have `None`.
- **`InviteListPolicy`** provides invite-only markets.
- **Factory admins** close, propose and correct the factory's markets.

## Clubs

| Contract | Signatories / observers | Purpose |
| --- | --- | --- |
| `ClubRegistry` | operator, vault | Numbers clubs, counts clubs per owner, holds the club rules and creator grants; `ClubRegistry_CreateClub` (a wallet with a grant) creates the club and its own factory |
| `Club` | operator, owner / members, invitees | The whole roster, invitations, market policy, listing, caps and creator track; it implements `EligibilityPolicy` |
| Club factory | operator, vault / club admins | An `OutcomiaMarketFactory` with `ByPolicy` the club; its admins stay in sync with the club, and it lists the club's unsettled markets |

- **Creator grants:** creating a club or accepting club ownership needs a grant
  for the wallet in `ClubRegistry.creators`, as on Solana.
  - **Granting:** `ClubRegistry_GrantCreator`, by any current protocol-root admin.
    It records the track the wallet qualified through (`Leaderboard`, `Official`,
    `ActiveMember`, `Forecaster`, `GraduatedMember`, `Vouched`, `Creator`,
    `Stake`, `Event`), the admin and the time. The admin checks the track's rule
    first; the ledger only records it.
  - **Revoking:** `ClubRegistry_RevokeCreator`, by any current protocol-root admin.
    It stops new clubs only: owned clubs keep running.
  - **One grant per wallet:** to change a track, revoke and grant again.
  - **Badge:** a club stores its creator's track in `Club.creatorTrack`; it stays
    when ownership moves.
- **Roles:**
  - **Owner:** manages admins and transfers ownership in two steps (nominate, then
    accept).
  - **Admins:** invite, remove members and run club markets; current admins resolve
    them.
  - **Members:** anyone except the owner may leave.
- **Joining:**
  - **Invites:** expire after 7 days, and the invitee must accept.
  - **Listed clubs:** a verified request-to-join listing also admits join requests
    (140-character note, 7 days, approved by an admin). A verified open listing lets
    anyone join with `Club_JoinOpen`.
- **Markets:** admins (or every member, by policy) create them. Each is members-only
  or public.
- **Removal:**
  - **Entry:** every fill re-checks both owners against the current `Club`, so a
    removal and a concurrent fill are ordered by the ledger.
  - **Clearing orders:** `OrderBook_CancelIneligible` (operator) clears a departed
    member's resting orders and returns their backing. Strangers can't see these
    orders, unlike on Solana.
  - **Exits:** they never need membership.
- **Why one contract:** the roster lives on one contract so members see their club
  without a disclosure service. Each change consumes the club, so changes within one
  club serialize. Limits: 256 members, 64 admins and 64 pending invitations.

## Rules and listings

These match Solana's club rules
(outcomia `docs/clubs.md`, club rules).

| Rule | Canton |
| --- | --- |
| Type | `PrivateClub` or `PublicClub`; only public clubs can be listed |
| Switching type | `Club_SetKind` (owner); the member cap follows the registry's current rules. Becoming private needs at most the private cap and drops the listing and pending join requests. Unlike Solana, no security deposit is paid or refunded. |
| Member caps | `publicMemberCap` / `privateMemberCap`, capped at 256 until membership moves to per-member contracts; every join path checks the cap |
| Admin cap | `maxClubAdmins` (owner included), checked on promotion and ownership transfer |
| Owned clubs | `ClubRegistry.owned`; creation and `ClubRegistry_AcceptOwnership` are refused at `maxOwnedClubs` |
| Creator grants | `ClubRegistry.creators`; creation and `ClubRegistry_AcceptOwnership` are refused without one |
| Rule changes | `ClubRegistry_SetRules` applies to new clubs and `Club_ApplyRules` to an existing one; lowering a cap removes nobody |
| Listing | `Club_SetListing`: request-to-join or open, a 1–32 character topic and up to 280 characters of description; any change clears verification |
| Verification | `Club_VerifyListing` by a protocol-root admin; club-scoped roles are rejected, so a club can't verify itself |
| Live markets | `OutcomiaMarketFactory.live` holds the numbers of a club factory's unsettled markets; each club market joins it at creation. Other factories keep it empty. |
| Settling | `OutcomiaFactory_SettleMarket` or `OutcomiaFactory_SettleMultiMarket` (anyone), with the market's final result and its own book. The club's fees must be withdrawn and no club penalty may be due. Unlike Solana, a market that never traded still needs a final result: resolve it, or void it once stranded. |
| Closing | `ClubRegistry_CloseClub` (owner), once no club market is live: it archives the club and frees the owner's club slot. Members keep their positions, and exits never need the club. Unlike Solana, there is no deposit to refund. |
| Fee share | See [trading](trading.md#fees) |

**Discovery:** the app's operator service discloses only verified public clubs.
Disclosure hands over the whole club contract, including the roster. Private clubs
are never disclosed. Requesters see the club only while their request is pending.

## Visibility

| Data | Who receives it |
| --- | --- |
| Club, roster, invitations | Operator, owner, admins, members and invitees |
| Club market terms and book | Eligible traders, through operator disclosure. `OrderReference` has no owner, so the book reveals prices and sizes, not who placed them. |
| Orders, positions, balances | Their owner, the vault and the operator |

Members who are removed keep any data they already received. Outcome disputes
(Solana milestone 3) are built; see [resolution](resolution.md#disputes). Club
security deposits and penalties (milestones 2 and 4) are not built on Canton yet.
A successful dispute of a club market records a penalty as due; as on Solana,
nothing collects it yet, so that market stays live and its club cannot close.
