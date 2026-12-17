# Addison Smith

Controls Manager at STACK Infrastructure | Data Center BMS & EPMS | Ignition Gold | Applied AI

My background is BMS and SCADA for data centers and industrial plants, and I build applied AI and OT data tools for controls.

Industrial automation taught me how things actually break. Most of what I build here comes out of that: tooling for the OT data plane, and AI that assists an engineer without ever touching the building.

I also run [Sixophor Software](https://sixophor.com/), a family-run studio in Upstate South Carolina building websites, dashboards and workflow automation for small businesses.

## OT data infrastructure

| Project | What it does |
|---|---|
| [ot-stack](https://github.com/AddisonTech/ot-stack) | One-command Compose demo of the data plane: mosquitto → Iris → Clio |
| [Hermes](https://github.com/AddisonTech/Hermes) | OPC-UA bridge and MCP server for AI agent access to plant-floor data (Rust) |
| [Iris](https://github.com/AddisonTech/Iris) | MQTT/Sparkplug bridge: subscribe, expose via REST + MCP, forward to a historian |
| [Clio](https://github.com/AddisonTech/Clio) | Zero-infra SQLite time-series historian for the OT stack |
| [ModBridge](https://github.com/AddisonTech/ModBridge) | Modbus TCP collector in Rust: live polling, CSV logging, REST API. Python port: [ModBridge_py](https://github.com/AddisonTech/ModBridge_py) |
| [Mnemosyne](https://github.com/AddisonTech/Mnemosyne) | Immutable Modbus register ledger; every poll hashed into a tamper-evident chain |
| [Niagara_MCP](https://github.com/AddisonTech/Niagara_MCP) | MCP server for Tridium Niagara stations (points, BQL, alarms, history), imported from [mefodiytr/niagaramcp](https://github.com/mefodiytr/niagaramcp). I made it build standalone for Niagara 4.14 and 4.15 and fixed its alarm tools on the file-based alarm database |

## Applied AI for controls

| Project | What it does |
|---|---|
| [bms-alarm-triage-agent](https://github.com/AddisonTech/bms-alarm-triage-agent) | Turns a raw BMS alarm queue into a short ranked list of what to look at first. ANSI/ISA-18.2 classification, deterministic core, LLM only at the explanation step |
| [controls_submittal_review_agent](https://github.com/AddisonTech/controls_submittal_review_agent) | Cross-checks a controls submittal (drawings, points list, sequence of operation) and drafts review comments with evidence. Plain-code rule checks, with a local model sorting real errors from drafting conventions. Never approves or rejects |
| [power-dashboard](https://github.com/AddisonTech/power-dashboard) | Simulated data center electrical system (utility, UPS, generator, ATS, PDUs) with Modbus collection, alarm management, and trending. Trigger an outage and hand the alarm flood to the triage agent. [Live demo](https://power-dashboard-vd3w.onrender.com) |
| [Hyperbolic](https://github.com/AddisonTech/Hyperbolic) | AI supervisor on a simulated building district that tries to beat the stock control sequence on cost, emissions, and comfort. Deterministic safety envelope on every action. [Replay viewer](https://addisontech.github.io/Hyperbolic/) |
| [Argus](https://github.com/AddisonTech/Argus) | Watches live Modbus registers for anomalies and explains them in plain English |
| [Vision_Inspect](https://github.com/AddisonTech/Vision_Inspect) | Local VLM visual inspection: defect detection, OCR, anomaly classification |
| [Smith_Agentic](https://github.com/AddisonTech/Smith_Agentic) | Local multi-agent system on CrewAI + Ollama. No cloud dependencies |

## Other builds

| Project | What it does |
|---|---|
| [Stoa](https://github.com/AddisonTech/Stoa) | Daily stock trading system that has to beat just holding SPY, on risk, before it touches real money. Pre-registered trials and walk-forward validation, with every result published. [Report](https://addisontech.github.io/Stoa/) |
| [Easymoose-racing-software](https://github.com/AddisonTech/Easymoose-racing-software) | RFID chip timing for road races, built for my wife's running company. First live race: 18,344 tag reads, 143 finishers, results posted the same morning |

## Background

Vertiv → AIRSYS → Daedalus Industrial → Mantis Innovation → STACK Infrastructure. Switchgear wiring to controls management. Rockwell Studio 5000, FactoryTalk View, Ignition, Niagara, BACnet/Modbus. Ignition Gold certified. Finishing a BS in IT (AI/ML and Data Analytics) at ECPI, February 2027.

[Portfolio](https://addisontech.github.io) · [LinkedIn](https://linkedin.com/in/addison-smith-tech) · [Blog](https://addisonsmithdev.wordpress.com)
