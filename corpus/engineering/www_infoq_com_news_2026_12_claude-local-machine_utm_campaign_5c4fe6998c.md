---
title: "[infoq] Do You Know What Claude Installs on Your Local Machine While You’re Not Looking?"
url: "https://www.infoq.com/news/2026/12/claude-local-machine/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-12-27T07:56:06Z"
metadata:
  {}
---

# [infoq] Do You Know What Claude Installs on Your Local Machine While You’re Not Looking?

> Source: engineering | Category: engineering | 2026-12-27T07:56:06Z

Do You Know What Claude Installs on Your Local Machine While You’re Not Looking?

Giorgio Natili's audit of Claude Desktop on macOS found 23.6 GB of local data, including a 19 GB Ubuntu virtual machine used by Cowork mode. Only about 318 MB was user work. Deleting the VM's root image only triggers a rebuild. Natili recommends extracting session outputs and configurations before removing the session disk.   By Olimpiu Pop
