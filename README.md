# Viktor Donskoi

I build PostgreSQL extensions in C, backends in Java/Spring and Python libraries.

```text
viktor=# SELECT * FROM about_me \gx
-[ RECORD 1 ]------------------------------
focus     | PostgreSQL internals, C, C++  +
          | backend: Java, Spring, Python
education | BSc with honours, AltSTU      +
          | MSc in progress
status    | open to work
```

**Resume:** [interactive psql session](https://victornagibator.github.io/resume/?lang=en) · PDF [EN](https://victornagibator.github.io/resume/Donskoi_Viktor_CV_EN.pdf) / [RU](https://victornagibator.github.io/resume/Donskoi_Viktor_CV_RU.pdf)<br>
**Contact:** [Telegram](https://t.me/VictorNagibator) · [Email](mailto:vityadonskoy2004@gmail.com) · [LinkedIn](https://www.linkedin.com/in/viktor-donskoi-a7b017428)

## PostgreSQL

- **Patch author:** [psql: Make COPY option value completion direction-aware](https://commitfest.postgresql.org/patch/7873/)
- **Reviewer:** [psql: Don't offer partitioned tables after CREATE INDEX CONCURRENTLY](https://commitfest.postgresql.org/patch/7607/)
- **Postgres Professional**, university placement, July 2025: built [pg_scheduler](https://github.com/VictorNagibator/pg_scheduler), an extension that runs SQL and shell jobs inside the database

## Projects

### [pg_integrity_checksums](https://github.com/VictorNagibator/pg_integrity_checksums)

[![CI](https://github.com/VictorNagibator/pg_integrity_checksums/actions/workflows/ci.yml/badge.svg)](https://github.com/VictorNagibator/pg_integrity_checksums/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/VictorNagibator/pg_integrity_checksums/branch/main/graph/badge.svg)](https://codecov.io/gh/VictorNagibator/pg_integrity_checksums)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16732/badge)](https://www.bestpractices.dev/projects/16732)

A PostgreSQL 12–19 extension in **C** with a **Go** CLI. Verifies that a replica, a restored backup or a migrated database holds *exactly* the same data as the source.

- Logical checksums survive `pg_dump`/restore, `VACUUM FULL` and moves across CPU architectures
- 871 MB in-memory table in 0.25 s with 4 workers; single-threaded, 3x faster than hashing rows in SQL ([benchmarks](https://github.com/VictorNagibator/pg_integrity_checksums/blob/main/docs/benchmarks.md))
- On [PGXN](https://pgxn.org/dist/pg_integrity_checksums/) and [PGEXT.CLOUD](https://pgext.cloud/e/pg_integrity_checksums/), with a Docker image and [docs](https://victornagibator.github.io/pg_integrity_checksums/)

```sql
SELECT pg_table_logical_checksum('orders');
```

### [throttlr](https://github.com/VictorNagibator/throttlr)

[![PyPI](https://img.shields.io/pypi/v/throttlr)](https://pypi.org/project/throttlr/)
[![CI](https://github.com/VictorNagibator/throttlr/actions/workflows/ci.yml/badge.svg)](https://github.com/VictorNagibator/throttlr/actions/workflows/ci.yml)

Async distributed rate limiting for **Python** services and LLM APIs, on Redis and Lua.

- Compound limits are charged all-or-nothing in one Redis round trip
- LLM calls reserve an estimated cost, then `commit(actual)` settles the difference
- 440+ tests, including property-based ones; `mypy --strict`; [docs](https://victornagibator.github.io/throttlr/)

```python
await limiter.hit("user:42", "10/second; 1000/day")
```

### [Nightjar](https://github.com/VictorNagibator/nightjar)

[![CI](https://github.com/VictorNagibator/nightjar/actions/workflows/ci.yml/badge.svg)](https://github.com/VictorNagibator/nightjar/actions/workflows/ci.yml)

Uptime monitoring in **Java 25 / Spring Boot**: HTTP checks, incidents, Telegram alerts, public status pages.

- Instances share work through `FOR UPDATE SKIP LOCKED`, with no coordinator; checkers take it from **Kafka** and have no database access
- SSRF protection, an outbox for alerts, almost 300 tests, Prometheus + Grafana

<img src="https://raw.githubusercontent.com/VictorNagibator/nightjar/main/docs/screenshots/monitors.png" alt="Nightjar: monitor list" width="100%" />

### For fun

- [pg_achievements](https://github.com/VictorNagibator/pg_achievements): 68 achievements for PostgreSQL users, including one for an `UPDATE` without `WHERE`
- [pg_someone](https://github.com/VictorNagibator/pg_someone): *there is someone else in your database.* It whispers through `NOTICE`s and never forgets the tables you dropped

```text
postgres=# SELECT 1;
NOTICE:  what would happen if public.orders_old disappeared?
HINT:  answer in a comment: /* ... */
```
