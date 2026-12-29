---
title: "Show HN: Stem Fission, a new music source separation model"
url: "https://github.com/facebookresearch/stem-fission"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-29T03:17:49Z"
metadata:
  score: "73"
---

# Show HN: Stem Fission, a new music source separation model

> Source: hackernews | Category: news | 2026-12-29T03:17:49Z

Score: 73 | Comments: 22

Hello all! I’m Reuben, and I lead the team that made Stem Fission, a new music source separation model. It takes a song and separates out the vocals&#x2F;drums&#x2F;bass&#x2F;other instruments inside of it.<p>Some of you might remember Demucs, a previous separation model published by Meta (although that was made by a different team). The field has advanced a lot since that was published, and we worked hard to see how far we could push the quality boundary now.<p>Stem Fission achieves a new state-of-the-art result on the MUSDB18-HQ benchmark. But the result I&#x27;m personally most excited about is from our blind listening test. We collected hundreds of ratings from human listeners on the quality of vocal stems, and people rated the outputs of our model just as highly as the ground truth stems (and much higher than prior models).<p>We recently published a research paper on this, and now we’re extremely happy to be open sourcing the weights + inference code under the MIT license! I&#x27;d love to hear what you think, what you end up using it for, and if it falls short of other models for anything. Happy to answer questions!<p>Paper: <a href="https:&#x2F;&#x2F;arxiv.org&#x2F;abs&#x2F;2612.27694" rel="nofollow">https:&#x2F;&#x2F;arxiv.org&#x2F;abs&#x2F;2612.27694</a>
GitHub: <a href="https:&#x2F;&#x2F;github.com&#x2F;facebookresearch&#x2F;stem-fission" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;facebookresearch&#x2F;stem-fission</a>
Hugging Face: <a href="https:&#x2F;&#x2F;huggingface.co&#x2F;facebook&#x2F;stem-fission" rel="nofollow">https:&#x2F;&#x2F;huggingface.co&#x2F;facebook&#x2F;stem-fission</a>
