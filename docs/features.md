# Technical Specifications & Data Privacy — ContractorDesk (Line) by JE Horizon

## Architectural Principles

1. **Local-First Execution:** All business logic, calculation engines, and file operations execute directly on the local machine.
2. **Zero Telemetry:** The application does not include third-party tracking pixels, behavioural analytics, or background telemetry beacons.
3. **Storage Isolation:** Application data is stored in the user's isolated local app directory using secure local storage (SQLite with atomic write transactions, Windows DPAPI encryption).
4. **Resilient Offline Operation:** Full functionality remains accessible without an active internet connection.

## Key Feature Matrix

### Centralize customer records and service history in one desk.

Operates entirely within local process memory and writes directly to local storage.
### Pre-configure trade price books for rapid, accurate job bidding.

Operates entirely within local process memory and writes directly to local storage.
### Convert accepted estimates directly into customer invoices.

Operates entirely within local process memory and writes directly to local storage.
### Run entirely locally on Windows or connect with the authenticated web desk.

Operates entirely within local process memory and writes directly to local storage.
### ACID-compliant local SQLite storage ensuring data ownership.

Operates entirely within local process memory and writes directly to local storage.


## Security & Integrity

- **Database Engine:** Embedded SQLite with Write-Ahead Logging (WAL) and foreign-key constraints.
- **Data Boundaries:** Zero customer data is uploaded to remote servers during regular usage.
