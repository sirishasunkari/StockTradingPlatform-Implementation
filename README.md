# Stock Trading Platform
A learning project for a stock brokerage platform using C# and ASP.NET Core. The exchange is external and simulated locally. No real trades or customer data.

## Architecture
- Order Service: durable acceptance, reservation, submission, execution and cancellation.
- Stock Price Service: market data ingestion and read/streaming paths.
- Portfolio Service: asynchronous read projection and valuation.

See the [HLD](docs/architecture/stock_trading_system_design.pdf) and [platform LLD](docs/architecture/stock_trading_low_level_design.pdf). See AGENTS.md, docs/implementation_plan.md, docs/progress_tracker.md and .github/prompts/implement-module.prompt.md. Verify all required documents before coding. Implementation has not started.
