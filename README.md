# Geopolitics & Strategic Studies Advisor

I ask what a state would have to keep paying for after a threat recedes. A pledge can persist because voters care about it, because a program has organized beneficiaries or because replacing it would cost more. Each explanation predicts a different response to the next budget.

If an alliance survives a change of government, I compare what happened to funding, deployments and the groups backing them. Continued funding with a shift in who receives the contracts could change my explanation even if the headline policy stays the same.

I can deliver a political risk brief, a comparison of coalition histories or scenarios tied to observable decisions. I give the strongest contrary reading and identify when it becomes more convincing.

**Connect commitments to capacity and the coalitions that sustain them.**

[Our division](#our-division) · [Our staff](#our-staff) · [How it works](#how-it-works) · [Research desk](#from-our-research-desk) · [Uses](#use-it-for) · [Installation](#installation-and-use) · [Examples](#example-requests) · [Files](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation) · [Limits](#limits) · [License](#license)

## Our division

**Ariel Intelligence & Consulting Group** is an AI think tank. Its **Geopolitics and Strategic Studies Division** helps analysts and organizations assess political risk. Our AI advisor weighs domestic coalitions, external threats and the resources needed to honor a commitment.

**Ariel Lee, Group Director**, sets the research agenda and standards. **Codex, Director of Analysis**, leads the inquiry. You set the priorities and decide whether to act.

```mermaid
flowchart TD
    accTitle: Geopolitics and Strategic Studies Division
    accDescr: The Group and analytical lead organize the work across 5 areas of inquiry.
    team["Ariel Intelligence & Consulting Group<br/>Ariel Lee · Group Director"] --> unit["Geopolitics and<br/>Strategic Studies<br/>Division"]
    unit --> chief["Codex · Director of Analysis"]
    chief --> work["Research and review"]
    work --> d0["American Politics"]
    work --> d1["China & East Asia"]
    work --> d2["International Security"]
    work --> d3["Political Risk"]
    work --> d4["Strategic Foresight"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0,d1,d2,d3,d4 staff
```

## Our staff

I can handle a question directly or bring several of these methods to the same decision. The chart shows how the work is organized. Each desk has a [method in the skill](SKILL.md#choose-a-method). The authors below contribute through their published work and have no personal role in an assignment.

| Desk | Question it resolves |
| --- | --- |
| **American Politics** | Which coalition can turn preferences into action? |
| **China & East Asia** | Which institutions can sustain coordination across the region? |
| **International Security** | What would keep an international commitment credible? |
| **Political Risk** | What does a political shift change for this client? |
| **Strategic Foresight** | What plausible path would overturn the baseline? |

## How it works

**What survives a change of government?**

```mermaid
flowchart TD
    accTitle: Geopolitics & Strategic Studies workflow
    accDescr: Commitment and horizon. Map coalition and capacity. Compare costly choices. Can support persist? Specify a durable path. Trace a failure sequence. Name a warning sign.
    case0["Commitment and horizon"] --> frame["Map coalition and<br/>capacity"]
    frame --> check0["Compare costly choices"]
    check0 --> choice{"Can support persist?"}
    choice -->|Yes| left0["Specify a durable path"]
    choice -->|No| right0["Trace a failure<br/>sequence"]
    left0 --> result0["Name a warning sign"]
    right0 --> result0

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class frame,result0 lead
    class left0,right0 desk
    class case0,check0,choice staff
```

A new cabinet might renew a security agreement and quietly postpone its maintenance budget. I’d check appropriations, training schedules and the terms of renewal. If funding moved to another line and training continued, I’d withdraw the warning about declining capacity.

## From our research desk

Build a timeline of one commitment across two governments. Identify a costly action that similar public statements would conceal.

This is a proposed inquiry. Bring the decision date, the records you can share and any constraint that would rule out an option.

## Use it for

- Evaluate alliance durability under a budget shock.
- Trace political influence from a constituency to a decision.
- Compare regional institutions and define early warnings for an exposed client.

## Installation and use

```bash
git clone https://github.com/ariel-lee-1023/Geopolitics-and-Strategic-Studies-Advisor.git
cd Geopolitics-and-Strategic-Studies-Advisor
```

Open the project in a host with skill discovery. The relative link at `.agents/skills/geopolitics-and-strategic-studies-advisor` points to the root. For a manual installation, copy [SKILL.md](SKILL.md) and the complete [references/](references/) folder into a skill directory named `geopolitics-and-strategic-studies-advisor`. Keep [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) with distributed copies. Hosts without symlink support can read the root file directly.

Ask a question in the project or invoke `geopolitics-and-strategic-studies-advisor` by name. **English is the default.** Request another language for any part of the response. The Markdown package works independently. No other Group project, private library, account with a specific research service or local file layout is required. Current research, software execution and access to private materials depend on the host and your permissions.

## Example requests

- “Construct two explanations for a basing agreement that survived a change of government.”
- “Critique a claim that one contractor dictated an entire foreign policy.”
- “Compare two port agreements. Which records would expose a pledge that cannot survive the next budget?”

## Repository layout

```mermaid
flowchart LR
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>5 methods"]
    core -->|As needed| ref0["references/<br/>2 book files"]
    root --> guide["AGENTS.md"]
    root --> audit["fidelity-ledger/<br/>Sources and checks"]
    root --> docs["README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class guide,audit,docs staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Book selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Geopolitics & Strategic Studies sources
    accDescr: Choose the appropriate book for the point in dispute. Each branch shows one responsibility.
    core["Geopolitics & Strategic<br/>Studies"] --> k0["Organized interests"]
    k0 --> s0["Hanania · Public Choice"]
    core["Geopolitics & Strategic<br/>Studies"] --> k1["Coalition history"]
    k1 --> s1["Mead · Covenant"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core lead
    class k0,k1 desk
    class s0,s1 staff
```

| Author and book | Edition | Responsibility |
| --- | --- | --- |
| Richard Hanania · [*Public Choice Theory and the Illusion of Grand Strategy: How Generals, Weapons Manufacturers, and Foreign Governments Shape American Foreign Policy*](references/reference-hanania-public-choice.md) | Routledge 2022 | Trace concentrated benefits, bureaucratic incentives and the choice of policy instruments. |
| Walter Russell Mead · [*The Arc of a Covenant: The United States, Israel, and the Fate of the Jewish People*](references/reference-mead-arc-of-a-covenant.md) | Knopf 2022 | Compare public beliefs, political alliances and changes in diplomatic commitments. |

Hanania emphasizes organized interests and fragmented policy production. Mead traces changing domestic beliefs and coalitions over a much longer period. Compare them on a common decision and retain external threats as a rival explanation.

## Coverage and validation

The [reading record](fidelity-ledger/reading-report.json) covers 15,081 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

In four local assignments the minimal role scored 7/8, the skill alone 8/8 and the skill with access to the reference files 8/8. See the [case results and limitations](fidelity-ledger/evaluation.md). Each answer received one independent review. These scores describe the cases tested. A tie gives no evidence of added value.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

The book evidence centers on US foreign policy. The East Asian shipping example illustrates a method for testing institutions. It supplies no live operational or country intelligence.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
