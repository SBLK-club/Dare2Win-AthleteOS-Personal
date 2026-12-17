# SBLK.club Dare2Win AthleteOS – Personal Edition

### The AI-native Personal Health & Performance Agent for Professional Athletes

*Develop the athlete. Empower the athlete. Sustain the career.*

**DARE2WIN. DARE2OWN. DARE2LAST.**

Powered by [Hermes Agent](https://github.com/NousResearch/hermes-agent), [Hermes Mobile](https://hermesagent.com/docs/user-guide/mobile), the Oura Cloud API and an athlete-owned longitudinal Case Capsule.

**Version:** 0.3 | **Status:** Synthetic-data pilot | **Platform:** Ubuntu 24.04 / Hostinger VPS | **Interface:** iOS & Android via Hermes Mobile

An initiative of [SBLK.club](https://sblk.club/) and [SBLK DARE2WIN](https://sblk.club/dare2win/).

---

## Vision

Professional athletes generate increasing amounts of information through wearable devices, training sessions, competitions, physiological measurements, coaching interactions and personal observations.

Yet much of this information remains fragmented across different applications, devices and institutional systems.

Dare2Win AthleteOS Personal Edition is designed to give each athlete a dedicated personal AI agent that helps them accumulate, understand, control and retain their longitudinal health and performance intelligence throughout their professional career.

The athlete's personal agent combines:

- Physiological and recovery intelligence.
- Individual performance baselines.
- Training and competition load.
- Athlete-reported outcomes.
- Evidence-grounded interpretation.
- Persistent personal context.
- Sustainable career development principles.

The athlete remains in control. The agent supports, but does not replace, qualified coaches, sports scientists or healthcare professionals.

## The SBLK Philosophy

| Principle | Purpose |
|---|---|
| **DARE2WIN** | Develop the capabilities required to realize individual sporting potential. |
| **DARE2OWN** | Empower athletes to control their data, decisions and economic future. |
| **DARE2LAST** | Build sustainable professional careers rather than pursue short-term success at the expense of long-term health. |

These principles are reflected in the agent's SOUL.md, ROGER.md and specialist Agent Skills.

## Architecture

The Personal Edition combines four technological components:

1. **Hermes Mobile:** The athlete's personal interface on iOS and Android.
2. **Hermes Agent:** The agentic runtime, persistent context, specialist skills and workflow orchestration.
3. **Oura Cloud API:** Authorized access to physiological measurements and recovery indicators.
4. **Athlete Case Capsule:** Portable longitudinal information infrastructure based on DuckDB, Parquet and structured data schemas.

The Personal Edition does not require Buzz.

```mermaid
flowchart TD
    A[Athlete] <-->|Personal interaction| M[Hermes Mobile]
    M <-->|Secure HTTPS| H[Dedicated Hermes Agent]
    S[DARE2WIN Skills and ROGER.md] --> H
    H <-->|MCP| C[Athlete Case Capsule]
    O[Oura Ring and App] --> API[Oura Cloud API]
    API --> I[Authorized OAuth Connector]
    I --> C
    C --> P[DuckDB and Parquet]
    C -.->|Future authorized sharing| T[Coaches and Research Partners]
```

## Specialist Agent Skills

### Recovery Intelligence

- Personal-Recovery-Insights
- Wearable-Time-Series-Analysis
- Personal-Baseline-Intelligence
- Recovery-Trajectory-Analysis
- PROM-DMO-Concordance
- Physiological-Recovery-Intelligence
- Evidence-Grounded-Interpretation

### Athlete Performance Intelligence

- Athlete-Recovery-Twin
- Elite-Tennis-Performance
- Training-Load
- Nutrition
- Behavioral-Change
- Return-to-Sport
- Dare2Last

### Orchestration Skills

- Daily-Athlete-Briefing
- Competition-Recovery-Intelligence
- Athlete-Coach-Reporting

The current release includes 14 reconstructed pilot adaptations of previously developed skill concepts and three new orchestration skills. Reconciliation with the original MUOVITI and Dare2Win skill libraries is planned.

## Oura Integration

The Oura connector implements:

- OAuth 2.0 authorization.
- Encrypted credential storage.
- Token refresh.
- API synchronization and pagination.
- Wearable data normalization.
- Source attribution and missing-data handling.

Oura measurements are imported into the Athlete Case Capsule through a separate synchronization process.

The agent accesses controlled analytical functions through MCP rather than receiving unrestricted access to wearable credentials or the underlying database.

Live Oura account integration remains subject to developer application registration, vendor permissions and end-to-end testing.

## The Athlete Case Capsule

The Athlete Case Capsule is the longitudinal information object at the heart of AthleteOS.

It is designed to retain continuity throughout the athlete's career, independently of changes in wearable devices, coaching teams or AI model providers.

Version 0.3 includes:

- DuckDB-based storage.
- Portable Parquet exports.
- Normalized wearable observations.
- Training session records.
- Athlete check-ins.
- Deterministic personal baseline comparisons.
- Measurement provenance.
- Separation of synthetic and live datasets.

Future releases will introduce athlete-managed consent, selective sharing, report persistence and controlled collaboration with coaches and research partners.

## MCP Tools

The initial implementation exposes four read-only analytical tools:

| Tool | Purpose |
|---|---|
| capsule_status | Data availability and freshness |
| capsule_summary | Descriptive metric summaries |
| capsule_compare | Personal baseline comparisons |
| capsule_context | Training and athlete check-in context |

Oura synchronization and data entry currently operate through separate local commands.

## Intended Athlete Experience

The athlete interacts with their dedicated Dare2Win agent through natural conversation.

Example questions:

- How has my physiological recovery developed since my last tournament?
- Compare my recent sleep and HRV with my personal baseline.
- Summarize my training load over the past seven days.
- What information is missing before discussing my next training block with my coach?
- Prepare a draft weekly performance report for my coaching team.

All interpretations must acknowledge measurement limitations, missing data and uncertainty.

Physiological indicators alone do not establish medical readiness or clearance for intensive training.

## Getting Started

### Prerequisites

- Ubuntu 24.04 Linux VPS.
- Dedicated unprivileged server user.
- Hermes Agent installation.
- Supported AI model provider.
- Secure HTTPS connectivity.
- Hermes Mobile for iOS or Android.
- Oura account and developer authorization for live integration.

### Installation

```bash
git clone https://github.com/SBLK-club/Dare2Win-AthleteOS-Personal.git

cd Dare2Win-AthleteOS-Personal

bash install-personal.sh
```

The installation script prepares the Python environment, installs dependencies, runs tests, initializes the synthetic Athlete Capsule, generates a Parquet export and prepares Hermes MCP configuration.

Hermes installation, mobile connectivity and live Oura authorization require separate configuration.

See:

- [Deployment Guide](docs/DEPLOY.md)
- [Athlete Onboarding Guide](docs/ONBOARDING.md)
- [Test Results](docs/TEST-RESULTS.txt)

## Pilot Status

Version 0.3 is an initial synthetic-data engineering demonstrator.

Included:

- 17 specialist and orchestration skills.
- 90-day synthetic athlete dataset.
- Oura OAuth and synchronization implementation.
- DuckDB and Parquet Capsule implementation.
- MCP analytical server.
- Automated integration tests.
- Hostinger deployment instructions.

Six tests passed in the original development environment. Two dependency-based integration tests remained pending.

Live deployment, mobile integration and real Oura account synchronization have not yet been validated.

## Athlete Sovereignty and Privacy

Dare2Win follows the principle that athletes should retain meaningful control over their longitudinal information.

The intended governance framework includes:

- Individual athlete authorization.
- Purpose-specific access permissions.
- Data portability.
- Separation of personal, coaching and research information.
- Explicit approval before disclosure to third parties.
- Independent review of analytical methods.
- Human-led coaching decisions.

Version 0.3 does not yet implement a production consent ledger, athlete-controlled cryptographic keys, a coach portal, multi-tenant access controls or automatic research sharing.

These are development objectives, not existing production capabilities.

Never store athlete data, API credentials, OAuth tokens or personal session histories in the GitHub repository.

## Personal Edition and Team Edition

The Personal Edition complements the existing [Dare2Win AthleteOS Team Edition](https://github.com/SBLK-club/Dare2Win-AthleteOS).

| Personal Edition | Team Edition |
|---|---|
| Individual athlete | Multidisciplinary performance team |
| Hermes Mobile | Buzz |
| Personal agent | Eight specialist agents |
| Athlete-controlled intelligence objective | Collaborative development workflows |
| Individual Athlete Capsule | Future authorized Capsule views |

Both editions share the DARE2WIN, DARE2OWN and DARE2LAST philosophy.

## Research and Development

Dare2Win AthleteOS provides a proposed technological foundation for scientific collaboration in:

**Athlete-Owned Multimodal Health and Performance Intelligence**

Potential research areas include longitudinal wearable analytics, athlete-reported outcomes, training-load interpretation, recovery trajectories and human–AI coaching collaboration.

Potential research and industry partners include university sports science and data science departments, professional athlete development programmes and wearable technology providers.

No institutional partnership, athlete participation or commercial endorsement is implied by this repository.

## Disclaimer

Dare2Win AthleteOS is a research and development initiative. It is not clinically validated and is not intended to diagnose, treat or predict medical conditions, provide medical clearance or independently prescribe training.

The athlete and qualified human performance team remain responsible for sporting and health decisions.

---

**SBLK.club – DARE2WIN. DARE2OWN. DARE2LAST.**

https://sblk.club/dare2win/
