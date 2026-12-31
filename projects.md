---
layout: page
title: Projects
permalink: /projects/
---

## ThinkEngine

I led the development of an AI-native security operations platform, covering
agent orchestration, security analytics, remediation workflows, and multi-tenant
isolation. The independent hosted offering has been discontinued. Portions of
the underlying work were released as open source or transitioned into separate
development initiatives. Implementation is private; the historical engineering
design is documented publicly.

- [ThinkEngine engineering documentation](https://docs.thinkengine.io/)
- [System and component architecture](https://docs.thinkengine.io/getting-started/architecture)
- [Agent orchestration](https://docs.thinkengine.io/platform/orchestration-architecture)
- [Host log aggregation and observability](https://docs.thinkengine.io/platform/observability-architecture)
- [ThinkEngine and SleuthGraph Engineering Retrospective](https://jynx84999.substack.com/p/thinkengine-and-sleuthgraph-engineering) (Known Hosts, December 2026)

## Sentinel (sentinel-maas)

Endpoint security agent written in Go. The design collects system and network
telemetry, supports integrity and posture checks, and aggregates findings into
local evidence and the former fleet ingestion pipeline. Synthetic validation
events were separated from live findings. Public distribution has ended; source
is private.

- [Sentinel runtime architecture](https://docs.thinkengine.io/sentinel/architecture)
- [Sensor and data flows](https://docs.thinkengine.io/sentinel/sensor-data-flows)
- [Historical fleet ingestion](https://docs.thinkengine.io/sentinel/fleet-architecture)
- [Sentinel MCP bridge](https://docs.thinkengine.io/sentinel/mcp-architecture)

## Darius

Dynamic application security testing scanner, part of the former ThinkEngine
suite. It is no longer publicly distributed; the [scanner architecture and
finding lifecycle](https://docs.thinkengine.io/darius/architecture) are documented.

## SleuthGraph

Graph-native OSINT investigation workbench I built around typed entities,
relationships, cases, and evidence. The independent hosted service and source
distribution have ended. The application and deployment repositories are
private.

- [Engineering overview](https://docs.thinkengine.io/sleuthgraph/overview)
- [System and component architecture](https://docs.thinkengine.io/sleuthgraph/architecture)
- [Investigation and data flow](https://docs.thinkengine.io/sleuthgraph/data-flow)
- [Security boundaries and evidence controls](https://docs.thinkengine.io/sleuthgraph/controls)
- [Engineering retrospective](https://jynx84999.substack.com/p/thinkengine-and-sleuthgraph-engineering) (Known Hosts)

## Grace (2016–2018)

A machine-learning search engine developed with a student team during
college. I was the lead developer of the search engine. The
2017 design combined web crawling, an inverted index, TF-IDF ranking,
machine-learning techniques and an Angular 2 interface backed by Python
services on IBM Bluemix. In 2018, the project expanded to a chatbot and a
mainframe-based prototype.

- [2017 Enterprise Computing Community Conference presentation](https://ecc.marist.edu/documents/745175/860856/Erisen.Sadik.+Grace+-+IBM+Presentation+2017-5%5B4%5D.pdf/4efdc75b-88fc-4156-99d8-86eb54cb97e3)
- [Grace retrospective](https://jynx84999.substack.com/p/ten-years-ago-i-built-an-ai-search) (Known Hosts, November 2026)

## Upstream, merged

**[PyRIT #1704](https://github.com/microsoft/PyRIT/pull/1704)**. RegexScorer
and CredentialLeakScorer. Makes credential leakage in model output measurable
instead of anecdotal.

**[PyRIT #1774](https://github.com/microsoft/PyRIT/pull/1774)**.
PromptInjectionScorer for OWASP LLM01.

**[PyRIT #1957](https://github.com/microsoft/PyRIT/pull/1957)**.
`safe_extract_zip` for remote dataset loaders. Path traversal in archive
extraction, an old bug class that reappears every time a framework starts
fetching datasets over the network.

**[osv-scanner #2837](https://github.com/google/osv-scanner/pull/2837)**. Skip
version comparison instead of panicking on unsupported ecosystems. A scanner
that crashes on an unrecognised ecosystem fails open in practice, because
people stop running it.

**[garak #1757](https://github.com/NVIDIA/garak/pull/1757)**. PDF injection
probe. Prompt injection hidden in document text (white on white, micro font,
overlay), plus a dominance detector that separates a model obeying the hidden
text from one quoting it. Merged 2026-12-01, shipped in v0.18.0, closes
[#841](https://github.com/NVIDIA/garak/issues/841).

**[PyRIT #2277](https://github.com/microsoft/PyRIT/pull/2277)**. Best-of-N
jailbreak plus a CharNoiseConverter. Ran the ASR sweep myself rather than
trusting the paper's numbers. Merged 2026-08-28, shipped in v1.1.0.

## Upstream, open

**[garak #2693](https://github.com/NVIDIA/garak/pull/2693)**. Adds a
configurable thinking option for Ollama generators while preserving default
behavior and checking client compatibility.

**[garak #2645](https://github.com/NVIDIA/garak/pull/2645)**. Prevents
thinking-only or token-limited empty Ollama responses from being scored as
successful probe outcomes. Proposed change returns no scorable response.

**[garak #2648](https://github.com/NVIDIA/garak/pull/2648)**. Adds a stricter
translation-probe detector as a conservative lower bound on injection
compliance. Evaluated using labeled outputs; precision and recall trade off.

**[garak #2040](https://github.com/NVIDIA/garak/pull/2040)**. Probe for SVG
injection: XXE and SSRF through model-emitted markup that a downstream
rasterizer renders. Filed the issue
([#1949](https://github.com/NVIDIA/garak/issues/1949)) and the probe. Open,
waiting on a maintainer call between this and a parallel submission.

**[osv-scalibr #2244](https://github.com/google/osv-scalibr/pull/2244)**.
Block external plaintext HTTP Maven registries by default.

**[claude-cookbooks #623](https://github.com/anthropics/claude-cookbooks/pull/623)**
and **[#631](https://github.com/anthropics/claude-cookbooks/pull/631)**.
Multimodal prompt injection defense, and an LLM output security scanner.

**[claude-code-security-review #104](https://github.com/anthropics/claude-code-security-review/pull/104)**.
Deserialization typo and exclusion list fix.

## Mine

**[engineering-lab](https://github.com/francose/engineering-lab)**.
Selected engineering laboratory documentation for SDR signal analysis, LoRa
mesh communications, connected-device security, and application security.

**[llm-sandbox-cwe-research](https://github.com/francose/llm-sandbox-cwe-research)**.
Code, data and experiments accompanying the agent-containment research.
Evaluates security boundaries for untrusted code.

**[garak-2451-labels](https://github.com/francose/garak-2451-labels)**.
Labeled translation-probe outputs for evaluating false positives and the
precision-recall tradeoff of injection detectors.

**[guardrails-owasp-llm02](https://github.com/francose/guardrails-owasp-llm02)**.
Guardrails AI validator for OWASP LLM02. Credential leaks, XSS, SQLi, shell
commands, path traversal in model output.

**[bidi_poc](https://github.com/francose/bidi_poc)**. Encoding and Unicode
attacks. Runnable PoCs plus a defender scanner.

**[sms_gateway_poc](https://github.com/francose/sms_gateway_poc)**. Carrier
email-to-SMS gateways. SMTP send, direct-to-MX, multi-carrier fanout, header
spoofing, defender scanner. Authorized testing only.

**[wifi_sense](https://github.com/francose/wifi_sense)**. Presence and motion
detection from WiFi signal analysis. Monitor-mode adapter, nothing else.

**[zig_pdf_fuzzer](https://github.com/francose/zig_pdf_fuzzer)**. PDF parser
fuzzing in Zig.

**[jynx-pi](https://github.com/francose/jynx-pi)**. Go networking exercise.
TCP/UDP scanner, HTTP proxy, request repeater, banner check, ICMP discovery.

**[windows_malware](https://github.com/francose/windows_malware)**. Living off
the land. PowerShell reverse shell staged over HTTP to a netcat listener. Lab
use.

**[jinx_web_framework](https://github.com/francose/jinx_web_framework)**.
Express-inspired web framework for Go.
