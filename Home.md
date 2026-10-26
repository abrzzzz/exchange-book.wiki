# Understanding the Tabdeal Exchange

## A book for developers who are new to the project

Prepared: 26 October 2026  
Source revision: `43860b9eb58f6538661ed5696a3405bc72235213`  
Source checkout: `/home/tabdeal/Me/Dev/Backend/exchange`

This book explains the project from its repository documents. It starts with the product and then explains the applications and services.
The intended reader knows basic Django concepts but does not know this exchange.

The book uses short sentences and consistent terms, as required by the repository's ASD-STE100 skill.
It applies the skill's structural rules and plain-language guidance. It does not claim certification against the official ASD dictionary.

The repository contains more detail than one introduction can teach. Each chapter gives source paths for further study.
These paths are relative to the source checkout unless a link gives an absolute path.

The book describes the checked-out documents. It does not prove which features are enabled in a running production environment.
Examples explain concepts. Their amounts and prices are illustrative unless the text identifies a documented rule.

## Contents

- [Part I — Understand the system](#part-i--understand-the-system)
  - [1. What the exchange does](#1-what-the-exchange-does)
  - [2. Read the names correctly](#2-read-the-names-correctly)
  - [3. The domain language](#3-the-domain-language)
  - [4. The system map](#4-the-system-map)
- [Part II — Follow a trader and their money](#part-ii--follow-a-trader-and-their-money)
  - [5. Identity and access](#5-identity-and-access)
  - [6. Balances and the accounting interface](#6-balances-and-the-accounting-interface)
  - [7. Deposits, withdrawals, and transfers](#7-deposits-withdrawals-and-transfers)
  - [8. Spot orders and trades](#8-spot-orders-and-trades)
  - [9. Prices, charts, and live data](#9-prices-charts-and-live-data)
  - [10. Swap and TDEX](#10-swap-and-tdex)
- [Part III — Understand the trading products](#part-iii--understand-the-trading-products)
  - [11. Isolated margin](#11-isolated-margin)
  - [12. Futures in special_margin](#12-futures-in-special_margin)
  - [13. Easy margin in special_leverage](#13-easy-margin-in-special_leverage)
  - [14. Pre-market and its current limits](#14-pre-market-and-its-current-limits)
  - [15. Trading bots and portfolios](#15-trading-bots-and-portfolios)
- [Part IV — Learn the other applications](#part-iv--learn-the-other-applications)
  - [16. Staking, loans, payments, and fund tokens](#16-staking-loans-payments-and-fund-tokens)
  - [17. Campaigns, notifications, and support](#17-campaigns-notifications-and-support)
  - [18. Reports, reconciliation, and the data warehouse](#18-reports-reconciliation-and-the-data-warehouse)
  - [19. APIs and regional services](#19-apis-and-regional-services)
  - [20. Shared infrastructure and smaller directories](#20-shared-infrastructure-and-smaller-directories)
- [Part V — Understand runtime behavior](#part-v--understand-runtime-behavior)
  - [21. Background work](#21-background-work)
  - [22. External systems and side services](#22-external-systems-and-side-services)
  - [23. Databases, Redis, and consistency](#23-databases-redis-and-consistency)
  - [24. Production and deployment](#24-production-and-deployment)
- [Part VI — Use what you learned](#part-vi--use-what-you-learned)
  - [25. Four worked examples](#25-four-worked-examples)
  - [26. How to investigate behavior](#26-how-to-investigate-behavior)
  - [27. Document conflicts and open questions](#27-document-conflicts-and-open-questions)
  - [28. A learning path and review questions](#28-a-learning-path-and-review-questions)
- [Appendix A — Application directory](#appendix-a--application-directory)
- [Appendix B — Glossary](#appendix-b--glossary)
- [Appendix C — Source guide](#appendix-c--source-guide)

# Part I — Understand the system

## 1. What the exchange does

Tabdeal lets traders deposit money, buy and sell crypto assets, and withdraw money. It also provides several investment and trading products.

The main backend is a large Django monolith. A monolith contains many applications that run together in one project.
Here, each application owns part of the product. For example, `account` owns identity and `exchange` owns spot orders.

The monolith does not perform every operation alone. Separate systems match orders, manage crypto assets, and interact with blockchain networks.
Other services produce candles, calculate DEX quotes, send SMS messages, and distribute live updates.

The main products differ in what the trader exchanges:

| Product | What the trader does | Main application |
|---|---|---|
| Spot | Buys or sells an asset | `exchange` |
| Isolated margin | Trades assets with automatic borrowing | `margin` and `exchange` |
| Futures | Trades perpetual contracts | `special_margin` |
| Easy margin | Opens a simplified leveraged position | `special_leverage` |
| Swap | Converts one balance into another at a quote | `swap` |
| Pre-market | Uses a retained workflow for pre-listing agreements | `pre_market` |
| Grid bot | Gives a strategy control over allocated spot funds | `trading_bot` |

The table identifies ownership. It does not mean every listed workflow can currently complete.
Later chapters explain disabled operations, especially in pre-market, staking, and portfolios.

An exchange must connect two kinds of truth. One describes what it owes each trader. The other describes assets held outside its internal ledger.
A successful trade changes internal balances. A blockchain withdrawal also requires external asset movement.
Accounting and reconciliation connect these responsibilities.

**Sources:** `aidocs/OVERVIEW.human.md`, `aidocs/runtime_surface.ai.md`, and the application READMEs in Appendix A.

## 2. Read the names correctly

Several names look similar but identify different things.

| Name | Meaning |
|---|---|
| Exchange repository | The whole codebase |
| Main service | The principal Django deployment |
| `exchange/` | The spot and margin order application |
| `tabdeal/` | The Django project package |
| `main/` | A thin HTTP application for regional services |
| `api/` | The public API adapter |
| `plotter/` | The Main application for PnL, summaries, alerts, and chart access |
| `services/plotter/` | A separate service that produces candles and chart data |

URL names also need care. `/api/` maps to the `exchange` application. `/api/v1/` maps to the `api` application.
The frontend uses many `/api/` routes. External trading clients use the public API.

Futures use the package name `special_margin`. Their main URL prefix uses a hyphen: `/special-margin/`.
The words “special margin” therefore identify futures in this project. They do not identify ordinary isolated margin.

The directory `rbac/` contains Kubernetes access definitions. Application staff permissions live elsewhere, especially in `account/authorizations/`.
An old index describes `rbac` differently. Its directory README provides the more specific description.

These distinctions prevent a common error: selecting a directory because its name sounds relevant.
Find the owning application before tracing a workflow.

**Sources:** `exchange/README.ai.md`, `api/README.ai.md`, `main/README.ai.md`, `rbac/README.ai.md`.

## 3. The domain language

A **trader** is the exchange's user identity. Many applications refer to the `Trader` model.

A **currency** identifies an asset or internal unit. `treasury.Currency` stores currency configuration.
A currency entry does not necessarily represent a blockchain token. For example, TT is an internal reward unit.

A **market** pairs two currencies. In BTC/USDT, BTC is the base currency and USDT is the quote currency.
An order price describes how much quote currency one unit of base currency costs.

An **order** expresses an intention to buy or sell. A **trade** records a matched execution.
One order can produce several trades when different counterparties fill portions of it.

A **maker** adds an order that rests in the book. A **taker** trades against available orders.
Maker and taker commission rates can differ.

An **account credit** represents an internal balance. A **blockchain address** identifies a destination on a network.
These concepts answer different questions. A trader's USDT balance does not identify one specific blockchain address.

A **freeze** reserves balance for an operation. The trader still has a balance, but cannot spend the reserved portion elsewhere.
A freeze can protect funds for an order or a pending withdrawal.

A **position** represents exposure. A leveraged trader's position differs from the exchange's temporary exposure during market-maker hedging.
Keep the owner explicit whenever you use this word.

**PnL** means profit and loss. Unrealized PnL describes an open exposure. Realized PnL records the result of a closed portion.

**Sources:** `aidocs/OVERVIEW.human.md` sections 3, 5, 9, and 12.

## 4. The system map

Read this diagram as a conceptual map. It omits transport details that differ between products.

```text
Web interface / Android app / trading client
                    |
              Public gateway
                    |
             Main Django service
                    |
      +-------------+--------------+----------------+
      |             |              |                |
   Identity      Treasury       Trading         Product apps
   and access    and ledger     domains         and reports
                    |              |
              Accounting       Core / OMS
              interface        and futures Core
                    |              |
                MySQL          Kafka / RPC

Main and its workers also communicate with:
  TDMA -> wallet manager -> Node Handler -> blockchain networks
  Market Maker -> TDMA -> external trading venues
  Plotter / DEX quote service / SMS service
  Redis pub/sub -> Node WebSocket -> connected clients
```

The Main service accepts requests and owns many business records. Core owns matching behavior.
TDMA coordinates external crypto asset operations. The wallet manager manages addresses and transactions.
Node Handler provides blockchain interaction.

These boundaries matter during failures. A database commit does not prove that an external operation finished.
A published event does not prove that every consumer processed it.

The rest of this book explains each boundary through concrete workflows.

**Sources:** `aidocs/runtime_surface.ai.md`, `aidocs/OVERVIEW.human.md` section 25, `special_margin/README.ai.md`.

# Part II — Follow a trader and their money

## 5. Identity and access

The `account` application owns the main trader identity system. It covers registration, login, credentials, devices, restrictions, and identity verification.

The documented registration journey starts with a phone number and an OTP. OTP means one-time password.
After verification, the system creates the trader record. Identity verification then determines access to further actions.

Endpoint names can preserve old meanings. The account README states that `login_or_register/` now performs login only.
New registration uses `register/`. A name alone does not establish behavior.

The product overview describes basic and advanced identity levels. Basic verification permits trading and specified deposit and withdrawal actions.
Advanced verification permits external crypto withdrawal. Current permissions also depend on restrictions, region, and configuration.

The CAN system answers action questions. For example, a caller asks whether a trader can submit an order or withdraw crypto.
The `trader.can.<action>()` interface calculates permission from the applicable rules.
Do not treat CAN as one permanent flag stored at registration.

Three access concepts remain separate:

| Concept | Question |
|---|---|
| Authentication | Who made this request? |
| CAN and restrictions | May this trader perform this action? |
| Staff permissions | May this operator perform this admin action? |

An API access switch adds another control. `application_api` can enable or disable a view and HTTP method.
This switch does not replace trader authentication or business permissions.

**Sources:** `account/README.ai.md`, `application_api/README.ai.md`, `aidocs/OVERVIEW.human.md` section 4.

## 6. Balances and the accounting interface

`treasury.AccountCredit` stores internal balance state. Its fields include `amount`, `frozen_amount`, `borrow`, and `interest`.
The account category separates funds used by different products.

The product overview describes account dimensions such as trader, currency, genre, pair, and ownership type.
The treasury README lists a uniqueness constraint on `(trader, currency, genre, pair)`.
These descriptions serve different purposes. Use the model definition when checking an exact database constraint.

The `pair` value normally equals `-1`. Isolated margin uses the pair dimension to separate market accounts.
This is one reason a margin balance differs from an ordinary spot balance.

Consider an illustrative account with 1,000 USDT and a 200 USDT freeze.
The freeze reserves 200 USDT for an operation. The reservation prevents another operation from spending the same funds.
Exact balance checks must use the accounting interface and the relevant account rules.

The in-process `accounting` application provides the standard interface for financial operations.
It coordinates account changes, audit records, idempotency, and database locks.

**Idempotency** means that repeating the same business operation does not apply its financial effect twice.
The accounting application stores a unique identifier for a business event.
A retry must use the same identifier when it represents the same event.

`AccountCreditLog` records balance movements. `AccountCreditFreezeLog` records freeze activity.
The accounting README states that non-freeze operations create credit-log rows.
Thus, a freeze and a completed debit have different audit effects.

The standard repository rule requires financial models to use the accounting interface.
Direct balance changes can separate the balance from its audit history and break reconciliation.

Do not confuse this live application with `core_api/accounting.py`.
That module contains a retired client for an external accounting service over Thrift.
The `USE_ACCOUNTING_SERVICE` flag refers to that external path. It does not define the status of the in-process accounting application.

**Sources:** `treasury/README.ai.md`, `accounting/README.ai.md`, `core_api/README.ai.md`, `accounting/INVARIANTS.human.md`.

## 7. Deposits, withdrawals, and transfers

The `treasury` application owns the main deposit and withdrawal workflows. Banking providers handle FIAT movement. TDMA participates in crypto movement.

A deposit combines external evidence with an internal credit. The external evidence can be a bank transaction or a confirmed blockchain transaction.
The application must associate that evidence with the correct trader and operation.

For crypto deposits, network selection matters. `WalletType` describes currency and network configuration.
Temporary and permanent deposit-address models support different address lifecycles.
`CryptoDeposit` records a deposit, with uniqueness on `(trx_id, v_out)` according to the treasury README.

Blockchain confirmation requirements delay internal credit until the required network evidence exists.
The product overview states that confirmation counts depend on the network.
The exact configured value belongs to the relevant network configuration.

A withdrawal starts from an internal request but requires an external outcome.
The system checks permission, limits, destination, and available funds. It then coordinates submission and later status handling.

A provider timeout means that the local caller lacks a confirmed result.
The remote service might still finish the operation. A timeout alone does not justify a refund or a second payment.
Each provider's workflow defines how inquiry and retry resolve this uncertainty.

Internal transfers can change liabilities without moving assets on a blockchain.
The current treasury README describes Tabdeal Pay transfers through the accounting interface.
It records a pending accounting state before the ledger operation and later settles uncertain outcomes.

The overview contains older claims about transfer availability and numeric limits.
The current code documents configurable limits, withdrawal tiers, and additional transfer workflows.
Treat old amounts as context until the current configuration and path confirm them.

**Sources:** `treasury/README.ai.md`, `treasury/INVARIANTS.human.md`, `aidocs/INVARIANTS.human.md` section 24.

## 8. Spot orders and trades

The `exchange` application owns markets, orders, trades, stop orders, and OCO orders.
It also connects these records to accounting, Core events, commissions, and downstream updates.

The central spot lifecycle is:

1. A request reaches an order endpoint.
2. The application checks trader permission and market rules.
3. The application reserves the required funds.
4. The application sends the order toward Core through the documented transport path.
5. Core matches the order against its book.
6. Core publishes execution events through Kafka.
7. Exchange consumers process those events and apply the corresponding local effects.

The overview explicitly places the balance freeze before the Kafka send.
This ordering prevents an accepted order from using funds that remain available for another action.

A limit order sets an amount and price. A market order requests execution against available liquidity.
A stop order waits for a trigger before it activates. A stop-limit order becomes a limit order after activation.
An OCO order links two alternatives so one cancels the other under its rules.

The overview describes GTC orders and excludes IOC, FOK, hidden orders, and iceberg orders.
GTC means good till cancelled. Preserve this product distinction when comparing the API with another exchange.

For an illustrative 1 BTC buy order, Core might match 0.4 BTC first and 0.6 BTC later.
The order represents the full request. The two trades represent the executions.
The application must account for fills, fees, and any remaining reservation correctly.

Cancellation also crosses a boundary. A local cancellation request and a confirmed Core cancellation are different events.
The repository contains consistency checkers and conflict records because these states can disagree during delays or failures.

Market Maker provides liquidity and manages its own exchange exposure.
Its orders participate in matching alongside trader orders. External hedging uses TDMA.
The Django repository also contains market-maker integration and operational code.

**Sources:** `exchange/README.ai.md`, `exchange/INVARIANTS.human.md`, `aidocs/OVERVIEW.human.md` sections 9, 10, 12, and 29.

## 9. Prices, charts, and live data

Different prices answer different questions.

| Price | Meaning in the product overview |
|---|---|
| Last price | Price of the most recent trade in a market |
| Index price | External reference derived from exchange prices |
| Market price | Proposed EMA-derived price, described as not yet launched in the overview |
| Mark price | Selected reference for liquidation |

EMA means exponential moving average. Do not assume that an overview's proposed calculation runs in production.
The overview states that all markets used index price as mark price when that document was prepared.
The exact trigger source can differ by product and configuration.

The Main `plotter` application provides market summaries, PnL records, and price alerts.
It also proxies chart requests to the separate Plotter service.

The Plotter service creates candles. A candle summarizes trades over a time interval through price and volume values.
The service produces one-minute candles and aggregates larger intervals.
It also computes market information and other chart-related results.

Live delivery follows another path. Producers publish websocket messages through Redis pub/sub.
The Node WebSocket service distributes those messages to subscribed clients.

The current service README identifies Node WebSocket as the live plane.
Older Django Channels consumers remain in the repository. Their presence does not prove that production clients use that serving path.

A chart, a live depth feed, and an execution record serve different purposes.
When one looks stale, investigate its producer and transport before assuming that trading itself stopped.

**Sources:** `plotter/README.ai.md`, `services/plotter/README.ai.md`, `services/node-websocket/README.ai.md`, `aidocs/settings_flags.ai.md`.

## 10. Swap and TDEX

The `swap` application converts balances through a quote workflow.
A trader requests a conversion from one currency to another. A market-maker oracle participates in pricing and execution.
Here, **oracle** means the designated counterparty and pricing role described by the swap application.

The product overview describes an exact-price promise for ordinary swap.
If the exchange cannot honor the quoted result, the request must fail under the product rules.
Do not extend that promise to every related external workflow.

The application supports several purposes:

- Ordinary currency conversion.
- Dust conversion, which combines small balances.
- DEX conversion through TDMA.
- TT reward conversion.
- Liquidation conversion for margin.
- Internal conversions for delisting, funds, and other products.

TDEX gives traders access to assets available through decentralized exchanges.
The platform still holds the trader's assets. The overview does not describe a connection to the trader's external wallet.

The DEX side service calculates quotes from liquidity-pool state.
It does not execute trades or hold balances. The execution path uses other systems, including TDMA.
An available quote therefore does not prove that external execution will succeed.

Swap connects many applications because several products need conversion without owning a separate spot book.
This makes a swap change relevant to liquidation, delisting, funds, and other callers.

**Sources:** `swap/README.ai.md`, `services/dexservice/README.ai.md`, `aidocs/OVERVIEW.human.md` sections 8 and 13.

# Part III — Understand the trading products

## 11. Isolated margin

The `margin` application adds borrowing and risk management to spot trading.
The product overview describes isolated margin as the supported ordinary margin product.
Each market's account isolates collateral and debt from other market accounts.

The trader places an order. The system borrows behind the operation when needed.
The trader does not receive a general borrowing action that permits withdrawal of the borrowed asset.
Automatic repayment handles debt as the position lifecycle progresses.

Consider a conceptual short position. A trader supplies collateral, borrows BTC, and sells BTC.
The trader later buys BTC to repay the debt. A lower repurchase price can produce a gain before fees and interest.
A higher repurchase price can produce a loss.

Interest accrues hourly under the documented product rules. Risk checks compare collateral value and debt.
The overview gives this risk-ratio formula:

```text
risk ratio = (collateral + borrowed amount) / borrowed amount
```

The overview displays `999` when borrowed amount equals zero.
A lower ratio indicates greater liquidation risk. This direction is easy to misunderstand from the name alone.

The overview identifies `1.05` as the global liquidation threshold.
The margin README describes a `liquidation_bar` on market configuration.
Do not infer that these descriptions permit arbitrary product thresholds. Check the configuration and invariants for the specific path.

Liquidation closes the exposure and uses conversion and insurance-fund flows.
The overview describes full liquidation rather than partial liquidation for ordinary margin.
Its insurance fund receives the documented liquidation commission and absorbs relevant gains or losses.

The code retains `TraderCrossMargin` infrastructure. The product overview says ordinary cross margin is unsupported.
Retained classes alone do not establish a live product. Confirm route access and operator configuration before relying on them.

**Sources:** `margin/README.ai.md`, `aidocs/OVERVIEW.human.md` sections 3.6, 6, and 30, `aidocs/INVARIANTS.human.md`.

## 12. Futures in special_margin

`special_margin` implements perpetual futures. A perpetual contract has no scheduled expiry.
The documented futures product uses cross margin. Account-level collateral supports the relevant positions together.

This differs from isolated margin. Ordinary margin borrows assets for spot trading.
Futures maintain contract exposure through their own Core, models, and event flow.

The application stores futures markets, orders, trades, positions, transfers, triggers, liquidation records, and ADL records.
`TraderSpecialMarginCredit` provides a separate futures credit table.
Do not assume that the main `AccountCredit` row alone represents all futures state.

The specific application README describes two communication mechanisms:

1. State-changing requests reach futures Core through synchronous Thrift calls.
2. Core effects arrive through the futures Kafka deployment on `API_RESULTS`.

Separate consumers persist effects and publish live updates.
The API accepts actions, Core processes them, and consumers maintain local representations of resulting state.
Those stages can complete at different times.

This description is more specific than the overview's incomplete futures lifecycle.
Do not replace it with the spot order's Kafka submission sequence.

The overview distinguishes unrealized and realized PnL.
Closing part of a position realizes the corresponding portion under the documented rules.
Liquidation operates at account level because the product uses cross margin.

ADL means auto-deleveraging. The repository contains ADL-related models and workflows.
This introduction does not invent a complete ADL algorithm from those names.

Funding remains an open topic in the overview and invariant register.
A funding model or field does not prove that periodic funding payments run.

**Sources:** `special_margin/README.ai.md`, `api/README.ai.md`, `aidocs/OVERVIEW.human.md` section 7, `aidocs/INVARIANTS.human.md`.

## 13. Easy margin in special_leverage

`special_leverage` provides a simplified leveraged position product. The documentation also calls it easy margin.
It differs from both isolated margin and the full futures application.

Its markets use USDT as the quote currency. Its execution variants determine how the exchange offsets the exposure.

| Variant | Exposure treatment |
|---|---|
| Fully hedged | Routes the corresponding exposure externally through TDMA |
| Partially hedged | Routes part externally and uses an internal counterparty for the rest |
| Non-hedged | Uses a designated internal counterparty |
| Oil non-hedge | Uses a separate variant for the documented commodity-family markets |

The internal counterparty means that the exchange can retain exposure.
A risk-management cursor monitors the imbalance and can force hedging under its rules.
This responsibility differs from simply submitting a trader's spot order to a book.

The overview gives only a short description of this product.
The application README documents executors, accounting checks, risk management, and insurance behavior.
Use that detailed source when investigating execution.

Some easy-margin behavior also exists in `margin` and `exchange` integration tasks.
The product label alone cannot identify the full path. Start from the endpoint and follow its selected service or executor.

**Sources:** `special_leverage/README.ai.md`, `margin/README.ai.md`, `exchange/README.ai.md`.

## 14. Pre-market and its current limits

Pre-market deserves separate treatment because its retained routes can suggest more functionality than the current code provides.

The `pre_market` application contains a pre-listing, OTC-style workflow.
OTC means over the counter. Here, a maker offers a fixed agreement and a taker explicitly accepts it.
The historical example is the HMSTR/IRT market.

It has no continuous matcher, OMS publication, Kafka flow, Celery tasks, or websocket consumers of its own.
New orders do not automatically cross against existing orders.
A validation rule directs a trader toward the explicit take operation when an order could take an existing offer.

The principal models are:

| Model | Responsibility |
|---|---|
| `PreMarket` | Market rules, rates, limits, and settlement times |
| `PreOrder` | Maker offer |
| `PreOrderTake` | One taker's acceptance of an offer |
| `PreTrade` | Agreement that would require settlement |
| `PreTradeAction` | Terminal action record for an agreement |

The retained maker states include `Initial`, `Active`, `Filled`, `Canceled`, and `Error`.
The retained trade states include `Active`, `Settled`, `Liquidated`, and `Canceled`.
These states describe stored records and intended transitions. They do not prove that current operations can reach every state.

The decisive current limit is explicit in the model code:

- `BasePreOrder._transfer` raises `NotImplementedError`.
- `BasePreOrder._rollback_transfer` raises `NotImplementedError`.
- `PreTrade.settle` raises `NotImplementedError`.
- `PreTrade.liquidate` raises `NotImplementedError`.

Submission, acceptance, cancellation, settlement, and liquidation cannot complete their money-moving stages through these methods.
Historical balances remain under `AccountGenre.PreMarket`, whose value is `8`.
Existing records remain useful for historical access and compatibility.

Read-only endpoints list markets, orders, trades, and historical prices.
The retained `PUT /pre_market/user_pre_order/` means “take an order.” It does not mean “edit an order.”
The seller settlement route also remains, but its settlement method is disabled.

Operator helpers contain fixed HMSTR dates and symbols.
The README does not identify an automatic scheduler for these lifecycle helpers.
Treat them as historical operator workflows, not a generic launch system for another token.

The application has additional historical coupling:

- Treasury's manual transaction history specifically checks HMSTR/IRT.
- CRM endpoints expose pre-market records.
- A copied rate field contains a documented snapshot mismatch.
- Historical tests are module-skipped pending accounting migration.

Restoration would require more than removing an exception.
The invariant checklist requires accounting-interface migration, correct locking, stable event identifiers, and confirmed settlement economics.

**Sources:** `pre_market/README.ai.md`, `pre_market/INVARIANTS.human.md`, `pre_market/models.py` methods named above.

## 15. Trading bots and portfolios

The `trading_bot` application gives a strategy control over allocated spot funds.
Its implemented product is the spot grid bot.

A grid divides a price range into levels. Buy orders sit below the current price and sell orders sit above it.
After a buy fills, the bot places a sell one step higher.
After a sell fills, the bot places a buy one step lower.

The bot creates order requests and delegates execution to the `exchange` application's order tasks.
It does not own another matching engine. Trigger checks and fills connect it to the ordinary order lifecycle.

Two grid generations remain in the code. The README describes different reservation behavior in V2.
The DCA enum value has no implementing bot subclass in the documented application.
An enum member alone does not establish a supported strategy.

Portfolios live in `exchange`, rather than in a separate portfolio application.
They describe curated currency baskets and subscription workflows.
Several endpoint and executor generations remain.

The current portfolio funding and return methods raise `NotImplementedError`.
Routes that need those transfers cannot complete through the retained accounting stubs.
Read-only structures and old records should not be mistaken for a working subscription product.

**Sources:** `trading_bot/README.ai.md`, `exchange/README.ai.md`, `exchange/INVARIANTS.human.md`.

# Part IV — Learn the other applications

## 16. Staking, loans, payments, and fund tokens

These applications share a financial theme but implement different workflows.

### Staking

The `staking` application contains crypto staking and a Farabi fund-broker integration.
Crypto plan enrollment and principal return currently raise `NotImplementedError` pending accounting migration.
Reward events can still credit the staking account. The later return to Main cannot complete through the disabled method.

The Farabi path relays identity and fund-order requests to the provider.
Its README states that this path does not change `account_credit`.
A “coming soon” subscription model is another separate concern.

### Banking

The `banking` application contains crypto-collateralized loan integration with Vency.
New public loan creation is disabled in the documented endpoints.
Existing loan servicing, provider status checks, and specified payment workflows remain.

Banking also stores bank statement snapshots and Proof-of-Reserve data structures.
Its raw layer stores external financial responses for later processing.
The README describes an IRT event schema whose population belongs to further work.
Do not infer that a declared schema already has an active producer.

### Payment services

`payment_services` lets a verified trader buy mobile airtime or internet packages with IRT.
The documented provider is Eniac.

The workflow reserves funds before the provider call.
A confirmed success finalizes the debit and settlement allocation.
A confirmed failure reverses the reservation under the workflow's rules.
Periodic tasks handle stale and uncertain transactions.

This is a useful example of an operation that needs more than an HTTP response.
The application must connect the provider result with exactly one financial result.

### Investment fund

`investment_fund` supports exchange-issued fund tokens through IRT swaps.
The documented instance is FGC. Pricing can use manual, compounded-rate, or asset-derived strategies.

A designated oracle account acts as counterparty.
Position events and snapshots track its holdings and PnL.
These tokens do not use an order book in this product.
The described mint and redeem events are internal ledger events, rather than blockchain minting.

**Sources:** `staking/README.ai.md`, `banking/README.ai.md`, `payment_services/README.ai.md`, `investment_fund/README.ai.md`.

## 17. Campaigns, notifications, and support

The `festival` application contains campaigns, loyalty programs, lotteries, and referral promotions.
It is a collection of campaign-specific workflows. Different campaigns can use different reward mechanisms.

Some campaigns transfer a reward from a designated account.
Others change a commission level or run a lottery at a scheduled time.
An old campaign model can remain long after its campaign ends.

Ordinary referral identity data belongs mainly to `account`.
Trade referral payouts also involve `exchange` and accounting.
Campaigns consume those structures rather than replacing them.

Notifications span several directories. `account` owns in-app notification records and related delivery behavior.
`messenger` owns bulk broadcasts, SMS provider configuration, templates, and OTP delivery audit records.
The SMS side service provides a separate provider-facing transport.

The `support` application stores forms for operational follow-up.
Examples include missing deposits, withdrawal inquiries, identity-verification requests, and bug reports.
Operators process these records through Django admin.

Support does not own the principal ledger.
Its actions can call treasury helpers to resolve a financial issue.
Therefore, an operator action can have financial consequences even when its entry point looks like a support form.

The overview and detailed README disagree about execution notifications.
The `exchange` README describes a notification task on full execution.
Check the concrete task and region before promising that all traders receive a particular message.

**Sources:** `festival/README.ai.md`, `account/README.ai.md`, `messenger/README.ai.md`, `support/README.ai.md`, `exchange/README.ai.md`.

## 18. Reports, reconciliation, and the data warehouse

Three responsibilities need separate names.

| Responsibility | Main owner | Purpose |
|---|---|---|
| Online financial changes | `accounting` | Applies the financial event with its audit effects |
| Reconciliation | `financial_accounting` | Detects disagreement between balances, logs, and business evidence |
| Analytical extraction | `datawarehouse` | Copies operational data into ClickHouse for reporting |

Reconciliation asks whether recorded balances agree with the events that should explain them.
It also compares local records with provider history.
An external transaction without a corresponding local record requires investigation.

`financial_accounting` maintains inconsistency records, balance sheets, and liability-change reports.
It also reconciles market-maker position events.
Most models use the default database. The README identifies `PositionEventReconcileInconsistency` on a separate database alias.

Some admin resolution methods can change account credit under locks.
Thus, the application mainly detects and reports, but specific repair actions perform financial writes.
Do not interpret “offline reconciliation” as “incapable of changing money.”

The `analytics` application stores operational reports and other product-related information.
It also contains survey, fraud, engagement, and monitoring concerns.
Its data can use the default database or the dedicated `analytics` alias.

The data warehouse is downstream of operational MySQL.
Scheduled extraction walks source records, transforms them, and writes ClickHouse data.
The README also describes a Kafka extraction path whose in-repository producer appears dormant.

A warehouse row is an analytical copy. It does not authorize a balance change.
Extraction delay also means that a report can lag behind a newly completed operation.

`documenter` publishes specified accounting vouchers to Business Central Accounting.
`metabase_report` stores a small local catalog of Metabase questions.
These applications support reporting but serve different interfaces.

**Sources:** `financial_accounting/README.ai.md`, `analytics/README.ai.md`, `datawarehouse/README.ai.md`, `documenter/README.ai.md`, `metabase_report/README.ai.md`.

## 19. APIs and regional services

The project has several HTTP surfaces.

| Surface | Main owner | Typical caller |
|---|---|---|
| `/api/` | `exchange` | Frontend and market-maker integrations |
| `/api/v1/` | `api` | External trading clients |
| `/fapi/` | `api` with futures domain calls | Futures API clients, subject to activation |
| Integration routes | `application_api` | Internal services and partners |
| `/main/argo/...` | `main` and regional services | Argo clients |

The `api` application translates Binance-shaped requests into domain operations.
It implements API-key authentication, signatures, rate limiting, and its response format.
Domain behavior still belongs to applications such as `exchange`, `margin`, and `special_margin`.

`application_api` groups partner-specific integrations.
It also owns `APIAccess` and `api_access_required`, which other applications use to gate endpoints.
The settings guide documents a fail-open timeout behavior for this switch's Redis lookup.
That is a specific operational limit, not a replacement for authentication.

Regional work introduces `main` and `user_profile`.
`main` parses requests and formats responses. `user_profile` supplies region-aware identity and access services.

The current README describes Argo wallet authentication with EIP-712 signatures.
It also describes delegated agents, replay protection, and region-specific CAN checks.
Some shared interfaces and Iran regional implementations remain scaffolding.

The Argo HTTP surface includes wallet authentication and perpetual read endpoints.
The deployment guide describes its own write and read releases within the wider system.
This is more specific than the older overview's one-country description.

`region_convertor` supplies older region-dependent constants and predicates.
Do not assume that it and `user_profile` expose the same regional contract.

**Sources:** `api/README.ai.md`, `application_api/README.ai.md`, `main/README.ai.md`, `user_profile/README.ai.md`, `region_convertor/README.ai.md`.

## 20. Shared infrastructure and smaller directories

`tabdeal` contains project configuration. Its important files include settings, root URLs, database routing, Celery configuration, and server entry points.
It connects the applications rather than owning their trading rules.

`utils` supplies shared model bases, enums, errors, logging, authentication helpers, and operational utilities.
A small change here can affect many applications because imports are widespread.

`request_client` wraps outbound HTTP requests and supplies a default timeout.
Its existence does not justify assuming that every integration uses it correctly.
Check the actual call when investigating a provider hang.

`core_api` supplies transport to Core and the retired external accounting interface.
The caller still owns the business event, retry meaning, and reconciliation rules.

`thrift_classes` contains generated protocol bindings.
These files describe external interface shapes. They do not explain the full business lifecycle by themselves.

`wallet` contains an older direct Bitcoin RPC path.
Its README describes a disabled periodic driver and a no-op check method.
It is not the external TMWM system used to explain current wallet management.

`database_scripts` contains operational database helpers.
`immediate_job_files` contains historical and one-time operational scripts.
`stress_tests` contains load probes. `tests` contains root-level integration tests.
`templates`, `docs`, and `nginx` support presentation, developer references, and request routing.

**Sources:** the corresponding directory READMEs, especially `wallet/README.ai.md` and `core_api/README.ai.md`.

# Part V — Understand runtime behavior

## 21. Background work

An HTTP request is only one entry point. Tasks, consumers, periodic jobs, and operator actions also change system state.

Celery runs background tasks. Redis provides broker and result-backend functions in the documented setup.
The central Celery file lists queues such as `default`, `msg_tasks`, and `order_tasks`.

Those names are not a complete list of active queues.
Tasks and Helm worker configurations also identify queues such as `trades_tasks`, websocket queues, and the scheduled queue.
A task can wait indefinitely if no worker consumes its selected queue.

`scheduled_task` registers periodic work through Celery beat.
Its task groups cover different time intervals. Execution records capture duration and success.
Most wrappers delegate domain work to another application.

The `Script` model supports one-time operational routines with persisted run logs and admin execution.
The repository requires this mechanism for new one-time operational scripts.
An operator can run a registered script inline or enqueue it.

Kafka serves different event boundaries, including spot Core events and futures Core effects.
Do not assume that every business event uses Kafka.
Some workflows use HTTP, Thrift, Redis pub/sub, or database-backed scheduling instead.

Root-level processes also matter. They include consumers, consistency checkers, price fetchers, and live-data producers.
An application import graph will not reveal every operational dependency.

The runtime index identifies the old `crontab/` tree and shell cron scaffolding as retired.
The `cronjobs/tasks.py` module remains relevant to Celery work.
Older directory prose can still describe historical cron containers, so verify the current deployment before claiming a script runs.

**Sources:** `scheduled_task/README.ai.md`, `cronjobs/README.ai.md`, `crontab/README.ai.md`, `aidocs/async_flows.ai.md`, `aidocs/runtime_surface.ai.md`.

## 22. External systems and side services

External systems own important parts of execution.

| System | Documented responsibility |
|---|---|
| Spot Core / OMS | Maintains the spot order book and matches orders |
| Futures Core | Processes futures actions and publishes effects |
| Market Maker | Provides liquidity and manages exchange exposure |
| TDMA | Coordinates and authorizes crypto asset operations |
| TMWM | Manages wallet addresses and transactions |
| Node Handler | Provides blockchain interaction |
| Price Service | Computes reference prices |

TMWM uses Node Handler rather than interacting directly with blockchain networks in the architecture overview.
Market Maker uses TDMA for external hedging.
These roles explain why Main cannot establish every outcome from its own database alone.

Repository side services have narrower responsibilities:

| Directory | Responsibility |
|---|---|
| `services/plotter` | Candles, chart data, market summaries, and related calculations |
| `services/dexservice` | DEX liquidity-pool quotes |
| `services/sms_server` | Provider-facing SMS gateway |
| `services/node-websocket` | Live message distribution from Redis pub/sub |
| `services/tcaptcha` | Behavioral bot detection and challenge tokens |
| `stb` | Separate Telegram bot project |

The detailed SMS README describes a small FastAPI gateway for Atieh and Mediana.
The wider codebase also contains other SMS provider clients and configuration.
Do not assign the entire SMS provider catalog to this small service.

The Telegram project includes a referral and reward bot plus an auxiliary button-injection bot.
It uses its own Django project and database. It differs from trader grid bots in `trading_bot`.

The captcha service also has its own Django project and data stores.
Its integration is HTTP-based. It does not hold financial balances.

**Sources:** `aidocs/OVERVIEW.human.md` section 25 and the service READMEs listed in the table.

## 23. Databases, Redis, and consistency

MySQL stores operational records. The documented architecture has a writable master and asynchronous read replicas.
The database router and model aliases influence where a query runs.

Asynchronous replication creates a delay between a master write and a replica read.
A request can successfully create a record while a subsequent replica query still cannot see it.
This matters for login, financial decisions, and any operation that immediately depends on a write.

The repository uses additional aliases for selected workloads.
Examples include analytics data and particular reconciliation records.
Check each model instead of assigning every model in one application to the same database.

The live in-process accounting service writes treasury balance tables through lazy model proxies.
The name `accounting` does not imply that all live ledger records use a separate accounting database.

Redis has several roles:

- Cache storage for market and application data.
- Celery broker and result storage.
- Rate-limit and other operational state.
- Live websocket pub/sub.
- Specialized state for selected financial and Core integrations.

Different roles can use different Redis instances or databases.
A Redis restart can therefore affect more than cached page speed.

Pub/sub distributes messages to current subscribers. It does not provide the durable history of a ledger.
Likewise, an HTTP success, a Core effect, a database projection, and a live client update can occur at different times.

The documents do not define one complete consistency guarantee across Main, Core, TDMA, and all consumers.
Use the specific workflow's identifiers, locks, states, and recovery path when reasoning about correctness.

**Sources:** `tabdeal/README.ai.md`, `accounting/README.ai.md`, `aidocs/deployment_topology.ai.md`, `services/node-websocket/README.ai.md`.

## 24. Production and deployment

The deployment guide describes Kubernetes and Helm as the production platform.
Images and values select which command a release runs.
The same Main codebase supports web workers, Celery workers, consumers, and specialized processes.

The current public gateway inside this repository's topology is `master-nginx`.
It runs as a NodePort DaemonSet.
The guide marks `backend-reverse-proxy` as non-operational.

Main HTTP serving uses Gunicorn with `tabdeal.wsgi` in the documented production path.
The old Uvicorn websocket release is superseded.
Node WebSocket serves the current live-data plane.

The repository does not establish the complete public path before `master-nginx`.
The overview's CDN and WAF description provides product-level context.
It does not replace the deployment guide's boundary around externally defined infrastructure.

The branch and release process separates source review from image creation:

1. Ordinary changes target `master`.
2. Test CI checks the relevant change under its configured rules.
3. A deployer advances the appropriate deployment branch.
4. Deployment-branch CI builds and publishes images.
5. A separate deployment action applies releases through the documented tooling.

Production image creation uses `deploy-master`. Deployment sources still live on `master`.
Image creation does not itself mean Helm deployed the result.
Some release domains require explicit deployment and are outside `deploy all`.

Sentry, Elastic APM, logs, metrics, and periodic checks support operations.
Socket timeouts and health checks also matter.
The settings guide explains that Celery Redis timeouts prevent silent connection failures from producing unbounded waits.

**Sources:** `aidocs/deployment_topology.ai.md`, `aidocs/runtime_surface.ai.md`, `aidocs/settings_flags.ai.md`.

# Part VI — Use what you learned

## 25. Four worked examples

### Example A: A trader buys spot BTC

Assume that a verified trader has enough available USDT. The trader submits a limit buy for BTC.

The request enters through a frontend or public API adapter.
The order domain checks access and market rules. Accounting reserves the required funds.
The order reaches Core, which can match it immediately or retain an unmatched portion.

When Core reports a trade, consumers apply the local execution effects.
The resulting records connect the order, trade, commission, and balance changes.
Other producers update derived data and live feeds through their own paths.

If the frontend shows an old order status, that alone does not prove that the trade failed.
The display, consumer, and execution stages need separate evidence.

### Example B: A mobile top-up times out

Assume that the trader confirms a top-up purchase. The application reserves the IRT amount and calls the provider.
The connection times out before the application receives a result.

Two outcomes remain possible: the provider processed the purchase, or it did not.
The local system needs the provider's status and transaction identifier to settle the request safely.
Its periodic recovery tasks handle the documented uncertain states.

An immediate refund followed by a provider success could give the product away.
A second provider request with a new identity could buy the product twice.
This example explains why timeout handling belongs to the business workflow.

### Example C: A futures order appears late

Assume that a futures request reaches Core through Thrift.
Core's subsequent Kafka effect updates the local state through a consumer.
Another consumer contributes the live update.

A delay between these stages can produce a temporarily old local view.
Investigate the request result, effect processing, and live publisher separately.
The spot order submission sequence cannot explain this path completely.

### Example D: A reader tries the pre-market route

Assume that a reader finds the pre-market submission endpoint and expects a working launch market.
The route still parses requests and reaches retained domain logic.
Its collateral method raises `NotImplementedError`.

The reader can study historical records and the intended model relationships.
The reader cannot complete the current collateral and settlement workflow through those stubs.
This example shows why a route list needs a lifecycle explanation.

**Sources:** `exchange/README.ai.md`, `payment_services/README.ai.md`, `special_margin/README.ai.md`, `pre_market/README.ai.md`.

## 26. How to investigate behavior

Start with one concrete question. For example, ask which application settles a particular withdrawal result.
A broad search for “transaction” will mix unrelated products.

Use this reading sequence:

1. Identify the endpoint or process entry point.
2. Read the owning directory's `README.ai.md`.
3. Read its `INVARIANTS.human.md` checklist when present.
4. Follow the called model, service, or executor.
5. Identify database changes and external messages.
6. Find the callback, consumer, or scheduled recovery path.
7. Read the relevant tests and known issues.

For a financial operation, record four identities: the local request, the ledger event, the remote operation, and the resulting execution event.
One identifier may connect several of them, but do not assume that it does.

For a background task, check the selected queue and worker configuration.
For a live feed, check the producer and Redis publication path.
For a stale read, check the model's database alias and replication delay.

The repository recommends LSP for resolvable Python symbols, text search for strings, and structural search for syntax patterns.
Django's dynamic references can require text confirmation even when symbol tools find no reference.

Human-owned and legacy documents have editing restrictions.
Their value as sources does not grant permission to change them.
The repository's standards also define required reading before Python, implementation planning, tests, migrations, and deployment changes.

This chapter explains a reading method. It does not propose an implementation change.

**Sources:** `CLAUDE.md` and the instructions supplied for this repository, `aidocs/code_review_playbook.ai.md`, `aidocs/test_selection.ai.md`.

## 27. Document conflicts and open questions

The overview provides product context. Detailed READMEs often describe later code or narrower behavior.
The following distinctions prevent incorrect conclusions.

| Topic | Conflict or limit | Reading rule |
|---|---|---|
| Futures transport | Overview describes a broad Kafka flow and leaves lifecycle details incomplete | Use the futures README's Thrift actions and Kafka effects |
| Accounting | Older prose mixes conditional external accounting with the live local application | Separate `accounting` from retired `core_api/accounting.py` |
| Websockets | Django consumers remain in older maps | Use the Node WebSocket and deployment guides for current serving |
| Wallets | `wallet/` sounds like current wallet management | Read its legacy Bitcoin status and distinguish external TMWM |
| RBAC | Older app index suggests application permissions | The directory contains Kubernetes access configuration |
| Pre-market | Routes and state models remain | Financial methods are disabled |
| Staking and portfolios | Product structures remain | Specific principal and funding operations are disabled |
| Futures API | Overview says it is unavailable | `/fapi/` exists, with activation-dependent access |
| Transfers | Overview excludes FIAT internal transfer | Treasury documents newer Tabdeal Pay transfer behavior |
| Notifications | Overview excludes execution notifications | Exchange documents a full-execution notification task |
| Regions | Overview describes one-country operation | Regional READMEs describe Argo surfaces and incomplete scaffolding |
| Cron | Historical directory prose describes containers and schedules | Current runtime index identifies retired scaffolding |

**Unclear from code:** the documents do not provide one complete consistency and recovery contract across all external systems.

**Unclear from code:** the overview does not establish a final canonical leverage definition for every product.

**Unclear from code:** the sources do not establish that periodic futures funding payments run in the deployed product.

**Unclear from code:** retained ordinary cross-margin infrastructure does not establish production availability.

**Unclear from code:** documented schemas and enum values do not establish live producers or supported products.

The phrase “Unclear from code” follows the repository convention.
Here, it identifies a question that this document review did not establish. It does not assert that no answer exists elsewhere.

**Sources:** the READMEs cited in preceding chapters, `aidocs/OVERVIEW.human.md` sections 38–39, `aidocs/INVARIANTS.human.md`.

## 28. A learning path and review questions

Read the book in three passes if the project is new to you.

**First pass:** Read Chapters 1–8 and the glossary. Explain identity, balances, orders, and trades in your own words.

**Second pass:** Read Chapters 9–19. Compare the products and identify each application's owner.

**Third pass:** Read Chapters 20–27. Follow one request across tasks, databases, external systems, and recovery.

Use these questions to check your understanding:

1. Why can a trader's internal USDT balance differ from the amount held at one blockchain address?
2. Which application owns spot orders, and which system matches them?
3. Why does the order path reserve funds before submission?
4. What distinguishes an order from a trade?
5. Why must a retry preserve the same financial event identifier?
6. Why does a provider timeout leave an uncertain outcome?
7. How do isolated margin, futures, and easy margin differ?
8. Why does a futures request need both RPC and effect processing in its explanation?
9. Which pre-market operations currently stop at disabled methods?
10. Why can a replica return old data after a successful write?
11. Which service produces candles, and which service distributes live messages?
12. Why does an enum value fail to prove that a product runs?

Suggested answers:

1. The ledger records a liability, while an address records network-level asset location.
2. `exchange` owns spot records, while external Core owns matching.
3. The reservation prevents another operation from spending the same funds.
4. An order is a request, while a trade is a matched execution.
5. The ledger must recognize the retry as the same event.
6. The remote operation can finish after the local caller loses its response.
7. They use different collateral, execution, and exposure models.
8. Core processes the request, while consumers later apply and publish resulting effects.
9. Submission, take, cancellation, settlement, and liquidation cannot complete their financial stages through the stubs.
10. Replication from the master is asynchronous.
11. Plotter produces candles, while Node WebSocket distributes live messages.
12. The implementation, caller, configuration, and running process must also exist.

For practical study, select one existing test in the owning application.
Read its fixture and assertions before reading the whole application.
Then connect those assertions to the lifecycle described in this book.

# Appendix A — Application directory

This directory groups applications by responsibility. It includes separate projects and operational directories where their distinction matters.
Each listed directory has a `README.ai.md` for further reading.

| Area | Directory | Main responsibility or limit |
|---|---|---|
| Project | `tabdeal` | Settings, routes, servers, Celery, and database routing |
| Identity | `account` | Trader identity, verification, CAN, and notifications |
| Regional identity | `user_profile` | Region-aware services and wallet authentication |
| Regional HTTP | `main` | Thin request and response adapter |
| Treasury | `treasury` | Currency configuration, balance records, deposits, withdrawals, transfers |
| Ledger | `accounting` | Standard interface for financial operations |
| Reconciliation | `financial_accounting` | Drift detection, reports, and specific operator repairs |
| Spot trading | `exchange` | Markets, orders, trades, stops, OCO, and Core integration |
| Public API | `api` | Public trading API and protocol adapters |
| Integrations | `application_api` | Partner endpoints, API access switches, and shared keys |
| Isolated margin | `margin` | Borrowing, repayment, risk, and liquidation |
| Futures | `special_margin` | Perpetual product and futures Core integration |
| Easy margin | `special_leverage` | Simplified positions and hedge variants |
| Conversion | `swap` | Quoted conversions and specialized swap purposes |
| Pre-listing | `pre_market` | Historical OTC workflow with disabled financial stages |
| Automated trading | `trading_bot` | Spot grid strategies using exchange orders |
| Staking | `staking` | Partly disabled crypto staking and separate Farabi integration |
| Banking | `banking` | Existing loans, statements, and Proof-of-Reserve structures |
| Purchases | `payment_services` | Mobile products purchased with IRT |
| Fund tokens | `investment_fund` | Fund pricing and internal position events |
| Campaigns | `festival` | Promotions, lotteries, and loyalty programs |
| Support | `support` | Operational forms, inquiries, and admin follow-up |
| Messaging | `messenger` | Broadcasts, SMS configuration, and delivery audit |
| Operational reports | `analytics` | Aggregates, surveys, fraud, and other operational concerns |
| Analytical extraction | `datawarehouse` | Operational data copied to ClickHouse |
| Market display | `plotter` | Main PnL, price alerts, summaries, and chart proxy |
| Accounting export | `documenter` | Selected BCA vouchers |
| BI catalog | `metabase_report` | Local Metabase question catalog |
| Legacy wallet | `wallet` | Older Bitcoin RPC path with disabled driver |
| Transport | `core_api` | Core client and retired external accounting client |
| Shared code | `utils` | Bases, enums, errors, logging, and utility integrations |
| HTTP support | `request_client` | Outbound request wrapper with timeout defaults |
| Region constants | `region_convertor` | Older region-dependent mappings and predicates |
| Protocol bindings | `thrift_classes` | Generated external protocol classes |
| Periodic operations | `scheduled_task` | Beat registration, scripts, and execution logs |
| Heavy tasks | `cronjobs` | Relevant Celery module plus historical scaffolding |
| Retired schedules | `crontab` | Superseded bare-metal scheduling records |
| Margin setup | `margin_jobs` | Manual bootstrap scripts |
| One-time history | `immediate_job_files` | Topic-grouped operational scripts |
| Database operations | `database_scripts` | Database administration helpers |
| Cluster access | `rbac` | Kubernetes roles and bindings |
| Gateway | `nginx` | Request routing and related image configuration |
| Independent services | `services` | Side-service index |
| Charts service | `services/plotter` | Independent candle and chart service |
| DEX quotes | `services/dexservice` | Independent liquidity-pool pricing service |
| SMS gateway | `services/sms_server` | Independent provider transport |
| Live distribution | `services/node-websocket` | Independent Redis-to-WebSocket service |
| Bot detection | `services/tcaptcha` | Independent behavioral challenge service |
| Telegram | `stb` | Independent campaign and auxiliary bot project |
| Integration tests | `tests` | Root-level test collection |
| Load probes | `stress_tests` | Performance and stress tools |
| Templates | `templates` | Django template resources |
| References | `docs` | Preserved developer references |

# Appendix B — Glossary

| Term | Meaning in this book |
|---|---|
| Account credit | Internal balance record |
| ADL | Auto-deleveraging |
| API adapter | Layer that translates an HTTP contract into domain calls |
| Audit log | Record that explains a financial or operational change |
| Base currency | Asset amount bought or sold in a market |
| CAN | Trader capability checks |
| Candle | Price and volume summary for an interval |
| Collateral | Assets that support a borrowed or leveraged exposure |
| Consumer | Process that reads and handles messages |
| Core / OMS | External order matching system for the relevant product |
| Counterparty | Other participant in a trade or agreement |
| Cross margin | Collateral shared across the relevant account's positions |
| DEX | Decentralized exchange |
| DWH | Data warehouse |
| Effect | Event that describes an outcome from futures Core |
| FIAT | Government-issued money |
| Freeze | Reservation that limits further spending |
| GTC | Good till cancelled |
| Hedge | Operation that offsets exposure |
| Idempotency | Repetition of one operation without a second financial effect |
| Index price | External market reference |
| IRT | Rial-denominated FIAT symbol used in the project |
| Isolated margin | Collateral and debt separated by a market account |
| Kafka | Message platform used for specified event streams |
| KYC | Know your customer, or identity verification |
| Ledger | Financial records of balances and movements |
| Liquidation | Forced closure under a product's risk rules |
| Maker | Participant whose order adds resting liquidity |
| Mark price | Selected reference price for liquidation |
| Monolith | One project that contains many application domains |
| OCO | Linked order alternatives, where one cancels the other |
| OTP | One-time password |
| Perpetual | Futures contract without scheduled expiry |
| PnL | Profit and loss |
| Projection | Local records derived from another system's events |
| Pub/sub | Message distribution to current subscribers |
| Quote currency | Currency in which a market price is expressed |
| Reconciliation | Comparison of records to detect disagreement |
| Replica | Database copy that follows the master |
| RPC | Remote procedure call |
| Settlement | Final financial processing under a workflow's rules |
| Slippage | Difference between the expected and executed conversion result |
| Taker | Participant whose order consumes available liquidity |
| TDMA | External coordinator for crypto asset operations |
| Thrift | Protocol and RPC framework used at specified service boundaries |
| TMWM | External wallet manager |
| TT | Internal reward unit with product-specific redemption rules |

# Appendix C — Source guide

These links open documents in the original checkout. They require that checkout to remain at the recorded path.
The book itself remains readable without it.

| Source | Best use |
|---|---|
| [Product overview](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/OVERVIEW.human.md) | Product concepts, business context, and explicit unknowns |
| [Runtime surface](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/runtime_surface.ai.md) | Application index, routes, and request flows |
| [Deployment topology](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/deployment_topology.ai.md) | Current release and infrastructure descriptions |
| [Async flows](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/async_flows.ai.md) | Tasks, consumers, callbacks, and background boundaries |
| [Settings guide](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/settings_flags.ai.md) | Feature switches and operational settings |
| [Global invariants](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/INVARIANTS.human.md) | Financial and operational constraints |
| [Known issues](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/ISSUES.human.md) | Further investigation of recorded risks |
| [Loose scripts](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/loose_scripts.ai.md) | Operational processes outside application entry points |
| [Test selection](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/test_selection.ai.md) | Further test discovery |
| [Review guide](/home/tabdeal/Me/Dev/Backend/exchange/aidocs/code_review_playbook.ai.md) | Cross-application review routing |
| [Account](/home/tabdeal/Me/Dev/Backend/exchange/account/README.ai.md) | Identity, access, verification, and notifications |
| [Treasury](/home/tabdeal/Me/Dev/Backend/exchange/treasury/README.ai.md) | Internal balances and money movement |
| [Accounting](/home/tabdeal/Me/Dev/Backend/exchange/accounting/README.ai.md) | Live financial operation interface |
| [Exchange](/home/tabdeal/Me/Dev/Backend/exchange/exchange/README.ai.md) | Spot order domain and downstream effects |
| [Margin](/home/tabdeal/Me/Dev/Backend/exchange/margin/README.ai.md) | Isolated margin and related integrations |
| [Futures](/home/tabdeal/Me/Dev/Backend/exchange/special_margin/README.ai.md) | Futures RPC, effects, and persistent state |
| [Easy margin](/home/tabdeal/Me/Dev/Backend/exchange/special_leverage/README.ai.md) | Position executors and hedging variants |
| [Pre-market](/home/tabdeal/Me/Dev/Backend/exchange/pre_market/README.ai.md) | Retained lifecycle and disabled accounting methods |
| [Pre-market invariants](/home/tabdeal/Me/Dev/Backend/exchange/pre_market/INVARIANTS.human.md) | Conditions required before restoring financial operations |
| [Swap](/home/tabdeal/Me/Dev/Backend/exchange/swap/README.ai.md) | Conversion workflows and specialized purposes |
| [Trading bots](/home/tabdeal/Me/Dev/Backend/exchange/trading_bot/README.ai.md) | Grid order strategy |
| [Regional HTTP](/home/tabdeal/Me/Dev/Backend/exchange/main/README.ai.md) | Regional entry points |
| [Regional identity](/home/tabdeal/Me/Dev/Backend/exchange/user_profile/README.ai.md) | Wallet authentication and regional services |
| [Node WebSocket](/home/tabdeal/Me/Dev/Backend/exchange/services/node-websocket/README.ai.md) | Current live-data distribution |
| [Plotter service](/home/tabdeal/Me/Dev/Backend/exchange/services/plotter/README.ai.md) | Candle production and chart data |

## Scope of the review

Preparation included the product overview, application index, purpose sections across the principal applications, and the full pre-market guide.
It also included selected financial model descriptions, invariant checklists, deployment details, async boundaries, and operational settings.
The disabled pre-market methods and external accounting flag were checked directly in source.

This is a teaching guide based on documents and limited source checks.
It is not a complete source audit, production verification, or financial reconciliation.
For a concrete behavior, continue from the chapter's sources into the current implementation and configuration.