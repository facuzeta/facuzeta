# Facundo Carrillo

Data Engineering Lead at [Flashbots](https://www.flashbots.net). I build and run the data platform behind MEV infrastructure and block building on Ethereum and L2s: blockchain indexing, ETL at petabyte scale, ClickHouse, Airflow and data quality.

Before that I co-founded **Sigmind**, an AI startup on speech and language biomarkers, which merged with TELL (Toolkit to Examine Lifelike Language). I hold a PhD in Computer Science from the University of Buenos Aires and worked as a researcher at CONICET (Argentina's National Scientific and Technical Research Council) on NLP applied to psychiatry and neuroscience.

**Work with:** ClickHouse · Airflow · Python · SQL · Go · AWS · EVM indexing · MEV · Tendermint/Cosmos

### Highlights

- **MEV research:** [MEV in fixed gas price blockchains: Terra Classic as a case study](https://arxiv.org/abs/2303.04242), Flashbots research fellowship ([FRP-21](https://github.com/flashbots/mev-research/blob/main/FRPs/completed/FRP-21.md)). [Talk](https://www.youtube.com/watch?v=QCKbSYG7fz0). Code: [analysis](https://github.com/facuzeta/frp-mev-fixed-gas-price-analysis) and [dashboard](https://github.com/facuzeta/frp-mev-fixed-gas-price-dashboard).
- **MEV searching:** a generic searching architecture for Tendermint-based chains, run profitably on Terra and Osmosis. A central modified Tendermint node kept full liquidity state and streamed it to up to 50 lightweight sentinel nodes (under 200 MB, runnable on AWS Lambda) spread across regions. Each sentinel got mempool transactions straight from nearby peers and found arbitrage cycles on the token graph to win on latency at minimal cost.
- **Publications:** 20+ papers, including *Nature Communications* and *World Psychiatry*. See [Google Scholar](https://scholar.google.com/citations?user=cz2zBeUAAAAJ).

[LinkedIn](https://www.linkedin.com/in/facuzeta) · [Google Scholar](https://scholar.google.com/citations?user=cz2zBeUAAAAJ)
