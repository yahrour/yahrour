# Youssef Ahrour

Backend developer focused on reliable services and systems that behave correctly when things fail. Software Engineering student at [1337](https://1337.ma) (42 Network). I care about the parts that are easy to get wrong: concurrency, correctness, and failure modes.

**Currently looking for:** backend / full-stack internships or junior roles. [Résumé](LINK) · [Email](mailto:youssefahrour.contact@gmail.com)

---

## Featured: PostgreSQL backup & restore service

[![CI](https://github.com/yahrour/postgres-backup-restore/actions/workflows/ci.yml/badge.svg)](https://github.com/yahrour/postgres-backup-restore/actions)

A backup service that makes restores **safe**, which is the part most backup setups get wrong. Restores are atomic per database, with rollback copies kept until you're satisfied.

- **Every backup is test-restored before it's kept.** If it doesn't restore, it isn't a backup.
- **Restores are atomic.** A database is only swapped into place once its replacement has restored successfully, so a failed restore never touches live data.
- Optional age encryption and AWS S3 replication.
- Proven by an end-to-end test suite running in CI.

**Stack:** Bash · PostgreSQL · Docker · AWS S3 · GitHub Actions  
**Repo:** [yahrour/postgres-backup-restore](https://github.com/yahrour/postgres-backup-restore)

---

## Open source

**Fixed an OAuth password-reset bug in a 100+ star project** ([merged PR](https://github.com/nizzyabi/platform/pull/31)). OAuth users were being routed into the wrong password-reset flow. I traced the split in the auth path and patched it without breaking existing flows.

---

## Other projects

**[Incident Lifecycle Manager](https://github.com/yahrour/incident-lifecycle-manager)**: self-hosted on-call platform that turns raw alerts into tracked incidents: deduplication, on-call rotation, automatic escalation, and MTTA/MTTR metrics. Team of four; I was technical lead and architect. NestJS modular monolith, feature-based React frontend, live updates over SSE.

**[Uptime Monitor API](https://github.com/yahrour/uptime-monitor-api)**: Go uptime monitoring API where each site runs in its own goroutine and reports to Healthchecks.io.

**[ReceiptFlow](https://github.com/yahrour/receipt-flow)**: AI-powered receipt organizer using Google Gemini 2.5 Flash to extract merchant, date, and amount from photos, with cursor-based pagination and a ~98% tested service layer.

---

## Skills

**Languages:** Go · TypeScript · C/C++ · SQL · Bash  
**Frontend:** React · Next.js · Tailwind CSS · TanStack Query  
**Backend:** Node.js · NestJS · Express · Gin · REST APIs · Authentication · Background jobs  
**Databases:** PostgreSQL · Prisma · SQLite · GORM  
**Infrastructure:** Docker · Linux · AWS S3 · GitHub Actions

---

[Portfolio](https://yahrour.github.io/) · [Email](mailto:youssefahrour.contact@gmail.com) · [Linkedin](https://www.linkedin.com/in/youssef-ahrour)
