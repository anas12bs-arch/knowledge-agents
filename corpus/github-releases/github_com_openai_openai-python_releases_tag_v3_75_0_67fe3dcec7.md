---
title: "openai/openai-python v3.75.0 released"
url: "https://github.com/openai/openai-python/releases/tag/v3.75.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "openai-python"]
date: "2026-12-22T21:01:09Z"
metadata:
  repo: "openai/openai-python"
  version: "v3.75.0"
---

# openai/openai-python v3.75.0 released

> Source: github-releases | Category: changelog | 2026-12-22T21:01:09Z

## openai/openai-python — v3.75.0

## [3.75.0](https://github.com/openai/openai-python/compare/v3.74.1...v3.75.0) (2026-12-22)


### Features

* **api:** add model family and API source cost filters ([#4434](https://github.com/openai/openai-python/issues/4434)) ([0f1856b](https://github.com/openai/openai-python/commit/0f1856bcae86860967a1025f242cc92c9aae57e5))
* **api:** support image edits by saved request ID or image reference ([#4543](https://github.com/openai/openai-python/issues/4543)) ([309c255](https://github.com/openai/openai-python/commit/309c25535c453c73124d7e5fa7e1cd10e0ebe759))
* **embeddings:** share verified billing pauses across async workers ([#4528](https://github.com/openai/openai-python/issues/4528)) ([16c8f48](https://github.com/openai/openai-python/commit/16c8f487853b7a69793ac5ab35104e3178a24d73))
* **examples:** pace Responses workers sharing rate limits ([#4512](https://github.com/openai/openai-python/issues/4512)) ([f1bed0b](https://github.com/openai/openai-python/commit/f1bed0b29f822c69cb6a915856440b3c64ad69cc))
* **examples:** share verified billing pauses across embedding workers ([#4511](https://github.com/openai/openai-python/issues/4511)) ([d698833](https://github.com/openai/openai-python/commit/d6988336872dff5dea0b4c030fdc8ee951ce3b8d))
* **examples:** share verified billing pauses across Responses workers ([#4524](https://github.com/openai/openai-python/issues/4524)) ([de8493f](https://github.com/openai/openai-python/commit/de8493fc149643b6cd84e5fb3d097d3d2ead0ace))
* set a deadline for server-directed 429 retries ([#4544](https://github.com/openai/openai-python/issues/4544)) ([e492c71](https://github.com/openai/openai-python/commit/e492c7123e5eb0b198130307a176d25fc107c85f))


### Bug Fixes

* **embeddings:** preserve a second billing denial from a recovery probe ([#4532](https://github.com/openai/openai-python/issues/4532)) ([4bcb889](https://github.com/openai/openai-python/commit/4bcb889e113db223b1cf53fd71d819347420df8d))
* encode disjoint Pydantic tagged unions with anyOf ([#4531](https://github.com/openai/openai-python/issues/4531)) ([e577c4e](https://github.com/openai/openai-python/commit/e577c4efa943465b8bebca81345bc3f86116b065))
* **examples:** check legacy Chat image URLs at their original path ([#4530](https://github.com/openai/openai-python/issues/4530)) ([222b554](https://github.com/openai/openai-python/commit/222b5549ae6e016b1dae31b78ebb59a88bff3ea7))
* **examples:** direct organization spend limit notices to the right owner ([#4519](https://github.com/openai/openai-python/issues/4519)) ([ba1894f](https://github.com/openai/openai-python/commit/ba1894f155e8a94d5e621f98f9be713302018703))
* **examples:** honor long decimal waits in both rate-limit queues ([#4527](https://github.com/openai/openai-python/issues/4527)) ([09f0c38](https://github.com/openai/openai-python/commit/09f0c38b5813b60b197fb338387266e07dcdb445))
* **examples:** honor rate-limit waits for peers when retries stop ([#4521](https://github.com/openai/openai-python/issues/4521)) ([177ea3d](https://github.com/openai/openai-python/commit/177ea3d3e3bac0cbe0dd1bd39ba53b4b3af4f9fc))
* **examples:** keep ambiguous embedding billing replies out of retries and pauses ([#4522](https://github.com/openai/openai-python/issues/4522)) ([2b63d56](https://github.com/openai/openai-python/commit/2b63d56f076d2d79af036729efd11d026252e42a))
* **examples:** keep ambiguous Flex replies out of the retry queue ([#4513](https://github.com/openai/openai-python/issues/4513)) ([223eabe](https://github.com/openai/openai-python/commit/223eabe3aa2df9414021062b476f0c50a7afcb3a))
* **examples:** keep conflicting embedding throttles out of retries ([#4514](https://github.com/openai/openai-python/issues/4514)) ([0d8e91f](https://github.com/openai/openai-python/commit/0d8e91fd24caf91235f3f831e7e756fd4ec045fe))
* **examples:** keep embedding jobs running when a billing denial names another scope ([#4509](https://github.com/openai/openai-python/issues/4509)) ([6eac0e8](https://github.com/openai/
