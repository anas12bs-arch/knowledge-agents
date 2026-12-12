---
title: "[eff] Certbot 5.11.0, Out Now, Strengthens the Web’s Encryption"
url: "https://www.eff.org/deeplinks/2026/12/certbot-5110-out-now-strengthens-webs-encryption"
source: "legal"
category: "legal"
tags: ["legal", "privacy", "compliance", "gdpr", "regulation", "eff"]
date: "2026-12-12T10:09:43Z"
metadata:
  {}
---

# [eff] Certbot 5.11.0, Out Now, Strengthens the Web’s Encryption

> Source: legal | Category: legal | 2026-12-12T10:09:43Z

Certbot 5.11.0, Out Now, Strengthens the Web’s Encryption

Last week we wrote about    the changes to the security of popular encryption algorithms    and how    we were prioritizing getting Certbot users onto stronger certificates   . On Tuesday, we followed through with the release of Certbot 5.11.0. Starting with this version, most users’ certificates will be automatically upgraded to the stronger    elliptic curve    P-384 when their certificates are due for renewal.  
  Certbot 5.11.0 is available for download on all distribution channels we can push updates to directly:    snap   ,    Docker   , and    PyPI   . We are also actively working with the major Linux distributions of Debian, Ubuntu, and EPEL (which serves RHEL-based distributions) to backport the switch to P-384 to the versions of Certbot in their repositories. As of writing, this is still a work in progress, but they’ve all agreed to work with us on this and we’re grateful for their quick efforts here.  
  What to Check Now  
  If you administer a web server, the most important thing for you to do is to   make sure you’re installing software updates  . The web is rapidly moving towards stronger encryption algorithms and you need to install updates as they become available if you want your sites to continue to work and be secure. That includes updating your operating system to be on the latest version, as older systems may not get all the latest features backported.   
  Keeping Certbot updated is most easily accomplished by installing it through the snap package which automatically stays up-to-date  , but this can also be done through the other distribution methods described above with various    tradeoffs   . For example, EPEL tends to be only a few Certbot versions behind, but other Linux distributions that are more focused on stability tend not to upgrade its Certbot version once the operating system is shipped.  
  If you want to make sure your version of Certbot is updated now while the Linux distributions are still working to backport this change
