<div align="center">



<a href="https://github.com/0xcircuitbreaker">
  <img src="./assets/readme/profile-hero-ghost-mesh.svg" width="100%" alt="0xcircuitbreaker - Founder and Lead Engineer; signal locked and systems online"/>
</a>

<br/>

<a href="https://daedalusdevelopmentgroup.com"><img src="https://img.shields.io/badge/daedalusdevelopmentgroup.com-39ff88?style=for-the-badge&logo=googlechrome&logoColor=020403" alt="Portfolio"/></a>

<br/><br/>

<p align="center"><sub><code>Building autonomous AI infrastructure, high-performance DeFi,<br/>and privacy-first blockchain protocols from the ground up.</code></sub></p>

<br/>

<a href="#opentine"><img src="https://img.shields.io/badge/01-OPENTINE-020403?style=for-the-badge&labelColor=b7ff3c" alt="01 OpenTine"/></a>
<a href="#priscus-research"><img src="https://img.shields.io/badge/02-PRISCUS%20RESEARCH-020403?style=for-the-badge&labelColor=39ff88" alt="02 Priscus Research"/></a>
<a href="#innova"><img src="https://img.shields.io/badge/03-INNOVA-020403?style=for-the-badge&labelColor=ff6b2b" alt="03 Innova"/></a>
<a href="#solidus-network"><img src="https://img.shields.io/badge/04-SOLIDUS%20NETWORK-020403?style=for-the-badge&labelColor=39ff88" alt="04 Solidus Network"/></a>

</div>

I founded [Daedalus Development Group](https://daedalusdevelopmentgroup.com/) and built [OpenTine](https://github.com/0xcircuitbreaker/opentine) so developers can trace an agent’s decisions and revisit the step where a run changed course. At [Priscus Research](https://priscus.ai/), I study how language models use compute as context grows, and what that means for running them on local hardware.

## OpenTine

OpenTine gives an agent run a history you can work with. Save a run, fork it at a recorded step, and compare the two paths. The original trace gives you a reference when a different tool call or model response changes the outcome.

![An agent run branches at its second step and follows a different search path](./assets/readme/opentine-run-tree.svg)

| Working with a run | What the code supports |
| --- | --- |
| Inspect and compare | Show recorded steps, fork a run, resume execution, and diff two histories. |
| Check provenance | Sign a run and verify its signature. Replay can inspect a saved trace. |
| Keep a project history | Repository commands manage related runs, and the CLI includes a server for self-hosted synchronization. |

**Try it on a saved run**

```bash
tine show result.tine
tine fork result.tine --from-step 3 --save fork.tine
tine diff result.tine fork.tine
```

[Source and quickstart](https://github.com/0xcircuitbreaker/opentine) · [CLI implementation](https://github.com/0xcircuitbreaker/opentine/blob/main/opentine/cli.py) · [Python package](https://pypi.org/project/opentine/)

## Priscus Research

At Priscus, we study how language models allocate computation. Alongside dense models and sparse expert routing, we investigate looped architectures that reuse a block across passes and diffusion architectures that refine a noisy state over successive steps. A separate line of research explores a new architecture class. Across these projects, we study long context and how models retain earlier capabilities during continued learning.

![Priscus research directions: dense, sparse expert, looped, diffusion, and a new architecture class](./assets/readme/priscus-research.svg)

In my local inference work, I measure how much context each concurrent agent can keep, how much memory its KV cache consumes, and how throughput changes as more agents share a GPU.

[Explore the research at priscus.ai](https://priscus.ai/)

## Blockchain research

### Innova

Innova is a hybrid Tribus proof-of-work and proof-of-stake chain. Two parts of the public node code illustrate where the privacy and consensus work meet the wallet and network.

![Innova public code paths for shielded payments and IDAG finality regression testing](./assets/readme/innova-code-paths.svg)

| Area | What you can inspect |
| --- | --- |
| Shielded payments | The Rust FCMP module decodes proof inputs, including outputs and tree roots. A three-node regression test exercises spendability through the wallet’s `z_send` privacy modes. [Rust implementation](https://github.com/innova-foundation/innova/blob/master/src/privacy_vnext/rust/src/fcmp.rs) · [Wallet regression](https://github.com/innova-foundation/innova/blob/master/contrib/test/shielded_fcmp_zsend_modes_test.sh) |
| IDAG finality | The repository includes a two-of-three finality bootstrap scenario that runs through the finality relay test with dedicated test keys. It gives protocol developers a repeatable setting for checking finality across nodes. [Finality regression](https://github.com/innova-foundation/innova/blob/master/contrib/test/idag_finality_2of3_test.sh) |

[Innova node source](https://github.com/innova-foundation/innova)

### Solidus Network

Solidus is a perpetual futures exchange in development. Its proposed topology gives ASIC, GPU, CPU, and mobile miners separate zones within each region. The exchange design pairs that hierarchy with on-chain order matching.

![Proposed Solidus hierarchy with region and zone chains, mining lanes, and order matching](./assets/readme/solidus-network-topology.svg)

<details>
<summary>Other hardware research · Project Lavalamp</summary>

Project Lavalamp investigates whether FPGA-generated timing noise can reduce leakage from shared execution resources on AMD Zen 5.

![Project Lavalamp hardware architecture](./assets/readme/lavalamp-architecture.svg)

</details>

![Ghost Mesh footer](./assets/readme/profile-footer-ghost-mesh.svg)
