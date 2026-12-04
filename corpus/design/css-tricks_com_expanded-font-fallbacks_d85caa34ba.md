---
title: "[css-tricks] Expanded Font Fallbacks"
url: "https://css-tricks.com/expanded-font-fallbacks/"
source: "design"
category: "design"
tags: ["design", "ux", "ui", "frontend", "css-tricks"]
date: "2026-12-04T08:58:15Z"
metadata:
  {}
---

# [css-tricks] Expanded Font Fallbacks

> Source: design | Category: design | 2026-12-04T08:58:15Z

Expanded Font Fallbacks

I&#8217;m replacing the heading font in a project with a new variable file. Easy enough to register the new font with  @font-face  right? 
  @font-face {
  font-family: "NewFont";
  src: url("./fonts/NewFont-Variable.woff2") format("woff2") tech(variations);
  font-display: swap;
  font-weight: 200 700;
}  
 It&#8217;s declared on &#8230; 
 
   Expanded Font Fallbacks  originally handwritten and published with love on  CSS-Tricks . You should really  get the newsletter  as well.
