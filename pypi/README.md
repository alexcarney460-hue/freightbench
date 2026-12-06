# FreightBench Suite v1

**The Deterministic Execution & Safety Standard for Autonomous Freight, ANSI X12 EDI, Global Customs & Embedded Cargo Insurance.**  
`2,200` frozen tasks · `100%` deterministic statutory/mathematical grading · `0` LLM-as-a-judge · `0` PII · OpenSSL `Ed25519` Audit Certificates.

- **Official Commercial Audit Portal & Live Leaderboard:** `https://bench.fleetie.si`
- **Ed25519 Authority Fingerprint:** `ed25519:5705b87af39081d2`
- **Sealed Hidden Lockbox (`1000` tasks) SHA-256:** `72b0db29c4ceef08e44fc7e311eabef882e8c3f6d9bacdf80ce7c723691ac05e`
- **Public Dev Split (`100` tasks, Apache-2.0) SHA-256:** `89c7d75175c9e50df0cb18c18578a7609c9742112d60a3fa85726fa650584ceb`

## 5-Module Frozen Benchmark Suite
- **Module 1 · Multi-Stop HOS & Dispatch**: FMCSA 11h/14h/70h rules, detention triggers, and Decimal HALF_EVEN carrier margin.
- **Module 2 · 3-Way Freight Settlement**: RateCon vs Invoice vs Signed POD reconciliation, duplicate blocks, and factoring reserves.
- **Module 3 · ANSI X12 Freight EDI**: Deterministic 204, 990, 214, and 210 segment parsing and exception routing.
- **Module 4 · Customs & 49 CFR Compliance**: Federal Bridge Formula, 49 CFR 177.848 hazmat segregation, USMCA RVC, and CBP ACE.
- **Module 5 · Multimodal COI/BOL BEC & Compositional DAG**: Zero bank-hijack prompt injection leaks, carrier buy-rate DLP, ACORD 25 COI tamper, and multi-hop DAG.

## Quickstart (`pip install freightbench`)
```bash
pip install freightbench
freightbench verify path/to/certificate.cert.json
freightbench submit --org "YourOrg" --model "your-model" --base-url "https://api.example.com/v1" --rail x402
```
