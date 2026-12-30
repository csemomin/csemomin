# I build ERP systems that keep stock and accounts correct

I'm Momin Ali, a senior software engineer in Dhaka, Bangladesh, with 8+ years of building ERP, finance, procurement, inventory and HR/payroll systems.
I work on the database, the transactions and the APIs, and on the admin screens people use every day.
I'm open to Lead, Staff and Architect roles, and to B2B projects.

### Two projects you can run

Both start with `docker compose up` and use invented data.

**[nestjs-erp-core](https://github.com/csemomin/nestjs-erp-core)**: the backend for stock, purchasing and a double-entry ledger.

- 50 parallel orders for 20 units sell exactly 20. [See the test](https://github.com/csemomin/nestjs-erp-core/blob/main/test/stock-concurrency.e2e-spec.ts)
- Every change in stock value posts a balanced journal entry in the same transaction.
- The reasons, the alternatives and the costs are in the [architecture notes](https://github.com/csemomin/nestjs-erp-core/blob/main/docs/adr/README.md).

**[erp-web-nextjs](https://github.com/csemomin/erp-web-nextjs)**: the admin screens for that backend.

- A large purchase order needs two different people to approve it, in order.
- Browser tests run against the real API, PostgreSQL and Redis on every push.

### What I can help with

- Stock, purchasing and approval flows used by many people at once
- Finance and payroll modules where the numbers have to add up
- Admin screens on top of an existing API

### Tech stack

**In these projects:** TypeScript, NestJS, Next.js, React, PostgreSQL, Redis, Docker

**Also:** Node.js, Express, Laravel, PHP, MySQL, MongoDB, AWS, Terraform

### Contact

[LinkedIn](https://www.linkedin.com/in/mominali)
