<p align="center">
  <img src="assets/banner.svg" alt="A psql session introducing Viktor and his PostgreSQL extensions" width="760">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,python,java,postgres,redis,kafka,spring,fastapi,qt,cmake,docker,linux,bash,git,githubactions&perline=8" alt="C, C++, Python, Java, PostgreSQL, Redis, Kafka, Spring, FastAPI, Qt, CMake, Docker, Linux, Bash, Git, GitHub Actions" width="420">
</p>

Software engineer focused on PostgreSQL extensions in C, backend services in Java and Python libraries. I also take part in PostgreSQL development: [patch](https://commitfest.postgresql.org/patch/7873/), [review](https://commitfest.postgresql.org/patch/7607/).

### [pg_integrity_checksums](https://github.com/VictorNagibator/pg_integrity_checksums)

Is the restored backup *really* the same data? One changed value, and the checksum tells you which row.

<img src="https://raw.githubusercontent.com/VictorNagibator/pg_integrity_checksums/main/docs/assets/demo.gif" alt="A table and its restored backup have the same checksum; after one value changes, row checksums point to the changed row" width="100%">

### [Nightjar](https://github.com/VictorNagibator/nightjar)

Watches your sites while you sleep and wakes you up in Telegram. Java, Kafka, PostgreSQL, one `docker compose` to run.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/VictorNagibator/nightjar/main/docs/screenshots/status-page.png" alt="Nightjar: public status page"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/VictorNagibator/nightjar/main/docs/screenshots/grafana.png" alt="Nightjar: Grafana dashboard"></td>
  </tr>
</table>

### [throttlr](https://github.com/VictorNagibator/throttlr)

Rate limits that charge everything or nothing, for Python services and LLM APIs. `pip install throttlr`

```python
await limiter.hit("user:42", "10/second; 1000/day")
```

### [pg_someone](https://github.com/VictorNagibator/pg_someone)

*There is someone else in your database.* It counts your visits, asks questions and remembers your answers.

```text
postgres=# SELECT 1;
NOTICE:  what would happen if public.orders_old disappeared?
HINT:  answer in a comment: /* ... */
postgres=# SELECT 1 /* nothing. it's old. */;
NOTICE:  that's not what you told me last time.
DETAIL:  last time you said "we still need it".
```

### [pg_achievements](https://github.com/VictorNagibator/pg_achievements)

68 trophies for PostgreSQL users. Some you earn, some you deserve.

```text
postgres=> UPDATE accounts SET balance = 0;
NOTICE:  🥇 [GOLD] Achievement unlocked: Forgot WHERE (+50)
```

---

<p align="center">
  <a href="https://victornagibator.github.io/resume/?lang=en">Interactive resume</a><br>
  <a href="https://t.me/VictorNagibator">Telegram</a> · <a href="mailto:vityadonskoy2004@gmail.com">Email</a> · <a href="https://www.linkedin.com/in/viktor-donskoi-a7b017428">LinkedIn</a>
</p>
