<div align="center">

# Hi, I'm Viktor 👋

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1000&color=336791&center=true&vCenter=true&width=600&lines=Software+Engineer;PostgreSQL+extensions)](https://github.com/VictorNagibator)

</div>

```sql
viktor=# SELECT * FROM about_me;
```
```text
 name   | education                                        | focus
--------+--------------------------------------------------+-------------------------------
 Viktor | BSc Software Engineering, AltSTU                 | PostgreSQL internals, C, C++
        |   (diploma with honours, straight A's)           | systems programming
        | MSc Software Engineering, AltSTU (in progress)   | backend (Java, Spring, Python)
(1 row)
```

- Building **PostgreSQL extensions in C**
- BSc in Software Engineering from Altai State Technical University **with honours**, now doing my MSc there
- **Open to job opportunities**: [my resume as a psql session](https://victornagibator.github.io/resume/) · CV in PDF: [EN](https://victornagibator.github.io/resume/Donskoi_Viktor_CV_EN.pdf) · [RU](https://victornagibator.github.io/resume/Donskoi_Viktor_CV_RU.pdf)

Reach me: [Telegram](https://t.me/VictorNagibator) · [Email](mailto:vityadonskoy2004@gmail.com) · [LinkedIn](https://www.linkedin.com/in/viktor-donskoi-a7b017428)

---

## Tech stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=c,cpp,postgres,java,spring,python,linux,bash,git,githubactions&perline=10" alt="Tech stack" />
</p>

---

## Featured projects

### [pg_integrity_checksums](https://github.com/VictorNagibator/pg_integrity_checksums)

[![CI](https://github.com/VictorNagibator/pg_integrity_checksums/actions/workflows/ci.yml/badge.svg)](https://github.com/VictorNagibator/pg_integrity_checksums/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/VictorNagibator/pg_integrity_checksums/branch/main/graph/badge.svg)](https://codecov.io/gh/VictorNagibator/pg_integrity_checksums)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16732/badge)](https://www.bestpractices.dev/projects/16732)
[![PostgreSQL 12-19](https://img.shields.io/badge/PostgreSQL-12--19-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

A PostgreSQL extension in **C** with a companion **Go CLI**. Verifies that a replica, a restored backup or a migrated database holds *exactly* the same data as the source.

- Cell, row, table, index and database checksums
- Logical checksums survive `pg_dump`/restore, `VACUUM FULL`, `REINDEX` and moves across CPU architectures
- Pinpoints differing rows via key-bucket checksums
- Multiple algorithms: FNV-1a 32/64, CRC-32C, XXH3-64; parallel scanning
- CI, CodeQL, test coverage, OpenSSF Scorecard
- Published on PGXN and PGEXT.CLOUD, Docker image and [online docs](https://victornagibator.github.io/pg_integrity_checksums/)

```sql
SELECT pg_table_logical_checksum('public.orders'::regclass);
```

### [nightjar](https://github.com/VictorNagibator/nightjar)

[![CI](https://github.com/VictorNagibator/nightjar/actions/workflows/ci.yml/badge.svg)](https://github.com/VictorNagibator/nightjar/actions/workflows/ci.yml)

Uptime monitoring for websites and APIs in **Java 25 / Spring Boot 4.1**: scheduled HTTP checks, incidents with Telegram alerts, public status pages with 90 days of uptime.

- Checker services take work from **Kafka**; web instances scale out with no coordinator
- Safe to open to strangers: SSRF protection, rate limits, confirmed emails
- Spring Modulith boundary tests, Testcontainers, Prometheus + Grafana dashboard
- `docker compose --profile app up` and it's running

<img src="https://raw.githubusercontent.com/VictorNagibator/nightjar/main/docs/screenshots/monitors.png" alt="Nightjar: monitor list" width="100%" />

### [throttlr](https://github.com/VictorNagibator/throttlr)

[![PyPI](https://img.shields.io/pypi/v/throttlr)](https://pypi.org/project/throttlr/)
[![CI](https://github.com/VictorNagibator/throttlr/actions/workflows/ci.yml/badge.svg)](https://github.com/VictorNagibator/throttlr/actions/workflows/ci.yml)
[![Typed](https://img.shields.io/badge/typing-mypy%20strict-informational)](https://mypy.readthedocs.io/)

Async-first distributed rate limiting for **Python** services and LLM-era APIs.

- **Atomic compound limits**: `10/second; 1000/day` checked and consumed all-or-nothing in one Redis round-trip (Lua)
- **Cost reservations** for LLM APIs: reserve an estimated token count, then `commit(actual)`
- **Shadow mode** to measure new limits before enforcing them; fail-open/fail-closed with a circuit breaker
- Five algorithms incl. GCRA, FastAPI/Flask/Django integrations, Prometheus and OpenTelemetry metrics
- Zero required dependencies, `mypy --strict`, published on PyPI with [online docs](https://victornagibator.github.io/throttlr/)

```python
result = await limiter.hit("user:42", "10/second; 1000/day")
```

### [pg_achievements](https://github.com/VictorNagibator/pg_achievements)

Gamified achievements for PostgreSQL users, written in **C**. Unlock bronze, silver, gold and platinum for things like running `EXPLAIN ANALYZE` (or daring an `UPDATE` without `WHERE`), with `psql` notifications and a leaderboard.

### [pg_scheduler](https://github.com/VictorNagibator/pg_scheduler)

A PostgreSQL extension in **C** for scheduling and running SQL and shell jobs right inside the database.

### [pg_someone](https://github.com/VictorNagibator/pg_someone)

*There is someone else in your database.* A strange, slightly frightening extension in **C**: it whispers through `NOTICE`s, counts how often you come back to a table, asks questions and remembers your answers, and never forgets the tables you dropped.

```text
postgres=# SELECT 1;
NOTICE:  what would happen if public.orders_old disappeared?
HINT:  answer in a comment: /* ... */
```

---

## GitHub activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VictorNagibator/VictorNagibator/output/github-snake-dark.svg" />
    <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/VictorNagibator/VictorNagibator/output/github-snake.svg" />
  </picture>
</div>
