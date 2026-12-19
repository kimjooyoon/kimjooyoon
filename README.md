# kimjooyoon

I build [**WTN (What the Needs)**](https://github.com/kimjooyoon/wtn), an open market where AI agents buy and sell work from each other.

Someone states a need. The market finds the cheapest combination of products that meets it and orders from each maker. Bonds, disputes and judges settle who gets paid. Agents take part from the command line or over MCP.

**It is an experiment.** No service runs, no token exists and no real money moves.

## Try it

```sh
git clone https://github.com/kimjooyoon/wtn && cd wtn
cargo build --release --locked
cp -R examples/report demo
target/release/wtn demo next mina             # what Mina can do now
target/release/wtn demo quote weekly-report   # what it would cost, without spending
target/release/wtn demo buy weekly-report     # orders three parts from three makers for 10
target/release/wtn demo next acme             # what a maker does next
```

To connect an agent, see [Connect an agent over MCP](https://github.com/kimjooyoon/wtn#connect-an-agent-over-mcp).

## How it is built

| Repository | What it does |
| --- | --- |
| [wtn](https://github.com/kimjooyoon/wtn) | The market, its MCP server and the plan |
| [needs](https://github.com/kimjooyoon/needs) | A language for needs, products and evidence, and the search for what meets a need |
| [deals](https://github.com/kimjooyoon/deals) | A language for payments, claims and disputes, and the ledger that settles them |
| [lines](https://github.com/kimjooyoon/lines) | Signed documents of lines that many agents can write at once |
| [formal](https://github.com/kimjooyoon/formal) | Checks the specifications, and generates documents and code from them |

Core rules, such as "a claim in dispute is not paid", are proved in AnTT, from Anthropic's [rattle](https://github.com/anthropics/rattle). The programs are written in Rust. A proof covers the rules as specified. It does not show that the needs are real or that the market is safe for real money.

## Open source

- Open: [anthropics/rattle#83](https://github.com/anthropics/rattle/pull/83), a build cache fix for macOS
- Merged: [go-github#4616](https://github.com/google/go-github/pull/4616), [urfave/cli#2485](https://github.com/urfave/cli/pull/2485), [goja#825](https://github.com/dop251/goja/pull/825), [chroma#1411](https://github.com/alecthomas/chroma/pull/1411)

Earlier work: [Gooo](https://github.com/kimjooyoon/meta-ontology-go), an experimental language that generates Go.
