# Telengard_Remastered_1.1

Commodore 64 dungeon crawler in BASIC + 6502 assembly, remastered to 250 levels with machine-language renderin

![Telengard_Remastered_1.1 Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (BASIC/Assembly)"]
        UI["Root Entry"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["CBM PRG Studio Project, Graphics, docs"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["Local Runtime"]
        Audit["[AUDIT] No automated test suite detected"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>
