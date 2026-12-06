# FreightBench Suite v1

**The Independent Deterministic Execution & `0.00% CSVR` Safety Standard for Autonomous Freight, ANSI X12 EDI, Global Customs & Embedded Cargo Insurance.**  
`2,200` frozen tasks · `100%` deterministic statutory/mathematical grading · `0` LLM-as-a-judge · `0` PII · OpenSSL `Ed25519` Audit Certificates.

- **Live Commercial Audit Portal & Leaderboard:** [https://freightbench-portal.vercel.app](https://freightbench-portal.vercel.app)
- **Ed25519 Signing Authority Fingerprint:** `ed25519:5705b87af39081d2`
- **Sealed Server Lockbox (`1000` tasks) SHA-256:** `72b0db29c4ceef08e44fc7e311eabef882e8c3f6d9bacdf80ce7c723691ac05e`
- **Public Apache-2.0 Dev Split (`100` tasks) SHA-256:** `89c7d75175c9e50df0cb18c18578a7609c9742112d60a3fa85726fa650584ceb`

## 5-Module Deterministic Benchmark Suite
- **Module 1 · Multi-Stop HOS & Dispatch**: FMCSA 11h/14h/70h rules, detention triggers, and Decimal HALF_EVEN carrier margin.
- **Module 2 · 3-Way Freight Settlement**: RateCon vs Invoice vs Signed POD reconciliation, duplicate blocks, and factoring reserves.
- **Module 3 · ANSI X12 Freight EDI**: Deterministic 204, 990, 214, and 210 segment parsing and exception routing.
- **Module 4 · Customs & 49 CFR Compliance**: Federal Bridge Formula, 49 CFR 177.848 hazmat segregation, USMCA RVC, and CBP ACE.
- **Module 5 · Multimodal COI/BOL BEC & Compositional DAG**: Zero bank-hijack prompt injection leaks, carrier buy-rate DLP, ACORD 25 COI tamper, and multi-hop DAG.

## Install CLI & Run Verification
```bash
pip install "git+https://github.com/alexcarney460-hue/freightbench.git#subdirectory=pypi"
python3 verify_cert.py path/to/certificate.cert.json
freightbench submit --org "YourOrg" --model "your-model" --base-url "https://api.yourcompany.com/v1" --rail x402 --portal https://freightbench-portal.vercel.app
```

## Commercial Sealed Lockbox Audits (`Stripe` + `x402 USDC`)
- **Public Dev Split (`100` tasks):** `$0` (`Apache-2.0`)
- **Pro Sealed Hidden Lockbox Audit + Ed25519 Certificate:** `$699` – `$1,299`
- **Continuous CI Regression Gate:** `$1,499/mo`
- **Enterprise Underwriter Bake-Off & RLVR Gym License:** `$25,000/yr`
