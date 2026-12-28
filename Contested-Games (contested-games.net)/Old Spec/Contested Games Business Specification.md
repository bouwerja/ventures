## Introduction

The business is a gaming platform that allows users to pay an entry fee to participate in "for-fun" tournaments. In these tournaments, users earn "XP" based on their performance, and those who exceed a specific XP threshold are automatically entered into a separate, promotional prize draw. This model is designed to operate as a promotional competition under the South African Consumer Protection Act (CPA), where the tournament entry fee covers the gaming service itself, while the prize draw serves as an ancillary, "for-fun" marketing benefit rather than a paid gambling activity.

Technologically, the platform utilizes a stack consisting of SvelteKit for the frontend and Golang for the backend, with a PostgreSQL database for reliable data storage. A critical component of the architecture is a dedicated "Compliance Engine" and an immutable, append-only `audit_logs` database table, which ensures that all entry events are tracked and tamper-proof. This backend design is specifically architected to provide independent auditors with verifiable, automated reports, ensuring that the XP-to-entry mapping and the random prize draw process remain transparent and compliant with CPA requirements.

## Audit Log System (PaperTrail)

The primary objective of this system is to maintain an immutable, verifiable record of all user activities that contribute to competition entries, ensuring full compliance with the Consumer Protection Act (CPA) Section 36.

### 1. Business Context & Objective

To maintain the "ancillary benefit" defense under CPA Section 36, the platform must prove that entries into the prize draw are (a) a direct result of tournament participation, (b) not arbitrarily inflated, and (c) not manipulated by internal staff. The audit log serves as the **"Source of Truth"** for independent auditors to verify the integrity of the prize draw process.

### 2. Functional Requirements

#### A. Event Logging (The "What")

The system must automatically generate an audit record for every "Entry-Generating Event."

- **Trigger:** XP threshold met.
- **Captured Data:**
    - `Log_ID` (Unique, sequential)
    - `User_ID` (Anonymized/Hashed)
    - `Event_Type` (e.g., `XP_EARNED`, `ENTRY_ALLOCATED`, `DRAW_CONDUCTED`)
    - `Delta` (The change in entry count, e.g., +1)
    - `Correlation_ID` (Reference to the specific Tournament/Match ID)
    - `Timestamp` (System clock, UTC)

#### B. Immutability (The "How")

- **Append-Only Restriction:** The system must be configured at the database level so that no user, developer, or admin has the `UPDATE` or `DELETE` permission on the `audit_logs` table.
- **Hash Chaining:** (Advanced) Each log entry should include a cryptographic hash of the previous log entry, ensuring that if a record is inserted or modified, the entire chain is broken.
    

#### C. Auditor Access

- **Read-Only Export:** A dedicated portal or API endpoint that allows an auditor to export a cryptographically signed CSV file of the log.
- **Verification Dashboard:** A UI that displays the "Total Entry Count" against the sum of "Log Deltas" to prove the database state has not been tampered with.

### 3. Data Flow Diagram

- **Step 1: [Activity](obsidian://open?vault=Ventures&file=Contested-Games%2FActivity.canvas):** User earns XP in the "for-fun" tournament.
- **Step 2: Business Logic:** Go backend calculates the entry entitlement (e.g., 500XP = 1 entry).
- **Step 3: Dual Commit:** The backend writes the user's updated entry count to the `promo_entries` table AND simultaneously writes an entry to the `audit_logs` table.
- **Step 4: Audit Verification:** At the end of the competition, the auditor compares the `promo_entries` total against the aggregated `audit_logs` data to ensure they match 100%.

```mermaid
flowchart TD

A[Activity] --> B[Business Logic]
B --> C[Dual Commit]
C --> D[Audit Verification]
```

### 4. Audit Compliance "Success Criteria"

The system is considered compliant if an independent auditor can:
1. **Reconstruct:** Take a raw dump of logs and arrive at the exact same "Current Entry" total shown on the platform.
2. **Validate:** Confirm that the logic (e.g., `500XP = 1 entry`) was applied consistently across all users without manual overrides.
3. **Cross-Reference:** Match every `ENTRY_ALLOCATED` log entry back to a `TOURNAMENT_PARTICIPATION` record, proving no "ghost entries" were injected.

### Recommendation / Notes

As this is a technical requirement, ensure that the Golang `service` handling this is treated as a **Critical System Component**. Any downtime or logic error in this service should trigger an immediate alert to the development team, as it poses a regulatory risk to the entire platform.
