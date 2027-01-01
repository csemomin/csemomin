# Momin Ali

**Senior software engineer, Dhaka. Open to Lead, Staff and Architect roles, remote or in Bangladesh, and to contract ERP work.**

I have spent 8+ years building ERP systems: purchasing, inventory, finance, payroll and fixed assets, including modules for banks and universities. I have led teams of 5 to 10 engineers. I write mostly TypeScript with NestJS and Next.js, and Laravel on the PHP side.

My employer and client code is private, so I built a public ERP in the same business areas, with invented companies and data. There is no hosted demo. Most parts start with `docker compose up`. The AI assistant needs the ERP API running first. The migration tool starts its databases, then runs a dry run. The Terraform sketch is validated and not deployed.

[![Dashboard of the admin screens: orders waiting for approval, expected deliveries, low stock, and stock value that agrees with the ledger](https://raw.githubusercontent.com/csemomin/erp-web-nextjs/main/docs/screenshots/dashboard.png)](https://github.com/csemomin/erp-web-nextjs)

## Start here

**10 minutes.** Open [nestjs-erp-core](https://github.com/csemomin/nestjs-erp-core). Its README has a review guide that links the code, the decision record and the test for three hard parts: stock locking, ledger posting and signed webhooks.

**1 minute, no code.** Watch the [67 second walkthrough](https://github.com/csemomin/erp-web-nextjs/blob/main/docs/walkthrough.mp4) of sign-in, order approval, goods receiving, stock and the ledger.

## What the projects prove

| Business problem | What I built | Proof |
| --- | --- | --- |
| Many people sell, receive and move the same stock at once | Row locks, idempotent requests, approvals and a double-entry ledger in [nestjs-erp-core](https://github.com/csemomin/nestjs-erp-core) | [50 parallel orders for 20 units sell exactly 20](https://github.com/csemomin/nestjs-erp-core/blob/main/test/stock-concurrency.e2e-spec.ts) |
| Staff need approvals and deliveries without security holes | Next.js screens where a script cannot read the login tokens, and injected scripts do not run, in [erp-web-nextjs](https://github.com/csemomin/erp-web-nextjs) | [Playwright tests against the real API on every push](https://github.com/csemomin/erp-web-nextjs/tree/main/e2e) |
| Payroll must add up and post to the books once | Calculate, approve, post, with money in whole minor units in [laravel-payroll-engine](https://github.com/csemomin/laravel-payroll-engine) | [A run cannot be posted twice, and a request that loses the race for a month gets a clear error](https://github.com/csemomin/laravel-payroll-engine/blob/main/tests/Feature/PayrollRunTest.php) |
| AI on company data must not leak or write on its own | Tool calls checked against the user's permissions, writes only after confirmation, in [nestjs-erp-ai-assistant](https://github.com/csemomin/nestjs-erp-ai-assistant) | [A user without ledger permission is refused, and the ERP is not called](https://github.com/csemomin/nestjs-erp-ai-assistant/blob/main/src/assistant.service.spec.ts) |
| Bad spreadsheet data ruins a new system | Dry run, reject report and reconciled import in [erp-data-migration](https://github.com/csemomin/erp-data-migration) | [Handover notes](https://github.com/csemomin/erp-data-migration/blob/main/docs/HANDOVER.md) and [validation tests](https://github.com/csemomin/erp-data-migration/blob/main/test/validate.test.js) |

## Skills

**Main:** Node.js, TypeScript, NestJS, Express, Next.js, React, Laravel, PHP, PostgreSQL, MySQL, Redis, MongoDB, Docker, GitHub Actions, AWS

**Also:** Terraform ([AWS sketch, validated and not deployed](https://github.com/csemomin/erp-aws-terraform)), SQL Server, Oracle, Kubernetes, GraphQL

**Secondary:** Python with FastAPI ([ERP reporting](https://github.com/csemomin/python-fastapi-erp-reporting)), Go ([webhook worker](https://github.com/csemomin/go-erp-event-worker)), Java with Spring Boot ([fixed assets](https://github.com/csemomin/spring-erp-fixed-assets))

## Contact

Experience and full work history: [LinkedIn](https://www.linkedin.com/in/mominali)
