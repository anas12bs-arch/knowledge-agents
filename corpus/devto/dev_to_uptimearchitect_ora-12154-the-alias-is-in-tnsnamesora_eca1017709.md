---
title: "ORA-12154: The Alias Is in tnsnames.ora. The Client Is Reading a Different File."
url: "https://dev.to/uptimearchitect/ora-12154-the-alias-is-in-tnsnamesora-the-client-is-reading-a-different-file-3p7g"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-20T20:44:02Z"
metadata:
  tag: "devops"
---

# ORA-12154: The Alias Is in tnsnames.ora. The Client Is Reading a Different File.

> Source: devto | Category: news | 2026-12-20T20:44:02Z

Why ORA-12154 'TNS:could not resolve the connect identifier specified' happens when the alias is in tnsnames.ora, measured with the 26ai client: which tnsnames.ora wins (TNS_ADMIN replaces the Oracle home's, ~/.tnsnames.ora overrides both, the current directory is ignored), the invisible causes (a leading space, a BOM, NAMES.DEFAULT_DOMAIN, an @ in the password), why a firewall reset shows up as ORA-12541 'no listener', and why a silent drop costs 20 seconds per connection. With a lab that proves each step.

Reactions: 0
