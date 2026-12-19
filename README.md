# Awesome-Edge-Analytics-Intelligence

# Top Edge Analytics & Intelligence Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Edge Stream Processing, Industrial IoT (IIoT) Data Ingestion, Edge Time-Series Databases, MQTT Brokers, Protocol Gateways (OPC-UA/Modbus) & Edge AI Analytics*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Analytics & Intelligence**. These platforms and engines collect, filter, normalize, and analyze high-frequency sensor and operational telemetry directly at the network edge—running streaming SQL queries, anomaly detection, predictive maintenance ML models, OPC-UA/Modbus/CAN bus protocol translation, and store-and-forward synchronization to central data lakes.

**Examples** include Palantir Edge Intelligence, Litmus, FogHorn (Johnson Controls), Crosser, ClearBlade, HiveMQ, Samsara, PTC ThingWorx, AWS IoT Greengrass, and Azure IoT Edge (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, ultra-lightweight edge stream processors (eKuiper, Benthos/Redpanda Connect, Apache NiFi MiNiFi), industrial protocol gateways (EdgeX Foundry, Apache PLC4X, Node-RED), high-throughput MQTT brokers (EMQX, Mosquitto, NanoMQ), and embedded time-series databases — ideal for IIoT architects, edge data engineers, OT/IT integrators, and embedded systems developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Edge AI & Edge Intelligence](https://palantir.com)**  
  Mission-critical edge intelligence software deploying Foundry ontologies, real-time streaming analytics, and AI models onto ruggedized forward hardware with asynchronous cloud sync.

- **[Litmus (Litmus Edge & Litmus Edge Manager)](https://litmus.io)**  
  Industrial IoT edge data platform featuring 250+ native PLC/OT connectors, no-code edge analytics, local time-series storage, and centralized fleet orchestration for smart manufacturing.

- **[FogHorn (Johnson Controls OpenBlue Edge)](https://johnsoncontrols.com)**  
  Low-footprint industrial edge intelligence engine executing real-time complex event processing (CEP) and machine-learning inference directly on factory gateways and PLCs.

- **[Crosser](https://crosser.io)**  
  Low-code streaming analytics and integration platform engineered for edge and hybrid environments to filter, transform, and analyze high-velocity machine data before cloud ingestion.

- **[ClearBlade](https://clearblade.com)**  
  Enterprise IoT and edge computing software platform combining real-time stream processing, digital twins, rules engines, and offline-resilient edge gateways.

- **[HiveMQ](https://hivemq.com)**  
  Enterprise MQTT messaging and data movement platform connecting millions of IoT/edge devices with high availability, data hub schema validation, and Kafka/cloud streaming bridges.

- **[Samsara (Connected Operations Cloud)](https://samsara.com)**  
  Cloud and edge sensor platform processing real-time vehicle telematics, AI dashcam computer vision, and industrial equipment diagnostics across physical operations.

- **[PTC ThingWorx](https://ptc.com)**  
  Industrial IoT and edge analytics platform uniting OT device connectivity (Kepware), real-time anomaly detection, digital twin modeling, and augmented reality maintenance workflows.

- **[AWS IoT Greengrass](https://amazon.com)**  
  Open-source-backed edge runtime and cloud service enabling devices to act locally on generated data, execute Lambda/Docker components, run local ML inference, and sync with AWS IoT Core.

- **[Microsoft Azure IoT Edge](https://microsoft.com)**  
  Cloud-managed edge runtime deploying containerized Azure Stream Analytics, Azure Machine Learning models, and custom modules onto Linux and Windows edge gateways.

## Open-Source GitHub Projects

- **[LF Edge eKuiper](https://github.com)**  
  Lightweight, ultra-fast open-source IoT edge analytics and stream processing engine written in Go that executes SQL queries and AI/ML rules directly on resource-constrained edge gateways.

- **[EdgeX Foundry (LF Edge)](https://github.com)**  
  Vendor-neutral, open-source microservices framework acting as a universal edge interoperability layer bridging OT protocols (Modbus, OPC-UA, BACnet, MQTT) with edge analytics and cloud apps.

- **[Node-RED](https://github.com)**  
  Popular open-source, browser-based low-code flow programming tool built on Node.js for wiring together industrial hardware devices, MQTT brokers, APIs, and real-time edge logic.

- **[EMQX](https://github.com)**  
  Flagship, massively scalable open-source distributed MQTT broker written in Erlang/OTP capable of handling millions of concurrent IoT connections with a built-in SQL rules engine for edge routing.

- **[Eclipse Mosquitto](https://github.com)**  
  Lightweight, battle-tested open-source MQTT message broker written in C ideal for low-power single-board computers, embedded gateways, and local edge telemetry buses.

- **[NanoMQ](https://github.com)**  
  Ultra-lightweight, blazing-fast open-source MQTT broker and messaging bus written in C/NNG designed specifically for multi-core IoT edge hardware and software-defined vehicles.

- **[Apache NiFi & MiNiFi](https://github.com)**  
  Enterprise open-source dataflow automation platform with MiNiFi, a sub-100MB C++/Java edge agent built to collect, prioritize, filter, and securely forward telemetry from remote points of origin.

- **[Apache PLC4X](https://github.com)**  
  Universal open-source industrial IoT adapter library providing unified Java, Go, Python, and C APIs to communicate directly with Siemens S7, Modbus, EtherNet/IP, and OPC-UA PLCs.

- **[open62541](https://github.com)**  
  Open-source C implementation of OPC UA (IEC 62541) enabling secure, standards-compliant industrial machine-to-machine communication and edge telemetry extraction.

- **[ThingsBoard (Community Edition)](https://github.com)**  
  Comprehensive open-source IoT platform featuring a visual rule engine for real-time edge/cloud stream processing, device telemetry storage, alarm triggers, and interactive dashboards.

- **[Redpanda Connect (formerly Benthos)](https://github.com)**  
  High-performance, single-binary open-source stream processor written in Go with stateless Bloblang transformations, local disk buffering, and connectors for MQTT, Kafka, NATS, and S3.

- **[Fluent Bit](https://github.com)**  
  CNCF graduated, super-fast, lightweight telemetry processor written in C capable of filtering, aggregating, and executing SQL stream queries on logs and sensor metrics at the edge.

- **[Vector (Datadog)](https://github.com)**  
  High-throughput, memory-safe open-source observability and data pipeline built in Rust for transforming, sampling, and routing edge telemetry with reliable disk-backed buffers.

- **[InfluxDB & Telegraf](https://github.com)**  
  Leading open-source time-series database and plugin-driven edge collection agent featuring 300+ input plugins (MQTT, OPC-UA, Modbus, SNMP, system sensors) and local downsampling.

- **[TimescaleDB](https://github.com)**  
  Open-source time-series and analytical SQL database built on PostgreSQL offering automated continuous aggregates, hyperfunctions, and columnar compression for edge servers.

- **[QuestDB](https://github.com)**  
  High-throughput open-source time-series database engineered in Java/C++ with SIMD acceleration and InfluxDB Line Protocol support for ingesting millions of sensor rows per second.

- **[DuckDB](https://github.com)**  
  Zero-dependency, in-process analytical SQL OLAP engine ideal for running fast vectorized aggregations, window functions, and Parquet rollups directly on edge compute nodes.

- **[Eclipse Zenoh](https://github.com)**  
  Zero-overhead open-source pub/sub, storage, and distributed query protocol written in Rust unifying microcontrollers, robotics, edge gateways, and cloud analytics.

- **[NATS & JetStream](https://github.com)**  
  Lightweight open-source distributed messaging system supporting edge leaf nodes and persistent JetStream store-and-forward streams across intermittent edge-to-cloud connections.

- **[Frigate NVR](https://github.com)**  
  Open-source real-time AI computer vision and NVR platform engineered for local edge hardware (Coral TPU, OpenVINO, TensorRT) with native MQTT event publishing.

### Additional Strong Open-Source Options

- **[Apache StreamPipes](https://github.com)** — Self-service open-source Industrial IoT toolbox enabling non-technical OT/IT users to build real-time streaming analytics pipelines visually.
- **[Fledge (LF Edge)](https://github.com)** — Open-source IIoT edge framework focused on industrial sensor data buffering, south/north protocol plugins, and local ML anomaly detection.
- **[tdengine](https://github.com)** — High-performance open-source time-series database and stream processing engine purpose-built for Industrial IoT and connected vehicles.
