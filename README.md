# ⚡ Oryptos CLI (`v3.0`)

**Zero-Disk-Resident (`RAM-Only Streaming`) Data Sanitization & Auditing Engine for AI Pipelines**

Built in **Rust** at **[ORYPTOS](https://oryptos.com)**, `oryptos-cli` cleans, deduplicates, redacts PII, and cryptographically audits multi-thousand-row JSON/JSONL training datasets at native systems speed—without touching disk or corrupting technical code.

![Oryptos CLI Benchmark](assets/benchmark.png)

---

### 🚀 Key Capabilities

- **🔒 Zero-Disk RAM Streaming (`ZDR`):** Processes and filters datasets entirely in memory with `0 B` written to temporary disk storage.
- **🛡️ Domain-Safe Technical Filtering:** Strips spam, boilerplate, and prompt injections while protecting **Python, C++, SQL, and mathematical reasoning** from false-positive drops.
- **🕵️ Automated PII Redaction:** Detects and redacts sensitive personal identifiers before data enters model training pipelines.
- **🧾 Deterministic Audit Reports:** Computes a post-clean **SHA-256 dataset checksum** and exports a structured JSON quality report for every run.

---

### 📊 Verified Benchmark (`s1K` Dataset Pass)

| Metric | Result |
| :--- | :--- |
| **Input Volume** | `1,000 rows` (`1.58 MiB`) |
| **Execution Time** | `142.68 ms` |
| **Temp Disk Written** | `0 B` (Strict RAM Stream) |
| **Verified Quality Score** | `97.6%` (`976` clean rows verified) |

---

### 💻 CLI Usage

**Batch Mode (Automated Pipelines):**
```bash
oryptos clean \
  -i raw_dataset.jsonl \
  -o clean_dataset.jsonl \
  -r audit_report.json \
  --pii redact
