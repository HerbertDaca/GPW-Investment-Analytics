# GPW Investment Analytics

**A research-oriented platform for fundamental equity analysis, systematic company scoring and historical strategy evaluation on the Warsaw Stock Exchange (GPW).**

> Public project showcase · Private working implementation

## Overview

GPW Investment Analytics is a personal quantitative research project that combines financial statement analysis, multi-criteria decision modelling and historical backtesting. Its objective is to turn company-level financial information into a structured, consistent and interpretable investment research process.

The project is designed around the Polish equity market, with long-term portfolio research as its primary use case. It combines spreadsheet-based analysis with programmatic data processing, rather than relying solely on discretionary stock selection.

## Core capabilities

| Capability | Description |
| --- | --- |
| Fundamental analysis | Evaluates companies across profitability, valuation, financial strength, growth and cash-flow quality. |
| Multi-criteria scoring | Combines financial indicators into a systematic framework for comparing companies. |
| Sector-specific modelling | Adapts the analytical framework to differences in business models and financial characteristics across industries. |
| Historical backtesting | Evaluates scoring and selection rules using historical market and financial information. |
| Model calibration | Explores alternative model configurations and assesses their historical behaviour. |
| Research workflow | Integrates financial reporting updates, qualitative risk assessment and source documentation. |
| Portfolio analysis | Supports structured portfolio planning and comparison of investment scenarios. |

## Analytical workflow

```mermaid
flowchart TD
    A["Market and financial information"] --> B["Data preparation and quality checks"]
    B --> C["Fundamental indicators"]
    C --> D["Sector-specific scoring"]
    D --> E["Company comparison and ranking"]
    D --> F["Historical backtesting and calibration"]
    F --> G["Model review"]
    G --> D
    E --> H["Portfolio research and risk assessment"]
```

The framework separates financial inputs, model assumptions, calculated outputs and qualitative interpretation. The purpose is to make analytical decisions easier to examine, update and challenge.

## Research and validation approach

The project investigates how systematic fundamental models behave across different sectors and historical periods. Particular attention is paid to:

- the comparability of financial indicators across companies and industries;
- the impact of missing financial information and changes in the investable universe;
- the sensitivity of company rankings to model specifications;
- the distinction between historical performance and prospective investment merit;
- the interpretation of unusually strong or weak financial results.

Backtesting is treated as a research and validation tool, not as evidence of guaranteed future returns. Historical evaluation remains subject to data availability, potential selection bias, model assumptions and changing market conditions.

## Technology stack

| Tool | Role |
| --- | --- |
| Python | Data processing, historical analysis and backtesting |
| JavaScript | Programmatic workbook generation and analytical workflow support |
| Microsoft Excel | Financial models, scoring, comparative analysis and research reporting |
| Git / GitHub | Version control and public project documentation |

## Project scope

This project brings together applied financial analysis, data engineering and quantitative decision support. It demonstrates practical work in:

- translating domain knowledge into structured analytical models;
- building multi-stage data-processing workflows;
- designing configurable evaluation frameworks;
- evaluating assumptions through historical analysis;
- communicating complex outputs through structured reports.

## Status and access

The working implementation is maintained privately and evolves as additional financial information becomes available.

This public repository is a portfolio showcase. It does **not** contain the working spreadsheet, source code, underlying datasets, third-party research content, model parameters, company rankings, portfolio positions or backtest results. It is not intended to provide an installable or reproducible release.

## Disclaimer

This project is maintained for analytical, educational and research purposes. It does not provide investment recommendations or constitute financial advice. Historical performance does not guarantee future results.
