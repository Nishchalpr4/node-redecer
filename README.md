# Node Reducer: Multi-layer Graph Architecture (Production Blueprint)

## 1. Overview
The Node Reducer is a sophisticated filtering Layer designed to manage Knowledge Graph complexity. it separates high-signal "Active" data (for analysis) from background "Cold" data (for record-keeping).

---

## 2. Architecture Diagram

```mermaid
graph TD
    subgraph "Extraction Layer"
        LLM[Extractive Pipeline] -->|Raw Payload|LG[LogicGuard Healing]
    end

    subgraph "Significance Tier"
        LG -->|Candidate Graph|NR[Node Reducer Engine]
        NR -->|Significance Score|S1{Score >= 5.0?}
        S1 -->|Yes|ACT[ACTIVE: is_active=True]
        S1 -->|No|CLD[COLD: is_active=False]
        CLD -->|Promotion Loop|NR
    end

    subgraph "Persistence (Neon DB)"
        ACT --> DB1[(Active Entity Master)]
        CLD --> DB1
        DB1 -->|Flag Set|UI[Visualization Dashboard]
        DB1 -->|Context Window|AGN[AI Summaries / RAG]
    end
```

---

## 3. Product Features & Implementation

### A. Significance Scoring (The Brain)
Every node starts with a score of 0. Points are awarded based on:
- **Type Weighting (+5.0)**: Automatic for LegalEntity, ProductDomain, etc.
- **Connectivity (+1.5 per rel)**: Reward nodes that are central to the current text.
- **Data Density (+2.5)**: Reward nodes with Descriptions or QuantData.
- **Structural Integrity (Survival)**: If a node is a bridge between two Active nodes, it **never** becomes Cold.

### B. Manual User Overrides (Pinning)
A new `is_pinned` column allows users to manually click any node in the UI and "Pin" it.
- **Effect**: Pinned nodes are **always Active**, even if they have 0 connections or low scores. This ensures the user has ultimate control.

### C. Promotion & Growth Reactions
| Scenario | Action | WHY? |
| :--- | :--- | :--- |
| **New Data Arrival** | Re-evaluate Cold nodes. | A footnote today might be a main chapter tomorrow. |
| **Cross-Doc Match** | Combine connectivity. | Multiple "weak" mentions across 5 documents can create a "strong" Active node. |
| **Bridge Promotion** | Auto-activate if it connects two Active nodes. | Ensures no "Ghost Links" where Active nodes are disconnected because of a Cold bridge. |

---

## 4. Tradeoffs & Performance

- **Pro (High Signal)**: Visualizations stay clean; LLM tokens are used on the most important 5% of the graph.
- **Pro (Traceability)**: Nothing is ever deleted. If a user deep-dives, the Cold Graph is there.
- **Con (Latency)**: Adds ~100-200ms of extra processing time during ingestion for score calculation.
- **Optimization**: We use **Bloom Filters** in memory to quickly check which nodes are already Active in the DB before re-calculating scores.

---

## 5. Summary of Implementation Steps
1.  **DB Migration**: Add `is_active` and `is_pinned` columns to `entity_master`.
2.  **LogicGuard integration**: Call `NodeReducer.evaluate(payload)` before saving.
3.  **UI Filter**: Update API to return `nodes where is_active=TRUE or is_pinned=TRUE`.

---

> [!NOTE]
> This design follows the "Platinum Standard" for Knowledge Graphs, where recall is captured by the LLM, but clarity is enforced by the system.
