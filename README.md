# Hi, I'm Vibhor

I build AI products with coding agents as my engineering team. My background is ten years in software, consulting and analytics, most recently in data and fintech.

## Options Trading & Research Platform

A private platform for Indian index options that I took from first build to first live trade in four weeks. It collects market data, tests strategies on past data, and places and monitors real orders. I decide what gets built, how it is checked and when it is released. AI agents (Claude Code) write the code.

```mermaid
flowchart LR
    A[Market data] --> B[Data checks]
    B --> C[Strategy testing]
    C -->|Evidence is strong enough| D[Paper trading]
    D -->|I approve| E[Live trading]
    E --> F[Monitoring and alerts]
    F ~~~ Z["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    style Z fill:none,stroke:none,color:transparent
```

### How a change gets released

```mermaid
flowchart LR
    A[I set the requirement] --> B[Agent builds it in an isolated copy]
    B --> C[Automated tests]
    C --> D[Side-by-side comparison with the live version]
    D --> E{I approve?}
    E -->|Yes| F[Release with a rollback plan]
    E -->|No| B
    F ~~~ Z["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    style Z fill:none,stroke:none,color:transparent
```

### What I learned about working with AI agents

- **Keep AI out of the final decision.** Agents build, test and investigate. Fixed rules generate every trading signal.
- **Check results, not explanations.** A faster test engine was accepted only once its results matched the old one exactly.
- **Fix the data first.** Strategy testing waited until the market data was reliable.
- **Expect most ideas to fail.** Of 178 strategy tests, 78 were rejected outright and only some reached live trading.

The code is private because the platform trades real money. I'm happy to walk through it.

## Contact

[LinkedIn](https://www.linkedin.com/in/vibhor-mittal/)
