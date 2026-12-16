<a name="profile"></a>
<div align="center">
  <a href="https://0xcircuitbreaker.com/"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/profile-hero-ghost-mesh.svg" /><img src="./assets/readme/profile-hero-ghost-mesh.svg" width="100%" alt="0xcircuitbreaker — George Sarris, Founder and Lead Engineer" /></picture></a>
  <p>
    <a href="https://0xcircuitbreaker.com/"><img src="./assets/readme/nav/portfolio.svg" width="188" height="40" alt="0xcircuitbreaker.com" /></a>
    <a href="https://daedalusdevelopmentgroup.com/"><img src="./assets/readme/nav/daedalus.svg" width="251" height="40" alt="Daedalus Development Group" /></a>
  </p>
  <p>Autonomous AI infrastructure, high-performance DeFi and privacy-first blockchain protocols.</p>
  <p>
    <a href="#opentine"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/nav/opentine.svg" /><img src="./assets/readme/nav/opentine.svg" alt="01 OpenTine" /></picture></a>
    <a href="#priscus-research"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/nav/priscus-research.svg" /><img src="./assets/readme/nav/priscus-research.svg" alt="02 Priscus Research" /></picture></a>
    <a href="#innova"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/nav/innova.svg" /><img src="./assets/readme/nav/innova.svg" alt="03 Innova" /></picture></a>
    <a href="#lucrum-finance"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/nav/lucrum-finance.svg" /><img src="./assets/readme/nav/lucrum-finance.svg" alt="04 Lucrum Finance" /></picture></a>
    <a href="#project-lavalamp"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/nav/project-lavalamp.svg" /><img src="./assets/readme/nav/project-lavalamp.svg" alt="05 Lavalamp" /></picture></a>
  </p>
</div>

I’m George Sarris, founder of [Daedalus Development Group](https://daedalusdevelopmentgroup.com/). I built [OpenTine](https://github.com/0xcircuitbreaker/opentine) to trace agent decisions and revisit the step where a run changed course. At [Priscus Research](https://priscus.ai/), I study how models adapt and how much compute they use as context grows.

## OpenTine

**Git for AI agent runs.** OpenTine records execution as a content-addressed graph. You can revisit a decision, try a different tool call and compare the two histories without losing the original.

<a href="./assets/readme/opentine-run-tree.svg"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/opentine-run-tree.svg" /><img src="./assets/readme/opentine-run-tree.svg" width="100%" alt="A recorded run branches at step 2. A harness continues the fork with a new query. The two answers and example costs are compared." /></picture></a>

*Illustrative run and costs. A plain fork copies recorded steps. Continuing with a new query requires a harness and a prompt.*

**Verify a result.** Check a run’s integrity, verify signatures with a trusted key and use `tine replay --verify` to check reproducibility. Compare recorded token usage and cost across runs.

**Review it with a team.** Synchronize repositories through a self-hosted server. MCP tools can record attestations and evaluations. Promotion policies can require signed evaluations to meet minimum scores.

**Inspect a saved run and fork at step 2**

```bash
tine show result.tine --cost
tine verify result.tine
tine fork result.tine --from-step 2 --save fork.tine
tine diff result.tine fork.tine
```

[Quickstart](https://github.com/0xcircuitbreaker/opentine) · [Fork implementation](https://github.com/0xcircuitbreaker/opentine/blob/v0.99.11/opentine/commands/flow.py) · [v0.99.11](https://github.com/0xcircuitbreaker/opentine/releases/tag/v0.99.11) · [PyPI](https://pypi.org/project/opentine/) · [Inspect an example run](https://tineyard.com/preview/northstar/research-agent/)

## Priscus Research

At Priscus, we study how language models allocate computation. Alongside dense models and sparse expert routing, we investigate looped architectures that reuse a block across passes and diffusion architectures that refine a noisy state over successive steps. A separate line of research explores a new architecture class. Across these projects, we study long context and how models retain earlier capabilities during continued learning.

<a href="./assets/readme/priscus-research.svg"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/priscus-research.svg" /><img src="./assets/readme/priscus-research.svg" width="100%" alt="Priscus research directions: dense, sparse expert, looped, diffusion, and a new architecture class" /></picture></a>

In my local inference work, I measure how much context each concurrent agent can keep, how much memory its KV cache consumes, and how throughput changes as more agents share a GPU.

[Explore Priscus Research](https://priscus.ai/) · [Try my interactive transformer demo](https://0xcircuitbreaker.com/)

## Blockchain research

### Innova

Innova combines Tribus proof of work with proof of stake. The v5.2.0.4 codebase includes FCMP++ membership proofs, IDAG finality tests and encrypted Nyx messaging.

<a href="./assets/readme/innova-code-paths.svg"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/innova-code-paths.svg" /><img src="./assets/readme/innova-code-paths.svg" width="100%" alt="FCMP++ membership verification, a two-of-three IDAG bootstrap test, and encrypted Nyx messages between endpoints." /></picture></a>

*These diagrams describe code and test scenarios in v5.2.0.4. Mainnet activation follows a separate schedule.*

**Shielded payments.** The [Rust FCMP++ module](https://github.com/innova-foundation/innova/blob/v5.2.0.4/src/privacy_vnext/rust/src/fcmp.rs) handles proof inputs. A [three-node wallet test](https://github.com/innova-foundation/innova/blob/v5.2.0.4/contrib/test/shielded_fcmp_zsend_modes_test.sh) checks spendability across `z_send` privacy modes.

**Finality.** The [bootstrap regression](https://github.com/innova-foundation/innova/blob/v5.2.0.4/contrib/test/idag_finality_2of3_test.sh) uses two of three test keys to exercise the relay. The threshold shown is specific to that test.

**Nyx.** The release updates session handling and asks users to compare pairing codes before approving a contact.

[Release notes](https://github.com/innova-foundation/innova/releases/tag/v5.2.0.4) · [Protocol and activation schedule](https://github.com/innova-foundation/innova/blob/v5.2.0.4/README.md)

### Lucrum Finance

Lucrum brings exchange, lending and managed pools into one DeFi protocol suite. The design puts those modules under shared governance through Tribunus.

<a href="./assets/readme/lucrum-protocol.svg"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/lucrum-protocol.svg" /><img src="./assets/readme/lucrum-protocol.svg" width="100%" alt="Tribunus governance connects Emporium exchange, Creditum lending and Fiscus managed pools." /></picture></a>

[Explore Lucrum](https://lucrumprotocol.com/) · [Architecture history ↓](#solidus-network)

<a name="solidus-network"></a>

### Solidus Network · Archived design

Before Lucrum, Solidus explored a 16-chain network for perpetual futures. One Prime chain coordinated three regions in the proposal. Each region had four mining zones, one per hardware class.

<a href="./assets/readme/solidus-network-topology.svg"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/solidus-network-topology.svg" /><img src="./assets/readme/solidus-network-topology.svg" width="100%" alt="Twelve proposed mining zones feed three regions and one Prime chain. A separate example shows ForumCore matching two orders." /></picture></a>

*The animation illustrates the proposed hierarchy and a matching example. It shows no live network activity or benchmark data.*

## Project Lavalamp

Can FPGA-generated entropy help reduce timing leakage when two threads share resources on AMD Zen 5? Lavalamp explores that question with a hardware prototype and software running on the host.

<a href="./assets/readme/lavalamp-architecture.svg"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/lavalamp-architecture.svg" /><img src="./assets/readme/lavalamp-architecture.svg" width="100%" alt="A simulated timing trace, an FPGA entropy source connected through host software, and two illustrative traces for comparison." /></picture></a>

**What would count as evidence?** Compare leakage and workload overhead with and without the prototype, holding the CPU, firmware, operating system and workload constant. Independent tests would need to reproduce the results.

<a href="#profile"><picture><source media="(max-width: 600px)" srcset="./assets/readme/mobile/profile-footer-ghost-mesh.svg" /><img src="./assets/readme/profile-footer-ghost-mesh.svg" width="100%" alt="0xcircuitbreaker · Back to top" /></picture></a>
