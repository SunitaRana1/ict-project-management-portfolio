# ICT Project Management Portfolio — Whakakori Together (CSMAX570)

**Client:** Rauawaawa Kaumātua Charitable Trust (Hamilton, Aotearoa New Zealand)  
**Role:** ICT Project Manager, UI/UX Designer & QA Lead  
**Delivery Framework:** Agile Scrum (3 Sprints, July – October 2026)  
**Source Code Repository:** [SunitaRana1/Whakakori-Together](https://github.com/SunitaRana1/Whakakori-Together)

---

## 1. Jira Agile Execution & Timeline

To manage scope pivots, bilingual UI accessibility requirements, and client handover milestones, the project was governed in Jira (`WT`) across **4 Epics** and **8 User Stories (`WT-13` – `WT-20`)** spanning three sequential sprints.

### Active Sprint 3 Board (`15 Sep – 23 Oct 2026`)
![Jira Sprint 3 Board](./jira-sprint3-board.png)

### Project Roadmap & Epic Timeline (`July – October 2026`)
![Jira Project Timeline](./jira-timeline.png)

---

## 2. Project Charter Summary

| Governance Area | Project Specification |
| :--- | :--- |
| **Project Title** | Whakakori Together — Zero-Hardware Interactive Movement & Aotearoa Quiz Platform |
| **Client Organization** | Rauawaawa Kaumātua Charitable Trust |
| **Problem Statement** | Kaumātua required an accessible, culturally grounded movement and cognitive engagement tool without costly wearables, handheld controllers, or complex setup. |
| **Strategic Scope Pivot** | Transitioned from an initial controller-based fishing game concept to a browser-based webcam pose-recognition experience supporting both Standing and Seated mobility modes. |
| **Key Milestones** | • **Sprint 1 (20 Jul – 10 Aug 2026):** Stakeholder discovery, scope pivot & Preliminary Study report<br>• **Sprint 2 (11 Aug – 14 Sep 2026):** Equal Standing/Seated mode UX, stacked English/te reo Māori labels & First Prototype<br>• **Sprint 3 (15 Sep – 23 Oct 2026):** Rear-facing hand-raise quiz, camera mirror fix, 5s accessibility fallbacks, 67 automated QA tests & Final Client Handover |

---

## 3. Requirements Traceability Matrix (RTM)

| Req ID | Stakeholder Need | Jira Epic & Story | Verification & Deliverable | Status |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-01** | Zero-hardware accessibility without handheld controllers | `WT-1` / `WT-13` | Browser webcam PoseNet avatar tracking validated in Preliminary Study | Done |
| **REQ-02** | Equal dignity for seated and standing kaumātua | `WT-1` / `WT-14` | Side-by-side Standing (*E tū*) & Seated (*E noho*) mode selector | Done |
| **REQ-03** | Bilingual cultural alignment in English & te reo Māori | `WT-1` / `WT-15` | High-contrast stacked bilingual labels across all navigation and quiz views | Done |
| **REQ-04** | Intuitive left/right hand-raise quiz selection without mirror confusion | `WT-2` / `WT-16`, `WT-17` | Rear-facing hand-raise visual guide (`Left = A`, `Right = B`) + `257x257` tensor horizontal mirror correction | Done |
| **REQ-05** | Culturally relevant Aotearoa New Zealand trivia content | `WT-2` / `WT-18` | 10 fact-checked NZ heritage, flora/fauna & geography questions (DOC, NIWA, Manaaki Whenua sources) | In Review |
| **REQ-06** | Graceful fallback when webcam permissions are denied or unavailable | `WT-3` / `WT-19` | 5-second auto-timer fallback + large on-screen `A` / `B` touch/click buttons | Done |
| **REQ-07** | Production stability and structured client UAT handover | `WT-4` / `WT-20` | 67 automated Vitest / Testing Library checks + Phase 2 Rauawaawa UAT handover guide | Scheduled |

---

## 4. RAID Log (Risks, Assumptions, Issues & Dependencies)

| Type | ID | Description & Impact | Mitigation / Resolution | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Risk** | **R-01** | Webcam horizontal mirroring causes users to raise the wrong hand for Option A/B. | Fixed horizontal canvas flip prior to `257x257` PoseNet tensor preprocessing (`WT-17`) and added rear-facing guide (`WT-16`). | Closed |
| **Risk** | **R-02** | Shared community tablets/PCs at Rauawaawa may block or lack camera access. | Implemented automatic 5-second countdown fallback and large clickable `A`/`B` buttons (`WT-19`). | Closed |
| **Assumption** | **A-01** | Kaumātua sessions are facilitated in well-lit community rooms with stable Wi-Fi. | Verified lighting tolerances and bundled quiz assets locally for low-latency loading. | Validated |
| **Issue** | **I-01** | Initial controller-based fishing prototype created hardware and mobility barriers for seated participants. | Executed formal scope pivot in Sprint 1 (`WT-13`) to zero-hardware webcam movement with dedicated Seated (*E noho*) mode. | Resolved |
| **Dependency** | **D-01** | Phase 2 live user acceptance testing (UAT) depends on Rauawaawa Trust scheduling ethics-approved kaumātua sessions. | Packaged complete UAT facilitation protocol and 67 automated regression tests for seamless Phase 2 transition (`WT-20`). | Active |
