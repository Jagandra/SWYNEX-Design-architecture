# SWYNEX-Design-architecture

Task 1 architecture submission for the SWYNEX Cloud Computing Internship (`SWX-2026-010554`, Demo web deployment simulated project).

## Architecture Diagram
See `architecture-diagram.png` — **SWYNEX Task 1 - Architecture (Bus Fare Gate Analogy)**.

### Boundaries & Flow
- **1. Identity Boundary (Tap Card):** Tester Role (no real keys) -> Mock Auth (test token only) -> passes `Token` to the Entry Gate.
- **2. Network Boundary (FARE GATE - Route Check):** Entry Gate -> Sandbox (`localhost:8080 | preview.swynex.test`) -> checks `component`, `environment`, `requests`, `storage_gb`, and `unit_cost` (read-only access to storage) -> runs checks (`T01 OK`, `T02 Missing`, `T03 Limit Hit`) -> outputs `Pass = Review | Fail = Hold` and logs the result.
- **3. Storage Boundary (Trip Log):** Read-only inputs (`practice-data.csv`, `mock-input.json`, `data-dictionary.csv`) -> output log (`validation-output.csv`).

## Tools & Setup
- **Diagramming:** draw.io (exported as `architecture-diagram.png`).
- **Hosting:** Public GitHub repository (`SWYNEX-Design-architecture`).
- **Reproduction:** Open `architecture-diagram.png` to review the boundary flow; pair with the supplied input files and validation log for test verification.

## Assumptions & Decisions
- Kept all five schema fields (`component`, `environment`, `requests`, `storage_gb`, `unit_cost`) and their units without silently replacing missing values.
- Separated validation outcomes into `Pass = Review` and `Fail = Hold` across normal (`T01 OK`), missing/empty (`T02 Missing`), and constraint/limit violation (`T03 Limit Hit`) checks.
- Used a bus fare gate analogy to keep identity, routing, and storage boundaries easy for reviewers to trace.

## Synthetic Data & Security
All inputs and test cases are synthetic/fictional practice data for a simulated deployment. No credentials, API keys, PII, real accounts, or production systems are used.

## Limitations
- Simulated sandbox design only; no live cloud infrastructure or automated CI/CD pipeline is deployed.
- Only the exported PNG diagram is stored in the repository (no separate `.drawio` source file).
