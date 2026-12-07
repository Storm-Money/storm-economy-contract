# Storm Money · storm-economy-contract

The Soroban smart contract behind **Storm Money: Chain Edition**. It holds the game rules and every player's state on the Stellar testnet. The [web client](https://github.com/Storm-Money/storm-money-web) writes to it, and the [backend](https://github.com/Storm-Money/storm-money-backend) indexes its events.

**Contents:** [What Storm Money is](#what-storm-money-is) · [How the repositories fit together](#how-the-repositories-fit-together) · [User workflow](#user-workflow) · [Roadmap](#roadmap) · [Contract interface](#contract-interface) · [Game rules](#game-rules) · [Deployments](#deployments) · [Build, test and deploy](#build-test-and-deploy) · [Limitations](#limitations) · [Project layout](#project-layout) · [Contributing](#contributing) · [Licence](#licence)

## What Storm Money is

Storm Money is a 20-round personal-finance game about one idea: **buy things that pay you, until what they pay covers what you spend.** You start with 10 cash and a salary of 8 per round. Expenses start at 5 and rise every 3 rounds. Each round you get two actions: buy a **stall** (+1 income per round), buy a **business** (+4 per round), or do a **side hustle** (+3 cash now). A die roll at the start of each round can bring a market dip, an emergency bill or a storm that destroys an uninsured asset. You become **Free** when your passive income covers your expenses. Your final score is passive income minus expenses at round 20. Running out of cash means bankruptcy.

**Chain Edition** runs the whole economy as a smart contract on the Stellar testnet. Every move is a real signed transaction, so anyone can replay any game from the public event log. The audience is crypto-curious players. They learn the money lesson and, along the way, what an on-chain app is: keys, signatures, fees, public state, and why on-chain randomness is hard.

| | |
|---|---|
| **Network** | Stellar **testnet** only. Test tokens, no real money. |
| **Live contract** | `CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE` ([Stellar Expert](https://stellar.expert/explorer/testnet/contract/CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE)) |
| **Leaderboard API** | https://backend-production-fb315.up.railway.app ([`/stats`](https://backend-production-fb315.up.railway.app/stats)) |
| **Play it** | Not hosted publicly yet. Run the web client locally ([storm-money-web#17](https://github.com/Storm-Money/storm-money-web/issues/17)) |
| **Success metric** | **Completion rate**: games finished ÷ games joined. On 2026-12-06 it was 1 finished out of 8 started. |

## How the repositories fit together

| Repository | What it is | Runs on |
|---|---|---|
| [storm-economy-contract](https://github.com/Storm-Money/storm-economy-contract) | The game rules and every player's state, as a Soroban smart contract written in Rust. **The source of truth.** | Stellar testnet |
| [storm-money-web](https://github.com/Storm-Money/storm-money-web) | The game client: a static page that creates a player key, signs transactions and calls the contract directly. | Any static host (none yet) |
| [storm-money-backend](https://github.com/Storm-Money/storm-money-backend) | An indexer plus a read-only API. It copies contract events into Postgres and serves the leaderboard and stats. | Railway (Node + Postgres) |

```mermaid
flowchart LR
  subgraph browser["Browser"]
    W["storm-money-web<br/>(index.html · app.js)"]
  end
  subgraph chain["Stellar testnet"]
    C["storm-economy contract<br/>(game state + rules)"]
    R["Stellar RPC"]
  end
  subgraph railway["Railway"]
    B["storm-money-backend<br/>(indexer + API)"]
    D[("Postgres")]
  end
  W -- "signed txs: join, roll_and_pay, take_action, …" --> R --> C
  W -- "get_state (read)" --> R
  C -. "contract events" .-> R
  B -- "getEvents, every 10 s" --> R
  B --> D
  W -- "GET /leaderboard, /stats" --> B
```

Three rules keep this simple:

1. **The contract is the only source of truth.** The backend is a cache of public events. If it is down or behind, gameplay still works; only the leaderboard goes stale.
2. **The web client talks to the chain directly.** There is no game server and no custody. The player's browser holds a disposable testnet key and signs its own transactions.
3. **The contract ID is the link between the repos.** It appears in three places, and they must match: `CONTRACT_ID` at the top of the web client's `app.js`, the backend's `CONTRACT_ID` environment variable, and the deployments table in the contract README. The contract has no upgrade function, so any rule change produces a new contract ID. That means updating all three, in the order set out in [storm-economy-contract#14](https://github.com/Storm-Money/storm-economy-contract/issues/14).

## User workflow

| # | The player… | What happens underneath |
|---|---|---|
| 1 | Opens the page | The web client loads the Stellar SDK and reads the leaderboard from the backend. |
| 2 | Clicks **Create your identity** | Generates an Ed25519 keypair in the browser. It is stored in `localStorage` and shown on screen on purpose. |
| 3 | Clicks **Get funded** | Friendbot sends test XLM to that address to pay transaction fees. |
| 4 | Picks a persona and name, then joins | Signed `join(player, persona)`. The persona changes real numbers on-chain; the name and avatar stay in the browser. |
| 5 | Plays a round | Signed `roll_and_pay` (die, payday, bankruptcy check), then up to two `take_action` calls. Loans, repayment and insurance are optional free actions. |
| 6 | Repeats to round 20 | The last action publishes `GameFinished` with the score. A bankrupt game ends early with score −999. |
| 7 | Checks the leaderboard | The backend has indexed the events and ranks finished games by score. |

**The known problem in this flow** is step 5: a full game takes 61 or more signed transactions, and most players stop partway. Cutting a round to a single transaction is the top roadmap item.

## Roadmap

The cross-repo tracking issue is [storm-economy-contract#14](https://github.com/Storm-Money/storm-economy-contract/issues/14). If this section and that issue disagree, the issue is right.

**Now: in review**
- CI on all three repos: contract [#12](https://github.com/Storm-Money/storm-economy-contract/pull/12), backend [#62](https://github.com/Storm-Money/storm-money-backend/pull/62), web [#13](https://github.com/Storm-Money/storm-money-web/pull/13).
- Contract **v3** ([contract#13](https://github.com/Storm-Money/storm-economy-contract/pull/13)). It adds `play_round`, which plays a whole round in one transaction, `get_config`, which reports the rule numbers, and events for joins, loans and insurance. It is already deployed on testnet at `CDRJL2JJEFNL6DZSA5HROPVSOIMLUI2374ZZSY7LATLG5YM7DBH4BUJ5`, but nothing uses it yet.
- Backend decodes v3 events ([backend#63](https://github.com/Storm-Money/storm-money-backend/pull/63)) and fixes the Railway TLS crash-loop ([backend#64](https://github.com/Storm-Money/storm-money-backend/pull/64)).
- Web: round planner ([web#14](https://github.com/Storm-Money/storm-money-web/pull/14)) and an in-game layout that keeps the next round above the fold ([web#15](https://github.com/Storm-Money/storm-money-web/pull/15)).

**Next: switch to v3 and get it in front of players**
1. Redeploy the backend from `main`. The live API is behind ([backend#65](https://github.com/Storm-Money/storm-money-backend/issues/65)).
2. Decide what happens to leaderboard history when the contract ID changes ([backend#67](https://github.com/Storm-Money/storm-money-backend/issues/67)).
3. Point the backend, then the web client, at v3. Each round becomes one signed transaction ([web#16](https://github.com/Storm-Money/storm-money-web/issues/16)).
4. Host the web client at a public URL and record it here ([web#17](https://github.com/Storm-Money/storm-money-web/issues/17)).

**After that**
- Read the rule numbers from `get_config` instead of hardcoding them in the client ([web#18](https://github.com/Storm-Money/storm-money-web/issues/18)).
- Add a browser smoke test in CI ([web#19](https://github.com/Storm-Money/storm-money-web/issues/19)).
- Stop `play_round` from failing a whole round over one unaffordable action ([contract#15](https://github.com/Storm-Money/storm-economy-contract/issues/15)).
- Turn database TLS verification back on outside Railway's private network ([backend#66](https://github.com/Storm-Money/storm-money-backend/issues/66)).

**Open decisions**
- Should the contract get an upgrade path, so a rule change stops leaving players behind on old contracts ([contract#16](https://github.com/Storm-Money/storm-economy-contract/issues/16))?

**How we judge progress:** completion rate. If one-transaction rounds and a public URL don't raise it clearly above 1 in 8, the problem is the game, not the plumbing.

## Contract interface

Every write needs the player's own signature (`player.require_auth()`). A game is one per address per contract.

| Function | Who calls it | What it does |
|---|---|---|
| `join(player, persona)` | Once per game | Creates the player's game with the chosen persona locked in. |
| `roll_and_pay(player)` | Start of every round | Rolls the event die, pays salary and passive income, charges expenses, and sells assets at half price if cash goes negative. Returns the roll. |
| `take_action(player, action)` | Up to twice per round | `BuyStall`, `BuyBusiness` or `SideHustle`. The action that uses up the round's last action moves the game to the next round, or ends the game at round 20. |
| `take_loan(player)` | Any time after the roll | +10 cash, +1 expense per round. Up to 3 loans. |
| `repay_loan(player)` | Any time after the roll | −10 cash, removes one loan. |
| `buy_insurance(player)` | Any time after the roll | +1 expense per round. Storms no longer destroy an asset. |
| `get_state(player)` | Anyone (read-only) | The full `Player` struct, including `persona`. |

**Events** (what the backend indexes): `RoundResolved` after each roll, `ActionTaken` after each action, and `GameFinished` at round 20 or on bankruptcy. On v2, `join`, loans and insurance publish no events; v3 adds them.

**Errors:** `AlreadyJoined` (1), `NotJoined` (2), `GameOver` (3), `Bankrupt` (4), `MustRollFirst` (5), `AlreadyRolled` (6), `NoActionsLeft` (7), `CantAfford` (8), `MaxLoansReached` (9), `NoLoanToRepay` (10), `AlreadyInsured` (11). Transactions that would fail are rejected during simulation, before any fee is spent.

## Game rules

The numbers are constants at the top of [`contracts/storm-economy/src/lib.rs`](contracts/storm-economy/src/lib.rs).

| Rule | Value |
|---|---|
| Rounds | 20 |
| Starting cash · salary | 10 · 8 per round |
| Expenses | 5, plus 1 every 3 rounds; +1 per loan; +1 if insured |
| Stall | Costs 8, pays +1 per round |
| Business | Costs 24, pays +4 per round |
| Side hustle | +3 cash now |
| Loan | +10 now, costs 10 to repay, maximum 3 |
| Event die (d6) | 1 **Market dip**: passive income halved this round · 2 **Emergency**: −12 cash · 3–5 **Calm** · 6 **Storm**: lose your most valuable asset unless insured |
| Free | The first round where passive income ≥ expenses |
| Final score | Passive income − expenses at round 20. Bankrupt = −999 |

| Persona | Effect, enforced on-chain |
|---|---|
| `Classic` | No changes |
| `Hustler` | Side hustle pays 5 |
| `Saver` | Expenses 1 lower every round |
| `Builder` | Stall costs 6, business costs 18 |
| `Gambler` | Side hustle pays 0 or 6 (same average, more variance) |

## Deployments

| Generation | Contract ID | Status |
|---|---|---|
| v1 | `CABDVHFVUJSNTWLHYWWSOWKIZS6OYFOSRLQNXPXI2OICFSHZCNMG4RAT` | Retired. No personas. Still on-chain for old games. |
| **v2** | `CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE` | **Live.** Used by the web client and the backend. Code on `main`. |
| v3 | `CDRJL2JJEFNL6DZSA5HROPVSOIMLUI2374ZZSY7LATLG5YM7DBH4BUJ5` | Deployed, not yet used. Code in [#13](https://github.com/Storm-Money/storm-economy-contract/pull/13). |

All three are on Stellar testnet. Wasm hash of v2: `8a3f34f05e886e3cb26a49343f0a9f7dacd7fd1571b468cea60530b96fab6c32`.

## Build, test and deploy

Requirements: Rust with the `wasm32v1-none` target, and the [Stellar CLI](https://developers.stellar.org/docs/tools/cli).

```bash
cd contracts/storm-economy
make build      # stellar contract build → target/wasm32v1-none/release/storm_economy.wasm
cargo test      # unit tests; snapshots live in test_snapshots/
```

Play a round from the terminal against the live contract:

```bash
stellar keys generate me --network testnet --fund
ME=$(stellar keys address me)
ID=CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE

stellar contract invoke --id $ID --source-account me --network testnet -- join --player "$ME" --persona Hustler
stellar contract invoke --id $ID --source-account me --network testnet -- roll_and_pay --player "$ME"
stellar contract invoke --id $ID --source-account me --network testnet -- take_action --player "$ME" --action SideHustle
stellar contract invoke --id $ID --source-account me --network testnet --send=no -- get_state --player "$ME"
```

Deploying a new generation is a **one-way door**: it creates a new contract ID and leaves existing games on the old one. Before running it, follow the cut-over order in [#14](https://github.com/Storm-Money/storm-economy-contract/issues/14).

```bash
stellar contract deploy --wasm target/wasm32v1-none/release/storm_economy.wasm --source-account <deployer> --network testnet
```

Then add the new ID to the deployments table above, and update it in the backend's `CONTRACT_ID` variable and in the web client's `app.js`.

## Limitations

- **Randomness is predictable.** `env.prng()` is seeded from ledger state, so a determined player can game the die. This is deliberate and part of the lesson. Never attach real value to this contract.
- **Many transactions per game.** v2 needs 61 or more signed transactions per game. v3's `play_round` brings that down to one per round.
- **No upgrades.** Changing a rule means deploying a new contract ID ([#16](https://github.com/Storm-Money/storm-economy-contract/issues/16)).
- **The rule numbers are duplicated.** The web client hardcodes them for its previews, so the two can drift ([storm-money-web#18](https://github.com/Storm-Money/storm-money-web/issues/18)).

## Project layout

```
Cargo.toml                      workspace
contracts/storm-economy/
  src/lib.rs                    rules, state, events, errors
  src/test.rs                   unit tests
  test_snapshots/               soroban-sdk test snapshots (checked in)
  Makefile                      build / test / fmt
docs/HISTORY.md                 build and verification log
```

## Contributing

Branch from `main` and open a pull request. `cargo test` must pass. Any change to rules or events needs a new deployment: say so in the PR, and link the backend and web changes it requires. The build and verification history is in [docs/HISTORY.md](docs/HISTORY.md).

## Licence

[Apache-2.0](LICENSE), the same as the other two Storm Money repositories.
