![Awesome Edge Analytics & Intelligence Banner](./assets/banner.svg)

# 🚀 Awesome Edge Analytics & Intelligence

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Analytics-Intelligence/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Edge-Analytics-Intelligence?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Analytics-Intelligence/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🌐 Top Edge Analytics, IIoT Stream Processing & Edge AI Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Edge Stream Processing, Industrial IoT (IIoT) Data Ingestion, Edge Time-Series Databases, MQTT Brokers, Protocol Gateways (OPC-UA / Modbus / CAN Bus) & Edge AI Analytics*  
**Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Edge Analytics & Intelligence**. These platforms and engines collect, filter, normalize, and analyze high-frequency sensor and operational telemetry directly at the network edge—running streaming SQL queries, anomaly detection, predictive maintenance ML models, OPC-UA/Modbus/CAN bus protocol translation, and store-and-forward synchronization to central data lakes.

**Open-source emphasis**: Includes major active projects for self-hosting, ultra-lightweight edge stream processors (eKuiper, Redpanda Connect, Apache NiFi MiNiFi), industrial protocol gateways (EdgeX Foundry, Apache PLC4X, Node-RED), high-throughput MQTT brokers (EMQX, Mosquitto, NanoMQ), and embedded time-series & OLAP databases (DuckDB, InfluxDB, TDengine, TimescaleDB, QuestDB) — ideal for IIoT architects, edge data engineers, OT/IT integrators, and embedded systems developers.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Edge Analytics & Industrial IoT (IIoT) Intelligence** market is estimated at **$12B–$18B+ in 2026**, growing at a **20%+ CAGR** as manufacturers, energy operators, and fleet networks push real-time AI inference and stream processing closer to physical assets.

The sector is **moderately fragmented**: hyperscalers (AWS, Microsoft) and industrial giants (Johnson Controls, PTC) dominate broad enterprise infrastructure, while specialized scale-ups (Litmus, HiveMQ, Crosser, ClearBlade) and vibrant open-source ecosystems (DuckDB, EMQX, Node-RED, InfluxDB) capture high-value niches across OT/IT protocol translation, low-latency MQTT messaging, and embedded time-series analytics.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue) |
| --- | --- | --- | --- | --- |
| **[AWS IoT Greengrass](https://amazon.com)** | Open-source-backed edge runtime and cloud service enabling devices to act locally on generated data, execute Lambda/Docker components, run local ML inference, and sync with AWS IoT Core. | $0.16/device/month (after free tier; AWS IoT Core messaging billed separately) | 12-month free tier: first 3 Greengrass Core devices/month free; AWS IoT Core includes 2.25M connection minutes & 500K messages/month for 12 months. | ~$575B+ (Amazon) |
| **[Microsoft Azure IoT Edge](https://microsoft.com)** | Cloud-managed edge runtime deploying containerized Azure Stream Analytics, Azure Machine Learning models, and custom modules onto Linux and Windows edge gateways. | Free open-source runtime; Azure IoT Hub Standard S1 starts at $25/month (400K messages/day); Stream Analytics on IoT Edge ~$1/device/month | Forever-free Azure IoT Hub F1 tier: up to 8,000 messages/day (unlimited devices, basic management; drops messages if exceeded). | ~$245B+ (Microsoft) |
| **[FogHorn (Johnson Controls OpenBlue Edge)](https://johnsoncontrols.com)** | Low-footprint industrial edge intelligence engine executing real-time complex event processing (CEP) and machine-learning inference directly on factory gateways and PLCs. | Enterprise 1-year or 3-year subscription contracts (sales-quoted based on portfolio size & hardware mix) | No public self-serve free tier; evaluation via sales-led demos and scoped proof-of-concept (POC) pilots. | ~$23B+ (Johnson Controls) |
| **[Palantir Edge AI & Edge Intelligence](https://palantir.com)** | Mission-critical edge intelligence software deploying Foundry ontologies, real-time streaming analytics, and AI models onto ruggedized forward hardware with asynchronous cloud sync. | Enterprise multi-year contracts (typically $100K–$1M+/year based on compute/storage & deployment scope) | Free Palantir AIP Developer Tier (sandbox with capped users & object types for learning); enterprise evaluations via structured AIP Bootcamps. | ~$2.8B+ (Palantir) |
| **[PTC ThingWorx](https://ptc.com)** | Industrial IoT and edge analytics platform uniting OT device connectivity (Kepware), real-time anomaly detection, digital twin modeling, and augmented reality maintenance workflows. | Enterprise annual subscriptions (sales-quoted based on connected assets, deployment & modules) | No permanent free tier; cloud-hosted sandbox trials phased out; evaluation via sales-led demos (licensed customers can spin up local dev instances). | ~$2.3B+ (PTC) |
| **[Samsara (Connected Operations Cloud)](https://samsara.com)** | Cloud and edge sensor platform processing real-time vehicle telematics, AI dashcam computer vision, and industrial equipment diagnostics across physical operations. | ~$27–$33+/vehicle/month (billed annually, 3-year min. term) + ~$99–$200+ upfront hardware | 30-day hardware/software trial via sales (trial hardware must be returned before day 30 or it converts to a paid purchase). | ~$1.2B+ (Samsara) |
| **[Litmus (Litmus Edge & Litmus Edge Manager)](https://litmus.io)** | Industrial IoT edge data platform featuring 250+ native PLC/OT connectors, no-code edge analytics, local time-series storage, and centralized fleet orchestration for smart manufacturing. | Foundation Tier starts at $1,500/month per site | Forever-free Developer Edition: all features & 250+ OT drivers unlocked, resets every 2 hours; 15-day production trials available via sales. | ~$35M+ est. |
| **[HiveMQ](https://hivemq.com)** | Enterprise MQTT messaging and data movement platform connecting millions of IoT/edge devices with high availability, data hub schema validation, and Kafka/cloud streaming bridges. | HiveMQ Cloud Starter from ~$0.34/hour (~$250+/month) + ~$0.80/M messages; self-managed Launch tier from $299/month | Free Lab tier (self-managed): $0, capped at 25 connections and 25 messages/second (30-day renewable license). | ~$27M est. ARR |
| **[ClearBlade](https://clearblade.com)** | Enterprise IoT and edge computing software platform combining real-time stream processing, digital twins, rules engines, and offline-resilient edge gateways. | IoT Core billed per-MB after free tier; Edge/Enterprise Platform via per-device SaaS licensing | ClearBlade IoT Core forever-free tier: first 250 MB/month free; no public self-serve free tier for Edge Platform (POCs via sales). | ~$6.2M–$7.2M est. |
| **[Crosser](https://crosser.io)** | Low-code streaming analytics and integration platform engineered for edge and hybrid environments to filter, transform, and analyze high-velocity machine data before cloud ingestion. | Custom pricing by edition (IPA by data volume; IIoT by flows, tags & sites) | Forever-free Plan (IPA): 1 user, unlimited flows, 100 MB/month data, 1 self-hosted node, 1 cloud sandbox; 30-day free trial for IIoT Edition. | ~$2.5M est. ARR |

---

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub_Stars descending)*

- **[DuckDB](https://github.com/duckdb/duckdb)** <a href="https://github.com/duckdb/duckdb/stargazers"><img src="https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white" alt="GitHub_Stars" /></a>  
  Zero-dependency, in-process analytical SQL OLAP engine ideal for running fast vectorized aggregations, window functions, and Parquet rollups directly on edge compute nodes.

- **[Frigate NVR](https://github.com/blakeblackshear/frigate)** <a href="https://github.com/blakeblackshear/frigate/stargazers"><img src="https://img.shields.io/github/stars/blakeblackshear/frigate?style=social&color=white" alt="GitHub_Stars" /></a>  
  Open-source real-time AI computer vision and NVR platform engineered for local edge hardware (Coral TPU, OpenVINO, TensorRT) with native MQTT event publishing.

- **[K3s](https://github.com/k3s-io/k3s)** <a href="https://github.com/k3s-io/k3s/stargazers"><img src="https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white" alt="GitHub_Stars" /></a>  
  Lightweight, CNCF-certified Kubernetes distribution packaged as a single binary for orchestrating containerized edge analytics and AI workloads on ARM and x86 IoT gateways.

- **[InfluxDB & Telegraf](https://github.com/influxdata/influxdb)** <a href="https://github.com/influxdata/influxdb/stargazers"><img src="https://img.shields.io/github/stars/influxdata/influxdb?style=social&color=white" alt="GitHub_Stars" /></a>  
  Leading open-source time-series database and plugin-driven edge collection agent featuring 300+ input plugins (MQTT, OPC-UA, Modbus, SNMP, system sensors) and local downsampling.

- **[TDengine](https://github.com/taosdata/TDengine)** <a href="https://github.com/taosdata/TDengine/stargazers"><img src="https://img.shields.io/github/stars/taosdata/TDengine?style=social&color=white" alt="GitHub_Stars" /></a>  
  High-performance open-source time-series database and stream processing engine purpose-built for Industrial IoT, smart energy, and connected vehicles.

- **[Node-RED](https://github.com/node-red/node-red)** <a href="https://github.com/node-red/node-red/stargazers"><img src="https://img.shields.io/github/stars/node-red/node-red?style=social&color=white" alt="GitHub_Stars" /></a>  
  Popular open-source, browser-based low-code flow programming tool built on Node.js for wiring together industrial hardware devices, MQTT brokers, APIs, and real-time edge logic.

- **[TimescaleDB](https://github.com/timescale/timescaledb)** <a href="https://github.com/timescale/timescaledb/stargazers"><img src="https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white" alt="GitHub_Stars" /></a>  
  Open-source time-series and analytical SQL database built on PostgreSQL offering automated continuous aggregates, hyperfunctions, and columnar compression for edge servers.

- **[Vector (Datadog)](https://github.com/vectordotdev/vector)** <a href="https://github.com/vectordotdev/vector/stargazers"><img src="https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white" alt="GitHub_Stars" /></a>  
  High-throughput, memory-safe open-source observability and data pipeline built in Rust for transforming, sampling, and routing edge telemetry with reliable disk-backed buffers.

- **[ThingsBoard (Community Edition)](https://github.com/thingsboard/thingsboard)** <a href="https://github.com/thingsboard/thingsboard/stargazers"><img src="https://img.shields.io/github/stars/thingsboard/thingsboard?style=social&color=white" alt="GitHub_Stars" /></a>  
  Comprehensive open-source IoT platform featuring a visual rule engine for real-time edge/cloud stream processing, device telemetry storage, alarm triggers, and interactive dashboards.

- **[NATS & JetStream](https://github.com/nats-io/nats-server)** <a href="https://github.com/nats-io/nats-server/stargazers"><img src="https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white" alt="GitHub_Stars" /></a>  
  Lightweight open-source distributed messaging system supporting edge leaf nodes and persistent JetStream store-and-forward streams across intermittent edge-to-cloud connections.

- **[QuestDB](https://github.com/questdb/questdb)** <a href="https://github.com/questdb/questdb/stargazers"><img src="https://img.shields.io/github/stars/questdb/questdb?style=social&color=white" alt="GitHub_Stars" /></a>  
  High-throughput open-source time-series database engineered in Java/C++ with SIMD acceleration and InfluxDB Line Protocol support for ingesting millions of sensor rows per second.

- **[EMQX](https://github.com/emqx/emqx)** <a href="https://github.com/emqx/emqx/stargazers"><img src="https://img.shields.io/github/stars/emqx/emqx?style=social&color=white" alt="GitHub_Stars" /></a>  
  Flagship, massively scalable open-source distributed MQTT broker written in Erlang/OTP capable of handling millions of concurrent IoT connections with a built-in SQL rules engine for edge routing.

- **[Eclipse Mosquitto](https://github.com/eclipse-mosquitto/mosquitto)** <a href="https://github.com/eclipse-mosquitto/mosquitto/stargazers"><img src="https://img.shields.io/github/stars/eclipse-mosquitto/mosquitto?style=social&color=white" alt="GitHub_Stars" /></a>  
  Lightweight, battle-tested open-source MQTT message broker written in C ideal for low-power single-board computers, embedded gateways, and local edge telemetry buses.

- **[RisingWave](https://github.com/risingwavelabs/risingwave)** <a href="https://github.com/risingwavelabs/risingwave/stargazers"><img src="https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white" alt="GitHub_Stars" /></a>  
  PostgreSQL-compatible distributed SQL streaming database for real-time materialized views, event-driven analytics, and continuous ETL from MQTT and Kafka streams.

- **[Redpanda Connect (formerly Benthos)](https://github.com/redpanda-data/connect)** <a href="https://github.com/redpanda-data/connect/stargazers"><img src="https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white" alt="GitHub_Stars" /></a>  
  High-performance, single-binary open-source stream processor written in Go with stateless Bloblang transformations, local disk buffering, and connectors for MQTT, Kafka, NATS, and S3.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** <a href="https://github.com/fluent/fluent-bit/stargazers"><img src="https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white" alt="GitHub_Stars" /></a>  
  CNCF graduated, super-fast, lightweight telemetry processor written in C capable of filtering, aggregating, and executing SQL stream queries on logs and sensor metrics at the edge.

- **[KubeEdge](https://github.com/kubeedge/kubeedge)** <a href="https://github.com/kubeedge/kubeedge/stargazers"><img src="https://img.shields.io/github/stars/kubeedge/kubeedge?style=social&color=white" alt="GitHub_Stars" /></a>  
  CNCF-graduated Kubernetes-native edge computing framework extending containerized application orchestration and device twin management to resource-constrained edge nodes.

- **[Apache IoTDB](https://github.com/apache/iotdb)** <a href="https://github.com/apache/iotdb/stargazers"><img src="https://img.shields.io/github/stars/apache/iotdb?style=social&color=white" alt="GitHub_Stars" /></a>  
  IoT-native time-series database with high-compression TsFile storage, edge-cloud data synchronization, and native integration with Apache Spark, Flink, and Grafana.

- **[Apache NiFi & MiNiFi](https://github.com/apache/nifi)** <a href="https://github.com/apache/nifi/stargazers"><img src="https://img.shields.io/github/stars/apache/nifi/stargazers?style=social&color=white" alt="GitHub_Stars" /></a>  
  Enterprise open-source dataflow automation platform with MiNiFi, a sub-100MB C++/Java edge agent built to collect, prioritize, filter, and securely forward telemetry from remote points of origin.

- **[Eclipse Zenoh](https://github.com/eclipse-zenoh/zenoh)** <a href="https://github.com/eclipse-zenoh/zenoh/stargazers"><img src="https://img.shields.io/github/stars/eclipse-zenoh/zenoh?style=social&color=white" alt="GitHub_Stars" /></a>  
  Zero-overhead open-source pub/sub, storage, and distributed query protocol written in Rust unifying microcontrollers, robotics, edge gateways, and cloud analytics.

- **[open62541](https://github.com/open62541/open62541)** <a href="https://github.com/open62541/open62541/stargazers"><img src="https://img.shields.io/github/stars/open62541/open62541?style=social&color=white" alt="GitHub_Stars" /></a>  
  Open-source C implementation of OPC UA (IEC 62541) enabling secure, standards-compliant industrial machine-to-machine communication and edge telemetry extraction.

- **[NanoMQ](https://github.com/nanomq/nanomq)** <a href="https://github.com/nanomq/nanomq/stargazers"><img src="https://img.shields.io/github/stars/nanomq/nanomq?style=social&color=white" alt="GitHub_Stars" /></a>  
  Ultra-lightweight, blazing-fast open-source MQTT broker and messaging bus written in C/NNG designed specifically for multi-core IoT edge hardware and software-defined vehicles.

- **[Bytewax](https://github.com/bytewax/bytewax)** <a href="https://github.com/bytewax/bytewax/stargazers"><img src="https://img.shields.io/github/stars/bytewax/bytewax?style=social&color=white" alt="GitHub_Stars" /></a>  
  Python-native, Rust-powered stream processing framework for building stateful real-time analytics, anomaly detection, and ML pipelines at the edge or in the cloud.

- **[Apache PLC4X](https://github.com/apache/plc4x)** <a href="https://github.com/apache/plc4x/stargazers"><img src="https://img.shields.io/github/stars/apache/plc4x/stargazers?style=social&color=white" alt="GitHub_Stars" /></a>  
  Universal open-source industrial IoT adapter library providing unified Java, Go, Python, and C APIs to communicate directly with Siemens S7, Modbus, EtherNet/IP, and OPC-UA PLCs.

- **[LF Edge eKuiper](https://github.com/lf-edge/ekuiper)** <a href="https://github.com/lf-edge/ekuiper/stargazers"><img src="https://img.shields.io/github/stars/lf-edge/ekuiper/stargazers?style=social&color=white" alt="GitHub_Stars" /></a>  
  Lightweight, ultra-fast open-source IoT edge analytics and stream processing engine written in Go that executes SQL queries and AI/ML rules directly on resource-constrained edge gateways.

- **[EdgeX Foundry (LF Edge)](https://github.com/edgexfoundry/edgex-go)** <a href="https://github.com/edgexfoundry/edgex-go/stargazers"><img src="https://img.shields.io/github/stars/edgexfoundry/edgex-go/stargazers?style=social&color=white" alt="GitHub_Stars" /></a>  
  Vendor-neutral, open-source microservices framework acting as a universal edge interoperability layer bridging OT protocols (Modbus, OPC-UA, BACnet, MQTT) with edge analytics and cloud apps.

- **[Apache StreamPipes](https://github.com/apache/streampipes)** <a href="https://github.com/apache/streampipes/stargazers"><img src="https://img.shields.io/github/stars/apache/streampipes/stargazers?style=social&color=white" alt="GitHub_Stars" /></a>  
  Self-service open-source Industrial IoT toolbox enabling non-technical OT/IT users to build real-time streaming analytics pipelines visually.

- **[Fledge (LF Edge)](https://github.com/fledge-iot/fledge)** <a href="https://github.com/fledge-iot/fledge/stargazers"><img src="https://img.shields.io/github/stars/fledge-iot/fledge/stargazers?style=social&color=white" alt="GitHub_Stars" /></a>  
  Open-source IIoT edge framework focused on industrial sensor data buffering, south/north protocol plugins, and local ML anomaly detection.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Analytics-Intelligence&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Analytics-Intelligence&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge Analytics & Intelligence**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new edge analytics tools
- 📢 **Share** it with your IIoT, data engineering, and embedded systems community
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
