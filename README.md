# I build ERP systems that keep stock and accounts correct

I'm Momin Ali, a senior software engineer in Dhaka, Bangladesh, with 8+ years of building ERP, finance, procurement, inventory and HR/payroll systems.
I work on the database, the transactions and the APIs, and on the admin screens people use every day.
I'm open to Lead, Staff and Architect roles, and to B2B projects.

### Where to start

These projects start with `docker compose up` and use invented data. There is no hosted demo.

**Hiring managers:** start with [nestjs-erp-core](https://github.com/csemomin/nestjs-erp-core). The README opens with a short review guide for stock locking, the ledger and signed webhooks.

- 50 parallel orders for 20 units sell exactly 20. [See the test](https://github.com/csemomin/nestjs-erp-core/blob/main/test/stock-concurrency.e2e-spec.ts)
- Every change in stock value posts a balanced journal entry in the same transaction.
- The reasons, the alternatives and the costs are in the [architecture notes](https://github.com/csemomin/nestjs-erp-core/blob/main/docs/adr/README.md).

**Full-stack reviewers:** start with [erp-web-nextjs](https://github.com/csemomin/erp-web-nextjs). The recorded walkthrough of sign-in, approval, goods receiving, stock and the ledger is at the top of that README.

- A large purchase order needs two different people to approve it, in order.
- A warehouse clerk books a partial delivery, then the rest, against the same order.
- Browser tests run against the real API, PostgreSQL and Redis on every push.

**Clients who want an ERP demo:** watch the same walkthrough. Then run either project locally if you want to click through it yourself.

**Python reviewers:** [python-fastapi-erp-reporting](https://github.com/csemomin/python-fastapi-erp-reporting). CSV import, rejected rows, stock and reconciliation reports. Python is a secondary language for me.

**Go reviewers:** [go-erp-event-worker](https://github.com/csemomin/go-erp-event-worker). Signed ERP webhooks, stored once, retried, and replayed when they fail. Go is a secondary language for me.

### What I can help with

- Stock, purchasing and approval flows used by many people at once
- Finance and payroll modules where the numbers have to add up
- Admin screens on top of an existing API

### Skills, and where to see them

| Skill | Where |
| --- | --- |
| Docker | [Dockerfile](https://github.com/csemomin/nestjs-erp-core/blob/main/Dockerfile), [docker-compose.yml](https://github.com/csemomin/nestjs-erp-core/blob/main/docker-compose.yml) |
| CI with GitHub Actions | [ci.yml](https://github.com/csemomin/nestjs-erp-core/blob/main/.github/workflows/ci.yml): lint, types, tests and a real start of the whole stack |
| PostgreSQL | [Row locking](https://github.com/csemomin/nestjs-erp-core/blob/main/docs/adr/0001-stock-locking.md), [row level security](https://github.com/csemomin/nestjs-erp-core/blob/main/docs/adr/0003-multi-tenancy.md) |
| Queues and webhooks | [Design](https://github.com/csemomin/nestjs-erp-core/blob/main/docs/adr/0006-webhook-delivery.md), [failure tests](https://github.com/csemomin/nestjs-erp-core/blob/main/test/webhooks.e2e-spec.ts) |
| Testing | [API tests](https://github.com/csemomin/nestjs-erp-core/tree/main/test), [browser tests](https://github.com/csemomin/erp-web-nextjs/tree/main/e2e) |
| React and Next.js | [erp-web-nextjs](https://github.com/csemomin/erp-web-nextjs) |
| Python, secondary | [python-fastapi-erp-reporting](https://github.com/csemomin/python-fastapi-erp-reporting) |
| Go, secondary | [go-erp-event-worker](https://github.com/csemomin/go-erp-event-worker) |

### Tech stack

**In these projects:** TypeScript, NestJS, Next.js, React, PostgreSQL, Redis, Docker

**Secondary languages, with a public repo:** Python, FastAPI, Go

**Also:** Node.js, Express, Laravel, PHP, MySQL, MongoDB, AWS, Terraform

### Contact

[LinkedIn](https://www.linkedin.com/in/mominali)
