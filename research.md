---
layout: page
title: Research
permalink: /research/
---

What I'm working on. Each area has something public attached to it: a
contribution, a tool, or a paper.

## Mathematical modeling and signal processing

### Quantitative EEG and neurofeedback

My earlier college research included quantitative EEG and neurofeedback.
As part of a student research team, I investigated changes
in brain activity and self-reported anxiety during infraslow fluctuation
training. Our poster received first place in its division of the
Microbiology and Immunology category at the 2018 MACUB conference. The
published abstract describes preliminary findings, not established clinical
efficacy.

- [Conference abstract (In Vivo, 2019)](https://macub.org/wp-content/uploads/2019/02/Winter-2019-In-Vivo-010319b.pdf#page=65)
- [Conference award record](https://macub.org/wp-content/uploads/2019/02/Winter-2019-In-Vivo-010319b.pdf#page=19)

### Time-series forecasting

Separately, I have been exploring how machine-learning models handle
sequential numerical data. I ran exploratory forecasting experiments with
TimesFM on historical atmospheric carbon dioxide measurements and sunspot
records on a local CPU.

These experiments prompted me to revisit Grace, my earlier machine-learning
search engine. I discuss the forecasting experiments and their connection to
that earlier work in my [Grace retrospective](https://jynx84999.substack.com/p/ten-years-ago-i-built-an-ai-search).

## Adversarial evaluation of LLM and agentic systems

Most of my time. Injection that survives a real pipeline, scoring harnesses
that measure it, and jailbreak techniques worth putting into a framework other
people run.

The work so far: prompt injection and credential-leak scoring in PyRIT, a
Best-of-N jailbreak implementation, a PDF injection probe for garak with a
detector that separates a model obeying hidden text from one quoting it, an
SVG injection probe for garak still in review, an OWASP LLM02 output
validator.

One thing I keep coming back to. Most published injection results are measured
against a bare model. The number I want is how much of it still works with a
retrieval pipeline, a system prompt, a tool allowlist, and an output filter in
the way. That gap is the actual risk estimate, and almost nobody reports it.

## Agent containment and egress

An agent that can reach the network makes most other controls advisory.
Capability scoping, token exchange, and treating egress as the control plane
rather than sandboxing as a checkbox.

The syscall side of it is written up with Todd Outten: whether a seccomp
argument-inspection gate actually contains an agent, and what does. See
[publications]({{ '/publications/' | relative_url }}).

The study measures system-level behavior independently of the agent's reported
results. This is also a broader systems engineering problem that connects to
mathematical modeling and signal processing. Verification requires comparing
observable behavior against defined constraints and accounting for the limits
of the available evidence.

## Supply chain

Contributions to Google's OSV tooling. A crash fix in the scanner's version
comparison, and blocking plaintext HTTP Maven registries by default in
SCALIBR's datasource client.

## Encoding and parser attack surface

Unicode attacks that get through review because the text looks fine. Trojan
Source, homographs, overlong UTF-8, null-byte truncation. PoCs and a defender
scanner in [bidi_poc](https://github.com/francose/bidi_poc).

Related: memory safety across build modes in languages that claim to give it to
you for free. Wrote that one up, see
[publications]({{ '/publications/' | relative_url }}).

## Messaging identity

Sender verification and impersonation surface in carrier and business
messaging. Email-to-SMS gateways, RCS, iMessage business channels. PoCs and a
defender scanner in
[sms_gateway_poc](https://github.com/francose/sms_gateway_poc).

## Passive RF sensing

Radio-frequency measurements are another form of time-series data. Changes in
the physical environment can alter the strength and structure of a received
wireless signal. The engineering question is how much the measurements can
tell us about those changes, and how reliably.

My [wifi_sense](https://github.com/francose/wifi_sense) project explores
received signal strength (RSSI) and channel state information (CSI) as
measurement sources. The prototype compares frequency-domain and
time-frequency representations of signal variation. Its scope is
experimental presence and motion sensing, not a validated measurement
system.

The main research questions are signal quality, interference, environmental
variability, uncertainty and reproducibility. A change in a wireless
measurement is not by itself proof of a particular physical event.
Meaningful evaluation requires controlled, consent-based experiments and
independent reference measurements.

This connects to my broader interest in signal processing and robotic
perception. An autonomous system needs to distinguish reliable sensor
observations from noise and incomplete evidence. I am interested in how
these measurements can be evaluated for that purpose, alongside the privacy
and security implications of sensing physical environments.

## Engineering laboratory documentation

My [engineering lab documentation](https://github.com/francose/engineering-lab) covers exploratory radio receiver
and LoRa studies, local connected-device management and control interfaces,
and defensive application security. The reports distinguish recorded
observations from hypotheses and proposed validation, and document limitations
without disclosing private laboratory data.

## OSINT tradecraft

Passive collection, pivot chains, and documenting a finding so someone else can
audit the reasoning. Also the product side of it:
[SleuthGraph](https://docs.thinkengine.io/sleuthgraph/overview) was my
graph-native investigation workbench. The hosted offering and public software
distribution ended; its engineering documentation remains public.
