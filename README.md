<!-- jeh-hero -->
<div align="center">

# 🧰 ContractorDesk (Line) by JE Horizon

**Local-First Trade Contractor Back Office — Customers · Multi-Site Jobs · Price Books · Estimates · Invoices**

[![Open in Microsoft Store](https://img.shields.io/badge/🪟_Open_in_Microsoft_Store-Launch_Store_App-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9NZQV4GSJTJH?launch=true&mode=full)
[![Direct Store Installer](https://img.shields.io/badge/Get_from_Microsoft-Direct_Store_Installer-005A9E?style=for-the-badge&logo=microsoft&logoColor=white)](https://get.microsoft.com/installer/download/9NZQV4GSJTJH)
[![Official Website](https://img.shields.io/badge/Website-JE_Horizon-0ea5e9?style=for-the-badge)](https://line.jehorizon.com/)
[![Documentation](https://img.shields.io/badge/Docs-User_Guide-10b981?style=for-the-badge)](https://jehorizon.com/help/line/)
![Privacy](https://img.shields.io/badge/Data-100%25_Local_Persistence-0f172a?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-Windows_MSIX_%7C_SQLite_%7C_Optional_Web_Sync-6366f1?style=for-the-badge)
[![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/PtuHZDv5ju)

[**🪟 Open in Microsoft Store App**](https://apps.microsoft.com/detail/9NZQV4GSJTJH?launch=true&mode=full) · [**⚡ Direct Store Launcher**](https://get.microsoft.com/installer/download/9NZQV4GSJTJH) · [**Store Web Listing (`9NZQV4GSJTJH`)**](https://apps.microsoft.com/detail/9NZQV4GSJTJH) · [**Product Page**](https://line.jehorizon.com/) · [**Help & Setup**](https://jehorizon.com/help/line/) · [**Installation**](docs/installation.md) · [**Architecture & Privacy**](docs/features.md) · [**Report an Issue**](../../issues)

</div>

> **Quick Open on Windows:** Click **[🪟 Open in Microsoft Store App](https://apps.microsoft.com/detail/9NZQV4GSJTJH?launch=true&mode=full)** to launch Microsoft Store directly, or run `Start-Process "ms-windows-store://pdp/?ProductId=9NZQV4GSJTJH"` (`winget install --id 9NZQV4GSJTJH --source msstore`).

```mermaid
flowchart LR
    CUST["Customer & Job Directory"] --> PB["Pre-Configured Trade Price Book"]
    PB --> EST["Rapid Job Estimate"]
    EST --> INV["One-Click Customer Invoice"]
    INV --> DB[("100% Local ACID SQLite")]
    DB -.->|"Optional Authenticated Sync"| WEB["line.jehorizon.com Web Desk"]
```

---
<!-- /jeh-hero -->

# ContractorDesk (Line) by JE Horizon

Line for Windows: customers, jobs, estimates, invoices, and your trade price book together.

**Community:** [Join the JE Horizon Discord][je-horizon-discord] for product questions and discussion.

[![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-Download-9NZQV4GSJTJH?style=flat&logo=windows)](https://apps.microsoft.com/detail/9NZQV4GSJTJH)
[![Product Overview](https://img.shields.io/badge/JE_Horizon-Official_Website-0ea5e9?style=flat)](https://line.jehorizon.com/)

**Official Store Listing:** [https://apps.microsoft.com/detail/9NZQV4GSJTJH](https://apps.microsoft.com/detail/9NZQV4GSJTJH)  
**Product Landing Page:** [https://line.jehorizon.com/](https://line.jehorizon.com/)  
**Documentation & Help:** [https://jehorizon.com/help/line/](https://jehorizon.com/help/line/)

---

## Notice & Distribution

This repository hosts **public product documentation, technical specifications, and issue tracking** for **ContractorDesk (Line) by JE Horizon**.

Application binaries, automatic updates, and licensed packages are distributed securely through the **Microsoft Store** and the **JE Horizon** official release platform. Application source code is proprietary and maintained separately.

---

## What ContractorDesk (Line) Does

ContractorDesk (Line for Windows) organizes your trade business operations: customer directory, multi-site job tracking, price-book estimating, and formal invoicing within a dedicated, responsive desktop workspace.

### Core Capabilities

- Centralize customer records and service history in one desk.
- Pre-configure trade price books for rapid, accurate job bidding.
- Convert accepted estimates directly into customer invoices.
- Run entirely locally on Windows or connect with the authenticated web desk.
- ACID-compliant local SQLite storage ensuring data ownership.


---

## Pricing & Licensing

- **Model:** Free Core Desk ($0 USD) for essential customer and job management. Advanced trade features available in extended editions.
- **Local Data Guarantee:** 100% local data persistence. Your records, databases, and configuration remain entirely on your device with zero mandatory cloud telemetry.

---

## System Requirements

- **Operating System:** Windows 10 or Windows 11 x64. Internet connection required only for optional web synchronization.
- **Architecture:** 64-bit Intel/AMD (x86_64)

For detailed installation and setup instructions, see [docs/installation.md](docs/installation.md).  
For technical architecture and privacy boundaries, see [docs/features.md](docs/features.md).

---

## Support & Contact

- **Support Center:** [https://jehorizon.com/help/line/](https://jehorizon.com/help/line/)
- **Email:** [support@jehorizon.com](mailto:support@jehorizon.com)
- **Issue Tracker:** Report verified issues and feature requests using our [GitHub Issues](../../issues).

Copyright (c) J.E. Herizon LLC. All rights reserved.

---

**More from JE Horizon:** [jehorizon.com](https://jehorizon.com) · [Hugging Face (`tjarvis91`)](https://huggingface.co/tjarvis91)

## Attribution

> Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)

Credit applies to this public product documentation. See the repository license for applicable terms.

```bibtex
@misc{jarvis2026contractordesk,
  author = {Jarvis, Thomas D.},
  title = {{ContractorDesk (Line) by JE Horizon}},
  organization = {JE Horizon LLC},
  year = {2026},
  url = {https://github.com/jarvist0254/contractordesk}
}
```

Questions or feedback? [Join the JE Horizon Discord][je-horizon-discord].

[je-horizon-discord]: https://discord.gg/PtuHZDv5ju

<!-- jeh-ecosystem-nav -->
---

<div align="center">

### 🧭 Explore the JE Horizon Ecosystem & Open in Microsoft Store

| 🖥️ Multi-GPU & OS | 🪟 Microsoft Store Windows Apps *(Click `🪟 Open in Store` to Launch Store App)* | 🔬 Local-AI Research & Models |
|---|---|---|
| [**Pool Forge** *(Patent Pending)*](https://github.com/jarvist0254/poolforge) · [🪟 Open in Store](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full) | [**Qovaryx**](https://jehorizon.com/qovaryx/) ([🪟 Open in Store](https://apps.microsoft.com/detail/9PM4GV91FGFC?launch=true&mode=full)) · [**PyRe GPU**](https://github.com/jarvist0254/pyre-gpu) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full)) | [**JE Horizon Research Hub**](https://github.com/jarvist0254/research) |
| [**Herizon Linux** *(Debian 13 + Offline AI)*](https://github.com/jarvist0254/herizon-linux) | [**OmniHorizon CRM**](https://github.com/jarvist0254/omnihorizon-crm) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NJSG0QJ7WCF?launch=true&mode=full)) · [**ContractorDesk**](https://github.com/jarvist0254/contractordesk) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NZQV4GSJTJH?launch=true&mode=full)) | [**Hugging Face (`tjarvis91`)**](https://huggingface.co/tjarvis91) |
| [**The Harness & J-Link** *(Patent Pending)*](https://github.com/jarvist0254/the-harness) | [**FilePerch**](https://github.com/jarvist0254/fileperch) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NQXV7HD0MMX?launch=true&mode=full)) · [**CutoverCheck**](https://github.com/jarvist0254/cutovercheck) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MWGM28H0KZC?launch=true&mode=full)) · [**RevLatch**](https://github.com/jarvist0254/revlatch) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MTLXPDK0LLR?launch=true&mode=full)) · [**ScopeStamp**](https://github.com/jarvist0254/scopestamp) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NGKPNG4KC03?launch=true&mode=full)) · [**Wittlet**](https://github.com/jarvist0254/wittlet) ([🪟 Open in Store](https://apps.microsoft.com/detail/9PD8F625136L?launch=true&mode=full)) | [**Qovaryx Archive (`Qovaryx`)**](https://huggingface.co/Qovaryx) · [**Portfolio**](https://jarvist0254.github.io) |

</div>
<!-- /jeh-ecosystem-nav -->
