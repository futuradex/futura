What is this
This project is a decentralized exchange on Solana for trading event markets as derivatives. You can list binary events like “Team A wins,” “Rate cut by June,” “Candidate X wins,” and trade them as:

Fixed-expiry futures that cash settle to 0 or 1

Perpetuals that use funding to track the fair odds

Prices always live in the range 0 to 1. Think of the price as the market’s current probability of “YES.” If you buy at 0.42 and the event resolves YES, you make 0.58 per contract. If it resolves NO, you lose your entry price.

Everything is non-custodial. You hold your own keys. The program enforces margin, risk, and settlement on chain.

Why build this on Solana
Fast: sub-second blocks help with tight spreads and smooth liquidations

Cheap: low fees make many small funding or oracle updates possible

Composable: works with Solana wallets, token programs, and bridges

Main parts
Markets
Each market represents one binary event. Example: US_Inflation_Below_3_July.
You can have many expiries for the same event, like monthly futures.
For perps, there is no expiry. The contract uses funding to anchor the price.

Oracle
We read a probability index from outside data. In practice this is a weighted mix of:

PolyMarket orderbook implied probability with a short TWAP

Backup feeds or a safe last price if feeds disagree
We have circuit breakers when sources are too far apart. During disputes the market slows or moves to batch auctions.

Margin and Collateral
Users post USDC or another stable as collateral. The engine checks two levels:

Initial margin when you open

Maintenance margin while you hold the position
Since payoff is bounded between 0 and 1, risk math is simple. Worst case is a jump to 0 or 1.

AMM or Orderbook
The MVP uses an AMM that quotes prices in the range 0..1. It can be:

Sigmoid CFMM for smooth depth

LMSR-style if you prefer closed-form math
We may add an RFQ path later for larger trades.

Liquidations
If your margin falls below maintenance, the system first tries a soft liquidation. It trims part of your position. If you still fail, it goes to hard liquidation. We use keeper bots to help close positions quickly and fairly.

Settlement

Futures: on resolution or at expiry, positions settle to 0 or 1.

Perps: when the event resolves, positions settle to 0 or 1. Funding stops.
There is a short pre-settlement halt window to stop last-second toxic flow. Then we run a batch auction to clear final trades, and settle.

Funding (only for perps)
Every interval, the contract computes funding = k * (mark_price − oracle_price).
Longs pay shorts if mark is above the oracle. Shorts pay longs if mark is below. This keeps perps close to fair odds.

Insurance Fund
The protocol collects a slice of fees and liquidation penalties into an insurance fund. If liquidations slip during wild moves, the fund covers the gap. If the fund is too full, we can burn a small cut of fees or lower take rates.

How trading works
For Futures

Pick a market and an expiry, like Election_2026_DEC.

Choose YES or NO direction by buying or selling.

Post collateral. The app shows required margin.

If you buy at 0.35 and later close at 0.50, you make 0.15 per contract.

If you hold to resolution and the event is YES, you get paid out to 1.00. If NO, your payoff is 0.00.

For Perps

Pick a market without expiry.

Open long or short with leverage within safe limits.

Pay or receive funding each interval depending on mark minus oracle.

When the event resolves, the perp settles to 0 or 1.

Listing a new market
Create a question with clear resolution criteria

Set allowed collateral tokens and haircuts

For futures, add expiries like near and far

For perps, set the funding parameter k and min tick

Point the market to the oracle id

Publish the market id so front ends can render it

Oracle and safety rules
Read multiple sources and compute a safe probability index

If sources diverge more than a set threshold, slow trading and widen fees

If there is a dispute on the base market, freeze funding for perps and let users unwind through auctions

Keep a signed history so anyone can audit updates

Risk model in one minute
Prices live in 0..1, so the max per-contract loss is at most 1

Initial margin is a percent of notional

Maintenance margin is lower than initial to avoid churn

The engine simulates a jump to 0 and a jump to 1 and takes the worst case

If equity falls under maintenance, trigger partial close, then full close if needed

Insurance fund backstops rare gaps

Fees
Swap fee paid on each trade into the pool or makers

Funding transfers between longs and shorts for perps

Liquidation fee to keepers

Part of fees grow the insurance fund

LP experience
LPs deposit collateral into a pool

Choose neutral mode or range mode

Optional auto-hedge bot on PolyMarket to reduce drift

Earn swap fees and a share of liquidation penalties

Withdraw at any time when the pool is solvent

Calendars and spreads
Futures have term structure. You can trade the near month vs the far month

Calendar spread = long near future and short far future in one ticket

This is popular with pros because it focuses on time value, not only direction

Program architecture on Solana
Market Registry Account: metadata for each market

Pool or Orderbook Accounts: state for pricing and inventory

User Margin Account: balances, positions, and PnL

Insurance Vault: stores insurance funds

Config Accounts: fees, risk limits, oracle ids

Key instructions

create_market

add_expiry or create_perp

deposit_collateral and withdraw_collateral

open_position and close_position

liquidate

settle_market

update_oracle

collect_funding for perps

Keeper bots
We publish open-source keeper scripts that anyone can run:

Oracle pusher: posts the latest safe probability

Funding poster: triggers funding intervals for perps

Liquidation bot: closes risky accounts through auctions

Settlement bot: opens and closes the settlement window when the event resolves

More keepers means more decentralized safety.

Front end flow
Connect Phantom or other Solana wallet

Pick a market and product type

The app shows your required margin, est. liquidation, and fee

Place trade and sign

Monitor PnL, margin, and funding

Close or hold to settlement

Security notes
All math is bounded between 0 and 1

We guard against price edge cases near 0 and 1 by clipping tiny tails

We use batch auctions during news shocks and right before settlement

We will run audits before mainnet and will ship a bug bounty

Roadmap
v0

Sigmoid AMM for two futures expiries per market

Simple oracle mix with circuit breaker

Basic keeper set and liquidation auctions

Insurance fund

v1

Perpetuals with funding

Calendar spreads as first-class trades

LP vault with auto-hedge

Points for real liquidity

v2

RFQ for big orders

Cross-chain oracle adapter

On-chain analytics: funding history, insurance health, oracle drift

What this is not
Not a custodial broker

Not a centralized betting site

Not advice. You can lose money if your call is wrong. Do your own research.

Quick glossary
Binary event: outcome is YES or NO

Price: probability of YES, from 0 to 1

Future: contract that settles at a fixed time

Perp: no expiry, uses funding to track fair value

Funding: periodic payment from one side to the other

Margin: collateral to cover risk

Liquidation: forced close when margin is too low

Insurance fund: pool that covers rare shortfalls

Local dev
Anchor workspace for programs

TypeScript SDK for client calls

Docker compose for mock oracle and keepers

Example scripts:

yarn create:market

yarn trade:open

yarn keeper:oracle

yarn settle

License and disclaimer
Code is open source. Use at your own risk. This is experimental software. There is no promise of profits or returns. Check your local rules before using it.
