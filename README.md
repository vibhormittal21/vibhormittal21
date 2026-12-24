# Hi, I'm Vibhor

I build AI products with coding agents as my engineering team. My background is ten years in software, consulting and analytics, most recently in data and fintech.

## Options Trading & Research Platform

A private platform for Indian index options that I took from first build to first live trade in four weeks. It collects market data, tests strategies on past data, and places and monitors real orders. I decide what gets built, how it is checked and when it is released. AI agents (Claude Code) write the code.

![Market data, data checks, strategy testing, paper trading if the evidence is strong enough, my approval, live trading, monitoring and alerts](platform.svg)

### How a change gets released

![I set the requirement, agent builds it in an isolated copy, automated tests, side-by-side comparison with the live version, I approve or send it back, release with a rollback plan](release.svg)

### What I learned about working with AI agents

- **Keep AI out of the final decision.** Agents build, test and investigate. Fixed rules generate every trading signal.
- **Check results, not explanations.** A faster test engine was accepted only once its results matched the old one exactly.
- **Fix the data first.** Strategy testing waited until the market data was reliable.
- **Expect most ideas to fail.** Of 178 strategy tests, 78 were rejected outright and only some reached live trading.

The code is private because the platform trades real money. I'm happy to walk through it.

## Contact

[LinkedIn](https://www.linkedin.com/in/vibhor-mittal/)
