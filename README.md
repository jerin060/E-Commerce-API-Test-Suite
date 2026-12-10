# 🛒 E-Commerce Product Inventory & Access Control API Test Suite

<!-- Replace <you> with your GitHub username after pushing -->
![API Tests](https://github.com/<jerin060>/ecommerce-inventory-api-tests/actions/workflows/api-tests.yml/badge.svg)
![Postman](https://img.shields.io/badge/Postman-collection%20v2.1-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-6.x-orange)
![Node](https://img.shields.io/badge/Node.js-%E2%89%A518-339933?logo=node.js&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP%20API1-BOLA%20tested-black)

An end-to-end **API test automation** project for an online shop's product-inventory backend, hosted on [ReqRes](https://reqres.in) (persistent collections, role-scoped API keys, per-customer sessions).

The focus goes beyond "does CRUD work?" to whether **every caller can do only what they're allowed to do**: store admin, read-only storefront, individual customers and attackers.

| **51** test cases | **262** assertions | **8** test areas | **4/4** planted bugs caught |
|:---:|:---:|:---:|:---:|

---

## ✨ Highlights

- **Full product lifecycle**: create → read → paginate → search → filter → sort → PATCH (merge) → PUT (replace) → delete → 404
- **Role-based access control (RBAC)**: manage key vs public (read-only) key vs no/invalid key, with a data-integrity check after every rejected write
- **OWASP API1: Broken Object Level Authorization**: two real customer sessions; customer B attacks customer A's wishlist by ID (read / update / delete) and must be denied
- **Contract testing**: JSON Schema validation of products, lists, sessions, app users and error bodies
- **Business invariants**: `in_stock ⇔ stock_qty > 0`, out-of-stock report, 2-decimal money precision
- **Data-driven**: bulk catalogue import from CSV (unicode, zero stock, min/max price, long names)
- **Self-cleaning and collision-free**: unique `runId` per run, teardown that skips gracefully, revoked-session check
- **Global quality gates** on every response: no 5xx, response-time SLA, JSON content type
- **"Test the tests"**: a fault-injection run plants 4 bugs in a contract mock and proves the suite catches each one
- **CI/CD**: GitHub Actions runs the mock on every push and the live regression nightly, publishing JUnit checks and an HTML report

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Design
      P[Postman<br/>requests + JS test scripts]
    end
    subgraph Repo[Git repository]
      C[(collection.json)]
      E[(environments)]
      D[(products.csv)]
    end
    subgraph Run
      N[Newman CLI<br/>scripts/run-tests.js]
      M[Local contract mock<br/>+ fault injection]
    end
    API[(reqres.in<br/>inventory & wishlists)]
    R[[HTML + JUnit reports]]
    GH[GitHub Actions<br/>push: mock · nightly: live]

    P -- export --> C
    C --> N
    E --> N
    D --> N
    N -- live --> API
    N -- offline --> M
    N --> R
    GH --> N
```

## 🔐 Access-control model under test

| Actor | Credential | Products | Customer wishlists |
|---|---|---|---|
| Store admin | `x-api-key: pro_…` | ✅ full CRUD | creates/removes customers & sessions |
| Storefront | `x-api-key: pub_…` | ✅ read · ❌ write | ❌ cannot see them |
| Customer A / B | `Bearer <session>` | — | ✅ own items only · ❌ other customer's items |
| Attacker | none / invalid / forged | ❌ 401 | ❌ 401 |

## 🧪 Test coverage

| Folder | Cases | What it proves |
|---|:---:|---|
| 00 · Setup & Smoke | 2 | Project reachable, collections exist, fresh test data generated |
| 01 · Product CRUD | 9 | Lifecycle, pagination maths, search, `data_contains` filter, sort order, PATCH vs PUT semantics, persistence |
| 02 · Business Rules | 3 | Stock/availability invariant, out-of-stock report, price precision |
| 03 · API Keys (RBAC) | 7 | 401 without/invalid key, public key read-only, no side effects from rejected writes |
| 04 · Customer Isolation | 15 | Sessions, `/app/me`, ownership, BOLA read/update/delete, public key can't see customer data, forged tokens |
| 05 · Validation | 6 | Missing envelope, wrong types, malformed JSON, 404s, page-size boundary (101) |
| 06 · Data-Driven | 3 × N rows | Bulk import from `data/products.csv` |
| 07 · Teardown | 6 | Cleanup, deleted product returns 404, deleted customer's session is revoked |

📄 Full detail: [Test Plan](docs/TEST_PLAN.md) · [Test Cases & Traceability](docs/TEST_CASES.md)

## 🚀 Quick start

```bash
git clone https://github.com/<you>/ecommerce-inventory-api-tests.git
cd ecommerce-inventory-api-tests
npm install

npm run test:mock        # full suite against the local contract mock (no account needed)
npm run test:mutation    # prove the suite catches planted bugs

cp .env.example .env     # add your ReqRes keys (Windows: Copy-Item .env.example .env)
npm run test:smoke       # verify keys + collections
npm test                 # full live run against reqres.in
npm run test:data        # data-driven bulk import (6 CSV rows)
```

Reports are written to `reports/` (`*-report-*.html` and `*-junit.xml`).

**In Postman:** import `collections/*.json` and `environments/reqres.template.postman_environment.json`, paste your keys into *Current value*, select the environment and click **Run collection**.

New to this? Follow the **[Step-by-Step Guide](docs/STEP_BY_STEP_GUIDE.md)**, which covers everything from creating the ReqRes account to the CI badge.

## 📁 Project structure

```
├── collections/   ecommerce-inventory-access-control.postman_collection.json
├── environments/  reqres.template (live) · mock (local)
├── data/          products.csv (data-driven rows)
├── scripts/       run-tests.js (cross-platform Newman runner) · mutation-check.js
├── screenshots/
│         ├──postman-collection.png
│         ├──postman-runner.png
│         ├──newman-cli.png
│         ├──-htmlextra-report.png
│         ├──github-actions.png
├── mock/          reqres-mock-server.js (contract mock + fault injection)
├── docs/          Test Workbook.xlxs
├── reports/       generated HTML + JUnit
└── .github/workflows/api-tests.yml
```

## 📊 Results

<!-- After your first live run, add screenshots to docs/images/ and uncomment:
![Newman CLI](docs/images/newman-cli.png)
![HTML report](docs/images/htmlextra-report.png)
![Postman runner](docs/images/postman-runner.png)
-->

| Run | Requests | Assertions | Failed |
|---|:---:|:---:|:---:|
| Contract mock (`npm run test:mock`) | 52 | 262 | 0 |
| Fault injection (`npm run test:mutation`) | 4 planted bugs | — | 4/4 caught |
| Live reqres.in (`npm test`) | _fill in_ | _fill in_ | _fill in_ |

See the [Test Summary Report](docs/TEST_SUMMARY_REPORT.md).

## 🧠 Design decisions

- **Why a mock as well as the live API?** ReqRes's free plan allows 250 requests a day. The mock follows the published OpenAPI contract, so scripts can be developed and CI can run on every push without using up the quota. The live run remains the real regression.
- **Why `oneOf([401, 403])` in some places?** Both are correct ways to reject a credential that lacks permission. The test checks the security outcome (access denied, nothing changed) rather than the provider's choice between the two codes.
- **Why delete everything?** The free plan has 100 records and 10 app users, and leftover data makes later runs non-deterministic.
- **Secrets:** Postman *current values*, a git-ignored `.env`, GitHub Secrets, and `skipSensitiveData` in HTML reports.

## 🛠️ Tech stack

Postman · JavaScript (Test Script) · Newman 6 (Test Automation) · GitHub Actions · ReqRes

## 👤 Author

**Your Name**, QA / API Test Automation Engineer · [LinkedIn](#) · [Email](#)

_Licensed under MIT._
