---
title: "ORA-12516 and ORA-00020: The App Server Came Back. Its Old Connections Never Left."
url: "https://dev.to/uptimearchitect/ora-12516-and-ora-00020-the-app-server-came-back-its-old-connections-never-left-3e35"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-08T11:16:41Z"
metadata:
  tag: "devops"
---

# ORA-12516 and ORA-00020: The App Server Came Back. Its Old Connections Never Left.

> Source: devto | Category: news | 2026-12-08T11:16:41Z

What a connection storm looks like on Oracle AI Database 26ai, measured: the application gets ORA-12516 and ORA-12537 while ORA-00020 only reaches the alert log, PROCESSES can't be raised without a restart even though V$PARAMETER says it can, a crashed app server leaves its sessions behind and the restarted one can't open its pool, SQLNET.EXPIRE_TIME only covers new connections, and a PDB SESSIONS cap fails logins with ORA-12523 and ORA-28547. With a lab on Oracle Database Free 26ai that proves each step.

Reactions: 0
