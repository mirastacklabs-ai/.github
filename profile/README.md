# MIRASTACK LABS

### The AI-Native **AIRGAPPED** Sovereign Platform of Platforms

> *Built for platform engineers who operate where the cloud cannot go.*

---

## What We Build

MiraStack Labs builds AI-native infrastructure software for **data centers, private clouds, and sovereign environments** — the places where operational reliability, data sovereignty, and air-gap compliance are non-negotiable constraints, not optional configurations.

We are building the world's first closed-loop AI DevOps control plane that spans the full infrastructure stack — from hardware silicon and network fabric through Kubernetes and DevSecOps to business intelligence — governed by explainable AI and always with a human in the loop.

Our software runs entirely on-premises, on open-source language models, without any dependency on cloud APIs or managed AI services. If your environment cannot call home, our platform feels right at home.

---

## Our Products

### MIRADORSTACK — AI Observability and 5-Why RCA Engine

The foundation of the MiraStack platform. MIRADORSTACK delivers full-stack observability across the entire infrastructure stack — hardware telemetry, network fabric, storage, hypervisors, Kubernetes, applications, and business KPIs — unified into a single AI-powered investigation and root cause analysis engine.

- **5-Why RCA** — GenAI-driven root cause analysis that traces a causal chain from application symptom to hardware anomaly, across every layer of your stack, with every conclusion cited with evidence and confidence scores
- **REDA Analytics** — Rate, Errors, Duration, and Anomaly signal framework with real-time baseline comparison, trend detection, iForest anomaly scoring, and live AI commentary
- **Cross-layer correlation** — Correlates a Kubernetes pod eviction with a server thermal event with a network switch port flap — because we collect all three
- **Hardware-native telemetry** — Redfish, SNMP, and IPMI alongside OpenTelemetry, giving you silicon-to-service visibility in a single investigation context
- **Human-in-the-loop governance** — MIRA investigates, correlates, and recommends. You decide and act. Always

---

## Open Source

Our open source work lives across two organisations:

**[github.com/mirastacklabs-ai](https://github.com/mirastacklabs-ai)** — Product repositories and the MIRA Framework  
**[github.com/mirastacklabs-ai](https://github.com/mirastacklabs-ai)** — Community open source — infrastructure primitives, telemetry agents, network fabric tooling, and security intelligence

All open source projects are Apache 2.0 unless stated otherwise.

---

### Observability and Signal Layer

#### [mirador-core](https://github.com/mirastacklabs-ai/mirador-core)
**The unified observability backend powering MIRADORSTACK.**

The core signal processing and correlation engine that ingests metrics, logs, and traces and makes them queryable, correlatable, and AI-accessible at scale. Written in Go. Designed for air-gapped sovereign deployments.

#### [mirador-signals-pipeline](https://github.com/mirastacklabs-ai/mirador-signals-pipeline)
**Collect, transform, and store OpenTelemetry signals.**

The signal pipeline layer — the configured OpenTelemetry Collector stack that handles ingestion routing, transformation, and storage into the Victoria signal backends. The declarative pipeline definitions for production MIRADORSTACK deployments.

#### [mirador-nrt-aggregator](https://github.com/mirastacklabs-ai/mirador-nrt-aggregator)
**Near-real-time signals aggregation pipeline.**

Go-native aggregation layer that computes derived signals — REDA metrics, baseline comparisons, rate calculations — over the raw telemetry stream at near-real-time latency. The bridge between raw signal storage and the MIRA intelligence layer.

#### [miradorstack-grafana-plugin](https://github.com/mirastacklabs-ai/miradorstack-grafana-plugin)
**Grafana plugin for MIRADORSTACK integration.**

Brings MIRADORSTACK data into the Grafana ecosystem for teams already invested in Grafana dashboards. Integrates with mirador-core's query APIs.

#### [miradorstack-grafana-datasource](https://github.com/mirastacklabs-ai/miradorstack-grafana-datasource)
**Grafana datasource connecting directly to mirador-core.**

The datasource plugin that lets Grafana query mirador-core natively, enabling mixed dashboards that combine MIRADORSTACK intelligence with existing Grafana data sources.

#### [opentelemetry-collector-contrib — Isolation Forest Processor](https://github.com/mirastacklabs-ai/opentelemetry-collector-contrib/tree/feature/isolation-forest-processor/processor/isolationforestprocessor)
**Online Isolation Forest anomaly detection for the OTel Collector.**

Our contribution to the OpenTelemetry Collector contrib repository — a custom processor that runs Online Isolation Forest anomaly detection directly on streaming spans inside the collector pipeline. Anomaly scores are emitted as metric labels, making anomaly-aware alerting and RCA available to any OTel-compatible backend without additional infrastructure.

---

### Telemetry Agents

#### [telegen](https://github.com/mirastacklabs-ai/telegen)
**One agent, many telemetry signals.**

A host-level eBPF observability agent for Linux servers. Eliminates the deployment complexity of maintaining separate agents for different signal types — telegen collects system metrics, network flows, process telemetry, and application signals in a single lightweight agent with Prometheus and OTLP export. Helm-deployable.

#### [telegen-sonic](https://github.com/mirastacklabs-ai/telegen-sonic)
**eBPF-based observability for SONiC network operating systems.**

An eBPF tc-ingress monitoring agent with a lightweight HTTP API and OTLP metric export for SONiC-based network switches. Brings the same telemetry quality to your network fabric that telegen brings to your servers. Includes optional ERSPAN and port-mirroring helpers for passive traffic analysis.

---

### Network Fabric

#### [cosmolet](https://github.com/mirastacklabs-ai/cosmolet)
**BareMetal Kubernetes BGP Service Controller.**

A network fusion layer bridging Kubernetes and bare metal networks. Cosmolet simplifies cross-domain connectivity, BGP-based service advertisement, and multi-cluster networking for high-performance data centers. Referenced in the MIRACLOUD sovereign cloud substrate as the network integration layer between Kubernetes workloads and the physical fabric.

#### [cosmonic](https://github.com/mirastacklabs-ai/cosmonic)
**Virtual NIC stack with stateful resilience.**

A virtual NIC stack focused on true resilience and stateful failover at the NIC level — preserving stateful connections across physical layer and media layer failures in data centers. Includes kernel/eBPF and DPDK variants with a high-performance load balancing component. Ambitious. The kind of problem that matters when you own the physical layer.

---

### Security

#### [cbomkit](https://github.com/mirastacklabs-ai/cbomkit)
**Cryptography Bill of Materials toolset.**

Tooling for generating, analysing, and managing Cryptography Bills of Materials (CBOM). Identifies cryptographic algorithms in use across your software stack, flags deprecated or prohibited algorithms, and produces the quantum readiness inventory that MIRASCAN uses for compliance reporting. Critical infrastructure for the post-quantum transition.

#### [Tor-IP-Addresses](https://github.com/mirastacklabs-ai/Tor-IP-Addresses)
**Hourly-updated Tor and Tor exit node IP address list.**

A continuously maintained, machine-readable list of Tor network IP addresses and exit nodes — updated hourly. Used by security teams, firewall rule generators, and threat intelligence pipelines that need current Tor egress data. One of the most widely used threat intelligence feeds in this category.

#### [TwitterIPLists](https://github.com/mirastacklabs-ai/TwitterIPLists)
**Hourly-updated Twitter/X IP range list.**

Continuously maintained IP range list for Twitter/X infrastructure — updated hourly as changes are detected. Used by network teams managing egress filtering and traffic classification in regulated environments.

---

### Testing and Simulation

#### [otel-fintrans-simulator](https://github.com/mirastacklabs-ai/otel-fintrans-simulator)
**Realistic OpenTelemetry workload simulator for financial transaction systems.**

Generates realistic OpenTelemetry metrics, logs, and traces for a financial transaction processing system. Used for testing MIRADORSTACK deployments, validating RCA engine behaviour under realistic financial services workload patterns, and demonstrating the platform to prospective customers in regulated industries without exposing production data.

#### [miradorstack-playground](https://github.com/mirastacklabs-ai/miradorstack-playground)
**Sandbox environment for experiencing MIRADORSTACK.**

A self-contained playground deployment that lets teams experience MIRADORSTACK capabilities without connecting to production infrastructure. Includes pre-loaded synthetic workloads and pre-built investigation scenarios.

---

### Coming Soon

#### MIRA Framework — Go-Native Agentic Orchestration - 
**The orchestration substrate that powers the MIRA intelligence layer — open sourced.**

MIRA Framework is what LangGraph would be if it were built in Go, designed for air-gapped environments, and built for platform engineers rather than data scientists. The agentic graph engine, tool interface specification, prompt template engine, model adapter layer, and human-in-the-loop governance primitives — extracted from MIRADORSTACK and prepared for the community.

```
Air-gap first  ·  Single binary  ·  Typed state  ·  Human approval gates
Open-source LLM native  ·  Apache 2.0
```

Watch this space.

---

## Our Philosophy

**Air-gapped first.** We design for the hard constraint. If it works in an air-gapped data center, it works everywhere. The inverse is not true.

**Intelligence before infrastructure.** We make existing infrastructure smarter before we replace it. Integration before replacement is how you earn trust in regulated environments.

**Explainable AI over blind automation.** Every conclusion MIRA reaches is cited with evidence. Every recommendation carries a confidence score. Engineers understand why, not just what.

**Human-in-the-loop governance.** MIRA investigates, correlates, and recommends. Humans decide and act. This is the correct design for systems that manage production infrastructure.

**Open source as foundation.** The framework is open. The domain intelligence is proprietary. This is how we contribute to the community while building a sustainable company.

---

## Who We Build For

Platform engineers, SREs, and infrastructure architects operating in:

- **Data centers** — On-premises infrastructure where operational data cannot leave the building
- **Private clouds** — VMware, OpenStack, and Kubernetes environments with strict security perimeters
- **Sovereign cloud** — Government and defense infrastructure with national data sovereignty requirements
- **Regulated industries** — Financial institutions, healthcare, and critical infrastructure operators subject to compliance frameworks that prohibit cloud-resident operational data

If your team manages infrastructure that cannot depend on a public cloud API at 3am during an incident, we built MIRA for you.

---

## Community

We welcome contributions across all our open source repositories. The highest-impact areas right now:

- **mirador-core** — Signal correlation engine improvements, new data source adapters, performance optimisation
- **telegen** — New eBPF probe types, additional export formats, platform support
- **telegen-sonic** — SONiC platform coverage expansion, new metric categories
- **cosmolet** — BGP policy extensions, multi-cluster topology support
- **Isolation Forest Processor** — Upstream contribution to opentelemetry-collector-contrib

Open issues, submit PRs, or start a discussion. We review actively.

---

## Contact

**Email:** [rv@mirastacklabs.ai](mailto:rv@mirastacklabs.ai)  
**LinkedIn:** [company/mirastacklabs](https://www.linkedin.com/company/mirastack-labs)  

---

<p align="center">
  <strong>MiraStack Labs Private Limited</strong><br/>
  Building the AI-Native **AIRGAPPED** Sovereign Infrastructure of the Future<br/><br/>
  <em>Silicon → Network → Cloud → DevSecOps → Business Intelligence</em>
</p>
