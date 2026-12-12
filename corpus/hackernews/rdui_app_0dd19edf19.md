---
title: "Show HN: RDUI – Reaction Diffusion Sandbox (WebGPU)"
url: "https://rdui.app"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-12T10:09:47Z"
metadata:
  score: "12"
---

# Show HN: RDUI – Reaction Diffusion Sandbox (WebGPU)

> Source: hackernews | Category: news | 2026-12-12T10:09:47Z

Score: 12 | Comments: 2

I had this playful dream of making a UI toolkit that uses reaction-diffusion as its building blocks. I imagined organic window-blobs that press into each other and stick together like soap bubbles, and solitons emitted when you click things, scurrying around and triggering things to happen. Fluid sims and all kinds of solitons, waves and ripples are normal fixtures in the reaction-diffusion world. It&#x27;s not a heaps serious idea, but I think it could be really fun!<p>I&#x27;ve contributed to GollyGang&#x2F;Ready, a VTK&#x2F;OpenCL app that runs RD simulations from .vti scene files. With Claude Code, I turned a lot of my Ready scenes into a web app, so now we can play with RD on any desktop (best with a GPU) or a newish phone. It is still licensed with GPL3, same as Ready.<p>The source is here: <a href="https:&#x2F;&#x2F;github.com&#x2F;danwills&#x2F;rdui" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;danwills&#x2F;rdui</a><p>And there&#x27;s a landing-page with clips here: <a href="https:&#x2F;&#x2F;danwills.github.io&#x2F;rdui&#x2F;" rel="nofollow">https:&#x2F;&#x2F;danwills.github.io&#x2F;rdui&#x2F;</a><p>The magnifying-glass in the &#x27;Rules&#x27; menu finds anything by name.. some of the interesting experiments are:<p>- Saturable Schrödinger: Has some lovely oscillating solitons. The Stamp tool has a soliton maker for this rule, so you can place them and collide them.. for example in &quot;Schrödinger soliton collisions&quot; - super fun, and it genuinely improved my intuition about how waves can behave like particles when trapped in a soliton!<p>- Sand: the series ended with some (IMO) very beautiful results.<p>- U cavity 6 (empties its cavity sooner): run at 512px or bigger, it reliably keeps cycling through its planned events!<p>WebGPU should work by default in Chrome and Edge on Windows, Mac and Android. Firefox works but is slower, and Safari should work from iOS&#x2F;macOS 26. Chrome on Linux needs flags, so here&#x27;s a command that opens it in its own profile:<p><pre><code>  google-chrome-stable --user-data-dir=$HOME&#x2F;.config&#x2F;chrome-webgpu --enable-unsafe-webgpu --use-angle=vulkan --enable-features=Vulkan,VulkanFromANGLE,DefaultANGLEVulkan --new-window &quot;https:&#x2F;&#x2F;rdui.app&quot;

</code></pre>
I&#x27;d love to hear any thoughts or ideas! And I&#x27;d also love to collaborate with anyone who&#x27;s interested! (email in my profile)
