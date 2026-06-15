<!--
  GitHub PROFILE README.
  To make it appear on github.com/sergioide007, this file must live as README.md
  in a public repository named exactly `sergioide007` (the special profile repo).
-->

<h1 align="center">Sergio Perez Ruiz</h1>

<p align="center">
  <b>Senior Software Engineer · building production AI agent systems</b><br/>
  Author of <i>Código Sintético / Synthetic Code — The Art of Orchestrating AI Agents</i>
</p>

<p align="center">
  <a href="https://specsolid.com">specsolid.com</a> ·
  <a href="https://medium.com/@sergioide007">Medium</a> ·
  <a href="https://www.linkedin.com/in/sergioide007">LinkedIn</a> ·
  <a href="mailto:sergio@specsolid.com">sergio@specsolid.com</a>
</p>

---

> **Design philosophy.** *I build agentic systems where cost, evaluation, and observability are first-class citizens — and where principles outlive frameworks.*

Twelve years engineering high-transactional banking, fintech, and retail systems (AWS/Azure, Kafka, Spring Boot, Node.js, Python) — now applied to the hardest part of the AI era: not making an agent *work* once, but making fleets of them **cheap, safe, testable, and observable in production**. I don't ship demos that age out with the next framework release; I ship the patterns underneath them, with the bill on the table and the tests in CI.

---

## The ecosystem — one body of work, not scattered projects

Everything below is the same idea seen from three distances: a **book** that opens the *how*, a set of **runnable labs** that make that *how* executable, and **products in production** that prove it in users' hands.

```mermaid
flowchart TB
    BOOK["📖 Código Sintético / Synthetic Code<br/>The Art of Orchestrating AI Agents<br/><i>20 chapters · EN + ES</i>"]

    subgraph LABS["🧪 codigo-sintetico-labs · runnable · tested · offline (no API key)"]
      direction LR
      GOV["ciu-tracker<br/><i>cost as a metric (CIU)</i>"]
      MC["agent-montecarlo<br/><i>budget the p85</i>"]
      ARCH["llm-port-java-node<br/><i>the model is a detail</i>"]
      COUNCIL["architecture-council<br/><i>multi-agent debate</i>"]
      EVAL["eval-harness-minimal<br/><i>evals + LLM-as-judge</i>"]
      KAFKA["kafka-agent-citizen<br/><i>event-driven agent</i>"]
      OTEL["agent-otel-tracing<br/><i>ReAct as a trace</i>"]
    end

    subgraph BUILD["🛠 Products in production"]
      SS["SpecSolid<br/><i>spec-driven dev + community</i>"]
      ALPA["alpaquitay-ai<br/><i>AI coding assistant · VS Code</i>"]
      MK["manan-kanchu<br/><i>AI Code Detector · VS Code</i>"]
    end

    BOOK -->|"chapter → code"| LABS
    BOOK -.->|"documents the how built in"| BUILD
    GOV --> MC
    ARCH --> KAFKA
    KAFKA --> EVAL
    OTEL -.->|"observes"| KAFKA
```

**They interlock the way the chapters do:** the gateway (`ciu-tracker`) feeds the CIU metric, which calibrates the Monte Carlo estimator (`agent-montecarlo`); the clean port (`llm-port-java-node`) is the use case the Kafka citizen (`kafka-agent-citizen`) triggers; its dead-letter queue feeds the eval suite (`eval-harness-minimal`); and the trace (`agent-otel-tracing`) makes all of it observable. → **[Start here: codigo-sintetico-labs](https://github.com/sergioide007/codigo-sintetico-labs)**

---

## AI Systems Portfolio

| Theme | Repository | What it demonstrates | Stack |
|---|---|---|---|
| **Economics & governance** | [ciu-tracker](https://github.com/sergioide007/ciu-tracker) · [agent-montecarlo](https://github.com/sergioide007/agent-montecarlo) | Cost as a first-class design metric; probabilistic budgeting | Python |
| **Clean architecture** | [llm-port-java-node](https://github.com/sergioide007/llm-port-java-node) · [architecture-council](https://github.com/sergioide007/architecture-council) | Provider-agnostic ports; multi-agent debate-and-consensus | Java · TS · Python |
| **Production & evals** | [eval-harness-minimal](https://github.com/sergioide007/eval-harness-minimal) · [kafka-agent-citizen](https://github.com/sergioide007/kafka-agent-citizen) | Testing non-deterministic systems; event-driven agents | Python · TS · Java |
| **Observability** | [agent-otel-tracing](https://github.com/sergioide007/agent-otel-tracing) | The ReAct loop as an OpenTelemetry trace | Python |
| **Products** | [alpaquitay-ai](https://github.com/sergioide007/alpaquitay-ai) · [manan-kanchu-code-ai](https://github.com/sergioide007/manan-kanchu-code-ai) · [SpecSolid](https://specsolid.com) | Shipped AI developer tools on the VS Code Marketplace | TypeScript |

*Every lab runs offline with a `Fake` adapter, ships a test suite that doubles as its executable spec, is MIT-licensed, and carries a bilingual README. Model ids and prices are ephemeral; the patterns are what's stable.*

---

## The book

**Código Sintético / Synthetic Code** teaches senior engineers, architects, and tech leads to **design, govern, and cost production multi-agent systems** — treating economics with the same rigor as quality, anchoring every pattern in durable engineering principles (Clean Architecture, DDD, event-driven design, observability) rather than this quarter's framework. Natively bilingual (EN/ES). Every empirical claim tied to a verifiable source; every example runnable. *In preparation.*

---

## Currently

- Writing the public series behind the book — one engineering write-up per week, each backed by one of the labs above.
- Open to: technical reviews, talks, and conversations with editors and engineering teams working on agentic systems in production.

<sub>📍 Lima, Peru · 🌎 ES (native) / EN (technical) · Bringing quality engineering education to the Spanish-speaking world, openly.</sub>
