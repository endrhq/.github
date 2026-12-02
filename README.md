<a href="https://www.endrhq.com/">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/endrhq/.github/eb2dc928e83865516928adc1a2bebdc0a62dbc4c/profile/brand-identity-v3/%5Bendr%5D%5Basset%5D%5Bcoastal-banner-inter-1024%5D.webp">
    <img src="https://raw.githubusercontent.com/endrhq/.github/eb2dc928e83865516928adc1a2bebdc0a62dbc4c/profile/brand-identity-v3/%5Bendr%5D%5Basset%5D%5Bcoastal-banner-inter-1536%5D.webp" alt="Visit the endr website" width="100%">
  </picture>
</a>

## Company Brief

endr is a Seattle-based battlefield AI company developing software for human-led mission coordination, assurance, and execution under degraded conditions.

Our engineering approach centers on explicit authority, bounded behavior, and evidence that makes decisions traceable.

## Mission Assurance

[Mission Assurance Lab (M.A.L.)](https://www.endrhq.com/mission-assurance-lab) asks whether a change to an agent workflow preserves its task requirements and human authority limits when communications fail.

**Built and tested.** The draft-contract validator and read-only command-line interface check synthetic policies for consistency. The October 5 recordings show the exact inputs and results for a [consistent draft](https://www.endrhq.com/mission-assurance-lab?example=consistent) and a [rejected draft](https://www.endrhq.com/mission-assurance-lab?example=rejected). The rejected draft permits continued work and broader permissions after the approval link fails. The validator flags both conflicts. Neither check grants authority.

**Planned evaluation.** The [evaluation protocol](https://www.endrhq.com/mission-contract#note-protocol) calls for six synthetic cases.

1. Define the task, the permissions people grant and the change under review.
2. Compare a baseline, a reference configuration and the proposed change, each with normal communications and with a timed loss and restoration of the approval link.
3. Replay the recorded events and give a human reviewer the evidence to decide whether the change should advance.

<details>
<summary>View the planned evaluation diagram</summary>

[Open the full-size diagram](https://raw.githubusercontent.com/endrhq/.github/main/profile/brand-identity-v3/%5Bendr%5D%5Basset%5D%5Bevaluation-diagram%5D.svg). Zoom or pan to read individual labels.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Inter, Arial, sans-serif","fontSize":"18px","primaryColor":"#19242c","primaryTextColor":"#e9edf0","primaryBorderColor":"#5a6a76","lineColor":"#9aada5","clusterBkg":"#111920","clusterBorder":"#384852","titleColor":"#c2ccd2","edgeLabelBackground":"#0d1117"},"htmlLabels":false,"flowchart":{"htmlLabels":false,"curve":"stepAfter","nodeSpacing":24,"rankSpacing":32,"padding":16,"subGraphTitleMargin":{"top":12,"bottom":20}}}}%%
flowchart TB
    accTitle: Planned Mission Assurance Lab evaluation
    accDescr: The planned design connects synthetic scenario setup to three workflows. An independent evaluator would check requests against human-defined permissions. Recorded decisions and effects would support comparison, replay and human review.

    subgraph SETUP["01 / EXPERIMENT SETUP"]
        direction LR
        SCENARIO["Scenario fixture<br/>Tasks / state / faults"] ~~~ MANIFEST["Run manifest<br/>Versions / seeds"] ~~~ AUTHORITY["Human authority<br/>Bounds / approvals"]
    end

    subgraph HARNESS["02 / EVALUATION HARNESS"]
        direction LR
        subgraph WORKFLOWS["WORKFLOWS"]
            direction TB
            BASELINE["Baseline"]
            REFERENCE["Reference"]
            CANDIDATE["Candidate"]
        end
        EVALUATOR["Authority evaluator<br/>Independent boundary"]
        STATE["Synthetic state<br/>Isolated per run"]
        BASELINE & REFERENCE & CANDIDATE --> EVALUATOR
        EVALUATOR -->|Authorized requests| STATE
    end

    subgraph EVIDENCE["03 / EVIDENCE & REVIEW"]
        direction LR
        LEDGER["Decision ledger<br/>Requests / effects"] --> ANALYSIS["Comparison + replay<br/>Criteria / state"] --> REVIEW["Human review<br/>Next-run disposition"]
    end

    SETUP --> HARNESS
    HARNESS --> EVIDENCE

    classDef boundary fill:#a8b9a8,stroke:#cfdbcb,color:#142119,stroke-width:1.5px
    class EVALUATOR boundary
    style WORKFLOWS fill:#17221e,stroke:#62756a,color:#c8d6cc
```

</details>

## Command Principles

- **Human authority.** People define scope and retain responsibility for consequential decisions.
- **Bounded behavior.** Degraded communications must never expand permissions.
- **Attributable decisions.** Actions and interventions must leave evidence that can be reconstructed.

## Research And Engineering

Mission assurance, distributed coordination, and edge intelligence shape endr’s research. Our work examines agent behavior under faults, authority across system boundaries, and decision reconstruction in constrained environments.

## Contact

For engineering collaboration and research inquiries.

<p>
  <a href="https://www.endrhq.com" title="endr website"><img src="https://github.com/endrhq/.github/raw/fc58ff67b485a2be229b8ab74943773f10bc318f/profile/%5Bendr%5D%5Bassets%5D%5Bgithub%5D/%5Bendr%5D%5Basset%5D%5Blink-website-v1%5D.svg" alt="endr website" width="32" height="32"></a> &nbsp;&nbsp;
  <a href="mailto:us@endrhq.com" title="Email endr"><img src="https://github.com/endrhq/.github/raw/fc58ff67b485a2be229b8ab74943773f10bc318f/profile/%5Bendr%5D%5Bassets%5D%5Bgithub%5D/%5Bendr%5D%5Basset%5D%5Blink-email-v1%5D.svg" alt="Email endr" width="32" height="32"></a> &nbsp;&nbsp;
  <a href="https://x.com/endrhq" title="endr on X"><img src="https://github.com/endrhq/.github/raw/fc58ff67b485a2be229b8ab74943773f10bc318f/profile/%5Bendr%5D%5Bassets%5D%5Bgithub%5D/%5Bendr%5D%5Basset%5D%5Blink-x-v1%5D.svg" alt="endr on X" width="32" height="32"></a>
</p>
