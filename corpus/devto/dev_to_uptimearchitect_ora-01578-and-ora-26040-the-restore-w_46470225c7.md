---
title: "ORA-01578 and ORA-26040: The Restore Worked. The NOLOGGING Load Didn't Come Back."
url: "https://dev.to/uptimearchitect/ora-01578-and-ora-26040-the-restore-worked-the-nologging-load-didnt-come-back-48lf"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-14T23:35:14Z"
metadata:
  tag: "devops"
---

# ORA-01578 and ORA-26040: The Restore Worked. The NOLOGGING Load Didn't Come Back.

> Source: devto | Category: news | 2026-12-14T23:35:14Z

Block corruption on Oracle AI Database 26ai, measured: a damaged block fails with ORA-01578 while COUNT(*) still works, the next RMAN backup refuses to run, and block media recovery fixes it in seconds. A NOLOGGING load after the last backup is different: the restore and recovery report nothing, the table then fails with ORA-26040, VALIDATE says OK, the backups go on, and the rows are gone. With a lab on Oracle Database Free 26ai that proves each step.

Reactions: 0
